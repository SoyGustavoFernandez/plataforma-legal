# Cómo usarlo

## Antes de empezar: conecta tu GitHub personal

1. En GitHub, con tu cuenta `soygustavofernandez`, crea un repositorio **privado** y vacío llamado `plataforma-legal`.
2. En la terminal, dentro de la carpeta del proyecto, ejecuta esto con tu correo personal:

       git init -b main
       git config --local user.name "Gustavo Fernández"
       git config --local user.email "TU-CORREO-PERSONAL"
       git remote add origin https://soygustavofernandez@github.com/soygustavofernandez/plataforma-legal.git
       git add .
       git commit -m "Configuración inicial"
       git push -u origin main

3. Si se abre una ventana para iniciar sesión, entra con tu cuenta personal.

`--local` hace que estos datos valgan solo para este proyecto y no cambien tu configuración del trabajo.

## Arrancar el equipo

1. Copia el contenido de esta carpeta en la raíz de un repositorio nuevo. La carpeta `.claude` puede estar oculta.
2. Abre una terminal ahí y ejecuta `claude`. La sesión ya arranca como project manager.
3. Escribe: `Inicia el proyecto`.
4. Cuando se detenga, revisa lo que te indique y edita `docs/APROBACIONES.md`.
5. Vuelve a Claude Code y escribe: `Ya aprobé, continúa`.

Para seguir otro día, abre `claude` y escribe: `Continúa el proyecto`. El avance está en `docs/ESTADO.md`.

Si quieres una sesión normal, sin project manager, quita la línea `agent` de `.claude/settings.json`.

## Crear otro agente a mano

Crea `.claude/agents/mi-agente.md`:

    ---
    name: mi-agente
    description: Qué hace y cuándo usarlo
    tools: Read, Write
    model: inherit
    ---

    Eres... Entregas... No debes...

Luego agrega su nombre a la lista `Agent(...)` de `project-manager.md`.
