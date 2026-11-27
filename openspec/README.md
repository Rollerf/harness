# OpenSpec

Este directorio contiene el schema `reviewable-change` en [`schemas/reviewable-change/`](schemas/reviewable-change/). Es una fuente reutilizable del harness. OpenSpec busca schemas de proyecto dentro de `<proyecto>/openspec/schemas/`; por eso hay que copiar o enlazar el directorio del schema en cada proyecto que lo use.

## Instalar en un proyecto

Desde la raíz del proyecto destino, con `HARNESS` apuntando a este repositorio:

```sh
HARNESS=/ruta/al/harness
openspec init --tools codex,claude,github-copilot .
mkdir -p openspec/schemas
cp -R "$HARNESS/openspec/schemas/reviewable-change" openspec/schemas/
openspec schema validate reviewable-change
openspec schema which reviewable-change
```

`--tools` es la parte específica de agente. Indica solo los que vayas a usar: `codex`, `claude`, `github-copilot` o una lista separada por comas. El schema y los artefactos que genera son iguales para todos. Si OpenSpec ya está inicializado, omite `openspec init`.

Para usarlo por defecto, añade esta clave a `openspec/config.yaml` sin borrar otras opciones existentes:

```yaml
schema: reviewable-change
```

## Crear un cambio

```sh
openspec new change mi-cambio --schema reviewable-change
openspec status --change mi-cambio
openspec instructions specs --change mi-cambio
openspec instructions plan --change mi-cambio
openspec validate mi-cambio --strict --no-interactive
openspec instructions apply --change mi-cambio
```

Las instrucciones de `specs` generan `openspec/changes/mi-cambio/specs/**/*.md` con comportamiento observable. Las de `plan` generan `openspec/changes/mi-cambio/plan.md` con decisiones, contratos, fases y evidencia prevista para la revisión. Redacta primero las specs: `plan` depende de ellas. Ejecuta la validación después de escribir ambos artefactos. `apply` utiliza las casillas de `plan.md` para seguir el progreso.

Con OpenSpec 2.2, cada escenario de la spec usa pasos separados `- **GIVEN**`, `- **WHEN**` y `- **THEN**`. La forma anterior en una sola línea no pasa la validación estricta.

El schema prefiere delegar en `researcher` la exploración acotada del código cuando haga falta y esté disponible. El agente principal sintetiza los hallazgos y redacta los artefactos. Si no instalas `researcher`, el mismo agente puede investigar directamente; consulta las [rutas de instalación](../README.md#instalar-el-subagente-researcher).

La skill [`review-pr`](../agents/skills/review-pr/SKILL.md) evalúa el resultado y prepara evidencias para frontend o backend; su instalación se explica en el [README principal](../README.md).

## Verificación del schema

Se probó con OpenSpec 2.2.0 en un proyecto temporal: `openspec schema validate reviewable-change` pasó, `specs` desbloqueó `plan`, `openspec validate verify-v2 --strict --no-interactive` pasó y `openspec instructions apply` leyó las tareas del plan.
