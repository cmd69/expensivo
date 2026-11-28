# expensivo

Instancia de **producción** del gestor de gastos. Usa imágenes pre-construidas desde DockerHub.

## Stack

- **Backend:** Python / FastAPI (imagen `cmd69/expensivo-backend:latest`)
- **Frontend:** Next.js (imagen `cmd69/expensivo-frontend:latest`)
- **Base de datos:** PostgreSQL 15 + Redis 7
- **Deploy:** Docker Compose con imágenes de registry
- **Tipo:** prod — no compilar aquí, solo desplegar

## Relación prod/dev

- **Repo prod (este): expensivo** — `/opt/docker/alkustom/expensivo/` (GitHub `cmd69/expensivo`, público). Fetch por HTTPS, push por SSH.
- **Repo dev: expensivo-dev** — `/opt/docker/alkustom/expensivo-dev/` (GitHub `cmd69/expense_manager`, privado) — código fuente aquí

**Para desarrollo, usar siempre `expensivo-dev`.** Este repo solo despliega.

## Deploy automático

Al mergear a `production` en expensivo-dev, el workflow *Production* corre en el runner self-hosted `expensivo` (label `aldocker`), que está en esta misma VM. Construye y sube las imágenes a Docker Hub y luego, **en esta carpeta**, ejecuta `git pull --ff-only`, `make backup-db`, `make deploy` y espera a que el backend esté healthy. No hay SSH ni secrets en GitHub. Setup del runner: `/opt/docker/infra/maquinas/140/github-runner/`.

Consecuencias:
- Commitear y pushear los cambios a ficheros versionados: si un cambio local choca con lo que trae `origin/main`, el `git pull --ff-only` del deploy falla.
- El deploy fija la versión con `EXPENSIVO_TAG=<sha7>` (ver cabecera de `docker-compose.yml`): `docker compose ps` muestra qué versión corre. Un `make up`/`make deploy` a mano sin la variable usa `:latest`.
- No renombrar targets `backup-db` / `deploy` del Makefile ni mover esta carpeta sin actualizar `PROD_DIR` en `.github/workflows/production.yml` de expensivo-dev.

## Arrancar

```bash
make up          # levantar servicios
make down        # parar
make logs        # ver logs
make deploy      # pull + up + migrate
make backup-db   # backup de la BD
```

## Ejecución de comandos

**Todos los comandos se ejecutan dentro del contenedor:**

```bash
make shell-backend                    # shell en el backend
make shell-db                         # psql en PostgreSQL
make migrate                          # alembic upgrade head
docker compose exec backend <cmd>     # cualquier comando
```

**Nunca ejecutar `python3`, `pip install`, `npm` u otros comandos directamente en el host.**

## Puertos

| Servicio | Puerto host |
|---|---|
| Frontend | 3030 |
| Backend | 8008 |
| PostgreSQL | 5432 |
| Redis | 6379 |

## Convención de commits

```
[NN] TYPE(scope): descripción breve
```

- `[NN]` secuencial por repo (último: `[12]`, siguiente: `[13]`)
- Tipos: `FEAT` `FIX` `DOCS` `REFACTOR` `CHORE` `TEST` `CI` `INFRA` `STYLE`
- Guía completa: `~/.agent/CODING.md`
