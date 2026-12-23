# ADR-004: Permisos, expedientes reservados y registro de accesos

- Estado: propuesta (decisiones G, H e I de P3)
- Fecha: 2026-12-23

## Decisión

- Cuatro perfiles fijos con la matriz de `seguridad.md`. Sin permisos configurables por el usuario en v1.
- Los permisos se comprueban en la capa de aplicación; la pantalla solo oculta.
- Expedientes reservados: un único filtro de visibilidad en la aplicación, aplicado a toda entidad ligada a un expediente y a lo que cuelga del cliente y de la persona. Cada archivo tiene un solo propietario y hereda su permiso y reserva. Reglas en `seguridad.md`.
- El socio puede marcar reservado a un cliente antes de que exista el expediente.
- La separación entre estudios sigue en la base (ADR-001).
- Registro de accesos en una tabla de solo agregar, escrita por la misma aplicación. Si no se puede registrar, no se entrega el dato.
- Búsqueda de conflictos: recorre todo el estudio; lo reservado se informa sin detalles a quien no está autorizado.
- Cobranzas: ficha de cobro del cliente (sin resumen, consentimiento, poder ni documentos), referencia interna, honorarios, gastos y pagos, también de casos reservados. La API le devuelve un objeto propio con solo esos campos.
- Se registran también las cargas de listas, calendario y lista del día, con los ids mostrados.

## Alternativas

| Alternativa | Por qué no o por qué sí |
| --- | --- |
| Reservados también con RLS en la base | Más protección, pero políticas en todas las tablas hijas y excepciones para alertas, cobranzas y conflictos. Es el refuerzo a añadir si las pruebas muestran que el filtro único no basta |
| Permisos configurables por estudio | Más difícil de probar y de explicar |
| La búsqueda de conflictos ignora lo reservado | Podría aceptarse un caso contra un cliente propio |
| Solo el socio busca conflictos | No revela nada, pero el abogado que recibe al cliente no puede alertar |
| Registro en un servicio externo | Costo; no hace falta en v1 |

## Consecuencias

- Un endpoint que olvide el filtro expondría un caso reservado dentro del mismo estudio: pruebas obligatorias por endpoint.
- El aviso de coincidencia reservada revela que existe algo, aunque no qué.
- El registro crece sin límite; en el volumen esperado no afecta el costo de forma apreciable. Su conservación legal se define tras P2.
- Quien administra la base podría alterar el registro.
