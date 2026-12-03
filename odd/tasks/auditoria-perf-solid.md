# Auditoría de rendimiento y SOLID

Objetivo: implementar el plan de auditoría verificado (build, bundle, watts, CSS/GPU, repositorio lazy) sin romper comportamiento.
Branch: `main` (árbol con cambios preexistentes sin commitear: 347 archivos, −27.362 líneas de comentarios).
Delivery: sin commits por el árbol sucio; decisión del usuario. Test runner: `vitest run`.

## Specs

- **S1** — Pedido del usuario, verbatim: "me agrada hace todo". Implementar el plan completo en el orden propuesto: build hygiene (P0-2/P0-3), correctitud de watts, fuentes + GPU/willChange, CSS, PriceChart diferido, repositorio lazy (P0-1).
- **S2** — `vite build` no debe emitir `Circular chunk`. `react-router`, `lucide-react`, `framer-motion`, `recharts` y `react-toastify` no deben caer en `react-core`.
- **S3** — `react-toastify` se elimina de `package.json`, `src/main.jsx` y `vite.config.js`. No hay ningún `toast()` en `src/`.
- **S4** — Un único módulo de formateo de precios con una única instancia de `Intl.NumberFormat('es-AR')`; salida idéntica a la actual.
- **S5** — Una única fuente de verdad para el consumo eléctrico: `PCBuilderContext` y `calculateTotalPowerConsumption()` devuelven el mismo número y comparten umbrales de PSU.
- **S6** — Google Fonts sin familias duplicadas ni pesos muertos.
- **S7** — El reveal por scroll no deja `willChange`/`translateZ`/`backfaceVisibility` permanentes.
- **S8** — `PriceChart` y `price-history.json` se difieren hasta que el gráfico entra en viewport.
- **S9** — El catálogo no se carga en el arranque de `/`: metadatos de categorías separados y carga bajo demanda.

Checks obligatorios por tarea: `npm test`, `npm run lint`, `npm run build`.

## Tasks

| ID | Specs | Ruta | Estado | Evidencia |
| --- | --- | --- | --- | --- |
| T1 | S2, S3 | inline | done | `react-core` 221.98→145.51 kB; `vendor` 233.75→19.99 kB; sin `Circular chunk`; `react-toastify` fuera de deps/CSS/entry; 22/22 tests |
| T2 | S4 | inline (characterization test) | done | `formatPrice.js` único con `Intl` singleton; `priceFormatter.js` eliminado; `PriceDisplay` ya no instancia `Intl` por tarjeta; 26/26 (+4 tests) |
| T3 | S5 | inline (tests primero) | done | `utils/compatibility/{utils,powerCalculator}.js`; motor y contexto comparten `getPsuRequirements`; 33/33 (+7 tests, incluye invariante motor↔calculadora) |
| T4 | S6 | inline | done | 8→6 familias: fuera `JetBrains Mono` y `Archivo Black`; `mono` remapeado a `Roboto Mono` |
| T5 | S7 | inline | done | `useMotionReveal` sin `style` permanente; único consumidor es `MotionReveal` |
| T6 | S8 | inline | done | `ui/InViewMount.jsx` envuelve `PriceChart` en ambas variantes (página y modal); verificado en navegador: "Histórico de Precios" monta al entrar en viewport |
| T7 | S9 | inline | done (con follow-up) | catálogo fuera del grafo estático; `/` ya no pide chunks de categoría; ver follow-up de Home |

## Log

- **L1** — Pedido original del usuario, verbatim: "me agrada hace todo".
- **L2** — Baseline: `npm test` → 22/22; `npm run lint` → 0 errores, 4 warnings preexistentes.
- **L3** — Árbol con 347 archivos modificados (−27.362 líneas, pelado de comentarios) y `.playwright-mcp/*` borrados. Sin commits para no mezclar trabajo ajeno.
- **L4** — Decisión: el split manual de `src/data/categories/**` y `src/components/PCBuilder/**` se elimina. Rollup preloadaba esos chunks en `/` por el `manualChunks` de app; el split de 14 JSONs que siempre se importan juntos no aportaba. Quedan chunks manuales solo para `node_modules`.
- **L5** — Decisión: `recharts` no lleva chunk manual. Cualquier asignación manual de su árbol produce `Circular chunk`; dejándolo a Rollup cae dentro del chunk lazy de `PriceChart` (376.9 kB, solo al abrir el gráfico).
- **L6** — Decisión: no se difirió la carga de Google Fonts del hero (`media="print" onload`). Provocaría reflow visible en la landing, peor que el request. Se atacó el peso muerto: familias duplicadas/fallback.
- **L7** — Decisión: Home sigue necesitando el catálogo para flash sale y mayorista. Ambas se pasaron a import dinámico (fuera del critical path), pero el chunk de datos se descarga después del paint. Follow-up recomendado: artefacto `featured-products.json` con la unión de IDs de `flashSaleConfig` + `mayoristaConfig` para que `/` no baje el catálogo completo.
- **L8** — Verificación en navegador (preview 4173): `/` carga 7 chunks JS y **ningún** `category-*`; `/categoria/teclados` 16 productos; detalle abre PriceChart con histórico; `/armatupc` muestra 8 slots y carga 12 CPUs. Cero errores de consola.
- **L9** — Verificación final: `npm test` 33/33, `npm run lint` 0 errores (4 warnings preexistentes), `npm run build` OK sin ciclos.
- **L10** — Pendiente por decisión del usuario: commits. El árbol tiene trabajo previo ajeno; se recomienda separar y luego commitear este cambio como `perf(build): ...` / `refactor(domain): ...`.
