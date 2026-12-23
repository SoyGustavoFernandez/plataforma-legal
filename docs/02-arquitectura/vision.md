# Visión de la arquitectura (v1)

Para aprobar en P3. Alcance: `docs/01-requerimientos/alcance.md`, con sus 11 decisiones ya aprobadas. Los contratos de API (`api/<modulo>.md`) se escriben después, antes de programar cada módulo. Nada de esto se ha ejecutado: no hay código.

## En una frase

Una sola aplicación .NET (que también entrega la pantalla Angular), una sola base PostgreSQL compartida por los estudios y separada por la propia base, un almacén privado de archivos y un proveedor de correo.

## Decisiones para aprobar en P3

| N.º | Decisión | Propuesta | Detalle |
| --- | --- | --- | --- |
| A | ¿Cómo se separan los estudios? | Una base compartida, con aislamiento impuesto por PostgreSQL (RLS) | ADR-001 |
| B | ¿Región de Azure? | Chile Central, provisional; se confirma antes de usar datos reales | ADR-008 |
| C | ¿Presupuesto mensual cuando se publique? | Unos USD 41 al mes, sin impuestos. Hoy no se contrata nada | ADR-008 |
| D | ¿Proveedor de correo? | Resend: USD 0 hasta 3.000 correos al mes (100 al día); luego USD 20 | ADR-006 |
| E | ¿Antivirus para los archivos? | No en local con datos ficticios. Decidir (tiene costo) antes de usar datos reales | ADR-005 |
| F | ¿Cómo es el segundo factor? | Aplicación de códigos (TOTP), obligatoria para todos; sin SMS ni correo | ADR-003 |
| G | ¿Quién ve y hace qué? | La matriz de `seguridad.md`: abogados y asistentes ven todos los expedientes no reservados; pagos solo socio y cobranzas; el asistente no crea expedientes ni confirma, cierra, anula o reabre plazos; el responsable es un abogado; la decisión de un conflicto es del socio | ADR-004 |
| H | En la búsqueda de conflictos, ¿qué pasa si la coincidencia está en un caso reservado? | Se avisa "hay una coincidencia reservada, consulte a un socio", sin más datos | ADR-004 |
| I | ¿Cobranzas ve los datos de cobro de casos reservados? | Sí: ficha de cobro, referencia interna, honorarios, gastos y pagos; nada del contenido, resumen, poder ni consentimiento | ADR-004 |

Aprobar B o D no es una aprobación legal del alojamiento fuera del Perú (RL-042).

Gustavo aprobó en el chat (2026-12-23) las decisiones A a I, incluyó en v1 el escalamiento de audiencias sin confirmar (R-33, diseño en ADR-006) y dejó para después la lista diaria de casillas (R-08). El estado de P3 es el que figure en `docs/APROBACIONES.md`.

## Componentes

```mermaid
flowchart LR
    U[Usuario del estudio<br/>navegador] -->|HTTPS, mismo origen| APP

    subgraph APP[Aplicación .NET 10: un solo proceso]
        WEB[Angular 22<br/>archivos estáticos]
        API[API REST<br/>sesión y permisos]
        M1[Módulo Clientes y expedientes<br/>incluye usuarios]
        M2[Módulo Plazos y calendario]
        M3[Módulo Escritos y pagos]
        AUD[Registro de accesos]
        JOB[Tareas en segundo plano<br/>alertas y reintentos]
        API --> M1 & M2 & M3
        M1 & M2 & M3 --> AUD
        M2 --> CALC[Calculadora de plazos<br/>DESACTIVADA]
        JOB --> M2
    end

    M1 & M2 & M3 & AUD --> DB[(PostgreSQL 18<br/>RLS por estudio)]
    M1 & M2 & M3 --> FILES[(Archivos privados<br/>PDF e imágenes)]
    JOB --> MAIL[Correo]
    MAIL -.estado de entrega.-> API
    OP[Operador de la plataforma] -->|comando en el servidor<br/>sin pantalla web| APP
```

CEJ, SINOE y El Juez Te Escucha son solo enlaces que el usuario abre en su navegador. La aplicación no se conecta a ellos.

## Tecnología (verificada el 2026-12-23)

| Pieza | Versión | Fuente |
| --- | --- | --- |
| .NET (LTS vigente) | .NET 10, parche 10.0.16; soporte hasta 2028-11-14. Existe .NET 11, pero no es LTS | [política de soporte](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core) |
| Angular | 22 (activa; LTS hasta 2028-06), TypeScript 6.0, Angular Material | [versiones](https://angular.dev/reference/releases) |
| Node.js (solo para compilar) | 24 LTS, mínimo 24.15.0 | [compatibilidad](https://angular.dev/reference/versions) |
| PostgreSQL | 18.7. Existe 19.0, pero en Azure está en vista previa | [PostgreSQL](https://www.postgresql.org/support/versioning/), [Azure](https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/concepts-supported-versions) |
| Acceso a datos | Entity Framework Core 10 con Npgsql (versión exacta del paquete por verificar al crear el proyecto) | |
| PDF | PDFsharp/MigraDoc 6.2.4, licencia MIT | [NuGet](https://www.nuget.org/packages/pdfsharp/) |

Las versiones exactas se fijan al crear el proyecto y se actualizan a su último parche.

## Organización del código

```
src/
  backend/
    Domain/          reglas propias del negocio, sin dependencias
    Application/     comandos y consultas (CQRS), permisos, puertos
    Infrastructure/  PostgreSQL, archivos, correo, PDF
    Host/            API, tareas en segundo plano, comandos del operador
    tests/           unitarias, de arquitectura y de aislamiento
  frontend/          Angular
```

Dentro de cada capa hay una carpeta por módulo (`Identidad`, `Clientes`, `Expedientes`, `Plazos`, `Escritos`, `Pagos`). Las dependencias apuntan hacia `Domain`. Un módulo usa a otro solo por sus interfaces públicas; lo comprueban pruebas de arquitectura.

CQRS en su forma simple: un comando cambia datos, una consulta los lee, ambos contra la misma base. Sin MediatR (ahora es de pago para algunas empresas), sin bus de mensajes, sin caché, sin microservicios. Ver ADR-002.

## Qué cubre cada módulo

| Módulo | Contenido | Depende de P2 |
| --- | --- | --- |
| 1. Clientes y expedientes | Estudios, usuarios, perfiles, segundo factor, reservados, registro de accesos, clientes, poder, consentimiento, conflictos, partes, casillas (sin contraseñas), enlaces, reasignación | Casi nada |
| 2. Resoluciones, plazos y calendario | Notificaciones, resoluciones, plazos con fecha manual, confirmación y cierre, audiencias con confirmación de asistencia y escalamiento, calendario, choques, alertas, lista del día, exportar e imprimir | Solo el cálculo |
| 3. Escritos y pagos | Borrador, aprobado, presentado; versiones; PDF; honorarios, cuotas, gastos, pagos en PEN y USD | Casi nada |

## Reglas transversales

- Los instantes se guardan en UTC; las fechas de vencimiento son fechas sin hora. "Hoy" y la pantalla usan `America/Lima`.
- Mientras no haya cálculo, las pantallas de plazos dicen que las fechas las puso el usuario y que la plataforma no vigila la casilla ni el CEJ.
- En v1 nada se borra físicamente: se anula, con motivo y rastro. Es provisional hasta validar RL-041 y RL-044.
- Los campos de notas advierten que no se deben escribir contraseñas.

## Riesgos abiertos

| Riesgo | Estado |
| --- | --- |
| No hay alta disponibilidad: una sola instancia. Una caída el día de un vencimiento afecta (R-10) | Se mitiga con exportar e imprimir la agenda. Alta disponibilidad cuesta aproximadamente el doble o más en base de datos |
| La alerta es solo por correo y puede no llegar (R-09) | Lista del día, suplente, estado de envío y aviso al socio |
| No hay lista diaria de casillas por revisar (R-08), aplazada | En v1 solo la advertencia en pantalla de que el registro es manual |
| Confirmar la asistencia no garantiza que alguien vaya, y una audiencia no registrada o con fecha errada no se escala (R-33) | Riesgo residual. El aviso legal sobre la inasistencia (RL-047) no se muestra hasta que esté validada |
| El operador con acceso al servidor o a la base podría leer datos (R-14) | No se elimina técnicamente; acceso mínimo, registrado y con compromiso de confidencialidad |
| Devolver o suprimir todos los datos de un estudio que se va (RL-044) no está en el alcance | Sin diseño detallado; requiere regla validada |
| Atender derechos del titular (R-21): v1 busca personas, pero no tiene exportación por persona | Pendiente de definir |
| Alojar datos fuera del Perú (RL-042): Chile y, para el correo, Estados Unidos | Lo debe responder el abogado antes de usar datos reales |
| Chile Central no tiene región emparejada: perder la región dejaría sin copia automática (R-10) | Sin mitigación en v1; una copia en otra región es una mejora con costo por cotizar |
| No hay aviso de accesos inusuales, salvo bloqueos (R-26) | Aceptado para v1; el segundo factor es el control principal |
| Quién mantiene feriados y suspensiones cuando se active el cálculo (R-02, P-05) | Sin responsable asignado |
| Numeración y formato del PDF de escritos (RL-033) | PDF básico; puede no servir para presentar tal cual |
