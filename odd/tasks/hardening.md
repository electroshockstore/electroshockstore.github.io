# Hardening post T1–T7

Objetivo: implementar el hardening verificado (seguridad, resiliencia, red, integridad y payload) sin romper comportamiento.
Branch: `main` con árbol sucio preexistente. Sin commits por esa razón. Runner: `vitest run`.

## Specs

- **S1** — Pedido del usuario, verbatim: "hace todo".
- **S2** — `localStorage` nunca rompe el arranque de Home; `safeStorage` con try/catch en acceso, lectura y escritura.
- **S3** — SEO a prueba de nulos en `generateProductDescription` y `useProductSEO`.
- **S4** — Redirect SPA rechaza paths protocol-relative, normaliza control chars y no lanza.
- **S5** — Fallos de chunks no tumban la app: `WidgetErrorBoundary`, `lazyWithRetry` con guarda de 30 s, `unhandledrejection`.
- **S6** — `fetchWithRetry` no reintenta 4xx; `fetchWithCache` coalesce in-flight y limita la caché.
- **S7** — Moneda única `ARS` en analítica.
- **S8** — Integridad de catálogo por test y en build; `validateProduct` acepta `price: 0`.
- **S9** — `/` no descarga el catálogo: `featured-products.json` y `search-index.json` generados en build.
- **S10** — `_headers` con scopes correctos y CSP por `<meta>` sin romper GA4/fuentes/imágenes.
- **S11** — Links externos centralizados con allowlist y `noopener,noreferrer`.
- **S12** — Lint sin warnings, esquema único de slots y normalización compartida.

## Tasks

| ID | Specs | Estado | Evidencia |
| --- | --- | --- | --- |
| W1 | S2 | done | `utils/storage/safeStorage.js`; `flashSaleConfig` migrado; `useCatalogState`/`useRecentSearches` migrados; 8 tests |
| W2 | S3 | done | `seo.js` y `useSEO.js` blindados; 4 tests |
| W3 | S4 | done | guard en `index.html`; verificado en navegador con `/?//evil.com` |
| W4 | S5 | done | `WidgetErrorBoundary`, `utils/lazyWithRetry.js`, `unhandledrejection` en `useErrorHandler`; 5 tests |
| W5 | S6 | done | `NetworkError.retryable`; outer catch solo reintenta transitorios; in-flight + LRU + TTL; 9 tests |
| W6 | S7, S8 | done | `ARS` en 3 eventos; `validateProduct` con `price: 0`; `scripts/validate-catalog.js` en build; `catalogIntegrity.test.js` (5) |
| W7 | S9 | done | `scripts/generate-home-data.js`; hooks consumen `/data/*.json`; `/` carga 6 chunks y no el chunk de datos |
| W8 | S10, S11 | done | `_headers` reescrito; CSP meta con 0 violaciones; 6/6 `window.open` migrados; 5 tests |
| W9 | S12 | done | 0 warnings de lint; `pcBuilderSlots.js`; `normalizeText.js` compartido; `pcBuilderConstants.js` (muerto) eliminado |

## Log

- **L1** — Pedido original, verbatim: "hace todo".
- **L2** — Baseline: 33 tests, 0 errores de lint (4 warnings), build OK.
- **L3** — Fuera de alcance por decisión técnica: reescribir `PriceChart` sin recharts y migrar a `LazyMotion`. El primero es una feature de producto con riesgo visual; el segundo no es seguro con `domAnimation` porque `BottomSheet` y `CategoryModal` usan `useDragControls` (requiere `domMax`, que anula casi todo el ahorro).
- **L4** — Corrección al documento: el throw del redirect SPA no impide montar React (un error en un `<script>` clásico no frena los scripts posteriores). El impacto real es excepción en consola y URL sin restaurar, no pantalla en blanco. Igual se blindó.
- **L5** — Integridad: se detectó el SKU duplicado `AiMERICAN-DDR4-16GB`. El id 431 (Aimerican DDR4 **8GB**) lo tenía copiado del id 427 (16GB), junto con `specifications.capacidadTotal: "16 GB"`. Se corrigió a `AiMERICAN-DDR4-8GB` y `"8 GB"`. La imagen sigue siendo la de 16GB porque no existe asset de 8GB.
- **L6** — `public/_headers` es inerte en GitHub Pages; se corrigió igual para una eventual migración a CDN. `Permissions-Policy` y `X-Frame-Options` tampoco aplican en GH Pages.
- **L7** — CSP: además de `googletagmanager`, `google-analytics` y `analytics.google.com`, GA4 pega a `www.google.com` y `www.google.com.ar`; se agregaron. Violaciones finales: 0.
- **L8** — Verificación en navegador: `/` = 6 chunks JS, sin `index-D1LFD9QG.js` (datos), solo `featured-products.json`; catálogo 16 productos; detalle con histórico; `/armatupc` 8 slots y 12 CPUs; búsqueda con `search-index`; `/?//evil.com` renderiza sin errores.
- **L9** — Verificación final: 69 tests, 0 problemas de lint, build OK.
- **L10** — Pendiente por decisión del usuario: commits (árbol con trabajo previo ajeno) y revisión del cambio de datos en `memorias.json`.
