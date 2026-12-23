# Flujos de trabajo del estudio (borrador, proceso civil)

Describe qué necesita el abogado, no cómo construirlo. Los códigos RL remiten a `reglas-legales.md`; las preguntas P, a `preguntas-para-abogado.md`. Ninguna regla está validada: no debe implementarse cálculo automático de plazos hasta que un abogado las apruebe.

Los pasos de práctica de estudio (quién suele hacer qué) son una descripción del oficio, no reglas legales, y deben confirmarse con el estudio.

## Mapa por módulo

| Módulo | Flujos |
| --- | --- |
| 1. Clientes y expedientes | F1, F2 |
| 2. Resoluciones, plazos y calendario | F3, F4, F6 |
| 3. Escritos y pagos | F5, F7 |
| Transversal: usuarios y permisos, alertas | F8, F9 |

## Perfiles de usuario propuestos

| Perfil | Necesita | No debe |
| --- | --- | --- |
| Socio o administrador del estudio | Ver todo lo de su estudio, asignar casos, gestionar usuarios, ver pagos | Ver datos de otro estudio |
| Abogado | Sus expedientes, confirmar plazos, firmar escritos | |
| Asistente o procurador | Registrar notificaciones, preparar escritos, agenda | Confirmar ni cerrar plazos: solo un abogado (decisión 4 de `alcance.md`) |
| Cobranzas | Clientes y pagos | Ver el contenido de los expedientes |

No se propone acceso de clientes en la primera versión (no está en el alcance).

---

## Módulo 1: Clientes y expedientes

### F1. Recibir un cliente

| Paso | Quién | Datos que usa | Qué puede salir mal |
| --- | --- | --- | --- |
| 1. Primera consulta y resumen del problema | Socio o abogado | Contacto, relato, documentos | Hay un plazo o una prescripción ya corriendo y nadie lo anota |
| 2. Revisar conflicto de interés (que el estudio no represente a la parte contraria) | Socio | Nombres y documentos de todas las partes frente a clientes y contrarios anteriores | Se toma un caso contra un cliente propio; la búsqueda falla por nombres escritos distinto (P-19) |
| 3. Informar el tratamiento de datos y registrar consentimiento cuando haga falta | Asistente | Texto informativo, fecha, medio, firma | Datos sensibles sin consentimiento escrito; se guarda más de lo necesario (P-16) |
| 4. Acordar honorarios y firmar contrato | Socio y cliente | Monto, forma y fechas de pago, alcance | No queda claro qué incluye (por ejemplo, apelaciones) |
| 5. Recibir poder y documentos | Abogado | DNI, poder, vigencia y facultades (RL-035) | Poder sin facultades especiales para contestar o conciliar |
| 6. Registrar el cliente | Asistente | Persona natural o empresa, documento, domicilio, correo, representante | Cliente duplicado; documento mal escrito |

### F2. Registrar un expediente

| Paso | Quién | Datos que usa | Qué puede salir mal |
| --- | --- | --- | --- |
| 1. Crear el caso, aun sin número (antes de demandar) | Abogado | Cliente, contraparte, materia, descripción | Trabajo previo sin dueño ni plazos |
| 2. Anotar número, distrito judicial, juzgado, juez y especialista | Asistente | Cargo de ingreso, primera resolución | Número mal digitado: se vigila otro expediente |
| 3. Definir materia, vía (conocimiento, abreviado, sumarísimo, ejecución), rol de nuestro cliente y cuantía | Abogado | Demanda, auto admisorio | Vía equivocada: todos los plazos salen mal (RL-013 a RL-024) |
| 4. Asignar responsable y suplente | Socio | Carga de trabajo | Sin suplente, un plazo vence durante vacaciones o enfermedad |
| 5. Registrar domicilios procesales y casillas de las partes (nunca la contraseña) | Asistente | Número de casilla, domicilio | Casilla equivocada en la demanda |
| 6. Guardar enlaces a CEJ, SINOE y El Juez Te Escucha | Asistente | Direcciones | Enlace falso o desactualizado (P-20) |

Etapa 2: traer datos o resoluciones automáticamente desde CEJ o SINOE.

---

## Módulo 2: Resoluciones, plazos y calendario

### F3. Recibir una notificación

| Paso | Quién | Datos que usa | Qué puede salir mal |
| --- | --- | --- | --- |
| 1. Revisar casilla y recibir cédulas, todos los días hábiles | Asistente o abogado | Acceso propio a SINOE (fuera de la plataforma) | Nadie revisa: el plazo corre igual |
| 2. Registrar la notificación | Asistente | Expediente, medio (casilla, cédula, en audiencia, edicto), fecha y hora de ingreso o entrega, cargo adjunto | Se anota la fecha en que se leyó y no la de ingreso: el plazo queda corrido. Ingreso o entrega en día inhábil o fuera de horario sin criterio definido (RL-046, P-28, P-29) |
| 3. Registrar la resolución | Asistente | Número, fecha, tipo (decreto, auto, sentencia), PDF, resumen | PDF de otro expediente; faltan anexos |
| 4. Si la misma resolución llega por casilla y por cédula, registrar ambas | Asistente | Ambas fechas | Se cuenta desde la que no corresponde (RL-006, P-02) |
| 5. Avisar al responsable | Sistema | Responsable y suplente | El aviso no llega y nadie lo nota |

Etapa 2: leer la casilla o el CEJ automáticamente.

### F4. Calcular un plazo

| Paso | Quién | Datos que usa | Qué puede salir mal |
| --- | --- | --- | --- |
| 1. Leer qué ordena la resolución y en cuántos días | Abogado | Texto de la resolución | La resolución fija menos días que el máximo legal (RL-022) |
| 2. Elegir la regla aplicable | Abogado, con sugerencia del sistema solo de reglas validadas | Materia, vía, tipo de acto, medio de notificación | Aplicar una regla civil a un caso laboral o de familia |
| 3. Determinar desde cuándo se cuenta | Sistema propone, abogado confirma | Fecha y medio de notificación | Contradicción en casilla y cédula (RL-005, RL-007); ingreso en inhábil o fuera de horario (RL-046) |
| 4. Contar días hábiles | Sistema | Calendario de feriados, suspensiones y no laborables, por distrito u órgano | Calendario sin actualizar (RL-004, RL-009, RL-010) |
| 5. Sumar término de la distancia si corresponde | Abogado | Localidades | Se suma cuando no toca, y se presenta tarde (RL-012) |
| 6. Confirmar el vencimiento y crear la tarea | Abogado | Vencimiento, explicación del conteo, regla usada | Se confía en una fecha que nadie revisó |
| 7. Recalcular si cambia algo (nueva suspensión, corrección de fecha) | Sistema avisa, abogado confirma | Plazos abiertos | La fecha vieja sigue en el calendario |
| 8. Cerrar el plazo con evidencia | Abogado | Cargo de presentación o motivo de no presentar | Se marca cumplido algo no presentado |

Lo que el abogado necesita ver en cada plazo: la fecha de partida, cada día contado y cada día saltado con su motivo, la regla y su fuente, quién confirmó y cuándo. Debe poder ingresar o corregir la fecha a mano dejando el motivo. Mientras haya duda (RL-005), necesita ver las dos fechas; una opción prudente es alertar sobre la más temprana, pero es decisión del abogado (P-01).

### F6. Asistir a una audiencia

| Paso | Quién | Datos que usa | Qué puede salir mal |
| --- | --- | --- | --- |
| 1. Registrar fecha, hora, tipo y modalidad (sala o enlace) | Asistente | Resolución que la fija | Fecha u hora mal digitada |
| 2. Si fue reprogramada, anular la anterior | Asistente | Nueva resolución | Quedan dos fechas en agenda |
| 3. Preparar: documentos, testigos, pliegos | Abogado | Expediente | Falta una prueba o no se cita al testigo |
| 4. Avisar al cliente | Asistente | Contacto | El cliente no asiste cuando debe declarar |
| 5. Asistir | Abogado | Credenciales, enlace, poder | Choque de dos audiencias; inasistencia de ambas partes a la de pruebas concluye el proceso (RL-047) |
| 6. Registrar resultado y resoluciones dictadas en el acto | Abogado | Acta, grabación | Lo notificado en audiencia tiene plazo desde ese día y nadie lo anota |
| 7. Crear los plazos derivados (alegatos, apelación) | Abogado | RL-026, RL-030 | Se olvida el plazo de alegatos |

El calendario debe reunir vencimientos, audiencias y vistas de la causa (RL-031), filtrables por responsable, y mostrar choques.

---

## Módulo 3: Escritos y pagos

### F5. Presentar un escrito

| Paso | Quién | Datos que usa | Qué puede salir mal |
| --- | --- | --- | --- |
| 1. Redactar el borrador | Abogado o asistente | Datos del expediente, número de resolución, pedido | Datos de otro cliente copiados de una plantilla |
| 2. Numerar el escrito y los anexos | Sistema propone | Escritos anteriores de la parte (RL-033) | Número repetido |
| 3. Revisar y aprobar | Abogado responsable | Borrador y anexos | Se envía la versión equivocada |
| 4. Verificar tasa judicial y adjuntar comprobante | Asistente | Monto vigente (P-21) | Falta la tasa: rechazo u observación |
| 5. Generar PDF y firmar | Abogado | PDF, firma (RL-034) | Falta firma; se altera el PDF después de firmar |
| 6. Presentar por Mesa de Partes (fuera de la plataforma) | Abogado o asistente | PDF y anexos | Se deja para el último minuto; portal caído (RL-011) |
| 7. Registrar el cargo (fecha, hora, número) y cerrar el plazo | El asistente puede registrar el cargo; solo un abogado cierra el plazo | Cargo | Se cree presentado sin cargo; el plazo queda abierto porque ningún abogado lo cierra |
| 8. Vigilar la respuesta del juzgado | Asistente | Casilla | Observación con plazo corto que nadie ve |

La plataforma necesita guardar versiones (borrador, aprobado, presentado) sin sobrescribir lo presentado. Generar un PDF no es presentarlo: la diferencia debe ser visible.

### F7. Honorarios y pagos

| Paso | Quién | Datos que usa | Qué puede salir mal |
| --- | --- | --- | --- |
| 1. Registrar el acuerdo de honorarios | Socio | Monto, moneda, cuotas, caso, cliente | Moneda confundida (soles y dólares) |
| 2. Registrar cuotas y gastos (tasas, notario) | Cobranzas | Conceptos separados de los honorarios | Se mezcla dinero del cliente para gastos con ingresos del estudio |
| 3. Registrar pagos recibidos | Cobranzas | Fecha, monto, medio, comprobante | Pago duplicado o aplicado a otro caso |
| 4. Ver saldos y vencidos | Socio, cobranzas | Cuotas | Reclamo a un cliente que ya pagó |
| 5. Comprobante tributario | Cobranzas, fuera de la plataforma | | La emisión de comprobantes electrónicos no está en el alcance ni se ha analizado (P-22) |

Un cliente moroso no debe hacer que el sistema oculte o desactive plazos: el abogado sigue respondiendo por el caso mientras no renuncie (RL-036).

---

## Transversal

### F8. Usuarios y permisos

| Paso | Quién | Datos que usa | Qué puede salir mal |
| --- | --- | --- | --- |
| 1. Alta de usuario en un solo estudio con un perfil | Administrador | Nombre, correo, perfil, registro de colegiatura | Usuario en el estudio equivocado |
| 2. Restringir expedientes reservados | Socio | Lista de autorizados | Todo el estudio ve un caso delicado |
| 3. Cambios y bajas el mismo día | Administrador | Fecha de salida | Ex empleado conserva acceso |
| 4. Reasignar expedientes y plazos del que sale | Socio | Plazos abiertos | Plazos sin responsable |
| 5. Revisar privilegios al menos cada semestre (RL-038) | Administrador | Lista de usuarios y permisos | Permisos acumulados |

Debe quedar registro de quién vio, cambió, exportó o borró (RL-038).

### F9. Alertas por correo

| Paso | Quién | Datos que usa | Qué puede salir mal |
| --- | --- | --- | --- |
| 1. Definir anticipaciones (por ejemplo varios días antes, el día anterior, el mismo día) | Estudio (P-23) | Vencimientos y audiencias | Una sola alerta que se pierde |
| 2. Enviar a responsable y suplente | Sistema | Correos | Correo errado: se filtra información y nadie se entera del plazo |
| 3. Contenido mínimo | Sistema | Referencia interna, fecha y enlace a la plataforma | Nombres y detalles del caso viajan por correo (secreto profesional) |
| 4. Detectar correos no entregados y escalar al socio | Sistema | Estado del envío | Fallo silencioso |
| 5. Avisar de plazos vencidos sin cerrar | Sistema | Plazos abiertos | Se descubre semanas después |

La alerta es una ayuda: el abogado no debe depender solo del correo; necesita además una lista de plazos del día al entrar.
