# Plataforma de gestión para estudios de abogados

Estas reglas valen para todos los agentes. El flujo lo dirige `project-manager`.

## Tecnología

- Backend: .NET en su versión LTS vigente, arquitectura limpia y CQRS
- Frontend: Angular
- Base de datos: PostgreSQL
- Entrega: Docker en local; más adelante, Azure App Service

## Reglas

- Los agentes se pasan el trabajo con documentos en `docs/`, no con mensajes sueltos.
- Cada agente escribe solo donde su rol lo indica. Si ve un error ajeno, lo reporta.
- Solo un humano edita `docs/APROBACIONES.md` y marca reglas legales como VALIDADAS. Ningún agente lo hace, ni usando la terminal.
- Ninguna regla legal sin validar se convierte en código.
- Cada estudio ve únicamente sus datos.
- No guardar contraseñas de SINOE, no resolver captchas y no leer CEJ o SINOE automáticamente.
- Datos de ejemplo siempre ficticios. No usar nombres, logos ni diseños de clientes.
- Ningún secreto en el repositorio.
- No decir que algo funciona si no se ejecutó.

## Git y GitHub

- El repositorio es personal y privado: `https://github.com/soygustavofernandez/`. Nunca usar cuentas, organizaciones, repositorios, paquetes ni credenciales de una empresa.
- Antes del primer commit de cada sesión, comprobar `git config --local user.name`, `git config --local user.email` y `git remote -v`. Si falta la identidad local, si el correo es de una empresa o si el remoto no es de `soygustavofernandez`, detenerse y avisar a Gustavo.
- No cambiar la configuración global de Git (`--global`).
- `devops-local` hace los commits, uno por módulo revisado, en una rama `modulo/<nombre>`. Los demás agentes no hacen commits.
- Ningún agente hace `git push`, crea repositorios ni cambia el remoto. Eso lo hace Gustavo.
