# Alcance de la versión 1 (borrador para P1)

Plataforma para estudios de abogados del Perú. Se aprueba como P1 en `docs/APROBACIONES.md`. Los códigos F, RL, R y P remiten a `flujos.md`, `reglas-legales.md`, `riesgos.md` y `preguntas-para-abogado.md`.

## En una frase

El estudio registra a mano sus clientes, expedientes, notificaciones, fechas, escritos y pagos; cada estudio ve solo sus datos. El cálculo automático de plazos es parte de v1, pero solo con reglas validadas por un abogado (P2).

## Qué entra, por módulo

Se construyen en este orden.

### Módulo 1: Clientes y expedientes (F1, F2, F8)

Es la base de los otros dos.

- Estudios separados: cada usuario pertenece a un solo estudio. Ninguna lista, búsqueda, archivo, enlace, correo ni exportación cruza estudios.
- Usuarios y permisos: ingreso, alta, baja y cuatro perfiles (socio o administrador, abogado, asistente o procurador, cobranzas). Cobranzas no ve el contenido de los expedientes.
- Expedientes reservados, y registro de quién vio, cambió, exportó o borró.
- Clientes: datos, documentos adjuntos, poder, registro de consentimiento y búsqueda de posibles conflictos de interés (decide una persona).
- Expedientes: con o sin número (texto libre hasta confirmar su formato, P-32), partes, juzgado, materia, vía, cuantía, responsable, suplente, casillas y domicilios (nunca contraseñas), enlaces a CEJ, SINOE y El Juez Te Escucha. Reasignación cuando alguien se va.

### Módulo 2: Resoluciones, plazos y calendario (F3, F4, F6, F9)

- Registro manual de notificaciones y resoluciones, con fecha y hora de ingreso o entrega, cargo y PDF.
- Plazos con fecha puesta a mano por el usuario (corregible dejando el motivo), con responsable, confirmación y cierre con evidencia.
- Audiencias y calendario del estudio, con filtro por responsable y aviso de choques.
- Alertas por correo y lista del día al entrar: responsable y suplente, sin datos del caso en el correo, aviso de envíos fallidos y de plazos vencidos sin cerrar.
- Exportar e imprimir la agenda.
- Aviso y escalamiento cuando nadie confirma la asistencia a una audiencia (R-33; cambio aprobado por Gustavo el 2026-12-23). La anticipación no se fija como valor legal; el efecto de la inasistencia sigue pendiente de P2 (RL-047).
- Cálculo de plazos civiles con conteo día a día y confirmación de un abogado (**depende de P2**).

### Módulo 3: Escritos y pagos (F5, F7)

- Escritos con estados separados (borrador, aprobado, presentado) y versiones. "Presentado" exige cargo.
- Generación de PDF. Se firma y se presenta fuera de la plataforma.
- Honorarios, cuotas, gastos y pagos, en soles o dólares, con saldos y vencidos. Una deuda no oculta ni desactiva plazos.

## Qué no entra en v1

- Leer CEJ o SINOE automáticamente. Solo se guardan enlaces.
- Resolver captchas.
- Guardar contraseñas de SINOE o de cualquier casilla.
- Funciones de IA.
- Acceso para clientes.
- Presentar escritos o firmarlos digitalmente desde la plataforma.
- Emitir comprobantes electrónicos.
- Cálculo de plazos de materias no civiles, y cálculo de prescripción y caducidad.

## Qué depende de P2

Ninguna regla legal sin validar se convierte en código. Hoy las 50 están sin validar (40 propuestas, 10 en duda). Tampoco se cargan como datos, valores por defecto ni textos de ayuda.

| Puede avanzar sin P2 | Espera la validación de la regla |
| --- | --- |
| Fechas de plazo puestas a mano por el usuario | Cálculo y sugerencia de vencimientos (RL-001 a RL-003, RL-005 a RL-031, RL-046, RL-048) |
| Cambiar a mano una fecha, con motivo | Aplicar o rechazar una prórroga acordada por las partes (RL-045) |
| Estructura de un calendario de feriados y suspensiones, vacío | Lista de feriados y días inhábiles (RL-004, RL-009, RL-010) |
| Alertas con anticipación en días calendario | Alertas o conteos en días hábiles |
| Registrar ambas fechas cuando hay casilla y cédula | Elegir desde cuál se cuenta (RL-005 a RL-007) |
| Registrar el día y la hora reales de ingreso o entrega | Decidir desde cuándo cuenta si es día inhábil o fuera de horario (RL-046) |
| Registrar audiencias y su resultado | Avisar o aplicar el efecto de que no asista ninguna parte (RL-047) |
| Campo de último acto del expediente | Aviso de abandono (RL-032) |
| Escrito con número puesto a mano y PDF básico | Numeración propuesta, formato legal del PDF y control de firma (RL-033, RL-034) |
| Guardar el poder | Verificar facultades o el efecto de una renuncia (RL-035, RL-036) |
| Hora de Perú en toda la plataforma | Límite de las 23:59 en Mesa de Partes (RL-011) |
| Permisos, registro de accesos sin borrado automático y respaldos (ver decisión 6) | Plazos de conservación, revisión semestral, frecuencia de respaldo, incidentes, derechos del titular y obligaciones de datos, incluidos documento de seguridad y oficial de datos (RL-037 a RL-044, RL-049, RL-050) |

- **Módulos 1 y 3:** casi todo puede avanzar sin P2.
- **Módulo 2:** puede avanzar el registro, el calendario y las alertas. El cálculo de plazos queda bloqueado.
- Las 10 reglas en DUDA (RL-005, 006, 007, 009, 010, 012, 032, 045, 046, 050) necesitan respuesta del abogado, no solo una firma. Sin RL-005, 007, 009, 010 y 046 no hay cálculo confiable.
- Mientras no haya cálculo, la pantalla debe decir que las fechas las puso el usuario y que la plataforma no vigila la casilla ni el CEJ.

## Decisiones para Gustavo

| N.º | Decisión | Propuesta |
| --- | --- | --- |
| 1 | ¿Se entrega v1 sin cálculo automático si P2 se demora? | Sí: fechas manuales primero; el cálculo se agrega después |
| 2 | ¿Se puede validar P2 por partes, regla por regla? | Sí: se programa solo lo marcado VALIDADA |
| 3 | ¿Se registran expedientes no civiles? | Sí, con fechas manuales y sin cálculo |
| 4 | ¿Un asistente puede confirmar o cerrar plazos? (P-18; consultar si la ley lo limita) | No: solo un abogado |
| 5 | ¿El socio ve todos los expedientes reservados? ¿"Socio" y "administrador" son un solo perfil? | Sí a ambas |
| 6 | ¿El registro de accesos y los respaldos se construyen antes de P2, como medidas de seguridad del producto? | Sí, sin fijar en el código los valores legales |
| 7 | ¿Quién da de alta un estudio y a su primer usuario? | El operador de la plataforma, sin acceso a expedientes |
| 8 | ¿Qué ve cobranzas para cobrar un caso? | Cliente, referencia interna, honorarios y pagos |
| 9 | ¿Comprobantes electrónicos y prescripción fuera de v1? (P-22, P-25) | Sí, fuera |
| 10 | ¿Segundo factor de ingreso en v1? (R-26) | Sí |
| 11 | ¿Se usará v1 con datos reales? | No hasta resolver con el abogado las obligaciones de datos (P-15 a P-17, P-31, RL-037 a RL-044, RL-049, RL-050) y saber dónde se alojan |

## Ideas para después

No están en v1.

- Lectura automática de CEJ o SINOE (etapa 2, sujeta a revisión legal).
- Resumen periódico de la agenda enviado fuera del sistema (mencionado en R-10).
- Análisis de otras materias (P-26).
- Lista diaria de casillas por revisar (R-08): queda para después por decisión de Gustavo del 2026-12-23.
