# Riesgos (borrador)

Errores del sistema que dañarían a un abogado o a su cliente. Gravedad: crítica (puede perderse un caso o filtrarse información protegida), media (daño reparable), baja (molestia). Las obligaciones legales citadas están en `reglas-legales.md` y siguen sin validar.

## Plazos

| ID | Error | Gravedad | Cómo evitarlo (qué debe exigir el producto) |
| --- | --- | --- | --- |
| R-01 | Fecha de vencimiento posterior a la real | Crítica | Mostrar el conteo día a día; confirmación de un abogado; solo reglas validadas; ante duda mostrar ambas fechas (RL-005) |
| R-02 | Calendario sin un feriado, suspensión o día no laborable, o con uno de más | Crítica | Calendario actualizable, con fuente y responsable, por distrito u órgano; recalcular y avisar plazos afectados (RL-004, RL-010) |
| R-03 | Aplicar reglas de otra materia o vía | Crítica | Materia y vía obligatorias; si no hay regla validada, no calcular y decirlo |
| R-04 | Usar fecha de lectura en lugar de fecha de ingreso o entrega | Crítica | Pedir ambas y adjuntar el cargo |
| R-05 | Cambio de ley que altera plazos en curso | Crítica | Guardar qué versión de la regla se usó; no recalcular en silencio (en lo civil, los plazos ya iniciados siguen la norma anterior, RL-048) |
| R-06 | Plazo borrado o marcado cumplido sin presentar | Crítica | Cierre con evidencia; nada se borra sin rastro |
| R-07 | Error de fecha por zona horaria o medianoche | Crítica | Todo en hora de Perú; el límite de Mesa de Partes es 23:59 (RL-011) |
| R-08 | El usuario cree que el sistema vigila la casilla o el CEJ | Crítica | Decir claramente que el registro es manual; lista diaria de casillas por revisar |
| R-09 | Alerta por correo no llega | Crítica | Suplente, detección de rebotes, lista de vencimientos al entrar |
| R-10 | Sistema caído el día del vencimiento | Crítica | Exportar e imprimir la agenda; resumen periódico fuera del sistema; respaldos probados (RL-039) |
| R-31 | Mover el vencimiento por un acuerdo de prórroga entre las partes que no tiene efecto | Crítica | No cambiar la fecha solo por registrar el acuerdo; mantener visible la fecha original hasta que un abogado decida; no confundirlo con la suspensión aprobada por el juez (RL-045, P-30) |
| R-32 | Contar mal una notificación que ingresa o se entrega en día inhábil o fuera de horario | Crítica | Registrar fecha y hora; marcar el caso como dudoso, mostrar las fechas posibles, avisar por la más temprana y exigir confirmación de un abogado (RL-046, P-28, P-29) |
| R-33 | Nadie asiste a la audiencia de pruebas (no registrada, con fecha errada o sin responsable) y el proceso se da por concluido | Crítica | Registrar fecha, hora y responsable de asistir; alertas previas y escalamiento si nadie confirma; advertir que la audiencia no se aplaza por no asistir (RL-047) |

## Secreto profesional y aislamiento

| ID | Error | Gravedad | Cómo evitarlo |
| --- | --- | --- | --- |
| R-11 | Un estudio ve datos de otro (listas, búsquedas, PDF, enlaces, correos, respaldos) | Crítica | Cada estudio ve solo lo suyo en toda función; pruebas específicas de que no se cruza |
| R-12 | Usuario del mismo estudio ve un caso reservado | Crítica | Permisos por expediente; registro de accesos (RL-037, RL-038) |
| R-13 | Ex empleado conserva acceso | Crítica | Baja inmediata; revisión semestral de privilegios (RL-038) |
| R-14 | Personal del proveedor de la plataforma lee expedientes | Crítica | Sin acceso por defecto; si hay soporte, autorizado, temporal y registrado; compromiso de confidencialidad |
| R-15 | Correo o notificación revela cliente, contraparte o materia | Crítica | Contenido mínimo con enlace que exija ingresar |
| R-16 | Archivos accesibles por un enlace sin autenticación | Crítica | Todo documento exige sesión y permiso |
| R-17 | Datos reales usados en pruebas o demostraciones | Crítica | Solo datos ficticios |

## Protección de datos personales

Un expediente contiene datos del cliente, de la contraparte, de testigos y a veces datos sensibles o de menores.

| ID | Error | Gravedad | Cómo evitarlo |
| --- | --- | --- | --- |
| R-18 | Incidente sin detectar o sin notificar en 48 horas | Crítica | Registro de accesos, procedimiento de incidentes y aviso del proveedor al estudio de inmediato (RL-040) |
| R-19 | Datos alojados fuera del Perú sin cumplir las exigencias | Media | Saber dónde se alojan datos, respaldos y correos antes de salir a producción (RL-042) |
| R-20 | Conservar datos indefinidamente o borrar un expediente que debía conservarse | Crítica | Política de conservación y devolución al terminar el servicio (RL-044, P-17) |
| R-21 | No poder atender acceso o rectificación | Media | Poder ubicar y exportar los datos de una persona (RL-041) |
| R-22 | Banco de datos sin inscribir o sin documento de seguridad | Media | Tarea del estudio y del proveedor antes de operar (RL-043, RL-049) |
| R-23 | Falta de oficial de datos personales cuando corresponde | Media | Revisar si aplica: el Reglamento lo exige, entre otros, a quien trata datos sensibles, con entrada gradual según ventas (RL-050, P-31) |

Multas de la Ley 29733 (art. 39): leves hasta 5 UIT, graves hasta 50 UIT, muy graves hasta 100 UIT, sin superar el 10% de los ingresos brutos anuales del año anterior.

## Credenciales

| ID | Error | Gravedad | Cómo evitarlo |
| --- | --- | --- | --- |
| R-24 | Guardar contraseñas de SINOE (aunque sea en un campo de notas) | Crítica | Prohibido; advertirlo en la pantalla |
| R-25 | Resolver captchas o leer CEJ/SINOE automáticamente | Crítica | Fuera del alcance; solo enlaces |
| R-26 | Cuenta robada de un abogado | Crítica | Autenticación fuerte, cierre de sesiones, aviso de accesos inusuales |

## Escritos y pagos

| ID | Error | Gravedad | Cómo evitarlo |
| --- | --- | --- | --- |
| R-27 | PDF con datos de otro caso o versión equivocada | Crítica | Vista previa, aprobación y versiones |
| R-28 | Creer que generar el PDF equivale a presentarlo | Crítica | Estados separados; "presentado" exige cargo |
| R-29 | PDF rechazado por formato o firma | Media | Cumplir RL-033 y RL-034; confirmar requisitos de la Mesa de Partes (P-24) |
| R-30 | Saldo o pago mal calculado | Media | Moneda explícita, historial de pagos, anulaciones con rastro |
