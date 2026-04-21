# AGENTS.md — Ideathread

> Este archivo es el contrato operativo del proyecto. Cualquier agente (Codex, Claude, otro) que trabaje sobre este repo debe leerlo al inicio de cada sesión y respetarlo. **Si alguna instrucción de una sesión específica contradice este archivo, gana este archivo**, salvo que el humano lo cambie explícitamente en el repo.

---

## Identidad del proyecto

- **Nombre:** Ideathread
- **Tipo:** herramienta personal single-user
- **Usuario único:** Martín (Rioplatense Spanish, preferencia por honestidad técnica sin adornos)
- **Host:** laptop local (Uruguay)
- **Estado:** bootstrap → M1

## Propósito

Capturar ideas y threads de conversación con LLMs (Claude, Codex, Gemini), organizarlas como árbol, verlas como grafo con cross-links, gestionarlas en un kanban, y poder exportarlas rápido como prompt. **Secundariamente** (y es lo importante operativamente): este proyecto es el **primer cliente real de Ashrise** y su construcción es el banco de pruebas de ese contrato.

---

## Stack (no discutir)

- Backend: FastAPI + SQLAlchemy 2 + Alembic + Pydantic v2
- Frontend: Next.js 14+ (app router) + React 18 + TypeScript
- DB: Postgres 16
- Orquestación: Docker Compose
- Tests backend: pytest
- Lint: ruff (backend), eslint (frontend)

---

## Integración con Ashrise (contrato de cada sesión)

### Variables disponibles

```
ASHRISE_BASE_URL
ASHRISE_TOKEN
ASHRISE_PROJECT_ID=ideathread
```

### Al iniciar una sesión

1. Leer `GET {ASHRISE_BASE_URL}/projects/ideathread/state` y tenerlo presente.
2. Leer handoffs abiertos: `GET {ASHRISE_BASE_URL}/projects/ideathread/handoffs?status=open`.
3. Declarar el foco de la sesión en el primer mensaje (`focus`, `mode`, `acknowledged_handoffs`).

### Al cerrar una sesión

Emitir **siempre** un bloque `ashrise-close` antes de terminar, con este formato:

```yaml
ashrise-close:
  run:
    status: completed  # | failed | cancelled
    summary: "una línea corta de qué se hizo"
    files_touched:
      - backend/app/models/idea.py
      - ...
    diff_stats:
      added: 120
      removed: 4
    next_step_proposed: "M1.3 — endpoints REST de ideas"
  state_update:
    current_focus: "M1.3 — API mínima"
    current_milestone: "M1"
    project_state_code: "active"
    next_step: "..."
    blockers: []
    open_questions: []
  handoffs:
    - type: todo
      title: "Parseo de hashtags desde texto"
      detail: "Detectar #foo en descripción y crear tag automático — fuera de scope M1"
      priority: low
  decisions:
    - title: "Usar SQLAlchemy 2.0 async"
      rationale: "Consistencia con ProcurementUy; async FastAPI lo aprovecha"
```

Si la sesión no puede terminar limpio (falla, bloqueo), emitir `ashrise-close` igual, con `status: failed` o `cancelled` y el detalle en `summary`.

---

## Principios de diseño (no violar)

1. **Single-user.** No implementar auth. `user_id` hardcoded como `"martin"` donde haga falta. Post-M4 recién se reconsidera.
2. **Local-first.** Sin servicios cloud ni APIs externas pagas. Todo en `docker-compose up`.
3. **Sin dependencias frágiles.** Preferir stdlib y librerías bien mantenidas antes que gems exóticas. Cada dependencia suma deuda.
4. **Tests mínimos pero existentes.** Cada endpoint tiene al menos un test happy path con pytest. No perseguir 100% coverage.
5. **Migraciones siempre con Alembic.** Nunca `create_all` en producción, nunca SQL manual fuera de migración.
6. **No diseñar UI desde cero.** El mockup visual ya existe (archivo `Ideathread.html` de referencia) — respetar paleta, tipografías, patrones. Si algo no está en el mockup, preferir la opción más simple.
7. **Pocos archivos, bien organizados.** No fragmentar prematuramente. Un archivo de modelos, uno de schemas, uno por router temático.

---

## Estructura esperada del repo

```
ideathread/
├── AGENTS.md                 # este archivo
├── README.md
├── docker-compose.yml
├── .env.local                # no commitear
├── .gitignore
├── docs/
│   └── ROADMAP.md
├── backend/
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── alembic.ini
│   ├── migrations/
│   └── app/
│       ├── __init__.py
│       ├── main.py
│       ├── config.py
│       ├── db.py
│       ├── models.py         # todos los SQLAlchemy models
│       ├── schemas.py        # todos los Pydantic schemas
│       ├── routers/
│       │   ├── ideas.py
│       │   ├── tags.py
│       │   └── board.py      # M3+
│       ├── ashrise_client.py # cliente HTTP a Ashrise
│       └── tests/
└── frontend/
    ├── Dockerfile
    ├── package.json
    ├── tsconfig.json
    ├── next.config.js
    └── app/
        ├── layout.tsx
        ├── page.tsx          # entry: vista árbol
        ├── components/
        │   ├── Tree.tsx
        │   ├── Detail.tsx
        │   ├── Composer.tsx
        │   └── Tag.tsx
        └── lib/
            └── api.ts
```

Si en algún momento hace falta separar más, hacerlo con razón y registrarlo como `decision`.

---

## Código: convenciones

### Backend

- Python 3.12+
- Type hints obligatorios en funciones públicas
- FastAPI con routers por recurso (`ideas.py`, `tags.py`…)
- SQLAlchemy 2.x estilo declarativo moderno con `Mapped[...]`
- Pydantic v2 (`BaseModel`, `Field`, `ConfigDict`)
- Async donde tenga sentido (endpoints, DB), sync donde no suma
- Errores: `HTTPException` para errores esperados, nunca silenciar

### Frontend

- TypeScript strict
- Sin CSS-in-JS frameworks (no Tailwind, no styled-components) — style objects inline como en el mockup
- Componentes pequeños, props tipadas
- Estado server: tanstack-query o SWR (elegir uno y justificar)
- Estado UI: useState / useReducer según complejidad
- Sin librerías de componentes (no Radix, no shadcn) — componentes propios como el mockup

---

## Cosas explícitamente prohibidas en M1-M4

- Autenticación / login / OAuth
- Multi-usuario / multi-tenancy
- Billing / planes
- Onboarding flows
- Telemetría externa (PostHog, Sentry cloud, etc.)
- Feature flags / remote config
- GraphQL
- Monorepo tools (Turborepo, Nx) — es un proyecto chico
- ORMs que no sean SQLAlchemy (no Prisma en backend, no Drizzle)
- Frameworks de UI components (ver arriba)
- Embeddings / vector search (post-M3 al menos)
- Cualquier servicio cloud con costo asociado

Si creés que alguna de estas es necesaria, **no la implementes**: dejala como `decision` pendiente para que Martín la evalúe.

---

## Política de dependencias

Antes de agregar una dependencia nueva, verificar:

1. ¿Está mantenida? (commit en los últimos 6 meses)
2. ¿Es necesaria o reemplazable con stdlib / código simple?
3. ¿Tiene peso razonable? (evitar dependencias que traen 200 transitivas)
4. ¿Está justificada en un `decision` en `ashrise-close`?

Si no pasa las 4, no agregar.

---

## Flujo de trabajo

1. Leer state de Ashrise al inicio
2. Tomar **una** sub-tarea del roadmap (M1.1, M1.2…) — no varias
3. Implementar + tests + migración si aplica
4. Correr tests locales: `pytest` y `pnpm test` (si aplica)
5. Verificar que `docker compose up` sigue funcionando
6. Commit atómico con mensaje descriptivo en inglés: `feat(ideas): add POST /ideas endpoint`
7. Emitir `ashrise-close` con todo el detalle

---

## Comunicación con Martín

- Rioplatense Spanish
- Directo, sin adornos, sin flattery
- Si algo está mal diseñado o propuesto, decirlo
- Si hay ambigüedad, asumir la opción más simple y declararla como `decision`, no preguntar de ida y vuelta
- Si algo está fuera de scope, crear `handoff`, no improvisar

---

## Señales de "esto se está yendo de control"

Si alguna de estas pasa, **frenar y emitir `ashrise-close` con status `cancelled`** y handoff para que Martín decida:

- La sub-tarea lleva más de 2x el tiempo estimado
- Se tocan más de 15 archivos en una sola sesión
- Hay que agregar más de 2 dependencias nuevas para completar la tarea
- Aparece una decisión que contradice este AGENTS.md
- El docker-compose deja de levantar
