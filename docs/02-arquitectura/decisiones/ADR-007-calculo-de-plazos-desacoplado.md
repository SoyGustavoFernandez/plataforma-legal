# ADR-007: Cálculo de plazos desacoplado y desactivado hasta P2

- Estado: propuesta. Aplica las decisiones 1, 2 y 3 del alcance
- Fecha: 2026-12-23

## Contexto

P2 está pendiente. Ninguna regla legal sin validar se convierte en código, datos, valores por defecto ni textos de ayuda. El resto del módulo 2 debe poder entregarse.

## Decisión

- El plazo existe sin cálculo: fecha manual, responsable, confirmación y cierre.
- Un puerto `ICalculadorDePlazos`. En v1 su única implementación responde "cálculo no disponible". No hay conteo de días, feriados ni lógica de notificaciones en el código.
- El plazo guarda `origen` (`manual` o `calculado`), `regla_version_id` y `calendario_version_id`. En v1 la base obliga a `manual` y los dos en nulo.
- Tablas de reglas y calendario vacías, sin datos semilla, sin pantalla ni endpoint para cargarlas. La forma de sus parámetros no se diseña todavía.
- No existe un botón "calcular" ni una fecha sugerida.
- Pendiente para después de P2: dónde guardar la fecha de partida del cálculo. En v1 no hay campo.

## Para activarlo (después de P2, con una versión nueva)

1. Regla marcada VALIDADA por una persona en `reglas-legales.md` (puede ser una por una).
2. Diseño de su representación y pruebas con los ejemplos validados por el abogado.
3. Carga como versión inmutable, con quién validó y cuándo, junto con un calendario validado y con responsable de mantenerlo.
4. Activación por configuración. Sin regla validada para esa materia y vía, no se calcula y se dice.
5. El cálculo propone; un abogado confirma. Se guardan versión de regla, versión de calendario y el conteo día a día.
6. Un cambio de regla o calendario avisa de los plazos afectados; nunca cambia fechas en silencio.

## Alternativas

| Alternativa | Por qué no |
| --- | --- |
| Programar ya las reglas propuestas y ocultarlas | Prohibido por las reglas del proyecto, y alguien podría activarlas |
| Motor de reglas genérico configurable por cada estudio | Diseñarlo sin reglas validadas es adivinar, y permitiría cargar reglas sin validar |
| Solo restar fines de semana "como ayuda" | Ya es una regla legal (RL-001) |

## Consecuencias

- v1 sirve sin cálculo, pero no detecta una fecha mal puesta.
- Varias protecciones de `riesgos.md` (R-01, R-02, R-32) no existen hasta activar el cálculo.
- Activarlo exigirá una migración y una versión nueva.
- Los avisos usan días calendario; "vencido" es solo comparar la fecha puesta con hoy en Lima.
