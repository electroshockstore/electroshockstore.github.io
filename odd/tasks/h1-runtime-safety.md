# H1 — Bugs & Runtime Safety (post-W1..W9)

Objetivo: corregir los cuatro defectos P0 del informe `odd/tasks/SDD_HARDENING_AMPLIO.md` (H-RUN-01, H-RUN-02, H-SEC-03, H-SEC-02).
Branch: `h1-runtime-safety` (a crear desde `main`; el worktree tiene W1–W9 sin consolidar — ver L2).
Delivery strategy: `single-pr`. Test runner: `vitest` (`npm test`), entorno `node` (sin DOM: no hay `jsdom`/`happy-dom` instalado).

## Specs

- **S1 — H-RUN-01 (Combo WhatsApp).** El mensaje de WhatsApp del armado manual DEBE listar **todos** los componentes seleccionados, incluidos todos los ítems de `ram` y `storage` (arrays), no sólo el primero.
  - Criterio: con 1 CPU + 2 RAM + 2 almacenamientos, el mensaje contiene los 5 nombres.
  - Criterio: el total se muestra vía `formatPrice` (con `$`) y el query param se construye con `encodeURIComponent` (sin `%0A` concatenado a mano, sin doble encode).
  - Check: `src/utils/__tests__/whatsappCombo.test.js`.
- **S2 — H-RUN-02 (galería).** La galería y el lightbox DEBEN tolerar `images` vacío sin `NaN` ni `% 0`, y el fallback de imagen DEBE derivarse de estado React por URL, no de mutar `e.target.style`, de modo que una imagen rota no oculte las siguientes.
  - Criterio: `images.length === 0` → avanzar/retroceder deja índice `0` (nunca `NaN`).
  - Criterio: índice fuera de rango tras cambiar de producto → se resuelve a `0`.
  - Criterio: si la URL actual falló, se muestra fallback; si la siguiente URL no falló, la imagen se muestra aunque la anterior haya fallado.
  - Check: `src/utils/__tests__/galleryIndex.test.js`.
- **S3 — H-SEC-03 (`openExternalUrl`).** Sólo DEBEN aceptarse URLs absolutas con protocolo explícito en `{https:, mailto:, tel:}`. Rutas relativas, protocol-relative (`//host`) y esquemas ausentes DEBEN rechazarse.
  - Check: `src/utils/__tests__/openExternalUrl.test.js`.
- **S4 — H-SEC-02 (404 en build).** `npm run build` DEBE generar `dist/404.html` a partir de `dist/index.html`, con `<meta name="robots" content="noindex, follow">` y un redirect a `/?/...` que sanitice caracteres de control y valide que el destino sea una ruta del mismo origen. `public/404.html` (desfasado, sin CSP y con redirect sin guard) DEBE dejar de existir.
  - Criterio: `build` incluye la generación; `deploy` ya no la repite.
  - Criterio: el HTML generado conserva el guard de `index.html` y no emite el script con `pathSegmentsToKeep`.
  - Check: `scripts/__tests__/generate404.test.js`.

## Tasks

| ID | Spec | Route | Descripción | Estado | Evidencia |
|---|---|---|---|---|---|
| T1 | S1 | inline | Extraer `buildComboMessage`/`buildComboWhatsAppUrl` y consumirlos en `ComboWhatsAppButton` | DONE | `src/utils/whatsappCombo.js`; `__tests__/whatsappCombo.test.js` (5 casos) |
| T2 | S2 | inline | Helpers de índice + `resolveGalleryImage`; `useImageGallery`/`useLightbox`/`ProductImageSection` sin mutación de DOM | DONE | `src/utils/galleryIndex.js`; `__tests__/galleryIndex.test.js` (9 casos); `.pis-fallback.visible` en `index.css` |
| T3 | S3 | inline | `new URL(url)` sin base en `isSafeExternalUrl` | DONE | `__tests__/openExternalUrl.test.js` (+5 casos relativos) |
| T4 | S4 | inline | `build404Html` testeable, generación en `build`, borrar `public/404.html` | DONE | `scripts/__tests__/generate404.test.js` (9 casos); `dist/404.html` verificado; `public/404.html` eliminado |

### Verificación global (2026-12-03)

- `npm test` → **16 archivos / 93 tests OK** (baseline era 13 / 69).
- `npm run lint` → **0 problemas**.
- `npm run build` → OK; última línea `404.html generado correctamente con assets compilados`.
- `dist/404.html` → tiene `noindex, follow`, CSP heredada de `index.html`, assets hasheados, guard `isSameOriginPath`, sin `pathSegmentsToKeep`.
- `dist/` no contiene `SDD_HARDENING_AMPLIO.md`.

### Excepciones de test declaradas

- Render de `ProductImageSection` (onError real de un `<img>`) no es ejecutable: no hay `jsdom`/`happy-dom`. Se cubre la regla en `resolveGalleryImage` y se quitó por completo la mutación imperativa (`e.target.style`), verificable por lint/build.
- El redirect de 404 se ejecuta de verdad en el test compilando el script emitido (`new Function`), no sólo por comparación de texto.


## Log

- **L1 (2026-12-03, pedido del usuario, verbatim):** «si hace tod» — habilitación explícita a ejecutar todo H1 (los 4 ítems P0) además del `git mv` del informe fuera de `public/`.
- **L2 (2026-12-03, hallazgo):** el worktree tiene ~250 archivos modificados/borrados sin commitear (todo W1–W9 vive sólo en el working tree; `main` = `ed4a458`). No se puede aislar un commit por work-unit sin arrastrar trabajo ajeno. Commits quedan pendientes de decisión del usuario.
- **L3 (2026-12-03, restricción de entorno):** no hay `jsdom` ni `happy-dom` instalado, así que no se pueden ejecutar tests de componentes. Se extrae la lógica a funciones puras testeables en `node` y se documenta la excepción para la parte puramente de render.
- **L4 (2026-12-03, decisión):** H1 implementado completo. Red de seguridad: 24 casos nuevos (5 WhatsApp, 9 galería, 1 de URLs relativas, 9 del 404) con RED observado antes de cada implementación (`4 failed | 5 passed`, módulos inexistentes + `isSafeExternalUrl('/producto/xyz') === true`). Funciones puras extraídas para poder testear sin DOM.
- **L5 (2026-12-03, corrección aceptada):** la primera versión del redirect de 404 redirigía también desde `/` generando `/?/` inútil. Detectado con simulación de runtime sobre `dist/404.html`; se agregó `pathname.length <= 1` y se convirtió esa simulación en test permanente (`redirect de 404 (script emitido)`).
- **L6 (2026-12-03, decisión de diseño):** `public/404.html` se elimina en vez de sincronizarse: era la única copia con redirect sin guard y sin CSP, y la generación en `build` garantiza `dist/404.html` siempre fresco. Riesgo remanente: `REQUIRED_BUILT_PATHS` de `deploy-gh-pages.js` todavía no exige `404.html` (queda en H-CI-01, fase H3).
- **L7 (2026-12-03, historia de git):** el trabajo se separó en `h1-runtime-safety` como `chore(repo)` de baseline (W1–W9) + cuatro commits por work-unit (T1–T4). Para lograrlo se revirtieron los archivos compartidos a su estado pre-H1 y se verificó la fidelidad de la reconstrucción: `npm test` volvió a dar exactamente 13 archivos / 69 tests, el baseline documentado en el informe. Única aproximación declarada: el contenido exacto de `public/404.html` en el working tree W1–W9 no era recuperable (se borró antes de respaldarlo y no estaba en los logs de fase ni en `dist/`), así que el baseline conserva la versión de `ed4a458`, que es el mismo archivo desfasado que describía el informe (sin CSP, referencia `/src/main.jsx`). La eliminación queda registrada en el commit de T4.
- **L8 (2026-12-03, higiene):** `public/data/{featured-products,search-index}.json` pasaron a `.gitignore` por ser artefactos de `generate-home-data.js` (predev/prebuild), y los diagnósticos se archivaron en `odd/tasks/` (`SDD_HARDENING_T1-T7.md`, `SDD_HARDENING_AMPLIO.md`) en vez de quedar en la raíz o en `public/` (donde Vite los publicaba).
- **L9 (2026-12-03, H-CI-01 + deploy):** antes de publicar se cerró H-CI-01 para no deployar por un pipeline sin gate: `deploy` ahora corre `verify` (lint + test), `REQUIRED_BUILT_PATHS` exige `404.html`, `sitemap.xml`, `robots.txt`, `data/featured-products.json` y `data/search-index.json`, y todo `execSync` con string pasó a `execFileSync('git', [args])` con `git add --`. Se verificó que la guarda aborta fuera de `main` sin tocar `gh-pages`. Luego: merge ff-only a `main`, push (`c2c9c4e`) y `npm run deploy` → `gh-pages` `952a28e..4c06ccb`. Verificado en vivo sobre `https://www.electroshock.com.ar`: root 200 con el build nuevo, `/404.html` con guard nuevo y sin `pathSegmentsToKeep`, y `SDD_HARDENING_AMPLIO.md` devuelve 404 (el informe ya no se publica).
