# ADR-002: Monolito modular, arquitectura limpia y CQRS simple

- Estado: propuesta
- Fecha: 2026-12-23

## Decisión

- Una sola aplicación .NET 10 (LTS) que sirve la API y los archivos de Angular 22 desde el mismo origen.
- Cuatro proyectos (`Domain`, `Application`, `Infrastructure`, `Host`) con carpetas por módulo y límites comprobados con pruebas de arquitectura.
- CQRS en el código: interfaces propias para comandos y consultas, con pasos comunes de validación, permiso, transacción (con el estudio) y registro de acceso. Una sola base.
- Tareas en segundo plano dentro del mismo proceso, con una tabla de pendientes en PostgreSQL (`FOR UPDATE SKIP LOCKED`).
- API REST bajo `/api/v1`, errores en formato ProblemDetails. Contratos en `docs/02-arquitectura/api/` antes de programar cada módulo.

## Alternativas

| Alternativa | Por qué no |
| --- | --- |
| Microservicios | No hay necesidad demostrada; más costo y más fallos |
| Un proyecto por capa y por módulo | Más de diez proyectos sin beneficio a este tamaño |
| MediatR | Desde la versión 13 es de doble licencia, con pago según ingresos ([anuncio](https://www.jimmybogard.com/automapper-and-mediatr-commercial-editions-launch-today/)); lo que se necesita es poco código |
| Bases separadas de lectura y escritura, o event sourcing | Complejidad sin necesidad |
| Cola externa (Service Bus, Redis) o planificador aparte | Una tabla basta; evita un servicio de pago |
| Angular alojado aparte | Obliga a configurar CORS y cookies entre orígenes |

## Consecuencias

- Se despliega y se respalda una sola cosa.
- La API y la pantalla se publican juntas.
- Si las alertas crecieran mucho, la tarea en segundo plano se puede mover a otro proceso sin cambiar la lógica.
- App Service necesita "Always On" para que las tareas no se detengan.
