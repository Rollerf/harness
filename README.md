# Agent harness

Configuración y recursos reutilizables para trabajar con agentes de código. El contenido compartido vive en rutas neutrales; cada agente solo necesita un paso de instalación cuando no lee esas rutas directamente.

## Estructura

| Ruta | Contenido |
| --- | --- |
| [`agents/skills/`](agents/skills/) | Fuente única de todas las skills. |
| [`agents/`](agents/) | Perfiles del subagente `researcher` para Codex y Copilot CLI. |
| [`AGENTS.md`](AGENTS.md) y [`AGENTS.openspec.md`](AGENTS.openspec.md) | Instrucciones globales alternativas: flujo RPI para Codex u OpenSpec compartido. |
| [`templates/repository.AGENTS.md`](templates/repository.AGENTS.md) | Plantilla de instrucciones locales para un repositorio. |
| [`openspec/`](openspec/) | Schema propio e instrucciones de instalación. |
| [`claude/`](claude/) | Configuración y plantillas específicas de Claude. |
| [`config.toml`](config.toml) | Configuración específica de Codex. |
| [`docs/agent-guidance-examples.md`](docs/agent-guidance-examples.md) | Ejemplos de instrucciones para repositorios y workspaces. |

## Instrucciones globales

La variante `AGENTS.openspec.md` expresa el flujo de OpenSpec sin sintaxis propia de un agente. Instálala como instrucciones personales según la herramienta:

| Herramienta | Destino global | Comprobación |
| --- | --- | --- |
| Codex | `~/.codex/AGENTS.md` | Inicia una sesión nueva y comprueba que se cargan las instrucciones. |
| Claude Code | `~/.claude/CLAUDE.md` | Ejecuta `/context all` y comprueba los archivos de memoria cargados. |
| GitHub Copilot CLI | `~/.copilot/copilot-instructions.md` | Inicia una sesión nueva y ejecuta `/instructions`. |

Por ejemplo, desde la raíz de este repositorio, copia el archivo al destino que uses:

```sh
mkdir -p ~/.codex ~/.claude ~/.copilot
cp -i AGENTS.openspec.md ~/.codex/AGENTS.md
cp -i AGENTS.openspec.md ~/.claude/CLAUDE.md
cp -i AGENTS.openspec.md ~/.copilot/copilot-instructions.md
```

Ejecuta solo las copias correspondientes a tus herramientas. Si ya hay instrucciones personales, integra el contenido en vez de sustituirlas. Los proyectos donde se planifiquen cambios con este flujo necesitan OpenSpec inicializado; consulta la [guía de instalación](openspec/README.md). La disponibilidad y la forma de invocar las skills dependen de la instalación de OpenSpec para cada herramienta. Consulta también las instrucciones personales de [Claude Code](https://code.claude.com/docs/en/memory#choose-where-to-put-claudemd-files) y [Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions).

Para un proyecto concreto, copia `templates/repository.AGENTS.md` a su raíz como `AGENTS.md` y sustituye los campos entre corchetes. Conserva solo las secciones aplicables. Claude Code lo carga directamente cuando no hay un `CLAUDE.md` o `CLAUDE.local.md` de proyecto; si existe uno, añade `@AGENTS.md` en ese archivo o configura Claude para leer ambos. Copilot CLI también reconoce el `AGENTS.md` del repositorio.

## Instalar las skills en un proyecto

`agents/skills/` es la fuente. Copia solo las skills que necesite el proyecto o crea enlaces simbólicos a ellas. Desde la raíz del proyecto destino, con `HARNESS` apuntando a este repositorio:

```sh
HARNESS=/ruta/al/harness
mkdir -p .agents/skills
cp -R "$HARNESS/agents/skills/review-pr" .agents/skills/
```

Codex y Copilot reconocen skills de proyecto en `.agents/skills/`. Para Claude, que utiliza `.claude/skills/`, enlaza la misma fuente o cópiala si el entorno no admite enlaces:

```sh
mkdir -p .claude/skills
ln -s ../../.agents/skills/review-pr .claude/skills/review-pr
```

Repite el patrón con `rpi-plan`, `rpi-implement` o `git-conventional-commit` según haga falta. Los pasos de Claude son específicos del agente; el contenido de las skills es común. Reinicia la sesión del agente después de instalarlas.

Para evaluar un cambio: «Usa la skill `review-pr` para revisar el diff contra `main`, ejecuta las comprobaciones pertinentes y prepara evidencia». Indica la PR o los branches. La skill deja un informe local; publicar comentarios o medios requiere una instrucción aparte.

Para el schema de OpenSpec, sigue la [guía de `openspec/`](openspec/README.md).

## Instalar el subagente `researcher`

Las skills RPI llaman a un investigador para exploración acotada. El rol es común, pero cada herramienta exige un formato y una ubicación distintos. Instala solo el perfil de las herramientas que uses, desde la raíz del proyecto destino:

| Herramienta | Archivo fuente | Ubicación en el proyecto |
| --- | --- | --- |
| Codex | [`agents/researcher.toml`](agents/researcher.toml) | `.codex/agents/researcher.toml` |
| Claude Code | [`claude/.claude/agents/researcher.md`](claude/.claude/agents/researcher.md) | `.claude/agents/researcher.md` |
| GitHub Copilot CLI | [`agents/researcher.agent.md`](agents/researcher.agent.md) | `.github/agents/researcher.agent.md` |

```sh
HARNESS=/ruta/al/harness
mkdir -p .codex/agents .claude/agents .github/agents
cp "$HARNESS/agents/researcher.toml" .codex/agents/
cp "$HARNESS/claude/.claude/agents/researcher.md" .claude/agents/
cp "$HARNESS/agents/researcher.agent.md" .github/agents/
```

Puedes instalarlo de forma personal en `~/.codex/agents/` o `~/.claude/agents/` si no quieres copiarlo a cada proyecto. Para Copilot, el perfil de proyecto va en `.github/agents/`. Tras instalarlo, abre una sesión nueva y pide al agente principal que delegue una investigación concreta en `researcher`.

El perfil `researcher.agent.md` está preparado para Copilot CLI. La CLI lo carga desde `.github/agents/` del proyecto.

En Codex, el perfil TOML fija `gpt-6-luna` con esfuerzo `high`. El `sandbox_mode` del perfil **no establece permisos de solo lectura independientes**: los subagentes heredan los permisos de la sesión principal. En Claude se limita a `Read`, `Glob` y `Grep`; en Copilot CLI, a `read` y `search`. El perfil de Copilot CLI solicita `gpt-6-luna` con `reasoningEffort: medium`. La CLI puede aplicar una configuración de sesión con mayor prioridad o volver al modelo de la sesión si el solicitado no está disponible para la cuenta.
