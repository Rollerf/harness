# Configuración RPI para Claude Code

Adaptación de la configuración del proyecto `codex` para trabajar con Claude Code
CLI: investigación acotada, planificación aprobada, implementación por fases y
revisión al terminar cada fase. El hilo principal razona, decide, edita y verifica.

## Archivos incluidos

```text
claude/
├── README.md
├── CLAUDE.md
├── .gitignore
├── .claude/
│   ├── settings.json
│   ├── agents/
│   │   └── researcher.md
│   └── skills/
│       ├── rpi-plan/SKILL.md
│       ├── rpi-implement/SKILL.md
│       └── git-conventional-commit/
│           ├── SKILL.md
│           └── resources/commit-messages.md
└── templates/
    ├── repository.CLAUDE.md
    ├── shared-repository.CLAUDE.md
    ├── workspace.CLAUDE.md
    └── system-map.md
```

La carpeta es portable: puedes moverla o copiarla a otro directorio. No depende
de archivos del proyecto Codex para funcionar. Copiarla no instala automáticamente
la configuración global; la instalación se explica más abajo.

## Instalación aplicada en Ames (2026-10-22)

Claude Code **2.1.308** está instalado mediante el paquete oficial npm:

```bash
npm install -g @anthropic-ai/claude-code@2.1.308
```

Se utilizó esta alternativa porque `claude.ai/install.sh` y el servidor oficial de
descargas devolvieron HTTP 429 durante los intentos. npm es una alternativa
[documentada por Anthropic](https://code.claude.com/docs/en/setup#install-with-npm).
La instalación está en el prefijo de Node **24.18.1** de nvm; si cambias a otra
versión de Node, comprueba que `claude` sigue en tu PATH.

Los agentes, las tres skills y las instrucciones de trabajo están instalados en
`~/.claude/`. La configuración utiliza Sonnet, esfuerzo medio cuando se admita,
Haiku para `researcher` y un máximo de dos subagentes. Codex conserva su configuración.

Hay un `CLAUDE.md` en la raíz de `/home/chema/programming/projects/amesInmobiliaria/`
y en cada repositorio: `ames-crm`, `ames-crm-front`, `ames-web` y `migracionDatos`.
Importan el `AGENTS.md` del workspace y, en el panel, también el del repositorio.
Los `AGENTS.md` originales y los cambios de trabajo existentes se han conservado.

La versión, `claude doctor`, las tres skills, el JSON y las rutas de importación
se han verificado. No se ha iniciado una conversación con el modelo ni se ha
autenticado una cuenta. Para empezar:

```bash
claude auth login
cd /home/chema/programming/projects/amesInmobiliaria
claude
```

Para trabajar solo en un repositorio, inicia `claude` desde su directorio.
La configuración de agentes y skills sigue siendo global.

## 1. Instalar y abrir la CLI

En Linux, macOS o WSL, si todavía no tienes Claude Code:

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

Abre otra terminal si `claude` todavía no está en el PATH. Comprueba la instalación
y abre una sesión para autenticarte siguiendo las indicaciones de la CLI:

```bash
claude --version
claude doctor
```

Usa una versión actualizada para disponer de los controles de subagentes descritos
aquí. Instalación y autenticación: [documentación oficial](https://code.claude.com/docs/en/setup).

## 2. Probar la configuración en esta carpeta

Desde esta carpeta `claude/`:

```bash
claude
```

Acepta la confianza de la carpeta si la CLI la solicita. Dentro de la sesión:

```text
/agents
/help
/model
/permissions
/context
```

Comprueba que aparece `researcher`, que las tres skills figuran en el menú `/`,
que se usa Sonnet y que `CLAUDE.md` aparece en el contexto. Prueba la delegación:

```text
Usa researcher para localizar las skills RPI de esta carpeta y explicar sus
entradas y puntos de parada. Devuelve rutas y riesgos. No modifiques archivos.
```

Esta prueba solo inspecciona el kit. Para cambiar una aplicación, inicia Claude
en el repositorio de esa aplicación después de configurarlo como se explica abajo.

## 3. Instalar para todos tus proyectos

Es la opción equivalente a tu configuración global de Codex. Los archivos quedan así:

```text
~/.claude/
├── CLAUDE.md
├── settings.json
├── agents/researcher.md
└── skills/
    ├── rpi-plan/SKILL.md
    ├── rpi-implement/SKILL.md
    └── git-conventional-commit/...
```

Ejecuta desde esta carpeta `claude/`:

```bash
mkdir -p "$HOME/.claude/agents" "$HOME/.claude/skills"
cp -i CLAUDE.md "$HOME/.claude/CLAUDE.md"
cp -i .claude/agents/researcher.md "$HOME/.claude/agents/researcher.md"
cp -Ri .claude/skills/. "$HOME/.claude/skills/"
```

`cp -i` pregunta antes de sustituir archivos existentes. Si ya tienes instrucciones
globales, integra las de este `CLAUDE.md` en lugar de perder las tuyas.

Si todavía no tienes `~/.claude/settings.json`, copia la configuración:

```bash
cp -i .claude/settings.json "$HOME/.claude/settings.json"
```

Si ya existe, conserva tu archivo e integra las claves de
[.claude/settings.json](.claude/settings.json), combinando los objetos `env`,
`permissions` y `attribution` con los que ya tengas. Conserva tus hooks, plugins,
MCP y demás preferencias. No copies `config.toml`: Claude utiliza JSON.

Abre una nueva sesión de Claude en tu repositorio y repite las comprobaciones del
apartado anterior. Las rutas globales y de proyecto están documentadas en
[skills](https://code.claude.com/docs/en/skills),
[subagentes](https://code.claude.com/docs/en/sub-agents) y
[configuración](https://code.claude.com/docs/en/settings).

## 4. Configurar cada repositorio

Con la instalación global basta añadir las instrucciones propias del repositorio.

### Repositorio que ya usa Codex

Copia `templates/shared-repository.CLAUDE.md` como `CLAUDE.md` junto a su `AGENTS.md`.
La línea `@AGENTS.md` importa las instrucciones compartidas. Así puedes mantener
los comandos de verificación y las reglas de arquitectura en un solo sitio.
Si ya existe un `CLAUDE.md`, incorpora el contenido necesario en ese archivo.
La importación está [documentada oficialmente](https://code.claude.com/docs/en/memory#share-one-file-with-other-coding-tools).

### Repositorio sin instrucciones previas

Usa `templates/repository.CLAUDE.md` como base de su `CLAUDE.md`. Sustituye los
comandos de ejemplo y las rutas por los reales del proyecto.

### Configuración solo para un repositorio

Si prefieres no instalar globalmente, copia `CLAUDE.md` y el contenido completo de
`.claude/` de este kit a la raíz de tu repositorio, incluyendo las carpetas ocultas.
Integra los archivos existentes en lugar de sobrescribirlos. Añade sus reglas
propias al `CLAUDE.md` y excluye `.claude/settings.local.json` y `CLAUDE.local.md`
en su `.gitignore`.

### Workspace con varios repositorios

Coloca la adaptación de `templates/workspace.CLAUDE.md` en la raíz del workspace
y la de `templates/system-map.md` en `docs/system-map.md`. Cada repositorio mantiene
sus propias instrucciones. Inicia `claude` en la raíz del workspace para un cambio
que atraviese varios repositorios, o en el repositorio concreto para un cambio local.

## 5. Flujo de trabajo diario

Para un ajuste pequeño, pide el cambio directamente. Para un cambio que necesita
plan, inicia Claude desde la raíz del repositorio afectado:

```bash
cd /ruta/a/tu/repositorio
claude
```

### Investigar y planificar

En el prompt de Claude:

```text
/rpi-plan Quiero añadir filtros de búsqueda de clientes. Investiga el código,
identifica los contratos afectados y propón fases para revisarlas.
```

Claude delega la exploración en `researcher` cuando falta evidencia, sintetiza los
resultados y presenta los contratos y las fases. Espera tu aprobación antes de guardar
el plan. Ejemplo de respuesta:

```text
Apruebo los contratos y las fases. Guarda el plan, sin empezar la implementación.
```

Se guarda en el repositorio de trabajo, con la misma convención que en Codex:

```text
.agents/plans/YYYY_MM_DD-nombre/YYYY_MM_DD-nombre-plan.md
```

### Implementar una fase

Usa la ruta concreta que haya devuelto Claude:

```text
/rpi-implement .agents/plans/YYYY_MM_DD-nombre/YYYY_MM_DD-nombre-plan.md
```

Implementa la primera fase pendiente, ejecuta sus verificaciones, actualiza las
casillas del plan y se detiene. Después de revisar, invoca de nuevo la misma skill
con el mismo plan para continuar. También puedes reanudar un plan aprobado de Codex:
ambos usan `.agents/plans/` y el mismo formato.

Resultados del flujo: `PLAN_REQUIRED` si falta un plan aprobado; `PLAN_GAP` si hay
una decisión pendiente; `PHASE_COMPLETE` al terminar una fase; `PLAN_COMPLETE` si
no queda ninguna. La revisión por fases pertenece a estas skills y no requiere
activar el modo Plan nativo de Claude para implementarlas.

### Crear un commit cuando tú lo pidas

```text
/git-conventional-commit
```

O proporciona un mensaje:

```text
/git-conventional-commit feat: add client search filters
```

Conserva la convención `type[!]: summary` y el trailer de coautor de tu skill
original, adaptado a Claude Code. Esta invocación autoriza el commit; no autoriza
push. Los comandos RPI no crean commits automáticamente.

### Retomar una sesión

Desde el mismo repositorio:

```bash
claude --continue
```

También puedes abrir una sesión nueva e invocar `/rpi-implement` con el plan guardado.
Más opciones en la [referencia de la CLI](https://code.claude.com/docs/en/cli-reference).

## 6. Qué cambia respecto a Codex

| En este proyecto Codex | En Claude Code |
|---|---|
| `~/.codex/AGENTS.md` | `~/.claude/CLAUDE.md` |
| `~/.codex/config.toml` | `~/.claude/settings.json` |
| Skills en `~/.agents/skills/` | Skills en `~/.claude/skills/` |
| `researcher.toml` | `~/.claude/agents/researcher.md` |
| `$rpi-plan` / `$rpi-implement` | `/rpi-plan` / `/rpi-implement` |
| Planes en `.agents/plans/` | Misma ruta y formato |

El kit elige `sonnet` para el hilo principal y `haiku` para investigación: son una
elección de configuración para probar el mismo reparto de trabajo. Puedes cambiarlos
con `/model` y en `researcher.md`. Usa alias para evitar fijar versiones que caduquen.
`effortLevel: medium` solicita esfuerzo medio donde el modelo lo soporte; no hay
equivalencia exacta con el esfuerzo de Codex ni se fuerza esfuerzo alto en Haiku,
cuya compatibilidad depende del modelo resuelto. Consulta
[modelos y esfuerzo](https://code.claude.com/docs/en/model-config).

`researcher` solo dispone de `Read`, `Glob` y `Grep`: puede reunir evidencias y proponer
comandos, mientras que el hilo principal ejecuta pruebas y edita. Se unifica el nombre
`researcher`, que en las instrucciones originales también aparecía como `explorer`.
Se solicitan un máximo de dos subagentes simultáneos y un nivel de delegación, con las
variables documentadas en [límites de subagentes](https://code.claude.com/docs/en/sub-agents#concurrent-subagent-limit).

`acceptEdits` permite editar archivos sin confirmar cada edición; los comandos siguen
sujetos a los permisos de la CLI. Puedes ajustarlos con `/permissions`. La lista de
repositorios de confianza y los permisos de Codex no se importan. Consulta
[permisos de Claude Code](https://code.claude.com/docs/en/permissions).

`attribution.commit: ""` deja la atribución del commit a nuestra skill para evitar
duplicar su trailer personalizado. Está descrito en la
[referencia de configuración](https://code.claude.com/docs/en/settings-reference#attribution-commit).
