# Performance Conventions

Apply these conventions to production services, workers, data access, browser applications and resource-sensitive tooling.

For the accessible explanation of performance as a system quality and delivery concern, read [Quality Perspectives](../../../IT/shared/reference/catalogues/qualities.md) and [Guidance for Tech Leads](../../../IT/foundations/guidance-for-tech-leads.md).

## Define the target

Before optimising, record the representative workload, data size, concurrency, throughput target, latency target and resource budget. Use percentile latency, including p95 and p99, rather than averages alone.

## Measure

- Measure CPU, memory, allocation, I/O, startup, throughput, latency and saturation.
- Use production-like data shape and realistic dependency behaviour.
- Compare alternatives on the same hardware, runtime versions, configuration and workload.
- Repeat measurements and record variance, environment and implementation details.
- Benchmark the complete service path when making capacity claims; a language microbenchmark is not a deployment plan.
- Establish regression thresholds for important workloads.

## Resource discipline

- Fix algorithmic, query and allocation problems before adding infrastructure.
- Bound work and input size at trust boundaries.
- Do not add caching, parallelism, batching or replicas without measuring their cost and benefit.
- Treat memory pressure, garbage collection, connection pools and queue growth as performance behaviour.
- Re-measure after changing runtime, libraries, persistence, deployment or concurrency settings.

## First load of browser applications

The first load is a requirement, not polish: a visitor waits for everything on the first-load path before they can act, and each reasonable addition makes it a little slower until the product is unusable. Set a first-load budget when the application is created (time to ready for input, bytes before ready, calls before ready, sequential round trips), measure it on a cold cache and a realistic network, and treat a regression as a defect.

- Put on the first-load path only what the first screen proves it needs. Load a heavy library or a rarely used feature when it is first rendered or first used (a route, a deferred view or a dynamic import), not when the application starts.
- Keep dependency direction honest: a container must not statically import the engine of a view it shows only sometimes.
- Hoist contracts and pure logic into base classes freely, but keep libraries out of base classes, barrel files (`index.ts`) and shared modules. Everything that inherits from or imports them pays for the library; put it in the leaf implementation that uses it.
- Prefer one pre-assembled startup request to many small ones, and run independent requests in parallel. Do not build a staircase of calls that wait on each other without a real data dependency.
- Do not run a start-up routine to register something that can be registered by key and loaded on first use.
- Do not make the first screen wait on a third-party host.
- Guard the budget with an automated check so new work cannot add it back unnoticed.

Report both the improvement and the remaining bottleneck.
