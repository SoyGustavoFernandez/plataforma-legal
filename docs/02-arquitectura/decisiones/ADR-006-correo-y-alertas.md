# ADR-006: Correo y alertas

- Estado: propuesta (decisión D de P3)
- Fecha: 2026-12-23

## Decisión

- El correo se envía detrás de una interfaz. En local va a Mailpit, un buzón de pruebas gratuito: ningún correo sale.
- Para publicar: **Resend**, plan gratuito (USD 0; 3.000 correos al mes, 100 al día, 1 dirección de avisos, registros 30 días). Si no alcanza, Pro a USD 20 al mes (50.000). [Precios](https://resend.com/pricing). No se abre cuenta sin aprobación.
- Un resumen diario por usuario, no un correo por plazo, para no agotar el límite. Hora configurable por estudio. Si el servidor estuvo caído, se envía al volver, sin duplicar.
- Todo aviso de un plazo o audiencia va al responsable y al suplente; sin suplente, también al socio.
- Aviso inmediato, fuera del resumen: plazo o audiencia creado o movido a hoy (o a una fecha ya pasada) después del envío del día, y plazo confirmado cuya fecha se corrige.
- Plazos vencidos sin cerrar: se repiten en cada resumen al responsable, al suplente y al socio hasta que se cierren o anulen.
- Audiencia sin confirmar (R-33): si sigue programada y faltan N días calendario o menos, se avisa a todos los socios activos, además del responsable y el suplente. Va marcada "sin confirmar" en cada resumen diario y en la lista del día, hasta que se confirme, se anule o llegue su hora. Si entra en ese margen (creada, movida o sin su confirmación) después del envío del día, el aviso es inmediato. N lo edita el socio por estudio; valor inicial 3, mínimo 1. Es un valor de producto, no legal.
- El día del vencimiento, la pantalla advierte: "La presentación puede depender del horario de atención del órgano o canal; verifíquelo". No fija ninguna hora.
- Aviso de rebote: llega sin sesión; el estudio se obtiene de `enrutamiento.envio_proveedor` (`modelo-datos.md`).
- Anticipaciones en días calendario, configurables por estudio. Los valores iniciales son del producto, no legales.
- Pendientes en la base, con reintentos. Los avisos del proveedor actualizan el estado; fallos y rebotes se muestran y se escalan al socio.
- La lista del día al entrar no depende del correo.

## Alternativas

| Alternativa | Por qué no |
| --- | --- |
| Azure Communication Services Email | Microsoft anunció su retiro el 2028-09-30 y recomienda no empezar soluciones nuevas ([resumen](https://groundmail.dev/blog/azure-communication-services-email-retirement/), [aviso en Microsoft Learn](https://learn.microsoft.com/en-us/azure/communication-services/concepts/email/sender-reputation-managed-suppression-list)) |
| Amazon SES | Muy barato (cerca de USD 0,10 por 1.000, sin verificar en la página oficial), pero exige cuenta de AWS y más configuración para los rebotes |
| SMTP de una cuenta personal u oficina | Sin estado de entrega fiable |
| SMS o WhatsApp | De pago y fuera del alcance |

## Consecuencias

- Las direcciones de los usuarios y la referencia interna se procesan en Estados Unidos, sea cual sea la región de envío ([Resend](https://resend.com/docs/dashboard/domains/regions)): entra en la revisión de RL-042. Aprobar este proveedor no es una aprobación legal.
- El límite de 100 al día alcanza para unas decenas de usuarios; hay que vigilarlo.
- Hace falta un dominio propio (costo anual por cotizar).
- Cambiar de proveedor solo afecta a un adaptador.
