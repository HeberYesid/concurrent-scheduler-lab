# Concurrent Scheduler Lab

[Leer en español](README.md)

A Java simulator that compares linear, exponential, and step priority aging. Use the console or the optional React dashboard to explore how waiting affects effective priority and scheduling metrics.

## Run locally

Use JDK 17 and Maven 3.8+. From the root:

```bash
mvn clean test
mvn -q -DskipTests compile exec:java "-Dexec.mainClass=com.proyecto.Main"
```

For the dashboard, start Spring Boot with `mvn spring-boot:run` in one terminal. In another terminal, use Node.js 24 and npm:

```bash
cd frontend
npm ci --ignore-scripts
npm run dev
```

Open the URL printed by Vite. The development proxy sends `/api` requests to Spring Boot on port 8080. Set a seed in the dashboard to compare strategies on the same synthetic workload.

## Architecture and decisions

```mermaid
flowchart LR
    UI["React dashboard"] -->|"POST /api/simulate"| API["Spring Boot controller"]
    CLI["Console entry point"] --> S["Scheduler service"]
    API --> S
    S --> H["Binary max-heap"]
    S --> A["Linear, exponential or step aging"]
    S --> M["Wait metrics and execution records"]
```

- The [heap ADR](docs/adr/ADR-001.md) describes extracting the highest effective priority and rebuilding the heap when waiting changes priorities.
- The [strategy ADR](docs/adr/ADR-002.md) explains how the same scheduler can run alternative aging rules.
- The [domain and pipeline ADR](docs/adr/ADR-003.md) records the boundaries around scheduling, storage and I/O.

## Tests, benchmarks and CI

The [Java tests](src/test/java) include JUnit integration tests and jqwik properties for heap and scheduler behavior. The [JMH benchmark](src/main/java/com/proyecto/benchmark/SchedulerBenchmark.java) exercises synthetic inputs from 1,000 to 500,000 processes and uses a static-priority queue as one baseline. The baseline omits aging work, so interpret the comparison accordingly.

[Frontend CI](.github/workflows/frontend.yml) runs the locked npm install, lint, and build on Node.js 24 for pull requests that touch the frontend or workflow. Run the Maven suite separately.

## Limits

The scheduler simulates tasks and yields experimental metrics for synthetic workloads. The benchmarks are machine-dependent. Treat aging interval calibration as an open question and refer to the [technical analysis](analisis_scheduler_concurrente.md) for its assumptions.
