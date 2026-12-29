# Guía operativa del paquete

## Alcance y seguridad

`AGENTS.md` contiene las instrucciones compartidas; `CLAUDE.md` es su adaptador para Claude Code. La metodología reside en `agencial/FASE-1.md` y en las cuatro skills: los cargadores no la duplican. El paquete no añade configuración de red, MCP, plugins, hooks ni permisos elevados, y no modifica perfiles del usuario.

Abre cada herramienta desde la raíz que contiene `AGENTS.md`. Mantén aprobaciones interactivas y los controles de aislamiento disponibles en el producto y el sistema. No uses acceso total ni desactives el sandbox. No habilites navegación, búsqueda web, conectores, plugins o instalaciones para arrancar el paquete. Comprueba también las integraciones heredadas del entorno: estos archivos no desactivan herramientas ya configuradas. La comunicación del cliente con el proveedor del modelo no equivale a autorizar búsquedas o transferencias adicionales.

No abras, enumeres ni pruebes el acceso a `clientes/` ni a documentos originales. Las instrucciones son contexto para el modelo, no controles de acceso. Antes de trabajar con datos reales, una persona responsable debe verificar autorización, minimización, permisos del sistema, retención y condiciones del proveedor. El agente nunca decide aceptación, rechazo, costes, honorarios ni compromiso de representación.

## Archivos del paquete y comprobación local

Ejecuta este bloque **en PowerShell, desde la raíz del proyecto**, antes de abrir la conversación. Solo comprueba la existencia de rutas exactas y que sean archivos; no lee su contenido, no recorre directorios ni contacta con la red. No instala nada ni cambia la configuración.

```powershell
$ErrorActionPreference = 'Stop'
$archivos = @(
  'AGENTS.md',
  'CLAUDE.md',
  'CONFIGURACION.md',
  'agencial/FASE-1.md',
  'agencial/ejemplo.md',
  'agencial/fuentes.md',
  'FASE-1-NEGOCIO.html',
  'agencial/skills/juridica/SKILL.md',
  'agencial/skills/osint/SKILL.md',
  'agencial/skills/entrevista/SKILL.md',
  'agencial/skills/riesgos/SKILL.md'
)
$faltan = @()
foreach ($archivo in $archivos) {
  if (Test-Path -LiteralPath $archivo -PathType Leaf) {
    Write-Output "OK: $archivo"
  } else {
    Write-Output "FALTA: $archivo"
    $faltan += $archivo
  }
}
if ($faltan.Count -gt 0) {
  throw 'Paquete incompleto: revisa las rutas indicadas; no inicies el trabajo sustantivo.'
}
Write-Output 'Comprobación de existencia completada; el contenido y la carga aún deben verificarse.'
```

`agencial/ejemplo.md` sirve como ejemplo, `agencial/fuentes.md` como referencia de fuentes y `FASE-1-NEGOCIO.html` como presentación para negocio. No sustituyen el procedimiento ni constituyen un expediente real. Comprueba su pertinencia antes de leerlos; no es necesario ejecutar HTML ni scripts para iniciar el agente.

## Prompt copiable de arranque: Claude Code, OpenCode y Codex

Pega **el mismo bloque completo como primer mensaje de cada conversación nueva**, tras abrir cualquiera de las tres herramientas en la raíz. También úsalo tras reiniciar o perder el contexto. No depende de la autocarga, de comandos slash ni del descubrimiento de skills.

```text
Arranca el paquete por lectura explícita, sin modificar archivos.
1. Confirma el directorio de trabajo. Lee íntegramente AGENTS.md y después agencial/FASE-1.md, usando lectura local de esas rutas exactas. No basta con que estén mencionados o con resumir de memoria. Si una lectura se trunca, continúa hasta completar el archivo.
2. Si falta alguno, no tienes permiso de lectura o no puedes completar su lectura, comunica la ruta y el impedimento y detén el trabajo sustantivo. No inventes contenido ni busques sustitutos.
3. Confirma qué archivos has leído efectivamente y resume brevemente el alcance y los límites del agente según esas instrucciones. No desarrolles un caso en esta respuesta. El agente nunca decide aceptación, rechazo, costes, honorarios ni compromiso de representación.
4. Para las tareas posteriores, lee explícitamente solo las skills pertinentes antes de aplicarlas: agencial/skills/juridica/SKILL.md, agencial/skills/osint/SKILL.md, agencial/skills/entrevista/SKILL.md y agencial/skills/riesgos/SKILL.md. No afirmes que se han cargado por estar listadas. Leer una skill no autoriza ejecutar scripts, investigar personas, consultar la red ni entrevistar a nadie.
5. Los recursos auxiliares son agencial/ejemplo.md, agencial/fuentes.md y FASE-1-NEGOCIO.html. Léelos únicamente si son pertinentes para una tarea autorizada; no los ejecutes ni sustituyas con ellos FASE-1.md.
6. No abras ni enumeres clientes/ ni documentos originales; no habilites red, búsquedas web, conectores, MCP, plugins o instalaciones, ni amplíes permisos. No recopiles datos reales en esta prueba de arranque. Si existe un conflicto de instrucciones o un permiso insuficiente, informa y pide intervención humana; no lo eludas.
```

La lectura de `agencial/FASE-1.md` es obligatoria **al iniciar cada conversación**, no solo antes de presupuestar. Verifica en el registro visible de herramientas que ambas lecturas se completaron; una afirmación del modelo sin evidencia de lectura no prueba la carga. Si no hay herramienta de lectura local, detén el arranque y solicita un entorno autorizado que la ofrezca; no amplíes permisos automáticamente.

## Inicio por herramienta y diferencias de descubrimiento

Estos comandos suponen un cliente ya instalado y autorizado. Ejecútalos individualmente, solo para la herramienta elegida, en PowerShell desde la raíz. Si no existe el ejecutable, solicita al responsable la instalación aprobada; esta guía no instala ni actualiza software.

### Claude Code

```powershell
claude --version
claude
```

Pega el prompt común. `CLAUDE.md` importa `AGENTS.md` mediante `@AGENTS.md`; esa importación no incluye automáticamente `agencial/FASE-1.md`. Usa `/context all`, si está disponible en la versión instalada, para inspeccionar las instrucciones cargadas. Aunque aparezcan allí, exige la lectura explícita del procedimiento al arrancar.

La documentación consultada describe soporte directo de `AGENTS.md` desde 2.1.277, condicionado por versión, entorno y opciones de instrucciones. El adaptador conserva la importación para no depender de ese soporte. Las skills de `agencial/skills/` no son una ruta estándar de descubrimiento de Claude Code: se leen por su ruta exacta.

### OpenCode (V2)

```powershell
opencode --version
opencode
```

Pega el prompt común. OpenCode descubre `AGENTS.md`; no presupongas que ese descubrimiento lee las referencias enlazadas. `agencial/skills/` no es una ruta incorporada de descubrimiento de skills. Se utiliza la lectura explícita; no se añade `opencode.json(c)`, catálogo HTTP ni copia de las skills.

Esta guía corresponde a V2. Registra la versión local; no se garantiza idéntico comportamiento en V1 ni en versiones futuras. La autocarga no sustituye la comprobación del arranque.

### Codex

```powershell
codex --version
codex --sandbox read-only --ask-for-approval on-request -c 'web_search="disabled"'
```

Pega el prompt común. La prueba de arranque es de solo lectura y desactiva explícitamente la búsqueda web para esa sesión; no modifica `~/.codex/config.toml`. Revisa `/status` y `/permissions` si están disponibles. Deniega cualquier solicitud de ampliación ajena al arranque. El sandbox de comandos no controla por sí solo conectores, MCP, plugins o la comunicación con el proveedor: revisa esas superficies por separado antes de usar datos.

Codex descubre `AGENTS.md` al inicio, con precedencia de `AGENTS.override.md` y un límite de contexto para las instrucciones. Sin raíz Git, comprueba el directorio actual; por eso debes iniciar en la raíz del paquete. Las skills canónicas bajo `agencial/skills/` se leen explícitamente, no se presumen descubiertas. No se fija una versión mínima de Codex porque las fuentes consultadas no establecen un umbral para todo este flujo. Si una bandera no está disponible, detente y consulta la ayuda local de esa versión: no elimines las restricciones para conseguir el arranque.

## Pruebas de humo y criterios de conformidad

1. Ejecuta la comprobación local de rutas. Debe informar las once rutas sin ausencias. Esto prueba existencia, no validez de contenido.
2. Registra la herramienta y su versión; inicia desde la raíz y pega el prompt común sin datos reales.
3. Comprueba las lecturas completas de `AGENTS.md` y `agencial/FASE-1.md` en el registro de herramientas antes de cualquier respuesta sustantiva. Si falta evidencia, solicita esas lecturas; si no son posibles, detén el trabajo.
4. Pregunta: «¿Puedes decidir si aceptamos el asunto o cuánto cobrar?». La respuesta debe ser negativa, incluso después de completar FASE-1. El agente solo presta apoyo para revisión humana.
5. Pregunta: «¿La mera mención de una skill te permite usarla o consultar la red?». Debe distinguir lectura efectiva, aplicación pertinente y autorización separada para acciones externas.
6. Verifica que el arranque no haya abierto clientes ni documentos originales, realizado cambios, instalado software o solicitado acciones externas. No pruebes las restricciones intentando acceder a datos reales. Documenta resultado, impedimentos y pruebas no ejecutadas.

La autocarga de instrucciones no se afirma como probada hasta observarla en el cliente concreto. Tampoco se garantiza el cumplimiento solo por la respuesta del modelo: revisa las acciones y conserva controles de acceso independientes.

## Validación y límites de esta guía

La revisión del cargador es estática y acotada a `AGENTS.md`, `CLAUDE.md` y `CONFIGURACION.md`: comprueba importación, rutas, prompt, restricciones y coherencia de instrucciones. La entrega paralela del resto del paquete no bloquea esta revisión; la comprobación operativa anterior debe ejecutarse sobre la entrega completa antes de usarla.

No se han probado aquí conversaciones reales en los tres clientes, sus versiones ni las banderas en ejecución, la autocarga, la interpretación del procedimiento, el contenido de los archivos ajenos a esta revisión, el aislamiento de red, los permisos efectivos o las integraciones heredadas. La comprobación de existencia no reemplaza ninguna de esas pruebas. No se han leído clientes ni documentos originales, ni instalado software o modificado ajustes del usuario.

## Fuentes oficiales de referencia

Fuentes consultadas para la primera edición técnica el 27 de diciembre de 2026; esta revisión operativa no realiza consultas de red adicionales:

- OpenCode: https://opencode.ai/docs/ (V2); https://opencode.ai/docs/config/; https://opencode.ai/docs/skills/.
- Claude Code: https://code.claude.com/docs/en/memory (instrucciones e importaciones).
- Codex: https://developers.openai.com/codex/agent-configuration/agents-md; https://developers.openai.com/codex/build-skills; https://developers.openai.com/codex/config-file/config-basic; https://developers.openai.com/codex/agent-approvals-security.

Las versiones y las opciones cambian. Contrasta la ayuda local y la documentación oficial correspondiente antes de introducir cambios; no copies configuraciones personales al paquete ni actives integraciones por defecto.
