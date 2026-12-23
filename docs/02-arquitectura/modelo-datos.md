# Modelo de datos (v1)

Modelo lógico. Los tipos y columnas exactos se cierran con el contrato de cada módulo.

## Cómo se separa cada estudio

Una sola base; cada fila de negocio lleva `estudio_id`. Motivo y alternativas en ADR-001.

1. **Row Level Security (RLS)** activada y forzada en toda tabla de negocio con `estudio_id`. La política compara con `current_setting('app.estudio_id', true)`. Si no está definido, no se ve ni se escribe nada.
2. La aplicación define ese valor **dentro de cada transacción** (`set_config(..., true)`), tomado de la sesión autenticada, nunca de la URL ni del cuerpo de la petición. Así no queda pegado a una conexión reutilizada. Sin sesión (avisos del proveedor de correo) se obtiene de la tabla de enrutamiento; ver abajo.
3. El rol de la aplicación no es dueño de las tablas, no es superusuario y no tiene `BYPASSRLS`.
4. **Claves foráneas compuestas** `(estudio_id, id)`: PostgreSQL no aplica RLS al comprobar claves foráneas, así que sin esto una fila podría apuntar a otra de un estudio ajeno.
5. Las restricciones de unicidad de negocio incluyen `estudio_id`, para que un error no revele datos de otro estudio. La única excepción es el correo de la cuenta, único en toda la plataforma (ver "Plataforma e identidad").
6. Filtro global de Entity Framework como segunda barrera.

| Rol de base | Para qué |
| --- | --- |
| `migrador` | Cambia el esquema. No lo usa la aplicación en marcha |
| `app` | Datos de negocio, con RLS. Sin `DELETE` en tablas de negocio; en `auditoria` solo `INSERT` y `SELECT`; en `enrutamiento` solo `INSERT` y `SELECT` |
| `app_identidad` | Solo el esquema `identidad` |

Solo dos esquemas quedan sin RLS, porque se usan antes de conocer el estudio. La prueba del catálogo los lista como únicas excepciones:

- `identidad`: cuentas, credenciales, sesiones, invitaciones, tokens de recuperación y eventos de ingreso. Lo usa un único componente con su propio rol. La gestión de usuarios filtra por estudio en código y tiene pruebas específicas.
- `enrutamiento`: `envio_proveedor` (id de mensaje del proveedor, `estudio_id`, id del envío). Sin datos personales ni de casos.

**Aviso de rebote o entrega (sin sesión):** se valida la firma, se busca el id del mensaje en `enrutamiento.envio_proveedor`, se abre una transacción con ese `estudio_id` y se actualiza `envio_correo`. El estudio nunca se toma del cuerpo del aviso. Si el id aún no está, se responde con error para que el proveedor reintente.

Las tareas en segundo plano recorren los estudios uno por uno, fijando `app.estudio_id`; no necesitan saltarse la RLS.

Identificadores: UUID v7. Columnas comunes: `creado_en`, `creado_por`, `modificado_en`, `modificado_por`, `version` (evita que dos personas se pisen) y, donde aplica, `anulado_en`, `anulado_por`, `motivo_anulacion`.

## Plataforma e identidad

```mermaid
erDiagram
    ESTUDIO ||--o{ CUENTA : tiene
    CUENTA ||--|| USUARIO : "perfil en el estudio"
    CUENTA ||--o{ SESION : abre
    ESTUDIO ||--o{ INVITACION : emite
```

- `estudio`: nombre, estado. Lo crea el operador.
- `cuenta` (esquema `identidad`): correo único, hash de contraseña, secreto TOTP cifrado, códigos de recuperación, `estudio_id`. Una persona pertenece a un solo estudio.
- `usuario`: nombre, perfil (`Socio`, `Abogado`, `Asistente`, `Cobranzas`), colegiatura, estado (activo, bloqueado, baja).
- `invitacion`: correo, nombre, perfil, estudio, caducidad. `cuenta` y `usuario` se crean al aceptarla, no antes.
- `evento_ingreso` (esquema `identidad`, sin `estudio_id` obligatorio): momento, huella (HMAC) del correo escrito, IP, resultado. Recoge los fallos con correo desconocido; no lo ven los socios. Si el correo es de una cuenta, además se registra en la `auditoria` de su estudio.

## Módulo 1: clientes y expedientes

```mermaid
erDiagram
    PERSONA ||--o| CLIENTE : "es cliente"
    CLIENTE ||--o{ CONSULTA : "primera consulta"
    CLIENTE ||--o{ CONSENTIMIENTO : registra
    CLIENTE ||--o{ PODER : otorga
    CLIENTE ||--o{ EXPEDIENTE : "tiene casos"
    EXPEDIENTE |o--o{ CONSULTA : "puede ligarse"
    EXPEDIENTE ||--|{ PARTE_EXPEDIENTE : incluye
    PERSONA ||--o{ PARTE_EXPEDIENTE : participa
    PARTE_EXPEDIENTE ||--o{ DOMICILIO_CASILLA : señala
    EXPEDIENTE ||--o{ ENLACE_EXTERNO : guarda
    EXPEDIENTE |o--o{ AUTORIZACION_RESERVADO : "permite ver"
    CLIENTE |o--o{ AUTORIZACION_RESERVADO : "permite ver"
    USUARIO ||--o{ AUTORIZACION_RESERVADO : autorizado
    CLIENTE ||--o{ REVISION_CONFLICTO : "se revisa"
    REVISION_CONFLICTO ||--o{ COINCIDENCIA : halla
    PERSONA ||--o{ COINCIDENCIA : "aparece en"
```

| Entidad | Datos principales |
| --- | --- |
| `persona` | Natural o empresa, tipo y número de documento, nombre, nombre normalizado (para buscar), domicilio, correo, representante |
| `cliente` | La persona que contrata; marca `reservado` |
| `consulta` | Resumen de la primera consulta, fecha, autor, expediente (opcional) |
| `consentimiento` | Texto informado, fecha, medio, documento firmado, expediente (opcional) |
| `poder` | Descripción, fecha, documento, expediente (opcional). Sin verificar facultades |
| `expediente` | Referencia interna generada (sin nombres), número (texto libre, opcional), distrito, juzgado, juez, especialista, materia, vía, rol del cliente, cuantía y moneda, responsable, suplente, reservado, estado, fecha del último acto |
| `parte_expediente` | Persona y rol (cliente, contraria, tercero, testigo) |
| `domicilio_casilla` | Domicilio procesal o número de casilla. **No existe campo de contraseña** |
| `enlace_externo` | Tipo (CEJ, SINOE, El Juez Te Escucha, otro) y URL `https` |
| `revision_conflicto`, `coincidencia` | Decisión de una persona, motivo, fecha. Cada coincidencia guarda referencias (persona, expediente), no copias de nombres, para filtrar al leer |
| `documento` | Nombre original, tipo, tamaño, hash SHA-256, clave en el almacén, estado de análisis y **un solo propietario** |

Qué campos ve cada perfil y cómo se hereda la reserva: `seguridad.md`.

**Propietario de un archivo.** `documento` tiene una columna por clase de propietario (cliente, expediente, consentimiento, poder, notificación, resolución, evento de plazo, escrito, versión de escrito, pago, gasto) y la base exige que exactamente una esté llena. El permiso y la reserva del archivo son los de su propietario. Sin propietario no se descarga.

El nombre normalizado usa las extensiones `unaccent` y `pg_trgm` para encontrar nombres escritos distinto (P-19). Decide una persona.

La referencia interna (por ejemplo `EXP-2027-0001`) es lo único del caso que viaja por correo.

**Responsable y suplente.** Todo expediente tiene responsable, que es un abogado (o socio con colegiatura). Si lo crea un abogado, queda como responsable; si lo crea el socio, lo elige. El suplente lo asigna el socio y puede ser abogado o asistente. Un plazo o audiencia nuevos heredan el responsable y el suplente del expediente, los cree quien los cree; solo el socio los cambia.

## Módulo 2: resoluciones, plazos y calendario

```mermaid
erDiagram
    EXPEDIENTE ||--o{ RESOLUCION : tiene
    EXPEDIENTE ||--o{ NOTIFICACION : recibe
    RESOLUCION |o--o{ NOTIFICACION : "llega por"
    EXPEDIENTE ||--o{ PLAZO : tiene
    RESOLUCION |o--o{ PLAZO : origina
    NOTIFICACION |o--o{ PLAZO : origina
    PLAZO ||--o{ PLAZO_EVENTO : historial
    EXPEDIENTE ||--o{ AUDIENCIA : programa
    PLAZO |o--o{ AVISO : genera
    AUDIENCIA |o--o{ AVISO : genera
    AVISO ||--o{ ENVIO_CORREO : "se envía en"
    REGLA_VERSION |o--o{ PLAZO : "usada (vacía en v1)"
    CALENDARIO_VERSION ||--o{ DIA_CALENDARIO : "contiene (vacío en v1)"
    CALENDARIO_VERSION |o--o{ PLAZO : "usado (vacío en v1)"
```

| Entidad | Datos principales |
| --- | --- |
| `resolucion` | Número, fecha, tipo (decreto, auto, sentencia), resumen, PDF |
| `notificacion` | Expediente (obligatorio), resolución (opcional: puede llegar después y se muestra como pendiente), medio (casilla, cédula, audiencia, edicto), fecha y hora de ingreso o entrega, fecha y hora de lectura, cargo |
| `plazo` | Descripción, fecha de vencimiento (manual), última fecha confirmada, responsable, suplente, estado (pendiente, confirmado, cerrado, anulado), `origen`, `regla_version_id` y `calendario_version_id` (nulos en v1) |
| `plazo_evento` | Creación, cambio de fecha con motivo, confirmación, cierre con evidencia (cargo o motivo de no presentar), anulación y reapertura con motivo. Solo se agrega |
| `audiencia` | Fecha, hora, duración en minutos, tipo, modalidad, sala o enlace, responsable de asistir, suplente, confirmación de asistencia (`confirmada_por`, `confirmada_en`; vacíos = sin confirmar), estado (programada, reprogramada, realizada, anulada), resultado |
| `preferencia_alerta` | Días calendario de anticipación, días para escalar audiencias sin confirmar y hora del resumen, por estudio |
| `aviso` y `envio_correo` | Qué avisar, a quién, cuándo, intentos y estado (pendiente, aceptado, entregado, rebotado) |

**Ciclo del plazo.**

- Alerta desde que se crea, confirmado o no. Solo dejan de alertar los cerrados y anulados.
- Corregir la fecha de un plazo confirmado le quita la confirmación y avisa de inmediato al responsable y al suplente. Mientras no se confirme de nuevo, alertas y "vencido" usan **la más temprana** entre la última fecha confirmada y la nueva, y se muestran las dos.
- Anular o reabrir: solo un abogado, con motivo. Al reabrir vuelve a pendiente y el historial se conserva. Un plazo cerrado o anulado no se edita sin reabrirlo.

**Audiencias.** La duración es obligatoria; el valor inicial (60 minutos) es del producto y se puede cambiar. Choque: dos audiencias vigentes con el mismo responsable de asistir cuyos intervalos (inicio más duración) se cruzan. Es un aviso, no bloquea, y no calcula traslados. Se calcula al consultar; si una de las dos es reservada, solo lo ve quien puede ver ambas, y además se avisa al responsable.

**Confirmación de asistencia.** La confirma el responsable de asistir, o el suplente si es abogado. Se borra al cambiar la fecha, la hora o el responsable, o si quien confirmó es bloqueado o dado de baja. Una audiencia reprogramada empieza sin confirmar. Sin confirmación se escala al socio (ADR-006).

La fecha de partida de un cálculo no tiene campo en v1: dónde guardarla se decide después de P2.

## Módulo 3: escritos y pagos

```mermaid
erDiagram
    EXPEDIENTE ||--o{ ESCRITO : tiene
    ESCRITO ||--|{ ESCRITO_VERSION : versiona
    ESCRITO |o--o| PLAZO : "responde a"
    CLIENTE ||--o{ ACUERDO_HONORARIOS : firma
    ACUERDO_HONORARIOS ||--o{ CUOTA : divide
    EXPEDIENTE |o--o{ ACUERDO_HONORARIOS : cubre
    EXPEDIENTE ||--o{ GASTO : genera
    CLIENTE ||--o{ PAGO : realiza
    PAGO ||--|{ APLICACION_PAGO : reparte
    CUOTA |o--o{ APLICACION_PAGO : recibe
    GASTO |o--o{ APLICACION_PAGO : recibe
```

| Entidad | Datos principales |
| --- | --- |
| `escrito` | Número (puesto a mano), sumilla, estado (borrador, aprobado, presentado), cargo |
| `escrito_version` | Contenido, PDF generado, hash, quién y cuándo. Lo aprobado y lo presentado no se sobrescriben |
| `acuerdo_honorarios`, `cuota` | Monto `numeric(14,2)`, moneda, vencimiento |
| `gasto` | Tipo (tasa, notaría, otro), detalle, monto `numeric(14,2)`, moneda (PEN o USD), fecha, vencimiento (opcional; sin él no cuenta como vencido). Separado de los honorarios |
| `pago`, `aplicacion_pago` | Fecha, monto, moneda, medio, comprobante; anulable, nunca editado en silencio |

No hay conversión de moneda: un pago se aplica a deudas de su misma moneda. "Presentado" exige cargo. El saldo se calcula, no se guarda. Una deuda no afecta plazos ni alertas.

## Reglas y calendario (vacíos en v1)

Son datos de la plataforma, iguales para todos los estudios, sin `estudio_id` y de solo lectura para la aplicación.

- `regla_version`: código de la regla, número de versión, vigencia, quién validó y cuándo, referencia, parámetros. Inmutable.
- `calendario_version` y `dia_calendario`: fecha, ámbito, tipo, fuente, responsable.

No se crea ninguna fila, ni ejemplos, ni valores por defecto. Cómo se representan los parámetros de una regla se diseña después de P2. Ver ADR-007.

## Registro de accesos

`auditoria`: `estudio_id`, usuario, momento, acción (ver, listar, buscar, crear, cambiar, exportar, imprimir, descargar, anular, reabrir, ingresar, fallo de ingreso, cambio de permiso), tipo e id del recurso, resultado, IP. Una carga de lista, calendario o lista del día genera una fila con los ids mostrados. Sin contenido de los casos ni texto buscado. Solo se agrega; sin borrado automático.

## Borrado

En v1 no se borra físicamente: se anula. Es **provisional**: RL-041 (cancelación) y RL-044 (supresión al terminar el servicio) pueden exigir suprimir o anonimizar. No se diseña hasta que estén validadas.

## Datos de ejemplo

Dos estudios ficticios, un usuario por perfil en cada uno y al menos un expediente reservado. Ningún feriado, regla ni plazo calculado.
