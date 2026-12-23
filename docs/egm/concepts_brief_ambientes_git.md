# Creación de ambientes de desarrollo Git (ventaStock)
* **Autor:** Usuario + agente
* **Fecha:** 2026-12-22

## Resumen
Se propone establecer tres "ambientes de desarrollo" como **ramas Git de integración** (`dev`, `QA` y `main`) dentro del repositorio local existente (`/home/angel/Documentos/portafolioDev/ventaStock`), partiendo de un **commit inicial limpio** del estado actual del proyecto. El alcance confirmado incluye: crear `.gitignore` raíz para excluir artefactos generados/secretos, commitear solo código/configuración/modelos/documentación, configurar el remoto `https://github.com/Angel12328/ventaStock.git`, crear las tres ramas desde el mismo commit y hacer push de las tres. Además, se documentará la nomenclatura y flujo de ramas en `docs/politics/politicas_ramas.md`.

**Aclaración de alcance (crítica):** en este contexto, "ambientes" se interpreta como ramas de integración Git (flujo de promoción de código). **No** implica ambientes de despliegue, infraestructura, variables de entorno por ambiente, pipelines CI/CD ni protección de ramas en GitHub (estas últimas requieren configuración en la plataforma, fuera del alcance de operaciones Git locales).

## Análisis (hallazgos consolidados por lente, con riesgos/objeciones concretas y puntos débiles)

### Diseño / Arquitectura de proceso (`egm-design`)
- **Modelo de promoción propuesto:** trabajo en ramas efímeras → PR a `dev` → promoción `dev -> QA -> main`. Es un flujo simple y entendible para un equipo pequeño, pero hoy es **solo una convención**: sin protecciones de rama, checks obligatorios ni CI, nada impide pushes directos o merges fuera de orden.
- **Ambigüedad "integrar las 3 ramas":** el enunciado no define si "integrar" significa crear, enlazar por flujo de promoción, hacer merge entre ellas o dejarlas sincronizadas. Con la decisión confirmada (las 3 desde el mismo commit) la interpretación operativa es: crear las 3 ramas apuntando al mismo commit inicial y publicarlas; su "integración" real será el flujo de promoción definido en la política.
- **Riesgo de diseño conceptual:** llamar "ambientes" a ramas puede inducir la falsa expectativa de que existen entornos desplegados (dev/QA/prod). La política debe nombrarlo explícitamente para evitar confusión operativa.
- **Falta de definición de "done" para QA/main:** no se especifican criterios de promoción (qué pruebas/revisión habilitan pasar de `dev` a `QA` o a `main`). Sin esto, las ramas se degradan a etiquetas sin significado.

### Detalles de codebase / estado real (`egm-codebase-details`)
- **Estado verificado del repo:** no hay commits (rama inicial aún sin historial efectivo, `master` por defecto en este entorno), no hay remotos configurados, no hay `.gitignore` en raíz. Existen: `AGENTS.md`, `opencode.jsonc`, `backend/` (`package.json`, `package-lock.json`, `node_modules/`, `modelo_relacional.mwb`, `modelo_relacional.mwb.bak`) y `frontend/` (scaffold Next.js con `.gitignore` propio, `package.json`, `package-lock.json`, `node_modules/`, `src/`, etc.). `docs/egm/` existe y está vacío.
- **Riesgo alto de contaminación del commit inicial:** `node_modules/` existe en `backend/` y `frontend/`. Sin `.gitignore` raíz aplicado **antes** de `git add`, es fácil commitear dependencias (miles de archivos), inflando el repo y exponiendo ruido/binarios innecesarios.
- **`.gitignore` raíz vs frontend:** `frontend/.gitignore` ya ignora su propio contexto, pero no cubre `backend/node_modules/` ni archivos comunes de raíz. Se necesita `.gitignore` raíz coherente (node_modules, dist/build/.next/out, `.env*`, logs, archivos IDE/OS) sin romper el de `frontend`.
- **Archivos sensibles/binarios:** hay que revisar que no existan `.env`, credenciales o secretos antes del commit. Los `.mwb/.bak` son binarios (MySQL Workbench); commitearlos es válido si se consideran fuente del modelo, pero dificultan diff/merge y aumentan peso. Debe ser decisión consciente.
- **`AGENTS.md` y `opencode.jsonc`:** están sin seguimiento; decidir si forman parte del "proyecto" a publicar. Son metadatos de trabajo/agente, no código de la app.

### Simplicidad / YAGNI (`egm-zoom-out`)
- **Adecuación al tamaño actual:** el proyecto está en etapa temprana (sin commits). Tres ramas fijas + política escrita es un costo de proceso bajo y aporta orden mínimo; es aceptable porque el usuario lo pidió explícitamente.
- **Lo que NO conviene agregar ahora:** CI/CD, plantillas de PR, CODEOWNERS, branch protection automatizada, GitFlow completo (`release/*`, `support/*`), versionado semántico o entornos desplegados. Sería sobre-diseño para el estado actual.
- **Regla de oro:** mantener la implementación al mínimo verificable: `.gitignore`, commit inicial limpio, 3 ramas, documento de política, remoto y push.

### Comprensión / Ambigüedades (`egm-comprehension`)
- **Términos a definir en la política (lenguaje ubicuo):**
  - "Ambiente" en este documento = rama de integración Git (no entorno de despliegue).
  - "Integrar ramas" = crear/publicar las 3 ramas y regir su relación por el flujo de promoción `dev -> QA -> main`.
  - "Proyecto a pushear" = código fuente, configuración versionable, modelos y documentación; excluye dependencias generadas (`node_modules`), artefactos de build, logs y secretos.
- **Ambigüedad de IDs en nomenclatura:** se exige ID obligatorio (`feature/<id>-descripcion-corta`, etc.) pero no se define la fuente del ID (issue de GitHub, ticket interno, secuencia manual). Sin fuente, la regla es difícil de cumplir de forma consistente.
- **"master vs main":** el entorno puede crear `master` por defecto al primer commit; el usuario pidió `main`. Debe explicitarse el paso de nombrado/renombrado para que la rama por defecto publicada sea `main`.

### Preparación de implementación (`egm-implementation-readiness`)
- **Precondiciones bloqueantes (verificar antes de ejecutar):**
  1. Confirmar que el remoto `https://github.com/Angel12328/ventaStock.git` está vacío o, si no lo está, definir estrategia (fallar y pedir confirmación; no hacer force-push por defecto).
  2. Confirmar autenticación GitHub disponible (HTTPS con token/credential helper o SSH). Sin credenciales, el push fallará al final.
  3. Confirmar identidad Git local (`user.name`/`user.email`) para poder crear el commit.
  4. Confirmar el alcance exacto del commit inicial (¿incluir `AGENTS.md`/`opencode.jsonc`? ¿incluir `.mwb.bak`?).
- **Secuencia mínima segura (borrador ejecutable):** crear `.gitignore` raíz → revisar `git status` (asegurar que `node_modules/` y `.env` no entran) → `git add` selectivo → commit inicial → crear/nombrar rama `main` → crear ramas `dev` y `QA` desde el mismo commit → `git remote add origin <url>` → `git push -u origin main dev QA`. (No ejecutar force-push; si el remoto no está vacío, detenerse.)
- **Puntos no deterministas que requieren decisión:** manejo de rama `master` local residual; si se usa `git branch -M main` o se crea `main` explícitamente; convención de mensaje de commit; si `docs/politics/politicas_ramas.md` entra en el commit inicial o en uno separado (recomendado: mismo commit inicial para dejar política versionada desde el origen).
- **Criterio de aceptación verificable:** `git branch -a` muestra `main`, `dev`, `QA`; `git remote -v` apunta al repo indicado; `git ls-files` no contiene `node_modules/` ni `.env`.

### Estructura / Forma del entregable (`egm-structural`)
- **Ubicación de política:** `docs/politics/politicas_ramas.md` (confirmada). Coherente con la separación ya usada (`docs/egm/` para artefactos EGM). Requiere crear el directorio `docs/politics/`.
- **Contenido mínimo de `politicas_ramas.md`:** propósito, definición de ramas (`main`, `QA`, `dev`), flujo de promoción, nomenclatura (`feature/<id>-descripcion-corta`, `task/<id>-descripcion-corta`, `bugfix/<id>-descripcion-corta`, `hotfix/<id>-descripcion-corta`), reglas de ID obligatorio, formato de descripción (kebab-case, sin acentos/espacios), PRs hacia `dev` y excepciones de hotfix (si aplica) documentadas.
- **Consistencia documental:** redactar en español, con ejemplos concretos y reglas observables. Evitar contradicciones con el estado real (p. ej., no afirmar que ya existe CI/protección de ramas).
- **Coherencia con `.gitignore`:** mantener `frontend/.gitignore` (específico de Next.js) y añadir `.gitignore` raíz como capa de protección del monorepo; evitar duplicación conflictiva, pero priorizar que la raíz bloquee `node_modules/` en cualquier subcarpeta.

## Metas vs. No metas
### Metas
- Dejar el repositorio con un historial inicial limpio y publicable (sin dependencias generadas ni secretos).
- Crear y publicar las ramas de integración `dev`, `QA` y `main` desde el mismo commit inicial.
- Configurar el remoto `origin` hacia `https://github.com/Angel12328/ventaStock.git` y hacer push de las 3 ramas.
- Definir la nomenclatura y reglas de flujo de ramas en `docs/politics/politicas_ramas.md`.
- Dejar criterios de verificación objetivos (ramas/remoto/contenido rastreado).

### No metas
- Configurar CI/CD, pipelines, despliegues ni ambientes de infraestructura (dev/QA/prod reales).
- Configurar protección de ramas, reglas de PR, CODEOWNERS o checks obligatorios en GitHub (requiere acceso/configuración en la plataforma).
- Reestructurar el código de `backend/` o `frontend/`, ni definir arquitectura de aplicación.
- Limpiar/reescribir historial futuro más allá del commit inicial acordado.
- Resolver autenticación de GitHub si las credenciales no están disponibles en el entorno.

## Alternativas consideradas
1. **Solo `main` (trunk-based) + ramas efímeras cortas.** Más simple y adecuado para un solo desarrollador/etapa temprana; descartada por no cumplir el requisito explícito de 3 ambientes/ramas.
2. **`main` + `dev` únicamente.** Menor sobrecarga y promoción más rápida; descartada porque el usuario pidió incluir `QA`.
3. **GitFlow completo (`develop`, `release/*`, `hotfix/*`, `main`).** Más robusto para releases formales, pero excesivo para el estado actual y añade complejidad innecesaria.
4. **Ramas Git + ambientes de despliegue/CI por rama.** Alinea mejor el término "ambiente", pero requiere infraestructura y configuración externa; fuera de alcance y YAGNI ahora.
5. **Propuesta seleccionada (mínima viable):** 3 ramas de integración (`dev`, `QA`, `main`) + `.gitignore` + política en `docs/politics/politicas_ramas.md` + push al remoto. Cumple lo pedido con el menor riesgo operativo.

## Decisiones clave y preparación para siguientes pasos
### Decisiones ya confirmadas (base de ejecución)
- Hacer commit inicial con el contenido actual del proyecto (excluyendo generados/secretos).
- Crear ramas `dev`, `QA` y `main` desde ese mismo commit.
- Configurar remoto `https://github.com/Angel12328/ventaStock.git` y hacer push de las 3 ramas (asumiendo remoto vacío).
- Crear `.gitignore` raíz y excluir generados (`node_modules/`, `dist/build/.next/out`, `.env*`, logs, IDE). No subir `node_modules`.
- Nomenclatura: `feature/<id>-descripcion-corta`, `task/<id>-descripcion-corta`, `bugfix/<id>-descripcion-corta`, `hotfix/<id>-descripcion-corta`; IDs obligatorios; PRs a `dev`; promoción `dev -> QA -> main`.
- Documentar la política en `docs/politics/politicas_ramas.md`.
- Comunicación/entregables en español.

### Decisiones pendientes (resolver antes de ejecutar cambios Git)
- **Nombre de rama inicial/publicada:** confirmar que la rama por defecto quede como `main` (no `master`) local y remotamente.
- **Alcance exacto del "proyecto":** ¿incluir `AGENTS.md` y `opencode.jsonc` en el repo remoto? ¿incluir `modelo_relacional.mwb.bak` o solo `.mwb`?
- **Fuente de IDs:** definir si `<id>` proviene de issues de GitHub u otra convención.
- **Regla de hotfix:** la nomenclatura lo contempla, pero falta definir si un hotfix se PR a `main` y luego se retropropaga a `QA/dev` (recomendado) o siempre entra por `dev`.
- **Remoto no vacío / credenciales:** si el remoto tiene commits o falla auth, detenerse y pedir instrucción (no forzar).

### Preparación para siguientes pasos (ejecución segura)
1. **Inventario y saneo previo:** revisar `git status` y confirmar ausencia de `.env`/secretos; definir lista de inclusión del commit.
2. **Crear `.gitignore` raíz** (y mantener `frontend/.gitignore`); verificar con `git status` que `node_modules/` queda fuera.
3. **Crear `docs/politics/politicas_ramas.md`** con la política acordada (incluyendo definiciones de "ambiente" y promoción).
4. **Commit inicial** con mensaje claro (ej. `chore: inicializa proyecto y politica de ramas`).
5. **Normalizar rama principal a `main`** y crear `dev` y `QA` desde el mismo commit.
6. **Configurar remoto y validar estado:** `git remote add origin https://github.com/Angel12328/ventaStock.git`; confirmar que está vacío/accesible.
7. **Push de las 3 ramas:** `git push -u origin main dev QA`.
8. **Verificación final:** `git branch -a`, `git remote -v`, `git log --oneline --decorate -1`, y `git ls-files` para asegurar que no se subieron generados/secretos.

### Criterios de aceptación (verificables)
- Existen local y remotamente las ramas `main`, `dev` y `QA` apuntando al commit inicial acordado.
- `origin` apunta a `https://github.com/Angel12328/ventaStock.git`.
- `docs/politics/politicas_ramas.md` existe y define nomenclatura/flujo según lo acordado.
- No hay `node_modules/`, artefactos de build ni secretos rastreados en Git.
- La rama por defecto/publicada para integración principal es `main` (no `master`).