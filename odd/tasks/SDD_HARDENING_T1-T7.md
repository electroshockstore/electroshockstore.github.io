# SDD — Hardening Técnico Post T1–T7 (Seguridad, Resiliencia, Red y Arquitectura)

**Proyecto:** `electroshockstore.github.io` (`electroshock-catalogo`)  
**Alcance:** Auditoría de hardening sobre el estado posterior a T1–T7 (solo diagnóstico y diseño; sin modificaciones en el código fuente).  
**Fecha:** 2026-12-03  

---

## 1. Línea Base Post T1–T7 (Verificada)

| Verificación | Estado actual medido | Observación |
|---|---|---|
| `npm test` | **6 archivos / 33 tests pasaron** | Cobertura concentrada en `packPricing`, `powerCalculator`, `priceFormat`, `productFilter`, `compatibility` |
| `npm run lint` | **0 errores, 4 warnings** | `react-hooks/exhaustive-deps` en `useAnalytics.js`, `useScrollToTop.js` (×2), `useVisualViewport.js` |
| `npm run build` | **OK (`2,810` módulos, 0 ciclos)** | Aviso `> 250 kB` por `PriceChart` (`376.90 kB`); sitemap `207` URLs (`190` productos) |

### Distribución real de `dist/assets/` post-T7

| Artefacto | Tamaño | Carga en `/` | Nota |
|---|---:|---|---|
| `PriceChart-Bl_JArtL.js` | `376.90 kB` | Lazy (`InViewMount`) | Recharts + d3 + victory-vendor; supera límite de `250 kB` |
| `index-CyJbNGx4.css` | `226.26 kB` | Eager | CSS global (`30` `!important`, `z-index` hasta `99999`) |
| `index-F78myjYi.js` | `201.72 kB` | Eager (entry) | App shell + Home + contextos raíz |
| `index-DrBS3BVf.js` | `191.85 kB` | Post-paint en `/` | Chunk de [src/data/index.js](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/data/index.js) disparado por FlashSale/Mayorista/Search |
| `react-core-DkbdJSz_.js` | `145.51 kB` | Modulepreload | React + ReactDOM + Scheduler |
| `framer-motion-B1c7yI-E.js` | `129.22 kB` | Modulepreload | `motion` completo importado en `13` archivos |
| `PCBuilder-Ckh6oLgg.js` | `55.93 kB` | Lazy (`/armatupc`) | — |
| `Catalog-sXV2vX-g.js` | `48.47 kB` | Lazy (`/categoria/*`) | — |

---

## 2. Arquitectura de Hardening Propuesta

```mermaid
flowchart TD
    Entry["index.html (SPA Guard + Meta CSP)"] --> Root["App Root (RouteErrorBoundary + UnhandledRejection Recovery)"]
    Root --> Pages["Lazy Routes + Retryable Dynamic Imports"]
    Pages --> Detail["ProductDetailPage"]
    Detail --> WidgetEB["WidgetErrorBoundary (Silent Fallback)"]
    WidgetEB --> Chart["InViewMount + PriceChart"]
    Pages --> Net["fetchWithRetry (4xx No-Retry + In-Flight Coalescing + LRU Cache)"]
    Pages --> SafeStorage["safeStorage Adapter (Try/Catch SSR & Private Mode)"]
    Pages --> SafeNav["openExternalUrl (noopener,noreferrer) + Schema Validators"]
```

---

## 3. Hallazgos de Hardening Priorizados

### H1 — Seguridad de Navegación, Headers HTTP y Redirect SPA (P0)

#### H1.1 `window.open(..., '_blank')` sin `noopener,noreferrer`
- **Evidencia:** Los `6` usos de `window.open` en el proyecto omiten el tercer parámetro de aislamiento de ventana, dejando expuesto `window.opener` en navegadores/webviews legacy y duplicando el teléfono de contacto:
  - [StickyCTA.jsx](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/components/Catalog/ProductDetail/StickyCTA.jsx#L44-L47)
  - [FlashSaleWhatsAppButton.jsx](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/components/Home/FlashSale/FlashSaleWhatsAppButton.jsx#L70)
  - [ComboWhatsAppButton.jsx](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/components/PCBuilder/ManualMode/Sidebar/ComboWhatsAppButton.jsx#L12)
  - [ExpandedMenu.jsx](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/components/ui/FloatingChatButton/ExpandedMenu.jsx#L12)
  - [ShareButton.jsx](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/components/ui/ShareButton.jsx#L286)
  - [WhatsAppButton.jsx](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/components/ui/WhatsAppButton.jsx#L31)
- **Diseño:** Centralizar `WHATSAPP_PHONE` y crear `openExternalUrl(url)` (`window.open(url, '_blank', 'noopener,noreferrer')` con anulación explícita `if (win) win.opener = null` y validación de protocolo `https:`/`mailto:`/`tel:`).

#### H1.2 Política de caché peligrosa y headers faltantes en `public/_headers`
- **Evidencia:** En [public/_headers](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/public/_headers#L3-L15):
  1. La regla global `/*` fija `Cache-Control: public, max-age=31536000, immutable`. Aunque `/*.html` la sobreescribe, rutas dinámicas o de control como `/sw.js`, `/data/price-history.json` y `/site.webmanifest` quedarían cacheadas **1 año inmutable** si se sirve detrás de un CDN que procese `_headers`.
  2. Incluye `X-XSS-Protection: 1; mode=block` (deprecado) y carece de `Content-Security-Policy` y `Permissions-Policy`. Además, GitHub Pages ignora `_headers`.
- **Diseño:**
  - Mover `Cache-Control: public, max-age=31536000, immutable` exclusivamente a `/assets/*` y `/images/*` (con hashing o versionado), usar `no-cache, must-revalidate` en `/sw.js` y `max-age=300` en `/data/*.json`.
  - Definir `Content-Security-Policy` (y `<meta http-equiv="Content-Security-Policy">` compatible con GA4, Google Fonts y JSON-LD si se mantiene en GitHub Pages) y `Permissions-Policy: camera=(), microphone=(), geolocation=()`.

#### H1.3 Sanitización del redirect SPA en `index.html` y `generate-404.js`
- **Evidencia:** En [index.html](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/index.html#L81-L92), `window.history.replaceState(null, null, l.pathname.slice(0, -1) + decoded + l.hash)` no valida que el path decodificado sea relativo al mismo origen ni captura errores. Un query manipulado `/?//evil.com` genera una URL protocol-relative y dispara `DOMException: SecurityError` antes de montar React.
- **Diseño:** Validar que la ruta resultante comience con un único `/` (no `//`), normalizar caracteres de control y envolver `replaceState` en `try/catch` con fallback a `'/'`. Aplicar la misma regla en [generate-404.js](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/scripts/generate-404.js).

---

### H2 — Resiliencia en Runtime, Fallos de Chunks y Defensas Nulas (P0)

#### H2.1 Error Boundaries granulares y recuperación de `ChunkLoadError` tras deploy
- **Evidencia:**
  - Solo existe un [ErrorBoundary](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/App.jsx#L105) en raíz. En [ProductDetail/index.jsx](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/components/Catalog/ProductDetail/index.jsx#L64-L68), `<Suspense><InViewMount><PriceChart /></InViewMount></Suspense>` no tiene boundary local: si falla `PriceChart-*.js` (`376.90 kB`) o `recharts`, cae toda la ficha del producto y la app entera.
  - [useErrorHandler.js](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/hooks/useErrorHandler.js#L38-L62) intercepta `error` en fase capture para `<script>`/`<link>`, pero **no escucha `unhandledrejection`**, que es como fallan los `import()` dinámicos cuando cambian los hashes de Vite en un nuevo deploy.
- **Diseño:**
  1. `WidgetErrorBoundary` alrededor de `PriceChart` (fallback nulo o mensaje discreto de reintento sin afectar la ficha).
  2. Helper `lazyWithRetry(importer)` para rutas (`Catalog`, `ProductDetailPage`, `PCBuilder`, `PuntosRetiro`) que reintente `1` vez con backoff y, ante fallo persistente de chunk, haga `window.location.reload()` protegido por una marca temporal en `sessionStorage` (`chunk_reload_at`, máx. 1 recarga cada 30 s) para evitar bucles infinitos.
  3. Suscripción en `useErrorHandler` a `unhandledrejection` filtrando `ChunkLoadError` / `Failed to fetch dynamically imported module`.

#### H2.2 `localStorage.getItem` sin `try/catch` en `flashSaleConfig.js`
- **Evidencia:** En [flashSaleConfig.js](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/data/flashSaleConfig.js#L8), `localStorage.getItem(STORAGE_KEY)` se ejecuta en top-level al importar el módulo **sin `try/catch`** (a diferencia de `setItem` en línea `21`, que sí está protegido). En modo privado estricto, iframes con almacenamiento bloqueado o SSR/tests sin `localStorage` habilitado, lanza `SecurityError` y rompe la carga de Home.
- **Diseño:** Crear `src/utils/storage/safeStorage.js` (`getItem`, `setItem`, `removeItem` encapsulados en `try/catch`) y adoptarlo en `flashSaleConfig.js`, [useCatalogState.js](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/hooks/useCatalogState.js) y [useRecentSearches.js](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/hooks/useRecentSearches.js).

#### H2.3 Null-safety en SEO y validación de esquema en `PCBuilderContext`
- **Evidencia:**
  - [seo.js](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/utils/seo.js#L228): `product.price.toLocaleString('es-AR')` sin guardia si `price` es `null`/`undefined`.
  - [useSEO.js](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/hooks/useSEO.js#L95): `product.brand.toLowerCase()` y `product.category.toLowerCase()` sin `?.`.
  - [PCBuilderContext.jsx](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/context/PCBuilderContext.jsx#L152-L156): `loadConfiguration(config)` acepta cualquier objeto sin validar estructura (`ram` o `storage` no-array rompen `ram.length`/`storage.forEach`).
- **Diseño:** Sanitizar/validar forma en `loadConfiguration` con una función `normalizeBuildConfig(config)` y blindar accesos en `seo.js` / `useSEO.js` usando `formatPriceNumber` / optional chaining.

---

### H3 — Hardening de Red, Caché e Integridad de Datos (P1)

#### H3.1 Bug de reintentos en errores HTTP 4xx dentro de `fetchWithRetry.js`
- **Evidencia:** En [fetchWithRetry.js](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/utils/api/fetchWithRetry.js#L31-L88), cuando `response.ok` es `false` y el status **no** está en `retryOn` (ej. `404` o `400`), el bloque interno lanza `throw new NetworkError(...)` (línea `47`). Sin embargo, el `catch` externo (línea `77`) evalúa `if (error instanceof NetworkError || error instanceof TimeoutError)` y **reintenta igualmente** hasta agotar `retries`.
- **Diseño:** Agregar propiedad `retryable` en `NetworkError` (o `HttpStatusError`) para que el loop solo reintente errores transitorios (`retryable === true`, `TimeoutError` o fallos de red nativos `TypeError`), abortando inmediatamente en `400/401/403/404`.

#### H3.2 Concurrencia y límites de `fetchWithCache`
- **Evidencia:** En [fetchWithRetry.js](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/utils/api/fetchWithRetry.js#L116-L143):
  - No existe coalescing de peticiones *in-flight*: llamadas concurrentes a `/data/price-history.json` antes de resolver la primera disparan múltiples `fetch`.
  - `cache = new Map()` no tiene límite de entradas ni purga de expiradas.
  - `JSON.stringify(options)` ignora `Headers` / `AbortSignal`.
- **Diseño:** Incorporar `inFlight = new Map()`, tope LRU (`MAX_CACHE_ENTRIES = 50`) y clave determinista basada en `url` + método + headers serializados explícitamente.

#### H3.3 Moneda inconsistente en GA4 (`COP` vs `ARS`) y validación de catálogo en build
- **Evidencia:** [analytics.js](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/utils/analytics.js#L69) envía `currency: 'COP'` en `view_item`, contradiciendo `priceCurrency: 'ARS'` en [seo.js](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/utils/seo.js#L111) y el mercado de la tienda (Buenos Aires, AR). Además, [productValidator.js](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/utils/validators/productValidator.js) no está integrado en `test` ni `build`.
- **Diseño:** Unificar moneda `'ARS'` y añadir un test/check de integridad del catálogo que verifique: `14` JSONs válidos con `validateProducts`, `id` y SKUs sin colisiones, y existencia real de todos los IDs referenciados en `flashSaleConfig.js` y `mayoristaConfig.js`.

---

### H4 — Hardening de Performance Restante, Lint y SOLID (P1/P2)

#### H4.1 Eliminar el chunk `index-DrBS3BVf.js` (`191.85 kB`) de Home y Search
- **Diagnóstico:** Aunque Home ya no bloquea el primer paint con categorías, `useFlashSaleProducts`, `useMayoristaProducts` y `useProductSearch` siguen haciendo `import('../data')`, bajando los `14` JSONs completos + compatibilidad (`191.85 kB`) apenas monta Home o al teclear 2 caracteres.
- **Diseño:**
  - Script `prebuild` que genere:
    1. `featured-products.json` con los productos exactos de `flashSaleConfig` + `mayoristaConfig` (para Home).
    2. `search-index.json` mínimo (`id, name, brand, model, sku, category, price, images[0]`) sin `specifications` ni `compatibility`.
  - En `Catalog`, usar `loadCategory(slug)` en `FilterResultsContext` en vez de importar estáticamente los `14` JSONs.

#### H4.2 Reducir `PriceChart` (`376.90 kB`), `framer-motion` (`129.22 kB`) y `index.css` (`226.26 kB`)
- **Diagnóstico:**
  - `PriceChart` pesa `376.90 kB` solo para renderizar un `AreaChart` simple. Reemplazarlo por un componente SVG responsivo propio (o uPlot/chart minimalista) eliminaría ~`350 kB` de JS en la ficha de producto y eliminaría la única advertencia de `vite build`.
  - `framer-motion` (`129.22 kB`) se precarga en `/` por importar `motion` completo en `13` archivos: migrar a `LazyMotion` (`domAnimation` + `m`) recorta el runtime de animaciones.
  - `src/styles/index.css` (`226.26 kB` compilado) mantiene `30` `!important` y `z-index` de hasta `99999` (más `2147483647` inline en [ProductDetail/index.jsx](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/components/Catalog/ProductDetail/index.jsx#L90-L95)): definir una escala única de capas (`--z-header`, `--z-modal`, `--z-floating`, `--z-toast`) y purgar reglas CSS huérfanas.

#### H4.3 Limpiar los 4 warnings de `exhaustive-deps` y deuda SOLID residual
- **Hooks con warnings actuales:**
  - [useAnalytics.js](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/hooks/useAnalytics.js#L20): usar `latestProductRef` para leer el producto actualizado o depender de los campos trackeados sin warning.
  - [useScrollToTop.js](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/hooks/useScrollToTop.js#L27): usar dependencia explícita (`[dependency, behavior, enabled]`) y evitar duplicar scroll con [useSEO.js](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/hooks/useSEO.js#L76-L81) y [ProductDetailPage.jsx](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/pages/ProductDetailPage.jsx#L20-L27).
  - [useVisualViewport.js](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/hooks/useVisualViewport.js#L49): pasar un `triggerKey` primitivo/serializado en lugar de `...dependencies`.
- **SOLID residual:**
  - Unificar `PC_BUILDER_SLOTS` en un único esquema compartido (hoy `PCBuilderContext` duplica `keyMap` en `selectComponent` y `removeComponent`, `pcBuilderConstants.js` lista `6` categorías y `ManualMode/index.jsx` hardcodea `8`).
  - Unificar `normalize()` de [useProductSearch.js](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/hooks/useProductSearch.js#L4-L10) con `normalizeText()` de [productFilter.js](file:///c:/Users/main_root/Downloads/electroshockstore.github.io/src/utils/productFilter.js#L4-L10).

---

### H5 — Plan de Testing de Hardening (Cierre de Riesgo)

| Suite nueva propuesta | Casos críticos a cubrir |
|---|---|
| `fetchWithRetry.test.js` | No reintentar `404`/`400`; reintentar `503`/timeout; coalescing in-flight y expiración TTL en `fetchWithCache` |
| `safeStorage.test.js` & `flashSaleConfig.test.js` | Fallo de `localStorage.getItem`/`setItem` (`SecurityError`), fecha inválida/corrupta |
| `PCBuilderContext.test.jsx` | `selectComponent`/`removeComponent` con categorías múltiples y simples; `loadConfiguration` con payloads corruptos/parciales |
| `useProductSearch.test.js` & `FilterContext.test.jsx` | Búsqueda sin acentos, ranking por relevancia, transición `/categoria/:slug` y aislamiento de renders |
| `seo.test.js` | `generateProductDescription` y `useProductSEO` con `price: null`, `brand: undefined` |
| `catalogIntegrity.test.js` | Validación de los `14` JSONs (`190` productos), unicidad de `id` y SKU, y existencia de IDs en `flashSaleConfig`/`mayoristaConfig` |

---

## 4. Roadmap de Ejecución Sugerido

1. **Bloque A — Seguridad & Crash Prevention (P0):** `openExternalUrl` (`noopener,noreferrer`), `safeStorage` (arreglar `flashSaleConfig.js`), sanitización del redirect SPA, `WidgetErrorBoundary` + `lazyWithRetry`, null-safety en `seo.js`/`useSEO.js`/`PCBuilderContext.loadConfiguration`, y corrección de `_headers` + CSP.
2. **Bloque B — Red, Integridad y Hooks (P1):** Fix de no-reintento 4xx + in-flight coalescing en `fetchWithRetry.js`, fix `currency: 'ARS'` en `analytics.js`, resolver los `4` warnings de `exhaustive-deps` (dejar lint `--max-warnings=0`), y suite de tests H5.
3. **Bloque C — Payload & Bundle Final (P1/P2):** `featured-products.json` + `search-index.json` + carga por categoría en `Catalog`, reemplazo/adelgazamiento de `PriceChart` (`376.90 kB`), `LazyMotion` y limpieza de `index.css`.
