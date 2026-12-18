# Cómo trabajamos con Git en DevXan

Usamos **GitHub Flow**: una sola rama de desarrollo (`main`), más la rama de ambiente `produccion` en los repos que la usan, ramas de trabajo cortas y todo entra por pull request. No hay `develop` ni `release/*` salvo en los casos de la sección [Excepciones](#excepciones).

Este archivo está en el repo `.github` de la organización, así que vale para todos los repos de DevXan que no tengan su propio `CONTRIBUTING.md`.

## Ramas

| Rama | Para qué | Sale de → vuelve a | Vida |
|---|---|---|---|
| `main` | Siempre deployable. Si el repo tiene staging, es lo que corre ahí; si no tiene (hoy, Cauce), solo corre el CI y no se despliega en ningún lado. | — | Permanente |
| `produccion` | Rama de ambiente: lo que corre en producción. Solo recibe promociones desde `main`. | `main` → — | Permanente |
| `feature/*` | Funcionalidad nueva o cambio de comportamiento. | `main` → `main` | 1 a 3 días |
| `fix/*` | Corrección de un bug, urgente o no. | `main` → `main` | Horas a 1 día |
| `chore/*` | Paquetes, configuración, CI, refactors, documentación. | `main` → `main` | 1 día |
| `spike/*` | Prueba descartable. **Nunca se mergea**: lo útil se rehace en `feature/*`. | `main` → nunca | 1 semana |

Ramas que no se validan: las de bots (`dependabot/*`, `renovate/*`) y las de sesiones de Claude Code (`claude/*`).

### Nombres

```
tipo/[TICKET-]descripcion-corta
```

- Minúsculas, kebab-case, sin tildes ni ñ, de 3 a 5 palabras.
- El ticket es opcional; si existe, va en mayúsculas al principio: `feature/CAU-42-cierre-de-caja`.
- Ejemplos: `feature/alta-proveedores`, `fix/redondeo-total-factura`, `chore/actualizar-dotnet-8-0-11`, `spike/evaluar-hangfire`.

## Commits y título del PR

Seguimos [Conventional Commits](https://www.conventionalcommits.org/es/v1.0.0/):

```
tipo(alcance): descripción en imperativo
```

| Tipo | Cuándo | Versión |
|---|---|---|
| `feat` | Funcionalidad nueva | Sube MENOR |
| `fix` | Corrección de bug | Sube PATCH |
| `perf` | Mejora de rendimiento | Sube PATCH |
| `refactor` | Cambio interno sin cambiar comportamiento | — |
| `test` | Tests | — |
| `docs` | Documentación | — |
| `style` | Formato, sin lógica | — |
| `build` | `.csproj`, paquetes, Vite | — |
| `ci` | Workflows de GitHub Actions | — |
| `chore` | Mantenimiento que no entra en lo anterior | — |
| `revert` | Revierte un commit anterior | Según lo revertido |

Un `!` después del tipo (`feat!:`) o un pie `BREAKING CHANGE:` marca un cambio incompatible y sube MAYOR.

Como mergeamos con **squash**, el título del PR es el commit que queda en `main`: ese es el que tiene que cumplir el formato.

## Pull requests

- Nada directo a `main`, aunque trabajes solo. El PR corre el CI y deja registro de qué cambió y por qué.
- Un PR, un objetivo. Si pasa de unas 400 líneas, partilo.
- Si algo lleva más de 3 días, dividilo en PRs chicos detrás de un feature flag.
- Si toca la base de datos, el script de migración va en el mismo PR. Nunca se ejecuta a mano en producción.
- Squash merge y borrar la rama al mergear.

## Versiones

Tags [SemVer](https://semver.org/lang/es/) anotados sobre el commit que se promueve a producción (`git tag -a v1.4.0 -m "..."`), solo en proyectos que tienen usuarios o versiones publicadas: apps, productos de la suite, librerías. En scripts y herramientas internas alcanza con `main`.

## Ambientes

Se resuelven con ambientes, no con ramas de trabajo:

- `main` → staging, deploy automático con cada merge, **si el repo tiene staging**. Si no tiene, `main` solo corre el CI y no despliega en ningún lado hasta que haya staging.
- `produccion` → producción. Es una **rama de ambiente**: no se trabaja en ella ni recibe ramas de trabajo. Solo se promueve `main` cuando staging está validado (sin staging: con el CI de `main` en verde), con el PR de versión (`chore/vX.Y.Z`) ya mergeado en `main`. El push a `produccion` dispara el deploy.
- Lo que está en `produccion` tiene que estar siempre en `main`. Si hace falta un fix urgente, va por `fix/*` → `main` y se vuelve a promover; nunca un commit directo en `produccion`.

Repos sin staging ni `produccion`: `main` despliega directo a producción. Si el repo tiene `produccion` (como Cauce), `main` no despliega en ningún lado.

### Cauce: monorepo `devxan` y repos espejo

- Cauce no tiene staging: el test en el VPS de GoodApps se dio de baja el 18/12/2026. `main` corre el CI en `devxan` y en los espejos; producción se publica al promover.
- Se trabaja y se abren los PR en el monorepo `devxan`. `cauce_api` y `cauce_backoffice` son espejos: reciben la historia filtrada por push y el CI corre allá.
- La promoción la hace `promover-produccion.ps1`: filtra la historia, mueve `produccion` en los espejos y crea el tag `vX.Y.Z`. Se corre desde la PC, porque desde las sesiones en la nube el push de tags está bloqueado.
- En `devxan` los PR también se mergean con **squash**. El filtrado no se rompe.

## Excepciones

Se agregan solo cuando aparece el caso, no antes:

- **App en tiendas (React Native):** `release/x.y` desde `main` mientras Apple o Google revisan. Los fixes de la revisión van a esa rama, el tag se pone ahí y la rama vuelve a `main`.
- **Versión vieja que hay que mantener** (un cliente que no actualiza): `support/x.y` desde el tag de esa versión. Nunca vuelve a `main`; los fixes se pasan con `git cherry-pick -x`.

## Cómo aplicarlo en un repo

1. **Validación en CI.** En el repo, Actions → New workflow → *Convenciones de PR* (sale de `workflow-templates/`). O copiá este archivo a `.github/workflows/convenciones-pr.yml`:

   ```yaml
   name: Convenciones de PR
   on:
     pull_request:
       types: [opened, edited, synchronize, reopened]
   permissions: {}
   jobs:
     convenciones:
       uses: DevXanAR/.github/.github/workflows/convenciones-pr.yml@main
   ```

   Para sumar prefijos en un repo puntual (por ejemplo `release` y `support` en una app móvil), pasalos en `with: { prefijos-extra: "release|support" }`.

2. **Protección de `main`.** Settings → Rules → Rulesets → New ruleset → Import a ruleset, y elegí [`rulesets/main.json`](rulesets/main.json). Bloquea el push directo, el force push y el borrado, permite solo squash y exige el check de convenciones. Importalo después de agregar el workflow; si no, el check requerido nunca aparece y no vas a poder mergear.

   **No lo importes en repos espejo** (`cauce_api`, `cauce_backoffice`): bloquearía el push del filtrado. Ahí el workflow y el ruleset van en `devxan`.

   Si el repo ya tiene checks requeridos (en `devxan`: `backend-ok` y `frontend-ok`), importalo como un ruleset **adicional** y no toques los existentes. GitHub suma las reglas de todos los rulesets activos, así que los checks se acumulan y gana la regla más estricta.

3. **Borrar ramas al mergear.** Settings → General → *Automatically delete head branches*.
