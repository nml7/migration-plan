# Local Modernization Guide for a Frozen Java Monolith Used by Spring Applications

This guide describes a practical, **local-only** approach to modernizing a large, frozen Java monolith that is consumed by multiple Spring-based applications.

Constraints:

- The monolith library **cannot be changed in pilot/production**, but you **can modify it locally**.
- Test environments are weak; most work happens on **developer machines**.
- Consumer applications are **Spring (Boot) based**.
- Goal is to:
  - Understand actual usage of the monolith.
  - Identify dead / rarely used code.
  - Generate characterization tests from real flows.
  - Create a safety net for future refactoring and modularization.

We achieve this with **local instrumentation + tracing + test generation**, without requiring any initial tests or production changes.

---

## 1. Overview of the Approach

At a high level, the workflow is:

1. Build an **instrumented local variant** of the monolith (never deployed to production).
2. Run consumer Spring apps locally against this variant.
3. Use **Java agents** and **in-monolith probes** to capture:
   - Which monolith code is executed.
   - Concrete input/output pairs for key entry points.
   - Call flows across app → monolith → DB.
4. Generate **characterization tests** from captured data.
5. Use coverage and traces to:
   - Identify dead or low-value code.
   - Plan extractions and refactors safely.

This lets you modernize around a frozen production monolith using only local tooling and code.

---

## 2. Instrumentation Building Blocks

We rely on three main mechanisms:

- **JaCoCo Java agent** for code coverage.
- **OpenTelemetry Java agent** for call-flow tracing.
- **Local probe layer** inside the monolith for input/output capture.
- Optionally, a **traffic capture & replay agent** like AREX.

### 2.1. JaCoCo: Runtime Coverage

JaCoCo is a free code coverage library for Java that provides an agent you can attach at JVM startup to collect coverage data during any run (including local manual testing). See the official site for downloads and documentation: [JaCoCo Java Code Coverage Library](https://www.eclemma.org/jacoco/).

You will use the **JaCoCo agent** (`jacocoagent.jar`) to see which classes/methods/lines in the monolith are executed when the Spring apps run locally.

### 2.2. OpenTelemetry Java Agent: Auto-Instrumentation

The OpenTelemetry Java instrumentation project provides a **Java agent JAR** that can be attached to any Java 8+ application. It dynamically injects bytecode to capture telemetry (traces, metrics, logs) from many popular libraries and frameworks, including Spring and JDBC, without code changes. See:

- GitHub project: [open-telemetry/opentelemetry-java-instrumentation](https://github.com/open-telemetry/opentelemetry-java-instrumentation)
- Spring Boot specific guide: [OpenTelemetry Java Agent for Spring Boot](https://uptrace.dev/blog/opentelemetry-java-agent-spring-boot)
- Deployment-focused setup guide: [Java & Spring Boot OpenTelemetry Setup Guide (SigNoz)](https://signoz.io/docs/instrumentation/java/opentelemetry-java/)

You will use this agent to get **end-to-end traces** showing how Spring endpoints call into the monolith, what DB operations occur, and which flows are most important.

### 2.3. AREX Agent (Optional): Traffic Capture and Replay

AREX is a lightweight Java agent and framework for **traffic capture and replay** using real-world data (payloads, DB records, cache items) for regression testing. It attaches via `-javaagent`, sits in the background, and records realistic data from live traffic without intrusive code changes. See: [arextest/arex-agent-java](https://github.com/arextest/arex-agent-java).

You can optionally use AREX or similar tools to capture and replay flows for automated test generation.

### 2.4. Custom Probe Layer in the Monolith (Local Only)

Since you can change the monolith locally, you can add a **probe package** that logs inputs/outputs for key methods.

Create a package, for example:

```text
com.yourorg.monolith.probe
```

Add a probe utility:

```java
package com.yourorg.monolith.probe;

import java.io.FileWriter;
import java.io.IOException;
import java.io.PrintWriter;

public final class Probe {

    private static final boolean ENABLED =
        Boolean.parseBoolean(System.getProperty("monolith.probe.enabled", "false"));

    private static final PrintWriter OUT;

    static {
        if (!ENABLED) {
            OUT = null;
        } else {
            try {
                String file = System.getProperty("monolith.probe.output", "probe.log");
                OUT = new PrintWriter(new FileWriter(file, true), true);
            } catch (IOException e) {
                throw new RuntimeException("Failed to init probe output", e);
            }
        }
    }

    public static void record(String entryPoint, Object[] args, Object result, Throwable t) {
        if (!ENABLED || OUT == null) return;

        long now = System.currentTimeMillis();
        String thread = Thread.currentThread().getName();

        OUT.printf("[%d][%s] %s args=%s result=%s exception=%s%n",
                   now, thread, entryPoint,
                   safeToString(args),
                   safeToString(result),
                   t == null ? null : t.getClass().getName());
    }

    private static String safeToString(Object o) {
        try {
            return String.valueOf(o);
        } catch (Exception e) {
            return "<error>";
        }
    }
}
```

Then, at key monolith entry points (service methods, batch entry classes, etc.), wrap the logic:

```java
public class OrderService {

    public Order createOrder(Customer customer, List<Item> items) {
        Object[] args = new Object[]{customer, items};
        Object result = null;
        Throwable error = null;
        try {
            result = doCreateOrder(customer, items); // existing logic
            return (Order) result;
        } catch (Throwable ex) {
            error = ex;
            throw ex;
        } finally {
            Probe.record("OrderService.createOrder", args, result, error);
        }
    }

    private Order doCreateOrder(Customer customer, List<Item> items) {
        // existing implementation
    }
}
```

Because probe logging is controlled by system properties, you can:

- Enable it in **local runs**.
- Keep it effectively disabled for any build that might be packaged for production.

---

## 3. Building a Local Instrumented Monolith Variant

The monolith in production must remain frozen, but locally you can build an **instrumented variant**:

1. Create a local branch or workspace where you add probe calls and supporting classes.
2. Ensure probes are guarded by `monolith.probe.enabled` and default to `false`.
3. Build and install the modified monolith to your local Maven repository:

```bash
mvn clean install -DskipTests
```

4. Configure your consumer Spring apps to depend on this local version (e.g., via `SNAPSHOT` coordinates or a different version suffix).

This variant is only used in local environments. Production continues to use the original frozen artifact.

---

## 4. Running Consumer Spring Apps Locally with Instrumentation

For each Spring consumer application:

1. Ensure it depends on the **instrumented monolith version** you just built.
2. Run it locally with both probes and agents attached.

### 4.1. Example: JaCoCo + OpenTelemetry + Monolith Probes

Assuming you have:

- `jacocoagent.jar`
- `opentelemetry-javaagent.jar`
- A Spring Boot fat JAR `your-app.jar`

Run:

```bash
java \
  -javaagent:/path/to/jacocoagent.jar=destfile=jacoco.exec,includes=com.yourorg.monolith.* \
  -javaagent:/path/to/opentelemetry-javaagent.jar \
  -Dmonolith.probe.enabled=true \
  -Dmonolith.probe.output=/tmp/monolith-probe.log \
  -Dotel.service.name=your-app \
  -Dotel.traces.exporter=logging \
  -jar target/your-app.jar
```

Notes:

- JaCoCo collects coverage for monolith classes matching `com.yourorg.monolith.*`.
- The OpenTelemetry agent auto-instruments Spring MVC, RestTemplate/WebClient, JDBC, and more.
- Probes write structured input/output logs for selected monolith entry points.
- Using `otel.traces.exporter=logging` makes traces visible in the console for local debugging (you can also send OTLP to a local backend if desired).

See the OpenTelemetry Java instrumentation docs for more configuration options and exporters:

- [OpenTelemetry Java Instrumentation (GitHub)](https://github.com/open-telemetry/opentelemetry-java-instrumentation)
- [OpenTelemetry Java Agent for Spring Boot](https://uptrace.dev/blog/opentelemetry-java-agent-spring-boot)
- [Java & Spring Boot OpenTelemetry Setup Guide (SigNoz)](https://signoz.io/docs/instrumentation/java/opentelemetry-java/)

### 4.2. Exercising Flows

With the app running under instrumentation:

- Use curl, Postman, browser, or existing local scripts to hit key endpoints.
- Try to approximate real production flows (if you have sample requests, replay them).

As you exercise the system:

- **JaCoCo** accumulates coverage data in `jacoco.exec`.
- **OpenTelemetry** logs traces showing app → monolith → DB flows.
- **Monolith probes** write entries to `monolith-probe.log` containing entry point names, arguments, results, and exceptions.

---

## 5. Analyzing Coverage and Call Flows

After running the app for a while:

### 5.1. Generate JaCoCo Coverage Reports

Use the JaCoCo CLI to generate an HTML report for the monolith:

```bash
java -jar jacococli.jar report jacoco.exec \
  --classfiles /path/to/monolith/classes \
  --sourcefiles /path/to/monolith/sources \
  --html target/jacoco-report
```

Open `target/jacoco-report/index.html` in a browser:

- Inspect which monolith packages, classes, and methods have execution coverage.
- Zero-coverage methods are candidates for dead or rarely used code (subject to cross-checking across multiple consumer apps).

Refer to the official JaCoCo documentation for more detailed options: [JaCoCo Java Code Coverage Library](https://www.eclemma.org/jacoco/).

### 5.2. Inspect OpenTelemetry Traces

With `otel.traces.exporter=logging`, traces appear in stdout. You might see log entries summarizing:

- Incoming HTTP requests to Spring controllers.
- Downstream calls into the monolith.
- Database queries executed via JDBC or JPA.

For richer visualization, attach the agent and export traces to a local backend such as Jaeger, Zipkin, SigNoz, or Uptrace and follow their setup guides:

- OpenTelemetry Java agent usage: [OpenTelemetry Java Instrumentation (GitHub)](https://github.com/open-telemetry/opentelemetry-java-instrumentation)
- Spring Boot / OTLP export examples: [OpenTelemetry Java Agent for Spring Boot](https://uptrace.dev/blog/opentelemetry-java-agent-spring-boot)
- SigNoz integration: [Java & Spring Boot OpenTelemetry Setup Guide](https://signoz.io/docs/instrumentation/java/opentelemetry-java/)

This gives you an end-to-end view of which monolith calls and DB operations are part of critical flows.

### 5.3. Examine Probe Logs

Inspect `monolith-probe.log` produced by the Probe utility:

- Each line represents a call to a probed entry point (e.g., `OrderService.createOrder`).
- It includes:
  - Timestamp and thread.
  - Entry point name.
  - Serialized arguments.
  - Serialized return value or exception.

You can parse this file programmatically to build a dataset of **input/output pairs** per monolith method.

---

## 6. Generating Characterization Tests from Captured Data

Characterization tests are regression tests that capture **current behavior** so you can refactor safely, even if you dont fully understand the intended business rules.

### 6.1. Test Locations

You can place characterization tests in:

- Each consumer Spring app (using its existing service/facade layer to call the monolith).
- A dedicated test harness project that depends on the monolith and mimics typical usage.

For Spring Boot consumers, a common pattern is to use `@SpringBootTest` with autowired services.

### 6.2. Manual Test Creation from Probe Logs

For a given entry point, e.g. `OrderService.createOrder`, choose one or more representative log entries:

```text
[1691851234567][http-nio-8080-exec-1] OrderService.createOrder args=[Customer{id=C123,...}, [Item{id=I1,qty=2,...}]] result=Order{id=O999,itemCount=2,...} exception=null
```

Create a test in the consumer app:

```java
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;

@SpringBootTest
class OrderServiceCharacterizationTest {

    @Autowired
    private OrderService orderService; // consumer-side service calling monolith

    @Test
    void createOrder_example1() {
        Customer c = new Customer("C123", "Acme", /* other fields based on log */);
        List<Item> items = List.of(new Item("I1", 2 /* other fields */));

        Order result = orderService.createOrder(c, items);

        assertEquals("O999", result.getId());
        assertEquals(2, result.getItemCount());
        // Optionally assert DB state via repositories
    }
}
```

This test:

- Uses inputs observed in real runs.
- Asserts outputs observed in probe logs.
- Locks down behavior so future changes can be validated.

### 6.3. Script-Assisted Generation

To scale up test creation, you can:

1. Write a small script (Python/Java) that parses `monolith-probe.log`.
2. For each entry point, select a handful of examples.
3. Emit JUnit test code (e.g., via templates or code generation libraries).

Then manually review and refine the generated tests before committing them. This balances automation with human oversight.

### 6.4. Optional: Traffic Replay with AREX

Instead of building your own probe format, you can adopt AREX for traffic capture and replay. The AREX agent:

- Attaches via `-javaagent`.
- Captures real data from live traffic.
- Works with an AREX storage service to record and later replay flows for regression testing.

Basic usage (local):

```bash
java \
  -javaagent:/path/to/arex-agent.jar \
  -Darex.service.name=my-service-name \
  -Darex.storage.service.host=localhost:port \
  -jar my-application.jar
```

See the AREX README for more details and standalone/local modes: [arextest/arex-agent-java](https://github.com/arextest/arex-agent-java).

---

## 7. Identifying Dead and Low-Value Code

With coverage and probe data aggregated across multiple consumer apps, you can start to identify code that is effectively unused.

### 7.1. Coverage-Driven Signals

From JaCoCo reports:

- Methods/classes with **zero coverage** across all local runs may be dead or unused.
- Conversely, heavily covered code paths are clearly active.

Be cautious:

- Local coverage is only as representative as the flows you exercise.
- If you have many consumer apps, repeat instrumentation across them and merge JaCoCo `.exec` files for broader visibility.

### 7.2. Probe-Driven Signals

From `monolith-probe.log`:

- Entry points that never appear in logs when exercising multiple apps are strong dead-code candidates.
- Entry points that appear rarely might be low-value or legacy functionality.

Combining both:

- Use coverage to detect **unexecuted implementation details**.
- Use probes to detect **unused public entry points**.

### 7.3. Planning Safe Removal

Even if production remains frozen, you can:

- Maintain a list of candidate dead APIs and implementations.
- Plan deprecation and removal in future versions of the monolith (when organizational constraints permit changes).
- Use characterization tests and coverage data as evidence when proposing removal.

---

## 8. Using the Harness for Modernization

Once you have:

- Characterization tests.
- Coverage maps.
- Trace data.
- Probe logs.

You can start modernizing around the monolith:

### 8.1. Extracting New Modules or Services

For heavily used flows:

1. Design new modules or services that encapsulate the same behavior with cleaner architecture.
2. Implement them with modern Java and Spring practices.
3. Use the existing characterization tests to:
   - Call the new implementation instead of the monolith.
   - Verify outputs match.
4. Gradually switch consumer apps to depend on the new modules/services.

The frozen monolith remains in production until you have enough confidence to reduce or replace it.

### 8.2. Guarding Refactors with Tests

As you refactor monolith code locally or replicate behavior in new components:

- Run characterization tests.
- Check JaCoCo coverage to ensure important paths remain exercised.
- Inspect traces to confirm flows behave as expected.

This reduces the risk of regressions while changing complex legacy logic.

---

## 9. Summary

Under tight constraints (frozen production monolith, weak test environments, multiple Spring consumers), you can still:

- Build an instrumented local monolith with probes.
- Attach JaCoCo and OpenTelemetry Java agents to Spring apps.
- Capture real usage (coverage, traces, inputs/outputs).
- Generate characterization tests.
- Identify dead or low-value code.
- Use this harness to safely guide modernization and eventual replacement.

Key external references used in this guide:

- JaCoCo coverage: [https://www.eclemma.org/jacoco/](https://www.eclemma.org/jacoco/)
- OpenTelemetry Java instrumentation: [https://github.com/open-telemetry/opentelemetry-java-instrumentation](https://github.com/open-telemetry/opentelemetry-java-instrumentation)
- OpenTelemetry Java agent for Spring Boot: [https://uptrace.dev/blog/opentelemetry-java-agent-spring-boot](https://uptrace.dev/blog/opentelemetry-java-agent-spring-boot)
- Java & Spring Boot OpenTelemetry setup: [https://signoz.io/docs/instrumentation/java/opentelemetry-java/](https://signoz.io/docs/instrumentation/java/opentelemetry-java/)
- AREX traffic capture & replay agent: [https://github.com/arextest/arex-agent-java](https://github.com/arextest/arex-agent-java)
