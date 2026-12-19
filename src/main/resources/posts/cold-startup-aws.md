---
title: AWS Lambda Cold Starts and Spring Boot
date: 2026-12-19
tags: [aws, lambda, java, spring boot, performance]
---

# AWS Lambda cold starts, explained

AWS Lambda runs your code in execution environments that the Lambda service creates and manages. Understanding what happens between deployment and an invocation helps explain cold starts—and which Spring Boot optimizations are likely to help.

## From deployment to the first request

Deployment uploads a function package (for example, a ZIP containing a Java application) and its configuration. You can publish an immutable function version from that deployment when you need versioned releases. Deployment does not normally mean that one execution environment stays running and ready forever. When an invocation arrives, Lambda routes it to an available environment or prepares one. Lambda may sometimes prepare environments ahead of an invocation, but applications should not rely on that behavior.

This simplified diagram shows an on-demand invocation with no ready environment:

```text
Build and deploy
    |
    v
Lambda stores code, runtime, and configuration
    |
    | First invocation arrives; no ready environment is available
    v
Lambda prepares an isolated execution environment
    |
    +--> Starts extensions
    +--> Starts the Java runtime
    +--> Loads function code and runs initialization
    |       +--> Creates the Spring application context
    |       +--> Configures beans and other application components
    |
    v
Lambda invokes the handler with the event
    |
    v
Environment may be frozen and reused, or eventually shut down
```

In the standard Lambda lifecycle, initialization includes starting extensions, bootstrapping the runtime, and running function initialization code. For a Java function, initialization includes loading classes and running static or framework startup code. A Spring application commonly creates its application context here: component scanning, auto-configuration, bean creation, and other startup work can all contribute.

The function must also be packaged for Lambda's invocation model. A traditional Spring Boot web application that starts an embedded server and listens on port 8080 is not, by itself, a Lambda handler. It needs a Lambda-compatible handler or adapter—for example, an adapter for Spring Cloud Function or Spring MVC/API Gateway events.

After an invocation completes, Lambda can freeze the environment and reuse it for later requests. Reuse is an optimization, not a guarantee: an environment can be shut down at any time, and another invocation may run in a different environment. Do not rely on in-memory state to persist between requests.

## What is a cold start?

A cold start is the additional work required when Lambda needs a new execution environment rather than one that is already initialized. It is not necessarily the first request ever sent to a function: scale-out, inactivity, deployments, or other lifecycle events can cause later requests to encounter a cold start too.

For a Java Spring Boot function, the startup portion can include:

- Preparing the execution environment and loading the deployment package.
- Starting extensions and the Java runtime.
- Loading application classes and dependencies.
- Creating the Spring application context and its beans.
- Any initialization work your application performs, such as reading configuration or connecting to a service.

The end-to-end delay observed by a caller can also include the trigger path—for example, API Gateway, networking, or an event source. Cold-start latency varies with the deployment package, runtime, memory setting, initialization work, and AWS-side conditions. A warm invocation skips most one-time environment and application initialization, but still includes the handler's own work and the surrounding service path.

```text
Cold invocation latency
    = environment preparation
    + runtime and extension startup
    + application initialization (including Spring)
    + handler work
    + trigger and network overhead

Warm invocation latency
    = handler work
    + trigger and network overhead
```

For standard on-demand initialization, Lambda initially gives the Init phase a limited time window. If initialization does not finish in that window, Lambda can retry initialization when the first invocation arrives, subject to the function's configured timeout. Provisioned Concurrency and SnapStart have different initialization lifecycles and limits.

## Ways to reduce startup time in Spring Boot

### Start with measurement

Measure the deployed function, not just a local `main()` startup. Compare cold and warm invocations and examine latency percentiles such as p50, p95, and p99. In CloudWatch logs, look for `Init Duration` in the `REPORT` line; `INIT_REPORT` is also available for cases such as SnapStart, Provisioned Concurrency, and initialization failures. Include the real trigger and downstream services in the test, and repeat it after configuration changes.

### Use SnapStart for Java when it fits

Lambda SnapStart initializes a published function version and saves a snapshot of its initialized memory and disk state. Lambda can then restore new environments from that snapshot rather than initializing the application from scratch. It supports Java managed runtimes starting with Java 11, and is often a strong option for Java applications with expensive startup such as Spring Boot.

SnapStart requires a published version and an alias or version-qualified invocation; it does not apply to `$LATEST`. It cannot be combined with Provisioned Concurrency. Before enabling it, review initialization for snapshot-safety:

- Avoid generating unique IDs, random seeds, or other per-environment values before the snapshot if those values must be unique after restore.
- Do not assume network connections opened during initialization remain valid after restore; validate or re-establish them.
- Refresh temporary credentials, expiring tokens, and time-sensitive cached values when needed.
- Use SnapStart runtime hooks when initialization or restore work must happen at a specific lifecycle point.

### Consider Provisioned Concurrency for strict latency targets

Provisioned Concurrency keeps a configured number of environments initialized and ready. It is useful for predictable, latency-sensitive traffic, but adds cost and must be configured on a published version or alias that receives the traffic. It is a different trade-off from SnapStart: it keeps environments ready rather than restoring them from snapshots.

### Reduce Spring and application initialization work

- Remove dependencies and auto-configurations the function does not use; a smaller classpath can mean less class loading and fewer startup tasks.
- Keep component scanning focused. Avoid creating large numbers of beans or doing expensive work in constructors and initialization callbacks.
- Avoid network calls, database migrations, or loading large datasets during application startup unless the function truly requires them before it can serve any request.
- Reuse thread-safe clients and immutable configuration across invocations, but ensure secrets and temporary credentials are refreshed appropriately.
- Consider Spring Boot AOT processing to prepare application metadata at build time. Test it with the Lambda adapter and all required libraries.
- Consider a GraalVM native image if startup and memory goals justify it. Native builds can reduce JVM startup and memory overhead, but require compatible dependencies, extra build steps, and careful benchmarking; they are not automatically the best choice.
- Use lazy initialization selectively. It can reduce startup work, but may move that work onto the first request that needs a bean and make that request slower.

### Tune the Lambda configuration

Lambda allocates more CPU as memory is increased. Test several memory settings: a higher setting can reduce Java and Spring initialization time enough to lower total execution time, though it may increase cost. Use representative cold-start and warm workloads when comparing configurations.

Keep the deployment artifact and any extensions lean. Extensions run in the execution environment and can add their own initialization work. If the function uses a database, account for Lambda scaling and connection limits: avoid eagerly opening unnecessary connections, size pools for the expected concurrency, and consider Amazon RDS Proxy where appropriate.

## A practical optimization sequence

```text
Measure real cold and warm latency
              |
              v
Remove unnecessary startup work and dependencies
              |
              v
Benchmark memory and packaging options
              |
              v
Try SnapStart (Java) and verify snapshot safety
              |
              v
Use Provisioned Concurrency if the latency target
still requires continuously ready environments
```

Choose the least complex option that meets the service's latency and cost goals. For a Spring Boot Lambda, SnapStart and reducing unnecessary initialization are good starting points; Provisioned Concurrency is an option when a stricter latency target justifies its ongoing cost.

## Further reading

- [Lambda execution environment lifecycle](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtime-environment.html)
- [Improving startup performance with Lambda SnapStart](https://docs.aws.amazon.com/lambda/latest/dg/snapstart.html)
- [Configuring Provisioned Concurrency](https://docs.aws.amazon.com/lambda/latest/dg/provisioned-concurrency.html)
- [Spring Boot Ahead-of-Time processing](https://docs.spring.io/spring-boot/reference/packaging/aot.html)