# ADR-003: Ingreso, sesiones y segundo factor

- Estado: propuesta (decisión F de P3)
- Fecha: 2026-12-23

## Decisión

- ASP.NET Core Identity dentro de la aplicación.
- Contraseña más código de una aplicación autenticadora (TOTP), obligatorio para todos, con códigos de recuperación de un solo uso.
- Sesión por cookie (`HttpOnly`, `Secure`, `SameSite=Strict`) con protección CSRF. Sin tokens guardados en el navegador.
- Sesiones registradas en la base y comprobadas en cada petición: una baja o un cambio de perfil surte efecto de inmediato.
- El secreto TOTP se cifra: Identity por defecto lo guarda sin cifrar y hay que sustituir esa parte.
- Alta solo por invitación de un solo uso. Invitar un correo que ya tiene cuenta (en este u otro estudio) responde y se ve igual: "invitación enviada", pendiente hasta caducar. Solo el dueño del buzón recibe el aviso de que ya tiene cuenta y no puede aceptarla.
- Contraseña olvidada: se pide por correo y la respuesta es siempre la misma. Enlace de un solo uso (30 minutos, valor de producto); para fijar la nueva contraseña se pide el TOTP o un código de recuperación. Cierra todas las sesiones, tiene límite de peticiones y queda registrado. No reinicia el segundo factor.
- Fallos de ingreso: los de correos desconocidos se guardan en `identidad.evento_ingreso`, sin estudio.
- Recuperación: el socio reinicia el segundo factor de sus usuarios. Si es el único socio quien lo pierde, lo hace el operador tras comprobar su identidad por un medio acordado; queda registrado.

## Alternativas

| Alternativa | Por qué no |
| --- | --- |
| Código por SMS | Costo y riesgo de suplantación de línea |
| Código por correo | El mismo correo que se puede haber robado |
| Proveedor externo (Microsoft Entra External ID, Auth0) | Otra dependencia, datos de cuentas fuera y posible costo; no hace falta |
| Llaves de acceso (passkeys) | Buena mejora posterior; .NET 10 ya las admite |
| Token JWT en el navegador | Más difícil de revocar y expuesto ante XSS |

## Consecuencias

- La plataforma custodia contraseñas (como hash) y secretos TOTP.
- Cada usuario necesita un teléfono o programa autenticador.
- La recuperación por el operador es un punto de posible engaño: necesita un procedimiento escrito.
