# Perf — Reducción de payload (2026-12-03)

Objetivo: bajar el peso real transferido por ruta medido con Playwright (contexto nuevo por ruta = cache fría),
no por intuición ni por el tamaño en crudo de los chunks.

## Mediciones (preview local, sin gzip — comparable antes/después)

| Ruta | Antes | Después | Variación |
|---|---|---|---|
| Home `/` | 801 kB | 422 kB | **−379 kB (−47%)** |
| Catálogo `/categoria/almacenamiento` | 824 kB | 593 kB | **−231 kB (−28%)** |
| Detalle `/categoria/almacenamiento/<sku>` | 1138 kB | 650 kB | **−488 kB (−43%)** |

## Estado en producción (cache deshabilitada vía CDP, gzip activo)

| Ruta | Total | JS | CSS | Imágenes | Errores |
|---|---|---|---|---|---|
| Home | 442 kB | 165 kB | 35 kB | 240 kB | 0 |
| Catálogo | 586 kB | 221 kB | 35 kB | 315 kB | 0 |
| Detalle | 671 kB | 225 kB | 35 kB | 326 kB | 0 |

## Qué se corrigió

1. **`herologo.png` → `herologo.webp`** (223 → 30 kB). Era el 52% del payload del Home.
2. **`megaphone_tiny.webp` eliminado** (155 kB). Estaba en `criticalImages` de `PreloadResources` con
   `fetchPriority: high`, mide 6720×4480 y **no se renderiza en ningún lado**. Peso muerto en cada visita.
3. **Imágenes al tamaño realmente renderizado** (medido con `getBoundingClientRect`, no estimado):
   - `transfer_tiny.webp` 4096² 411 kB → 640 px 18 kB
   - `cash_tiny.webp` 2048² 118 kB → 640 px 23 kB
   - `puntos_retiro.webp` 1024² 179 kB → 800 px 100 kB
   - `arma_tu_pc.webp` 1500×900 105 kB → 960 px 53 kB
   - `map_location.webp` 1332×602 109 kB → 480 px 16 kB
4. **Variantes `_card.webp` para el catálogo** (`scripts/generate-card-thumbnails.js`): 182 variantes a 640 px
   para la primera imagen de cada producto (6.9 MB → 3.5 MB). `ProductImage` intenta `_card` y cae al original
   si falta, así que un producto nuevo sin script no rompe nada. De paso, `ProductImage` dejó de mutar
   `e.target.style` en `onError`.

## Qué se descartó y por qué

- **Split de `src/data/index.js` por categoría (H-PERF-01 del informe).** El informe hablaba de 191.85 kB, pero
  eso es el tamaño *en crudo*: medido, el chunk son **40 kB gzip** y es el 20% del catálogo. Requiere volver
  asíncrono el contexto de filtros, romper la búsqueda global salvo que se carguen todas las categorías, y
  `SidebarFilters` ya necesita el set completo. Riesgo alto, gane moderado: mala relación.
- **Reescribir `PriceChart` sin recharts.** 100 kB gzip en el detalle, pero recharts sostiene tooltip, ejes,
  responsive y gradient. Es un rewrite con riesgo real de regresión visual en la página de conversión.
- **CSP estricta y fuentes.** Ninguna de las dos es medible sin QA visual; quedan para una fase con verificación
  de diseño.

## Limpieza de imágenes huérfanas (2026-12-03)

`scripts/find-orphan-images.js` detecta imágenes de `public/` sin referencias con dos pruebas:
el nombre no aparece en ningún archivo de texto del repo (incluye variantes con `%20`) y tampoco
aparece en el build compilado de `dist/`. Se conserva ante cualquier duda.

Se eliminaron **24 archivos (4.21 MB)**: `images/flash.png` (1.86 MB), las grillas grandes
`category_grid/{refrigeracion,procesador}_grid_tiny.webp` (1.23 MB, sólo existía la versión
`thumbs/`), `hero/{location,stop,atenttion,methods}_tiny.webp`, y los `category_filter/*_mayor.*`
del diseño viejo. `optimize-all.js` ahora filtra sus entradas por existencia.

Verificado tras el borrado: 8 rutas (Home, búsqueda, 2 categorías, detalle, `/producto/:id`,
`/armatupc`, `/puntos-de-retiro`) con **0 errores HTTP de imagen y 0 `<img>` rotas**.

Pendiente de decisión: quedan **332 fotos de producto sin referencias (19.85 MB)** en
`images/<categoria>/`. No son assets de diseño: son ángulos extra de productos que el catálogo
actual no lista. Se conservan hasta confirmación.

## Riesgo remanente
- Las imágenes redimensionadas se ven a 1.5x–2x en pantallas retina; se eligió el ancho a partir del tamaño
  renderizado medido, pero conviene una pasada visual en mobile y en `PuntosRetiro`/`PCBuilder`.
- `npm run optimize:cards` es manual. Un producto nuevo agregado sin correrlo usa la imagen completa
  (correcto, pero más lento) hasta la próxima corrida.
