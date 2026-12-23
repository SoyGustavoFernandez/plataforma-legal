# Seguridad (v1)

Diseño; nada está probado todavía. Los plazos y obligaciones legales (RL-037 a RL-050) no están validados y no se fijan en el código.

## Qué se protege

Expedientes, datos de clientes, contrapartes y testigos (a veces sensibles o de menores), fechas de vencimiento y cuentas de usuario.

## Amenazas principales

| Amenaza | Riesgos | Control |
| --- | --- | --- |
| Un estudio ve datos de otro | R-11 | RLS, claves compuestas, `404` ante ids ajenos, pruebas en cada endpoint |
| Usuario sin permiso ve un caso reservado | R-12 | Un solo filtro de visibilidad para listas, búsquedas, detalle, archivos, calendario, exportación y correo |
| Robo de cuenta | R-26 | Segundo factor obligatorio, bloqueo por intentos, cierre de sesiones |
| Ex empleado conserva acceso | R-13 | Bloqueo o baja cortan las sesiones de inmediato |
| Personal del proveedor lee expedientes | R-14 | El operador no tiene pantalla ni perfil con acceso a datos; ver "Operador" |
| El correo revela información | R-15 | Solo referencia interna, fecha y enlace |
| Archivo accesible sin sesión | R-16 | Sin enlaces públicos; toda descarga pasa por la API |
| Plazo borrado, anulado o cerrado en falso | R-06 | Sin borrado, historial; cerrar, anular y reabrir solo por abogado |
| Contraseña de SINOE guardada | R-24 | No hay campo para ella y se advierte en pantalla. Un texto libre no se puede impedir del todo |
| Archivo malicioso subido | | Lista de tipos, verificación del contenido, límite de tamaño, antivirus por decidir (ADR-005) |

## OWASP Top 10:2025

Lista vigente: [top10.owasp.org/2025](https://top10.owasp.org/2025).

| Riesgo | Control en esta plataforma |
| --- | --- |
| A01 Control de acceso roto | Denegar por defecto; cada comando y consulta declara qué permiso exige (prueba de arquitectura que falla si no lo declara); RLS; visibilidad de reservados; protección CSRF; la aplicación no descarga URL que escriba el usuario |
| A02 Configuración insegura | HTTPS y HSTS; cabeceras CSP, `nosniff` y antienmarcado; sin errores detallados fuera de desarrollo; contenedores sin root e imágenes con versión fija; base y almacén sin acceso público; configuración validada al arrancar |
| A03 Fallas en la cadena de suministro | Pocas dependencias, versiones fijadas con archivos de bloqueo; `dotnet list package --vulnerable` y `npm audit` en cada módulo; Dependabot (gratuito); revisión de licencias antes de añadir un paquete |
| A04 Fallas criptográficas | TLS en tránsito; cifrado en reposo de la base, archivos y respaldos; contraseñas con el hash de ASP.NET Core Identity; secreto TOTP cifrado por la aplicación; sin criptografía propia |
| A05 Inyección | Entity Framework con parámetros; prohibido concatenar SQL; validación de entradas; Angular escapa el HTML y no se usa `bypassSecurityTrust`; en CSV se neutralizan las celdas que empiezan con `= + - @` |
| A06 Diseño inseguro | Aislamiento en la base; confirmación humana de plazos; estados explícitos (presentado exige cargo); cálculo desactivado; pruebas de abuso en las historias |
| A07 Fallas de autenticación | TOTP obligatorio; contraseña de 12 caracteres o más; bloqueo temporal y límite de peticiones; mensajes que no revelan si el correo existe (ingreso, invitación y recuperación); sesión con caducidad y revocable |
| A08 Integridad de software y datos | Migraciones versionadas; hash SHA-256 de cada archivo; versiones aprobadas y presentadas inmutables; avisos del proveedor de correo aceptados solo con firma válida |
| A09 Fallas de registro y alerta | Registro de accesos solo-agregar; registro técnico sin datos personales; aviso al usuario y al socio por bloqueos por intentos, y al socio por envíos fallidos |
| A10 Manejo de condiciones excepcionales | Ante error se deniega; si no se puede registrar el acceso, no se entrega el dato; cambios en una transacción; errores genéricos al usuario; si el correo falla queda pendiente y visible, nunca se descarta |

R-26 pide además avisar de accesos inusuales: en v1 solo se cubre con el aviso de bloqueos.

## Ingreso y sesiones

Detalle en ADR-003. Alta por invitación de un solo uso y con caducidad; TOTP obligatorio antes de ver datos; códigos de recuperación; recuperación de contraseña olvidada; cookie `HttpOnly`, `Secure`, `SameSite=Strict`; cierre por 30 minutos de inactividad y máximo de 12 horas (valores de producto, ajustables); pantalla para cerrar sesiones.

## Permisos

Propuesta a aprobar (decisión G). "R" significa solo lectura. "Abogado" en una celda del socio: solo si tiene colegiatura.

| Acción | Socio | Abogado | Asistente | Cobranzas |
| --- | --- | --- | --- | --- |
| Usuarios, perfiles, bloqueos, bajas | Sí | No | No | No |
| Ver registro de accesos | Sí | No | No | No |
| Marcar reservado (expediente o cliente) y autorizar | Sí | No | No | No |
| Ficha de cobro del cliente (ver abajo) | Sí | Sí | Sí | R |
| Resumen de consulta, documentos del cliente, poder | Sí | Sí | Sí | No |
| Registrar consentimiento | Sí | Sí | Sí | No |
| Anular consentimiento | Sí | Sí | No | No |
| Buscar conflictos de interés | Sí | Sí | Sí | No |
| Registrar la decisión de un conflicto | Sí | No | No | No |
| Crear expediente | Sí | Sí | No | No |
| Ver y editar expedientes, resoluciones, notificaciones, audiencias | Sí | Sí | Sí | No |
| Anular cliente o expediente | Sí | No | No | No |
| Anular notificación o resolución sin plazos | Sí | Sí | Sí | No |
| Anular notificación o resolución con plazos | Abogado | Sí | No | No |
| Asignar o reasignar responsable y suplente | Sí | No | No | No |
| Crear plazo o corregir su fecha | Sí | Sí | Sí | No |
| Confirmar, cerrar, anular o reabrir plazo | Abogado | Sí | No | No |
| Anular o reprogramar audiencia (con motivo y aviso al responsable) | Sí | Sí | Sí | No |
| Confirmar asistencia a una audiencia (solo su responsable, o el suplente si es abogado) | Abogado | Sí | No | No |
| Exportar o imprimir la agenda (solo lo que puede ver) | Sí | Sí | Sí | No |
| Configurar anticipaciones y hora del resumen | Sí | No | No | No |
| Redactar escrito y anular borrador | Sí | Sí | Sí | No |
| Aprobar escrito; anular uno aprobado o presentado | Abogado | Sí | No | No |
| Registrar presentación y cargo | Sí | Sí | Sí | No |
| Acuerdo de honorarios | Sí | No | No | R |
| Cuotas, gastos y pagos (incluye anularlos) | Sí | No | No | Sí |

- Socio y administrador son un solo perfil.
- El asistente registra el cargo; el plazo sigue abierto hasta que un abogado lo cierre.
- No se puede dar de baja ni bloquear al último socio activo.

### Qué ve cobranzas

**Ficha de cobro:** nombre o razón social, tipo y número de documento, domicilio, correo y nombre del representante. Además, referencia interna, acuerdos, cuotas, gastos, pagos y sus comprobantes.

**No ve:** resumen de la consulta, consentimiento ni su adjunto, poder, documentos del cliente, contrapartes o testigos, revisiones de conflicto, ni nada del expediente. La API le entrega un objeto propio con solo esos campos, no la ficha completa recortada en pantalla. El contrato firmado es un documento del cliente: no lo ve. El detalle de un gasto es texto libre y la pantalla advierte no describir el caso.

## Expedientes reservados

Para quien no está autorizado, lo reservado no existe: ni en listas, conteos, calendario, búsquedas, avisos o exportaciones; el acceso directo responde `404`.

| Qué | Quién lo ve |
| --- | --- |
| Expediente reservado y todo lo que lleva su id (documentos, resoluciones, notificaciones, plazos, audiencias, escritos, alertas, y consulta, poder o consentimiento ligados a él) | Socio y autorizados del expediente. Responsable y suplente (también de sus plazos y audiencias) quedan autorizados |
| Lo del cliente sin expediente (consulta, documentos, poder, consentimiento, revisión de conflicto), si el cliente está marcado reservado o tiene algún expediente reservado | Socio, autorizados del cliente y autorizados de sus expedientes reservados |
| Ficha `persona` (cliente, contraparte, testigo) | Socio, autorizados del cliente y quien pueda ver al menos un expediente donde participa. Sin ningún expediente, todos según su perfil, salvo cliente marcado reservado. Nunca se muestra su participación en un reservado |
| Coincidencias de conflicto | Se filtran al leer. A quien no puede ver la persona o el expediente: "hay una coincidencia reservada, consulte a un socio". Lo mismo al registrar una persona que parece duplicar una oculta |
| Honorarios, gastos, pagos y sus comprobantes | Solo socio y cobranzas, también en casos reservados (decisión I). Un abogado autorizado no los ve |

### Archivos

Cada archivo tiene un solo propietario y hereda su permiso y su reserva.

| Archivo | Hereda de |
| --- | --- |
| Cargo de notificación, PDF de resolución | Expediente |
| Evidencia de cierre de plazo | Plazo y su expediente |
| PDF de escrito, cargo de presentación, comprobante de tasa adjunto a un escrito | Escrito y su expediente |
| Consentimiento firmado, poder | Su registro: cliente, o expediente si está ligado |
| Documento del cliente o del expediente | Cliente o expediente |
| Comprobante de pago o de gasto | Pago o gasto (solo socio y cobranzas) |

Este control está en la aplicación, no en la base (ADR-004): necesita pruebas por cada endpoint.

## Usuarios: bloqueo y baja

- **Bloquear:** corta el acceso al instante. Sus pendientes quedan marcados "sin responsable activo" y sus avisos van al suplente y al socio.
- **Dar de baja:** exige reasignar en la misma operación los expedientes, plazos abiertos y audiencias programadas donde es responsable o suplente. Lo mismo si un cambio de perfil deja de permitirle ser responsable.

## Registro de accesos

Qué se registra: ver un detalle, cargar listas, calendario y lista del día, buscar, crear, cambiar, anular, reabrir, descargar, exportar, imprimir desde la aplicación, ingresos, fallos y cambios de permiso. La aplicación no puede modificarlo ni borrarlo; sin borrado automático. El socio lo consulta. No puede detectar capturas de pantalla ni copias hechas fuera.

## Operador de la plataforma

Crea el estudio y la invitación del primer socio con un comando en el servidor; nunca fija su contraseña. No hay usuario de soporte que entre a los estudios. Quien administra el servidor o la base podría leer datos: se limita a una persona, con segundo factor en Azure, registro de actividad y compromiso de confidencialidad. Si se necesitara soporte con acceso a datos, se diseña aparte: autorizado por el socio, temporal y registrado.

## Archivos y PDF

Almacén privado; nombre interno `estudio/uuid`; el nombre original nunca se usa como ruta; solo PDF, JPG y PNG, comprobando el contenido; máximo 25 MB (ajustable); descarga como adjunto con `nosniff`; nunca se ejecuta ni se convierte lo subido. El PDF generado no lleva firma ni equivale a presentación.

## Correo

- Asunto y cuerpo sin nombres, materia, juzgado ni número de expediente.
- El enlace no da acceso: exige ingresar.
- El estado se sigue por los avisos del proveedor; rebotes y fallos se muestran y se avisa al socio. "Entregado" no significa leído.
- Antes de publicar: SPF, DKIM y DMARC en un dominio propio (el dominio tiene costo anual, por cotizar).

## Secretos

| Dónde | Cómo |
| --- | --- |
| Local | `.env` (ya excluido en `.gitignore`) y `dotnet user-secrets`; en el repositorio solo `.env.example` sin valores |
| Azure | Identidad administrada para base y archivos (sin contraseña); Key Vault para la clave del correo, su firma de avisos y la clave que protege las sesiones |
| Claves de cifrado de la aplicación | Persistentes y fuera de la imagen (volumen en local; almacén privado protegido con Key Vault en Azure). Si se pierden, se cierran las sesiones y hay que volver a registrar el segundo factor |

Ningún secreto en código, imágenes ni registros. Revisión con `gitleaks` antes de cada commit.

## Respaldos

| Qué | Local | Azure |
| --- | --- | --- |
| Base | Script `pg_dump` a una carpeta fuera del repositorio | Copias automáticas con restauración a un momento, 35 días, dentro de la región |
| Archivos | Copia del volumen junto al volcado | Versionado y borrado recuperable en Blob |
| Prueba de restauración | Antes de cerrar el módulo 1 y en cada cambio del procedimiento | Periódica; frecuencia por decidir |

Las copias contienen datos de todos los estudios: mismo control de acceso que la base. Chile Central no tiene región emparejada ([lista de regiones](https://learn.microsoft.com/en-us/azure/reliability/regions-list)): no hay copia automática en otra región. Una copia adicional fuera de la región no está incluida; es una mejora a valorar.

## Qué sale del Perú al publicar

En la etapa local, con datos ficticios y Mailpit, la aplicación no envía datos fuera del equipo.

| Qué | Dónde se procesa | Contiene |
| --- | --- | --- |
| Base PostgreSQL y sus copias | Chile (Chile Central) | Todos los datos |
| Archivos (Blob), versiones y borrados recuperables | Chile. Elegir redundancia local o por zonas, nunca geográfica | Documentos de casos y clientes |
| Claves de sesión (Blob) y secretos (Key Vault) | Chile. Sin región emparejada, Key Vault replica solo dentro de la región ([fiabilidad](https://learn.microsoft.com/en-us/azure/reliability/reliability-key-vault)) | Claves, no datos de casos |
| Registros y métricas de App Service | Chile los que se configuren. Microsoft puede procesar telemetría del servicio fuera de la región ([residencia de datos](https://azure.microsoft.com/en-us/explore/global-infrastructure/data-residency)); alcance para App Service por confirmar | Datos técnicos, IP; sin datos de casos |
| Cuenta de Azure del operador (Microsoft Entra ID) y soporte de Microsoft | Puede ser global | Datos del operador; lo que se adjunte a un caso de soporte |
| Resend (correo) | **Estados Unidos**, para cualquier región de envío: datos de cuenta, metadatos, registros ([regiones](https://resend.com/docs/dashboard/domains/regions)). Sus 22 subencargados publicados están en Estados Unidos ([lista](https://resend.com/legal/subprocessors)) | Correo del usuario, asunto y cuerpo (referencia interna, fecha, enlace; enlaces de invitación y recuperación) |
| Buzón del destinatario | Según el proveedor de correo de cada usuario | Lo mismo que el correo |
| Repositorio en GitHub | Fuera del Perú | Código y datos ficticios; ningún dato real ni secreto |
| Antivirus, si se contrata | Por verificar antes de aprobarlo | Archivos |

Consultado el 2026-12-23. Aprobar la región (decisión B) o el proveedor (decisión D) **no es una aprobación legal**: el flujo transfronterizo lo decide el abogado.

## Incidentes y cumplimiento

El sistema aporta el registro de accesos para investigar. Faltan, y no son software: procedimiento de incidentes, documento de seguridad, inscripción del banco de datos, oficial de datos, contratos, flujo transfronterizo (RL-042) y conservación o supresión al terminar el servicio (RL-044); además RL-040, RL-043, RL-049 y RL-050. Por la decisión 11 del alcance, v1 no usa datos reales hasta resolverlos.

## Pruebas mínimas obligatorias

1. Con dos estudios, cada endpoint con un id ajeno responde `404`.
2. Toda tabla con `estudio_id` tiene RLS forzada, salvo los esquemas `identidad` y `enrutamiento` (prueba que consulta el catálogo).
3. Sin estudio definido, la base no devuelve filas.
4. Cada endpoint, por cada perfil, con un caso reservado, incluidas las descargas de cada clase de archivo.
5. Cobranzas no recibe en ninguna respuesta resumen, consentimiento, poder ni documentos.
6. Un usuario bloqueado o dado de baja pierde la sesión de inmediato.
7. Los correos no contienen datos del caso.
8. Invitar o recuperar un correo de otro estudio responde igual que uno inexistente.
9. Corregir la fecha de un plazo confirmado mantiene las alertas y avisa al abogado.
10. No existe ninguna regla ni feriado cargado.
11. Una audiencia sin confirmar dentro del margen llega al socio; confirmada, no. Cambiar su fecha, hora o responsable quita la confirmación.
