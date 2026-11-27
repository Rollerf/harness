# OpenSpec y revisión de PRs

Este repositorio contiene el schema [`reviewable-change`](../openspec/schemas/reviewable-change/schema.yaml) y la skill [`review-pr`](../skills/review-pr/SKILL.md). El schema sigue la idea de [Codely](https://github.com/CodelyTV/agent-harness): specs de comportamiento y un plan por fases. La skill evalúa el cambio y prepara evidencia; no publica una PR.

## Instalar en un proyecto

Ejecuta estos comandos desde la raíz del proyecto destino. Sustituye `/ruta/a/codex` por la ruta de este repositorio.

```sh
openspec init --tools codex,claude,github-copilot .
mkdir -p openspec/schemas .agents/skills .claude/skills .github/skills
cp -R /ruta/a/codex/openspec/schemas/reviewable-change openspec/schemas/
cp -R /ruta/a/codex/skills/review-pr .agents/skills/
cp -R /ruta/a/codex/skills/review-pr .claude/skills/
cp -R /ruta/a/codex/skills/review-pr .github/skills/
```

Codex lee la skill de `.agents/skills/`, Claude de `.claude/skills/` y Copilot de `.github/skills/`. Las tres copias pueden sustituirse por enlaces a una fuente común si el entorno los admite. Reinicia la sesión del agente para que detecte la skill. No hace falta instalar la skill en este repositorio de configuración para probar el schema.

Configura OpenSpec en `openspec/config.yaml`:

```yaml
schema: reviewable-change
```

Si ya tienes un `config.yaml`, añade o cambia solo la clave `schema`. Comprueba la instalación:

```sh
openspec schema validate reviewable-change
openspec schema which reviewable-change
```

## Crear y aplicar un cambio

```sh
openspec new change mi-cambio --schema reviewable-change
openspec status --change mi-cambio
openspec instructions specs --change mi-cambio
openspec instructions plan --change mi-cambio
openspec validate mi-cambio --strict --no-interactive
openspec instructions apply --change mi-cambio
```

Pide al agente que redacte las specs y el plan a partir de esas instrucciones. Las specs describen comportamiento observable; el plan registra decisiones, contratos, fases, comprobaciones y evidencia de revisión. `apply` sigue las casillas de `plan.md`, una fase por vez, salvo que solicites completar todas.

En Codex o Claude: «Usa la skill `review-pr` para evaluar el diff contra `main` y prepara el informe con evidencia». En Copilot CLI: «Usa `/review-pr` para evaluar esta PR». Proporciona la URL o número de PR, o indica el branch base y el branch actual. La skill selecciona evidencia según el cambio: capturas desktop y móvil para UI; entrada/salida y diagramas Mermaid cuando correspondan al backend. Si no puede ejecutar la aplicación o capturar imágenes, lo dirá en el informe.

La skill solo deja el informe y los medios locales. Para subir capturas, comentar o editar la PR, da una instrucción explícita aparte.

## Prueba realizada

Con OpenSpec 1.8.0 se copió el schema a un proyecto aislado en `/tmp`, se creó un cambio de ejemplo y se verificó que `specs` desbloquea `plan`. `openspec schema validate reviewable-change` y `openspec validate sample-review --strict --no-interactive` pasaron. `openspec instructions apply` leyó las tareas de `plan.md`.
