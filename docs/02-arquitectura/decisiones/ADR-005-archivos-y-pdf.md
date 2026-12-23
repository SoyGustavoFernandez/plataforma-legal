# ADR-005: Archivos y generación de PDF

- Estado: propuesta (decisión E de P3)
- Fecha: 2026-12-23

## Decisión

- Archivos fuera de la base, detrás de una interfaz: un volumen en local y un contenedor privado de Azure Blob Storage después. Sin enlaces públicos ni temporales para el usuario: la API comprueba permiso, registra y transmite.
- Solo PDF, JPG y PNG, comprobando el contenido real; máximo 25 MB (ajustable).
- PDF generado en el servidor con PDFsharp/MigraDoc (licencia MIT), a partir de texto con formato limitado.
- Antivirus: una interfaz de análisis preparada y desactivada. Se decide antes de usar datos reales.

## Antivirus: opciones

| Opción | Costo | Observación |
| --- | --- | --- |
| Ninguno | USD 0 | Aceptable solo con datos ficticios. Un archivo infectado podría pasar de un usuario a otro del mismo estudio |
| Microsoft Defender for Storage con análisis de malware | De pago: cargo por cuenta más por GB analizado. **Precio vigente no confirmado**: una fuente antigua indica USD 0,15 por GB | Poco trabajo, solo sobre Blob. [Descripción](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-storage-introduction) |
| ClamAV en contenedor propio | Sin licencia, pero pide al menos 3 GiB de RAM ([documentación](https://docs.clamav.net/manual/Installing/Docker.html)) | Obliga a un plan más grande y a mantenerlo |

Propuesta: seguir sin antivirus en local y, antes de publicar, cotizar Defender en la calculadora de Azure y volver a pedir aprobación.

## Alternativas

| Alternativa | Por qué no |
| --- | --- |
| Archivos dentro de PostgreSQL | El almacenamiento de base cuesta unas cinco veces más que Blob y agranda los respaldos |
| Disco del App Service | Menos control y respaldo más difícil |
| QuestPDF | Gratis solo con ingresos anuales menores a USD 1.000.000 ([licencia](https://www.questpdf.com/license/community.html)) |
| PDF desde HTML con un navegador | Consume mucha memoria y amplía la superficie de ataque |

## Consecuencias

- Base y archivos se respaldan por separado y pueden quedar desfasados tras una restauración.
- El PDF será sencillo; el formato legal (RL-033) no está validado y no se implementa.
- Los archivos anulados se conservan y ocupan espacio.
