# Commit and Push Command

Crea un commit con los cambios actuales y hace push automáticamente.

## Instrucciones

1. **Genera el mensaje de commit** usando el agente `commit-message-standardizer`:
   - Lanza el agente con la Task tool: `subagent_type: "commit-message-standardizer"`
   - El agente ejecutará lint y build, analizará los cambios y **retornará** un mensaje de commit
   - Si el agente reporta errores de lint/build, NO continúes hasta que estén resueltos

2. **Ejecuta el commit** con el mensaje recibido del agente:
   - Usa `git add .` para agregar todos los cambios (o los archivos relevantes)
   - Ejecuta `git commit -m "<mensaje>"` con el mensaje exacto que retornó el agente
   - **IMPORTANTE**: El mensaje debe ser limpio, sin estas líneas:
     - `🤖 Generated with [Claude Code](https://claude.com/claude-code)`
     - `Co-Authored-By: Claude <noreply@anthropic.com>`

3. **Ejecuta el push**:
   - Solo si el commit fue exitoso, ejecuta `git push`
   - Muestra el resultado del push al usuario

4. **Manejo de errores**:
   - Si lint/build falla → el agente lo reportará, NO hagas commit
   - Si el commit falla → NO hagas push, informa el error
   - Si el push falla → informa el error al usuario

## Responsabilidades

| Componente | Responsabilidad |
|------------|-----------------|
| **Agente** | Validar (lint/build), analizar cambios, generar mensaje |
| **Comando** | Ejecutar `git add`, `git commit`, `git push` |

## Notas

- El agente NO ejecuta comandos git, solo genera el mensaje
- Este comando orquesta todo el flujo: validación → commit → push
