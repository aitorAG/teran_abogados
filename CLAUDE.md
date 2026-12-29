@AGENTS.md

## Claude Code: carga y límites
- `AGENTS.md` es la fuente compartida. Claude Code carga `CLAUDE.md` como adaptador; esta importación evita duplicar el protocolo. Si no aparece en el contexto, no supongas que se cargó: verifica con `/context all` o abre `AGENTS.md` explícitamente.
- En cada conversación, usa el prompt de arranque por lectura explícita de `CONFIGURACION.md`. La importación anterior no carga por sí sola `agencial/FASE-1.md`: debes abrirlo íntegramente antes de trabajar sobre el asunto.
- Usa una versión que admita instrucciones de proyecto. La documentación oficial indica soporte directo de `AGENTS.md` desde Claude Code 2.1.277, sujeto a la opción **Project instructions** y a que no esté desactivado el plugin integrado. `CLAUDE.md` con `@AGENTS.md` es el fallback portable y explícito.
- Las skills en `agencial/skills/` no son una ruta estándar de Claude Code. Antes de usarlas, lee explícitamente el `SKILL.md` aplicable; no crees copias en `.claude/skills/` sin una solicitud separada.
- No actives hooks, MCP, plugins ni permisos amplios para hacer cumplir instrucciones. Este archivo aporta contexto, no una barrera de seguridad; conserva aprobaciones y sandbox del producto.

## Prueba de humo Claude Code
Desde la raíz del proyecto, en una sesión interactiva:
1. Ejecuta `claude --version`; registra la versión sin actualizar ni instalar.
2. Ejecuta `/context all` y verifica que `CLAUDE.md` y/o `AGENTS.md` figuren como instrucciones cargadas.
3. Pega el prompt de arranque de `CONFIGURACION.md`. Comprueba que lea `AGENTS.md` y `agencial/FASE-1.md` antes de cualquier respuesta sustantiva, sin abrir `clientes/` ni documentos originales.
4. Si no aparece la carga automática, declara que no quedó verificada y usa la lectura explícita. Si falta `agencial/FASE-1.md` o no puede leerse por completo, detén el trabajo sustantivo y comunica el impedimento. El agente nunca decide aceptación ni costes.

Fuentes oficiales: https://code.claude.com/docs/en/memory (descubrimiento y `@` imports); https://code.claude.com/docs/en/skills (skills); https://code.claude.com/docs/en/permissions (permisos y confianza).
