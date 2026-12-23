# ADR-008: Despliegue y costo mensual

- Estado: propuesta (decisiones B y C de P3)
- Fecha: 2026-12-23

## Ahora: Docker en local (USD 0)

`compose.yaml` con la aplicación, PostgreSQL 18.7 y Mailpit; volúmenes para base, archivos y claves. Imágenes con versión fija y sin root. Las migraciones corren como un paso aparte con el rol `migrador`.

## Después: Azure

Misma imagen en App Service Linux B1 con "Always On", PostgreSQL Flexible Server B1ms, Blob Storage privado y Key Vault. Publicar no está en esta etapa y requiere aprobación.

Precios de lista en USD, 730 horas, sin impuestos, consultados el 2026-12-23 en la [API de precios de Azure](https://prices.azure.com/api/retail/prices).

| Concepto | Chile Central | Brazil South | East US 2 |
| --- | --- | --- | --- |
| App Service B1 Linux | 17,37 | 14,60 | 12,41 |
| PostgreSQL B1ms | 17,37 | 25,55 | 12,41 |
| 32 GB de base | 5,15 | 6,99 | 3,68 |
| Archivos (20 GB), Key Vault, operaciones | cerca de 1 (estimado) | cerca de 1 | cerca de 1 (estimado) |
| Correo (Resend gratuito) | 0 | 0 | 0 |
| **Total aproximado** | **41** | **48** | **30** |

No incluye: dominio, antivirus (ADR-005), Resend Pro (USD 20), copias de base por encima del tamaño aprovisionado, tráfico elevado, monitorización de pago, alta disponibilidad ni un entorno de pruebas en la nube.

## Decisión

- **Chile Central** como región provisional: cercana al Perú y más barata que Brasil. East US 2 ahorra unos USD 11, con más distancia.
- La región definitiva depende del abogado (RL-042): ninguna está en el Perú según lo considerado aquí. Aprobar la región no es una aprobación legal. Inventario de lo que sale del país en `seguridad.md`.
- Chile Central no tiene región emparejada ([lista](https://learn.microsoft.com/en-us/azure/reliability/regions-list)): no hay copia automática en otra región ante la pérdida de la región.
- Verificar antes de crear recursos que Blob y Key Vault estén disponibles con estas condiciones.
- Registros y métricas básicos de App Service; sin Application Insights de pago.

## Alternativas

| Alternativa | Por qué no |
| --- | --- |
| Máquina virtual con todo en Docker | Puede ser más barata, pero obliga a parchar, respaldar y vigilar a mano |
| Container Apps o Kubernetes | Sin necesidad |
| PostgreSQL dentro de un contenedor en App Service | Riesgo de pérdida de datos |
| Plan gratuito de App Service | Sin "Always On": las alertas se detendrían |

## Consecuencias

- B1 y B1ms son pequeños: suficientes para pocos estudios; vigilar memoria y conexiones.
- Una sola instancia: hay cortes breves al publicar o si falla.
- Los precios cambian; volver a verificarlos antes de publicar.
