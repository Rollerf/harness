# Agent harness

Configuración y recursos reutilizables para trabajar con agentes de código. El contenido compartido vive en rutas neutrales; cada agente solo necesita un paso de instalación cuando no lee esas rutas directamente.

## Estructura

| Ruta | Contenido |
| --- | --- |
| [`agents/skills/`](agents/skills/) | Fuente única de todas las skills. |
| [`agents/researcher.toml`](agents/researcher.toml) | Configuración del agente de investigación. |
| [`openspec/`](openspec/) | Schema propio e instrucciones de instalación. |
| [`claude/`](claude/) | Configuración y plantillas específicas de Claude. |
| [`config.toml`](config.toml) | Configuración específica de Codex. |
| [`docs/agent-guidance-examples.md`](docs/agent-guidance-examples.md) | Ejemplos de instrucciones para repositorios y workspaces. |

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
