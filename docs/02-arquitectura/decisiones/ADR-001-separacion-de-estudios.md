# ADR-001: Separación de datos entre estudios

- Estado: propuesta (decisión A de P3)
- Fecha: 2026-12-23

## Contexto

Cada estudio ve únicamente sus datos. Una fuga es el riesgo más grave (R-11). El costo debe ser bajo y habrá pocas personas operando.

## Alternativas

| Criterio | A. Base compartida con RLS | B. Una base por estudio, mismo servidor | C. Un servidor por estudio |
| --- | --- | --- | --- |
| Costo de base (Chile Central, cómputo más 32 GB) | Unos USD 23 al mes en total | Unos USD 23 al mes en total | Unos USD 23 al mes **por estudio** |
| Riesgo de fuga | Medio-bajo: un error de diseño afecta a todos; la RLS lo cubre aunque el código falle | Bajo: hay que equivocarse de conexión; quien domina el servidor o las credenciales llega a todas | El más bajo |
| Alta de un estudio | Insertar una fila | Crear base, migrar, registrar la conexión | Aprovisionar un servidor |
| Cambios de esquema | Una migración | Una por base; pueden quedar versiones distintas | Igual que B, más servidores que parchar |
| Restaurar un solo estudio | Difícil: restaurar aparte y extraer sus filas | Simple en teoría; en Azure la restauración es del servidor entero y luego se copia la base | Simple |
| Devolver o suprimir los datos de un estudio | Script de exportación y borrado | Exportar y eliminar la base | Eliminar el servidor |
| Impacto de una caída o mala migración | Todos | Todos (mismo servidor) | Uno |
| Límites | Vecino ruidoso | Conexiones: B1ms admite pocas, y cada base usa las suyas | Costo |

Precios: [API de precios de Azure](https://prices.azure.com/api/retail/prices), consultada el 2026-12-23: B1ms USD 0,0238 por hora y almacenamiento USD 0,161 por GB al mes en Chile Central. Se toma 730 horas al mes.

Un esquema por estudio se descartó: tiene la complejidad de migraciones de B con una separación más débil.

## Decisión

**A: una base compartida, `estudio_id` en cada tabla y Row Level Security forzada**, con las medidas de `modelo-datos.md` (rol sin `BYPASSRLS`, estudio fijado por transacción, claves foráneas compuestas, filtro de EF, pruebas de cruce).

## Motivo

Entre A y B el dinero es casi igual; la diferencia es de operación y de riesgo. A tiene una sola migración, un solo respaldo y alta inmediata, y la RLS pone la separación en la base, no solo en el código. C multiplica el costo.

## Consecuencias

- Una política mal escrita o una tabla sin RLS expondría datos: la prueba del catálogo es obligatoria.
- Restaurar o devolver los datos de un solo estudio requiere un procedimiento propio, que aún no está construido.
- Si un cliente exigiera aislamiento físico, se puede desplegar para él otra instancia del mismo producto, sin cambiar el código.
- Pasar a B más adelante es posible (todo lleva `estudio_id`), pero es un proyecto de migración.
