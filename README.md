# Taberna El Gólem Alquímico
### Meta 3.1 — Análisis y Diseño de Sistemas

Simulación de consola que modela la actividad de una taberna mientras demuestra comunicación desacoplada mediante un **Event Bus**. Los componentes reaccionan a pedidos, bebidas, alimentos y música sin invocarse directamente entre sí.

## Descripción del problema

En una taberna coinciden procesos distintos: la barra prepara bebidas, la cocina procesa alimentos, una banda toca música y otros componentes reflejan la actividad. Si cada componente depende directamente de los demás, una modificación obliga a cambiar varias clases y hace más difícil extender el sistema.

## Objetivo

Implementar el patrón **Publisher/Subscriber** con un bus de eventos genérico para reducir el acoplamiento y permitir que nuevos componentes se suscriban a los sucesos que les interesan.

## ¿Cómo funciona?

1. Un componente publica una instancia de evento, como `PedidoRealizadoEvent` o `BandaTocandoEvent`.
2. `EventBus` busca las suscripciones cuyo tipo es compatible con el evento.
3. El bus invoca los manejadores registrados.
4. Los suscriptores procesan el evento y, cuando aplica, publican nuevos sucesos.

En esta implementación, la barra y la cocina manejan pedidos; el panel escucha eventos de forma general, y el sonido y el sistema de humo reaccionan a la banda.

```mermaid
flowchart LR
    P[Pedidos] -->|PedidoRealizadoEvent| B[EventBus]
    B --> R[Barra]
    B --> C[Cocina]
    B --> L[Panel LED]
    BA[Banda] -->|BandaTocandoEvent| B
    B --> S[Sonido]
    B --> H[Sistema de humo]
    B --> L
```

## Características

- Suscripción y baja de manejadores por tipo de evento.
- Distribución compatible con supertipos: un manejador de `Event` puede observar distintos eventos.
- Colecciones concurrentes para el registro de suscriptores.
- Componentes de barra y cocina que trabajan con tareas asíncronas.
- Extensión del escenario con `SistemaDeHumo` como suscriptor independiente.

## Arquitectura y tecnologías

Java estándar; no se encontraron frameworks, base de datos ni servicios externos.

| Paquete | Responsabilidad |
| --- | --- |
| `src/bus/` | Contratos de evento, manejador y `EventBus`. |
| `src/eventos/` | Tipos concretos de sucesos de la simulación. |
| `src/componentes/` | Pedidos, barra, cocina, banda, sonido, panel y humo. |
| `src/Main.java` | Registro de suscripciones y secuencia de la demostración. |

Consulta el [Event Bus](src/bus/EventBus.java), la [interfaz de eventos](src/bus/Event.java), la [simulación principal](src/Main.java) y el [sistema de humo](src/componentes/SistemaDeHumo.java).

## Requisitos e instalación

Se requiere JDK 17 o superior. El repositorio no incluye Maven, Gradle ni dependencias externas.

## Ejecución

Abre `src/` como proyecto Java en IntelliJ IDEA y ejecuta la clase `Main`. La simulación usa pausas entre escenas para representar actividad concurrente; su duración total depende de esos intervalos.

## Pruebas y estado

No se encontraron pruebas automatizadas. Es una demostración académica de arquitectura basada en eventos, no un sistema real de punto de venta.

## Autoría y licencia

Repositorio personal de `Dierik28`, según propietario e historial. No se identificó archivo de licencia.

