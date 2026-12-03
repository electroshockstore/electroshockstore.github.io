# SDD — Auditoría Integral y Hardening Amplio (Post-W1..W9)

**Proyecto:** `electroshockstore.github.io` (`electroshock-catalogo`)  
**Alcance:** Auditoría técnica ampliada sobre el estado actual del repositorio (post-hardening W1–W9). Documento de diagnóstico y diseño; no modifica código fuente ni datos.  
**Fecha:** 2026-12-03  

---

## 1. Línea Base Actual Verificada

| Verificación | Resultado observado | Detalle |
|---|---|---|
| `npm test` | **13 archivos / 69 tests OK** | Cobertura concentrada en utilidades, `safeStorage`, `seo`, `openExternalUrl`, `lazyWithRetry`, `fetchWithRetry`, `catalogIntegrity`, `powerCalculator` y reglas parciales de compatibilidad |
| `npm run lint` | **0 errores, 0 warnings** | ESLint limpio |
| `npm run build` | **OK (`2,817` módulos)** | `prebuild` genera `featured-products: 9` y `search-index: 190`; `validate-catalog` valida `14` categorías / `190` productos; sitemap con `207` URLs |
| Chunks principales | `PriceChart` `375.37 kB` · `index.css` `226.26 kB` · `index` entry `205.90 kB` · `src/data/index.js` `191.85 kB` · `react-core` `145.51 kB` · `framer-motion` `129.22 kB` | Aviso `> 250 kB` persiste por `PriceChart`; Home ya no descarga `src/data/index.js`, pero Catálogo y Detalle sí |

---

## 2. Mapa de Superficies Auditadas

```mermaid
flowchart TD
    Sec["1. Seguridad (CSP, 404, URLs)"] --> App["electroshockstore.github.io"]
    Runtime["2. Resiliencia Runtime (DOM, Scroll, Timers, Boundaries)"] --> App
    Data["3. Datos, Assets Huérfanos e Integridad"] --> App
    Perf["4. Payload Restante y Flujo de Catálogo"] --> App
    Tooling["5. CI/CD, Deploy Script y Testing"] --> App
```

---

## 3. Hallazgos de Hardening Ampliado

### Bloque 1 — Seguridad, CSP y Superficie Pública

#### H-SEC-01: CSP con `'unsafe-inline'`, dominios sobredimensionados y `frame-ancestors` ausente
- **Evidencia:** [index.html:5](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/index.html#L5) define:
  - `script-src 'self' 'unsafe-inline' https://www.googletagmanager.com`: `'unsafe-inline'` permite ejecutar cualquier `<script>` inyectado, anulando el principal control XSS de CSP.
  - `connect-src` incluye `ws://localhost:* http://localhost:*` incluso en el artefacto de producción.
  - `img-src` (y [PreloadResources.jsx:24](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/components/SEO/PreloadResources.jsx#L24)) permite `https://images.unsplash.com` y `https://raw.githubusercontent.com` sin evidencia de consumo activo en el catálogo actual (todas las imágenes de productos verificadas apuntan a rutas locales `/images/...`).
  - `upgrade-insecure-requests` y la ausencia de `frame-ancestors`: la directiva `frame-ancestors` no es válida dentro de `<meta http-equiv="Content-Security-Policy">` según la especificación CSP3, y GitHub Pages ignora [public/_headers](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/public/_headers). Resultado: **en producción sobre GitHub Pages no hay protección anti-clickjacking efectiva**.
- **Diseño objetivo:**
  1. Reemplazar `'unsafe-inline'` en `script-src` por hashes SHA-256 exactos de los 2 scripts inline estáticos de `index.html` (redirect SPA + init de `gtag`) y del script de `generate-404.js`, más `'strict-dynamic'` si aplica o validación en build que recalcule los hashes automáticamente.
  2. Inyectar `ws://localhost:* http://localhost:*` en CSP solo en desarrollo (plugin Vite `transformIndexHtml` cuando `mode === 'development'`), manteniendo producción estricta.
  3. Auditar y retirar `images.unsplash.com` y `raw.githubusercontent.com` de CSP/`PreloadResources` si no se utilizan.
  4. Documentar/planificar proxy CDN (ej. Cloudflare) si se requiere `X-Frame-Options` / `frame-ancestors` / HSTS reales en el dominio `electroshock.com.ar`.

#### H-SEC-02: Desfase de seguridad entre `public/404.html`, `scripts/generate-404.js` e `index.html`
- **Evidencia:**
  - [public/404.html](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/public/404.html) conserva el script de redirección previo sin validación `isSameOriginPath` ni `try/catch`, carece de `<meta http-equiv="Content-Security-Policy">`, duplica `<meta name="theme-color">` (líneas `14` y `32`), omite `<div id="portal-root"></div>` y referencia `/src/main.jsx` sin compilar.
  - En `package.json`, `npm run build` **no ejecuta** `scripts/generate-404.js` (solo corre en `npm run deploy`), por lo que cualquier `vite build` copia el `public/404.html` desactualizado a `dist/404.html`.
  - [scripts/generate-404.js:10-21](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/scripts/generate-404.js#L10-L21) construye la URL destino sin sanitizar caracteres de control (`[\u0000-\u001f\u007f]`) ni `try/catch`.
- **Diseño objetivo:** Mover la generación de `dist/404.html` al paso `build` (o `postbuild`), blindar el script en `generate-404.js` con el mismo guard de origen/control chars de `index.html`, y eliminar o sincronizar `public/404.html`.

#### H-SEC-03: `openExternalUrl` acepta URLs relativas por el base fallback
- **Evidencia:** [openExternalUrl.js:8-15](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/utils/openExternalUrl.js#L8-L15) evalúa `new URL(url, getBaseOrigin())`. Si recibe una ruta relativa sin esquema (`/algo` o `//evil.com`), resuelve al protocolo `https:` del `origin` (o protocol-relative en `window.open`) y la considera válida.
- **Diseño objetivo:** Parsear `new URL(url)` sin segundo argumento `base` para que solo pasen URLs absolutas con protocolo explícito en `ALLOWED_PROTOCOLS` (`https:`, `mailto:`, `tel:`).

---

### Bloque 2 — Bugs Funcionales y Resiliencia en Runtime

#### H-RUN-01: Bug de pérdida de ítems en `ComboWhatsAppButton.jsx` (PC Builder)
- **Evidencia:** En [ComboWhatsAppButton.jsx:7-14](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/components/PCBuilder/ManualMode/Sidebar/ComboWhatsAppButton.jsx#L7-L14):
  ```js
  const item = Array.isArray(value) ? value[0] : value;
  return `• ${item.name}`;
  ```
  Cuando el usuario agrega 2+ módulos de RAM o 2+ unidades de almacenamiento (`ram` y `storage` son arrays en `PCBuilderContext`), el botón de WhatsApp **descarta todos los elementos a partir del índice 1**, mientras `totalPrice` sí suma el array completo. Además concatena `%0A` manualmente en lugar de usar `encodeURIComponent(message)` y muestra `totalPrice` sin símbolo `$`.
- **Diseño objetivo:** Aplanar los arrays con `flatMap`, agrupar o listar todas las unidades seleccionadas, y construir el query param con `encodeURIComponent` y formato monetario consistente (`formatPrice`).

#### H-RUN-02: Bug de galería rota persistente y división por cero en `ProductImageSection` / `useImageGallery`
- **Evidencia:**
  - [ProductImageSection.jsx:72-75](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/components/Catalog/ProductDetail/ProductImageSection.jsx#L72-L75): `onError` muta directamente `e.target.style.display = 'none'` y `e.target.nextElementSibling.style.display = 'flex'`. Si falla una imagen y el usuario navega a la siguiente (`next()`/`prev()`/`goTo()`), la etiqueta `<img>` conserva `display: none` porque no tiene `key={gallery.currentImage}` ni estado React por URL.
  - [useImageGallery.js:10-23](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/hooks/useImageGallery.js#L10-L23): no resetea `currentIndex` cuando cambia el array `images` (al navegar de un producto con 5 fotos a otro con 2 fotos), y si `images.length === 0`, `next()`/`prev()` calculan `(prev + 1) % 0` (`NaN`). Mismo riesgo en [useLightbox.js:20-26](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/hooks/useLightbox.js#L20-L26).
- **Diseño objetivo:** Reemplazar la mutación imperativa `e.target.style` por estado React (`failedUrls` en `Set` o `hasError` por `currentImage`), agregar guardas `if (images.length === 0) return;` y resetear `currentIndex` al cambiar `images`.

#### H-RUN-03: Error Boundaries solo en raíz y `PriceChart`; rutas lazy sin aislamiento
- **Evidencia:** [App.jsx:48-55](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/App.jsx#L48-L55) solo envuelve el árbol entero en un único `<ErrorBoundary>` raíz (línea `106`). Aunque `PriceChart` ya está aislado con [WidgetErrorBoundary.jsx](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/components/ErrorBoundary/WidgetErrorBoundary.jsx), si falla `Catalog`, `ProductDetailPage`, `PCBuilder` o `PuntosRetiro` tras un deploy o dato anómalo, cae toda la shell (Header, SearchBar, Footer) en lugar de mostrar un fallback acotado por ruta.
- **Diseño objetivo:** Colocar un `RouteErrorBoundary` por `<Route>` (o envolviendo `<AnimatedRoutes />` dentro de `AppShell`) que permita seguir navegando desde el `Header` y limpie caches/reintente la ruta sin tumbar la aplicación completa.

#### H-RUN-04: Conflictos de scroll-lock y timers/listeners sin limpieza
- **Evidencia:**
  1. **Scroll-lock fragmentado:** [CategoryModal.jsx:16-34](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/components/Catalog/CategoryFilter/CategoryModal.jsx#L16-L34) y [useLightbox.js:32-48](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/hooks/useLightbox.js#L32-L48) llaman a `useLockAppScroll(isOpen)` **y además** mutan directamente `document.body.style.overflow = ''` / `document.documentElement.style.overflow = ''` al cerrar. [FloatingChatButton/index.jsx:32-44](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/components/ui/FloatingChatButton/index.jsx#L32-L44) tampoco usa `useLockAppScroll` y tiene dos efectos independientes que sobreescriben `document.body.style.overflow`. Si se abren dos overlays seguidos, el cierre de uno desbloquea el scroll mientras el otro sigue abierto.
  2. **Timer huérfano:** En [FloatingChatButton/index.jsx:25-29](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/components/ui/FloatingChatButton/index.jsx#L25-L29), el `setTimeout(() => setShowHint(false), 3000)` interno no guarda su timer ID ni se cancela en el cleanup.
  3. **Doble registro de scroll:** [useCollapseOnScroll.js:62-63](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/components/layout/Header/MobileHeader/useCollapseOnScroll.js#L62-L63) suscribe `onScroll` tanto a `el` (`[data-app-scroll]`) como a `window` en fase `capture`; cuando scrollea `el`, `window` capture también intercepta el evento y dispara `onScroll` dos veces.
  4. **Preload duplicado:** [PreloadResources.jsx:12-34](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/components/SEO/PreloadResources.jsx#L12-L34) vuelve a inyectar `https://www.googletagmanager.com` (ya declarado en `index.html:40`) y no deduplica ni remueve los `<link>` al desmontar (en React StrictMode dev inserta cada etiqueta dos veces).

#### H-RUN-05: `PCBuilderContext` sin validación de esquema ni límites de slots
- **Evidencia:** [PCBuilderContext.jsx:152-156](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/context/PCBuilderContext.jsx#L152-L156) (`loadConfiguration`) solo verifica `config && typeof config === 'object'`. Si faltan `ram: []` o `storage: []` o vienen como `null`, rompe `powerCalculator` / `Sidebar` / `removeComponent`. Asimismo, `selectComponent` agrega elementos ilimitadamente a `ram` sin verificar la cantidad de slots de la motherboard seleccionada ni persistir el armado en `safeStorage` ante recargas accidentales.

#### H-RUN-06: Accesibilidad (a11y) en modales, lightbox y botones
- **Evidencia:** [CategoryModal.jsx](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/components/Catalog/CategoryFilter/CategoryModal.jsx), el lightbox de [ProductImageSection.jsx:150-217](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/components/Catalog/ProductDetail/ProductImageSection.jsx#L150-L217), `BottomSheet.jsx` y `PickupPointModal.jsx` carecen de `role="dialog"`, `aria-modal="true"`, `aria-labelledby`, focus trap (Tab escapa al contenido detrás) y restauración del foco al botón que abrió el modal al cerrar.

---

### Bloque 3 — Integridad de Datos, Assets Huérfanos y SEO

#### H-DAT-01: `358` imágenes huérfanas (`25.24 MB`) y duplicados en `public/`
- **Evidencia medida:**
  - Escaneo completo de `public/images/` contra `src/data/categories/*.json`, `src/` e `index.html`: existen **`358` archivos de imagen sin ninguna referencia** que suman **`25,243,909` bytes (~25.24 MB)** y se copian íntegramente a `dist/images/` y a la rama `gh-pages` en cada deploy.
  - En raíz de `public/`: [public/electroshock_logo.webp](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/public/electroshock_logo.webp) (`19,502` bytes, mismo peso que `logotipo_tiny.webp`) y [public/vite.svg](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/public/vite.svg) no tienen referencias en `src/` ni `index.html`.
  - **Rutas con espacios sin codificar (`19` entradas):** `motherboards.json` (`id: 609`, `/images/motherboard/B460m-a R2.0.webp`) y `portatiles.json` (`id: 1300`: `tiny ryzen 7hp/...`; `id: 1302`: `dell optiplex 3090/...`). Los espacios en URLs pueden fallar en parsers estrictos de preload/JSON-LD/social crawlers.
  - **Asset desalineado pendiente (reportado en W6):** producto `id: 431` (Aimerican DDR4 8GB) apunta aún a la imagen de 16GB porque no existe `AIMERICAN_DDR48.webp`.
- **Diseño objetivo:** Archivar o purgar las `358` imágenes huérfanas tras confirmar con historial/stock futuro; renombrar carpetas/archivos con espacios a `kebab-case`/`snake_case`; eliminar `vite.svg` y `electroshock_logo.webp`.

#### H-DAT-02: Brechas en `validate-catalog.js` y `catalogIntegrity.test.js`
- **Evidencia:** [validate-catalog.js](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/scripts/validate-catalog.js) valida `validateProducts`, `id` y el campo `product.sku` declarado en el JSON, pero **no valida**:
  1. Unicidad del slug de ruta generado por `generateSKU(product.name, product.brand)` (que es el identificador real que usa [ProductDetailPage.jsx:42](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/pages/ProductDetailPage.jsx#L42) y [generate-sitemap.js:81](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/scripts/generate-sitemap.js#L81) — aunque hoy dio `0` colisiones en los `190` productos, una futura colisión haría inaccesible el segundo producto).
  2. Existencia física en `public/` de cada ruta local en `product.images`.
  3. Integridad referencial de IDs de `public/data/price-history.json` (`71.9 KB`) y validación de `stock` entero `>= 0` (hoy `validateProduct` no valida `stock`).

#### H-SEO-01: Inconsistencias SEO, NBSP y `sitemap.xml`
- **Evidencia:**
  - [index.html](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/index.html#L14) (y líneas `49`, `56`), [public/404.html](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/public/404.html#L10-L11), [useSEO.js](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/hooks/useSEO.js#L88-L123) y [seo.js](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/utils/seo.js#L143-L231) contienen caracteres NBSP (`\u00a0`) y dobles espacios/puntos (`"Zona Sur,  Buenos Aires."`).
  - [generate-sitemap.js:12-27](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/scripts/generate-sitemap.js#L12-L27) duplica el mapa de `14` archivos de categoría en lugar de compartir una única fuente de metadatos con `validate-catalog.js` y `generate-home-data.js`, y calcula `lastmod` con `fs.statSync(filePath).mtime` (en CI/clones limpios todas las fechas colapsan a la fecha del `checkout`).
  - [robots.txt:15](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/public/robots.txt#L15) incluye `Crawl-delay: 0` para `Googlebot` (directiva ignorada por Google).

---

### Bloque 4 — Payload Restante y Flujo de Datos en Catálogo/Detalle

#### H-PERF-01: `FilterResultsContext` y `useProducts` siguen cargando `src/data/index.js` (`191.85 kB`) en Catálogo y Detalle
- **Evidencia:** Aunque Home ya consume `featured-products.json` (`2.9 kB`) y `SearchBar` consume `search-index.json` (`39 kB`), [FilterResultsContext.jsx:3](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/context/FilterResultsContext.jsx#L3) y [useProducts.js:2](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/hooks/useProducts.js#L2) siguen importando estáticamente `src/data/index.js`, arrastrando los `14` JSONs (`248.9 KB`) y los `5` mapas de compatibilidad del PC Builder (`16.8 KB`, innecesarios fuera de `/armatupc`).
- **Diseño objetivo:**
  1. En `prebuild`, emitir también JSONs por categoría bajo `public/data/categories/<slug>.json` (o dynamic `import()` por categoría sin el barrel `src/data/index.js` ni `extendProductsWithCompatibility`).
  2. Hacer que `FilterResultsContext` cargue solo la categoría activa (`loadCategory(slug)`), reservando `allProducts` únicamente para `/buscar` o `/categoria/todos`.
  3. Desacoplar `extendProductsWithCompatibility` para que solo se ejecute dentro de `/armatupc`.

#### H-PERF-02: `index.css` (`226.26 kB`) y escala de `z-index`
- **Evidencia:** [src/styles/index.css](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/styles/index.css) mantiene `30` declaraciones `!important`, `34` `@keyframes`, `25` `backdrop-filter`, `17` `blur(` y `z-index` hasta `99999` (complementado con `2147483647` en [platform.js](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/constants/platform.js#L2-L3) y [ProductImageSection.jsx:153](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/components/Catalog/ProductDetail/ProductImageSection.jsx#L153)).
- **Diseño objetivo:** Consolidar una escala semántica de `z-index` (`10`..`100`), retirar `!important` innecesarios y purgar reglas CSS huérfanas que ya migraron a clases Tailwind.

---

### Bloque 5 — Hardening de Tooling, Deploy y Testing

#### H-CI-01: Riesgos en `scripts/deploy-gh-pages.js`
- **Evidencia:**
  1. [deploy-gh-pages.js:59-65](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/scripts/deploy-gh-pages.js#L59-L65): `gitAddInBatches` construye una línea de comando shell `git add "f1" "f2" ...` con `execSync`. En Windows (`cmd.exe`), lotes de 50 rutas largas de `public/images/` se acercan al límite de `8,191` caracteres y son sensibles a caracteres especiales. Debe usar `execFileSync('git', ['add', '--', ...batch])`.
  2. [deploy-gh-pages.js:11-17](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/scripts/deploy-gh-pages.js#L11-L17): `REQUIRED_BUILT_PATHS` no verifica `404.html`, `sitemap.xml`, `robots.txt`, `data/featured-products.json` ni `data/search-index.json`.
  3. El flujo `npm run deploy` no exige `npm test` ni `npm run lint` previos (puede publicar código roto si se corre directamente).
- **Diseño objetivo:** Agregar `test && lint` como gate de `deploy`, ampliar `REQUIRED_BUILT_PATHS` con los artefactos críticos (`404.html`, `sitemap.xml`, `data/featured-products.json`, `data/search-index.json`) y migrar `execSync` a `execFileSync` sin shell.

#### H-TEST-01: Cobertura faltante en flujos interactivos y motor completo
- **Brechas actuales (post `69` tests):**
  1. `compatibilityEngine.js` (`844` líneas): faltan tests de regresión sistemáticos para `validateRAM`, `validateStorage`, `validateCooling`, `validatePSU` y `getBuildSummary`.
  2. Contextos y hooks: `PCBuilderContext` (`selectComponent`, `removeComponent`, `loadConfiguration` malformado), `FilterContext`, `FilterResultsContext`, `useProductSearch` (sobre `search-index.json`), `usePriceHistory` y `useErrorHandler` (`unhandledrejection`).
  3. Componentes críticos: `ComboWhatsAppButton` (multi-RAM/multi-Storage), `ProductImageSection` (recuperación tras `onError` + galería vacía), `ProductDetailPage` (resolución por SKU vs ID y redirección canónica).

---

## 4. Roadmap Recomendado (Fases Siguientes)

| Fase | Prioridad | Ítems incluidos | Resultado esperado |
|---|---|---|---|
| **Fase H1 — Bugs & Runtime Safety** | **P0** | `H-RUN-01` (ComboWhatsApp multi-ítem), `H-RUN-02` (error state galería + `% 0`), `H-SEC-02` (`404.html` + `generate-404` en build), `H-SEC-03` (`openExternalUrl` absoluto) | Cero pérdidas de ítems en WhatsApp, galería resiliente y `404.html` consistente en todo build |
| **Fase H2 — Resiliencia UI, Scroll & A11y** | **P1** | `H-RUN-03` (`RouteErrorBoundary`), `H-RUN-04` (scroll-lock único, timer chat, `useCollapseOnScroll`, `PreloadResources`), `H-RUN-05` (`loadConfiguration` schema), `H-RUN-06` (a11y modales/lightbox) | Navegación recuperable ante fallos de ruta, cero conflictos de scroll y soporte teclado/lectores |
| **Fase H3 — Assets, CSP Estricta & Deploy** | **P1** | `H-DAT-01` (purga `25.2 MB` huérfanos + espacios en rutas + asset 8GB), `H-DAT-02` (unicidad `generateSKU` + existencia imágenes), `H-SEC-01` (CSP sin `'unsafe-inline'`), `H-CI-01` (`deploy-gh-pages` gates + `execFileSync`) | Repo/deploy ~25 MB más liviano, CSP estricta real y deploy blindado |
| **Fase H4 — Desacoplamiento Catálogo & Testing** | **P2** | `H-PERF-01` (lazy por categoría en `Catalog`/detalle), `H-PERF-02` (escala `z-index` + limpieza CSS), `H-SEO-01` (NBSP + sitemap unificado), `H-TEST-01` | Eliminación de `src/data/index.js` en Catálogo/Detalle y cobertura completa de flujos críticos |
