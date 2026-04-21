# Ideathread — Roadmap

**Proyecto:** Ideathread
**Tipo:** herramienta personal single-user
**Objetivo primario:** probar Ashrise como cliente real
**Objetivo secundario:** tener una herramienta útil para capturar ideas y threads con LLMs

---

## Principios

1. **Single-user.** Cero auth, cero multi-tenant, cero billing. `user_id` hardcoded a `"martin"` hasta que haya razón concreta para cambiarlo.
2. **Offline-first, local-first.** Todo corre en Docker Compose local. Sin servicios cloud, sin APIs externas pagas, sin telemetría.
3. **Stack conocido.** FastAPI + Next.js + Postgres. Sin experimentos.
4. **M1 tiene que ser útil en una semana.** Si no, el proyecto mismo deja de servir para probar Ashrise.
5. **Cada milestone cierra con algo funcionando.** No se empieza M2 si M1 no quedó usable.

---

## Stack

- **Backend:** FastAPI (Python 3.12), SQLAlchemy 2.x, Alembic, Pydantic v2
- **Frontend:** Next.js 14+ (app router), React 18, TypeScript
- **DB:** Postgres 16
- **Orquestación:** Docker Compose
- **Estilo visual:** dark theme tipo Tenderlab (Space Grotesk + Inter + IBM Plex Mono, paleta `#0b1220` base + cian/violeta de acento)
- **Integración externa:** Ashrise API (lectura de state, cierre con `ashrise-close`)

---

## Milestones

### M1 — Capturar y ver (objetivo: 1 semana)

**Criterio de cierre:** puedo crear una idea desde el browser, agregarle turns (pegar respuesta de Codex), ver el árbol con sus hijos, y copiar el thread linealizado al clipboard. Los datos persisten en Postgres.

**Sub-tareas:**

- **M1.1 — Bootstrap infra**
  - `docker-compose.yml` con 3 servicios: `db`, `backend`, `frontend`
  - Healthchecks en los tres
  - `docker compose up` levanta todo sin errores
  - Frontend muestra "hola mundo" en `http://localhost:3200`
  - Backend responde `GET /health` en `http://localhost:8200/health`

- **M1.2 — Schema y migraciones**
  - Tablas: `ideas`, `turns`, `tags`, `idea_tags`
  - Alembic inicializado, primera migración aplicada
  - Seed opcional con 2-3 ideas de ejemplo

- **M1.3 — API mínima**
  - `POST /ideas` (title, desc, tags[], parent_id?)
  - `GET /ideas` (lista plana con nesting info)
  - `GET /ideas/{id}` (con turns y tags)
  - `POST /ideas/{id}/turns` (role, who, txt)
  - `GET /tags` (lista de tags usados)
  - Todos los endpoints con tests mínimos (happy path)

- **M1.4 — UI árbol**
  - Vista árbol con expand/collapse (como el explorador de Contaduría)
  - Click en una idea → panel de detalle a la derecha
  - Panel de detalle muestra turns en orden, con el color del autor
  - Composer para agregar turn (pegás el texto, elegís quién, confirmás)
  - Botón "Copiar thread a clipboard" que linealiza desde la raíz

- **M1.5 — Crear idea**
  - Formulario "nueva idea" con: título, descripción, tags (input con autocomplete de tags existentes), padre opcional (select del árbol)
  - Validación client-side básica
  - Al crear, el árbol se actualiza y queda seleccionada

**Handoffs esperados al final de M1:**
- hashtag parsing automático desde texto
- búsqueda
- auth

---

### M2 — Grafo y cross-links (objetivo: 3-4 días)

**Criterio de cierre:** puedo ver todas mis ideas como grafo force-directed, con aristas sólidas para relación padre-hijo y aristas punteadas para cross-links. Los cross-links se detectan automáticamente.

**Sub-tareas:**

- **M2.1 — Detección de cross-links**
  - Tabla `cross_links` (from_id, to_id, reason, score)
  - Job/endpoint que recorre pares de ideas y detecta:
    - tags compartidos (≥2 tags en común)
    - similitud de título (simple: trigrams o fuzzy match, **sin embeddings** en esta etapa)
  - Umbral configurable, default conservador (pocos falsos positivos)
  - Se ejecuta on-demand al principio, luego en hook post-insert

- **M2.2 — Endpoint de grafo**
  - `GET /graph` devuelve nodos + aristas (sólidas y punteadas)

- **M2.3 — Vista grafo en UI**
  - Force-directed simulation en canvas (custom, sin d3)
  - Aristas sólidas vs punteadas visualmente distintas
  - Drag de nodos
  - Click → selecciona y navega al árbol

- **M2.4 — Hashtag parsing en composer**
  - Si en el texto escribís `#foo`, al guardar se crea el tag y se asocia

---

### M3 — Tablero kanban (objetivo: 2-3 días)

**Criterio de cierre:** puedo arrastrar ideas entre columnas (Backlog / Ready / In progress / Done) y eso queda persistido.

**Sub-tareas:**

- **M3.1 — Schema de board**
  - Tabla `board_state` (idea_id, column, position)

- **M3.2 — API de board**
  - `GET /board`
  - `PUT /board/{idea_id}` (column, position)

- **M3.3 — UI kanban con drag-and-drop**
  - 4 columnas fijas
  - Card minimalista: título, tags (primeros 3), turns count, fecha
  - HTML5 drag-and-drop nativo (sin librerías)
  - Optimistic update

---

### M4 — Búsqueda y refinamientos (objetivo: 2 días)

- Búsqueda full-text simple en Postgres (`to_tsvector` sobre title + desc + turns.txt)
- Filtro global por tag
- Atajos de teclado (`⌘K` para búsqueda, `n` para nueva idea)
- Export a JSON de todo el árbol

---

### Post-M4 (si todavía tiene sentido)

Cosas que **no** son parte del scope inicial pero podrían venir:
- Embeddings + similitud semántica real (pgvector)
- Integración bidireccional con Ashrise (Ideathread es a la vez cliente y dashboard)
- Exportar thread directamente como prompt a archivo
- Plugin de browser para capturar conversaciones de Claude.ai / ChatGPT / Codex sin copiar y pegar

---

## Contrato Ashrise

Este proyecto consume Ashrise como capa de coordinación **desde M1.1**. Detalles:

- `project_id`: `ideathread`
- `current_focus` se actualiza al cambiar de sub-tarea
- Cada sesión de Codex abre y cierra un `run`
- Decisiones arquitectónicas importantes (stack, esquemas de tablas, librerías elegidas) van como `decisions`
- Si se encuentra algo fuera de foco, va como `handoff` (no se implementa en la sesión corriente)

### Decisiones arquitectónicas ya tomadas (no re-discutir sin razón)

| Decisión | Valor | Razón |
|---|---|---|
| Framework backend | FastAPI | stack estándar de Martín |
| ORM | SQLAlchemy 2.x | idem |
| Migraciones | Alembic | idem |
| Framework frontend | Next.js 14+ app router | stack estándar |
| Lenguaje frontend | TypeScript | calidad |
| DB | Postgres 16 | idem |
| User model en M1-M4 | single-user hardcoded `martin` | scope; auth es post-M4 |
| Librería de grafo | ninguna — custom canvas | <500 nodos, d3 es overkill |
| Librería drag-and-drop | ninguna — HTML5 nativo | scope |
| Embeddings | **no** en M1-M3 | complejidad; fuzzy match alcanza |

---

## Matriz de riesgos

| Riesgo | Prob | Impacto | Mitigación |
|---|---|---|---|
| Scope creep (querer grafo bonito antes de que M1 funcione) | alta | alto | sub-tareas estrictas, no saltar |
| Integración Ashrise frágil | media | alto | es exactamente lo que estamos probando — anotarlo es parte del éxito |
| Codex se distrae con diseño UI | alta | medio | M1.4 usa el mockup ya entregado como referencia, no re-diseñar |
| Codex quiere meter auth "por las dudas" | media | medio | AGENTS.md lo prohíbe explícitamente hasta post-M4 |
| Drift de puertos con ProcurementUy/Ashrise | baja | bajo | puertos ya fijados en .env.local |
