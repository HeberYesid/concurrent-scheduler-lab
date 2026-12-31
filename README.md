# Scheduler concurrente · Prioridad y tiempo de espera

[Read in English](README.en.md)

¿Qué ocurre con una tarea de baja prioridad si nunca dejan de llegar tareas urgentes? Este laboratorio en Java compara tres maneras de aumentar su prioridad mientras espera.

[Motor de envejecimiento](src/main/java/com/proyecto/domain/algorithm/AgingEngine.java) · [Benchmark JMH](src/main/java/com/proyecto/benchmark/SchedulerBenchmark.java)

Para explorar el diseño, lee [por qué se eligió la cola de prioridad](docs/adr/ADR-001.md) y [cómo se intercambian las estrategias](docs/adr/ADR-002.md). Para ejecutar las pruebas locales usa `mvn clean test` con Java 17 y Maven.

## Arquitectura actual

```mermaid
flowchart LR
    UI["Panel React"] -->|"POST /api/simulate"| API["Controlador Spring Boot"]
    CLI["Consola"] --> S["Servicio de planificación"]
    API --> S
    S --> H["Heap binario de máximos"]
    S --> A["Aging lineal, exponencial o por pasos"]
    S --> M["Métricas y registros de ejecución"]
```

El [ADR de la cola](docs/adr/ADR-001.md) describe el uso del heap para extraer la prioridad efectiva más alta y reordenar tras aplicar aging. El [ADR de estrategias](docs/adr/ADR-002.md) explica cómo se intercambian las reglas de prioridad dentro del mismo servicio.

## Panel web opcional

Desde la raíz, inicia la API con `mvn spring-boot:run`. Con Node.js 24 y npm, ejecuta en otra terminal:

```bash
cd frontend
npm ci --ignore-scripts
npm run dev
```

Abre la URL que indica Vite. Su proxy envía `/api` al backend en el puerto 8080. Una semilla fija permite repetir la carga sintética y comparar estrategias.

La [CI del frontend](.github/workflows/frontend.yml) instala dependencias fijadas y ejecuta lint y build en solicitudes de cambio que tocan esa carpeta o el flujo. Ejecuta las pruebas Java localmente con `mvn clean test`.

El laboratorio simula tareas y obtiene métricas sobre cargas sintéticas. Los tiempos de JMH dependen del equipo y la calibración de `agingInterval` sigue abierta. Consulta los supuestos en el [análisis técnico](analisis_scheduler_concurrente.md).

## Características

- Scheduling basado en prioridad efectiva.
- Estrategias de aging lineal, exponencial y por pasos.
- Modelos de dominio inmutables para procesos, métricas y resultados.
- Repositorio en memoria e IO por consola.
- Pruebas unitarias, de propiedad, integración y benchmark con JMH.

## Requisitos

- Java 17
- Maven 3.8+

## Estructura

- `src/main/java/com/proyecto/Main.java`: punto de entrada de la simulación.
- `src/main/java/com/proyecto/domain`: reglas de negocio, modelos y algoritmos.
- `src/main/java/com/proyecto/infrastructure`: IO y persistencia en memoria.
- `src/main/java/com/proyecto/benchmark/SchedulerBenchmark.java`: benchmarks JMH.
- `src/test/java`: pruebas automatizadas.
- `docs/adr`: decisiones de arquitectura.
- `analisis_scheduler_concurrente.md`: análisis formal del problema y de la solución.

## Cómo ejecutar

### Compilar y probar

```bash
mvn clean test
```

### Empaquetar

```bash
mvn clean package
```

### Ejecutar la simulación principal

La clase principal es `com.proyecto.Main`.

En PowerShell, el argumento del plugin debe ir entre comillas:

```powershell
mvn -q -DskipTests compile exec:java "-Dexec.mainClass=com.proyecto.Main"
```

En bash o shells compatibles, también funciona la forma clásica:

```bash
mvn -q -DskipTests compile exec:java -Dexec.mainClass=com.proyecto.Main
```

## Benchmarks

El benchmark principal está en `com.proyecto.benchmark.SchedulerBenchmark`. Evalúa escalas de 1.000 a 500.000 procesos y compara el scheduler con un baseline de cola de prioridad estática.

## Pruebas

El proyecto incluye:

- pruebas de dominio y validación de modelos,
- pruebas del heap y de las estrategias de aging,
- pruebas de integración del scheduler,
- pruebas de propiedad con jqwik,
- pruebas de benchmark asociadas a JMH.

## Documentación adicional

- `docs/adr/ADR-001.md`
- `docs/adr/ADR-002.md`
- `docs/adr/ADR-003.md`
- `docs/adr/ADR-004.md`
- `analisis_scheduler_concurrente.md`

## Nota

Si ejecutas `mvn exec:java` por primera vez, Maven puede descargar el plugin correspondiente automáticamente. Si prefieres, también puedes abrir el proyecto en tu IDE y ejecutar `com.proyecto.Main` directamente.
