# Cerebro Proyecto Dusakawi — Visor de Base de Conocimiento

Capa visual de exploración de conocimiento para el segundo cerebro de Dusakawi
EPSI: combina las notas Markdown (Obsidian) con el grafo generado por
Graphify (`graph.json`) en un único "IDE de conocimiento" — explorador +
grafo interactivo + inspector de nodo + lector de Markdown + búsqueda global.

Este proyecto es **completamente independiente** de `Proyecto_Dusakawi` (la
app principal Next.js) y de la base de conocimiento en sí. **Nunca escribe**
sobre los archivos `.md`, la estructura de Obsidian ni el `graph.json` de
Graphify — solo los lee (`fs.readFile` / `fs.readdir`, sin ninguna escritura,
ver `src/knowledge/markdown-reader.ts` y `src/knowledge/graphify-reader.ts`).

## Requisitos

- Node.js 18.18 o superior.
- La carpeta de la base de conocimiento y el `graph.json` de Graphify ya
  generados (no los crea esta app).

## Instalación

```bash
npm install
```

## Configuración — rutas a la base de conocimiento

Copia `.env.local.example` a `.env.local` y ajusta las dos rutas si tu
disposición de carpetas es distinta a la asumida por defecto.

Por defecto (`next.config.ts`), esta app asume que vive como carpeta
**hermana** de `Proyecto_Dusakawi`:

```
C:\Proyecto\Visor_base_de conocimientos   <- este proyecto
C:\Proyecto\Proyecto_Dusakawi             <- proyecto principal, hermano
```

Y por lo tanto resuelve automáticamente:

```
KNOWLEDGE_BASE_PATH=C:\Proyecto\Proyecto_Dusakawi\Cerebro_Proyecto_Dusakawi\Proyecto_Dusakawi
GRAPHIFY_JSON_PATH=C:\Proyecto\Proyecto_Dusakawi\Cerebro_Proyecto_Dusakawi\graphify-out\graph.json
```

Si tu carpeta está en otro lugar, crea `.env.local` (mismo formato que el
`.env.local.example`) con las rutas reales — tiene prioridad sobre los
valores por defecto.

## Desarrollo

```bash
npm run dev
```

Abre http://localhost:4400.

## Build de producción

```bash
npm run build
npm run start
```

## Modo 3D — "cerebro digital"

Selector **2D | 3D** en la parte superior del grafo (`src/components/graph/graph-panel.tsx`).
El 3D es la experiencia inmersiva por defecto; el 2D queda disponible para
análisis rápido tipo mapa. **Ambos modos consumen exactamente el mismo
Knowledge Index** (mismas props, mismo `depth.ts`/`context-mode.ts`) — no hay
datos ni lógica de filtrado duplicados, solo dos motores de render distintos.

Motor: `react-force-graph-3d` + `three` (WebGL), sin reinventar un motor 3D
propio. Piezas nuevas:

```
src/graph/community-color.ts   Paleta por comunidad + mixHex/boostHex (mezcla de
                                color hacia el fondo para Modo Contexto — la librería
                                solo expone opacidad GLOBAL, no por nodo/enlace).
src/graph/emphasis-opacity.ts  Factor de atenuación compartido con el Canvas 2D.
src/graph/cluster-force.ts     Ancla 3D por comunidad (esfera de Fibonacci) + fuerza
                                d3-force-3d custom que agrupa nodos por comunidad.
src/components/graph/knowledge-graph-3d.tsx  Escena 3D: cámara orbital, física
                                perpetua y sutil, Bloom SELECTIVO (solo el nodo en
                                foco, no toda la pantalla), niebla, partículas
                                ambiente, Modo Contexto por color, doble clic → abre
                                documento, clic → selección + vuelo de cámara.
src/components/graph/graph-panel.tsx  Conmutador 2D/3D.
```

### Bug real encontrado y corregido durante la verificación

Llamar a `d3ReheatSimulation()` en cuanto la instancia de la librería existía
(antes de que corriera su primer "digest" interno de `graphData`, que es lo
que fija `state.layout`) hacía que el siguiente frame de animación intentara
`state.layout.tick()` con `state.layout` aún `undefined` → excepción no
capturada dentro del bucle de `requestAnimationFrame` → **el bucle moría para
siempre** (pantalla negra, sin física, sin respuesta de cámara, para el resto
de la sesión de esa instancia). Fix: registrar la fuerza de cluster de
inmediato (eso sí es seguro) pero posponer el reheat hasta el primer
`onEngineTick` real (que por construcción solo puede dispararse después de
que `state.layout` ya exista). También se encontró que `d3AlphaMin` y
`cooldownTime` son dos condiciones de parada INDEPENDIENTES — dejar cualquiera
activa congela la simulación; se pusieron `d3AlphaMin={0}` y
`cooldownTime={Infinity}` para lograr la deriva/flotación perpetua y sutil
que pide el diseño.

También se ajustó el gesto de doble clic: el clic simple ya mueve la cámara
(vuelo de foco), así que si ese vuelo arrancara de inmediato, el segundo clic
de un doble clic real podría terminar apuntando a donde el nodo YA NO está.
Se pospuso el vuelo de cámara hasta el final de la ventana de doble clic
(380ms) — si en ese lapso llega un segundo clic sobre el mismo nodo, el vuelo
se cancela y se abre el documento directamente, sin que la cámara se haya
movido a mitad de gesto.

### Fondo "cerebro digital" — degradado + retícula (no color plano)

Iteración de diseño tras feedback directo: un fondo de color plano — negro **o**
blanco — se sentía como un "vacío", sin importar el tono. La causa no era el
color sino la ausencia de textura/profundidad. Fix (`createBackgroundTexture`
en `knowledge-graph-3d.tsx`, asignado a `scene.background`, no solo a la prop
`backgroundColor` que solo fija el color de "clear" base): una textura
`THREE.CanvasTexture` con degradado radial azul/cian muy oscuro + una retícula
tenue tipo circuito impreso con pequeños "nodos" en algunas intersecciones —
inspirado directamente en la imagen de referencia que compartió el usuario
(estructura fría cian/azul + acentos cálidos naranja tipo "neurona").

Esto obligó a volver al fondo oscuro (`BG_HEX = "#050810"`), porque Bloom
(brillo selectivo del nodo en foco) solo funciona por umbral de luminosidad
sobre fondos oscuros — se había retirado durante la iteración de fondo blanco
porque ahí lavaba toda la escena; ahora vuelve (`UnrealBloomPass`,
`postProcessingComposer().addPass(...)`), junto con la niebla (`FogExp2`,
densidad re-tunada para el fondo oscuro) y las partículas ambiente
recoloreadas a azul/cian frío (antes slate neutro) para ser coherentes con la
paleta de la imagen de referencia.

## Verificado en esta sesión

Se corrió `npm run build` y `npm run start` (build de producción — el modo
desarrollo con React Strict Mode duplica el montaje inicial de forma que
puede enmascarar/duplicar el bug de carrera descrito arriba) contra los datos
reales del proyecto (30 documentos, 338 nodos, 422 relaciones, 23
comunidades). Con navegador headless (Chromium + SwiftShader, WebGL2
confirmado disponible) se probó de punta a punta, sin errores en consola ni
en la página:

- **2D**: selección de nodo en el grafo, apertura de documento desde el nodo
  raíz, navegación por wikilinks, búsqueda global (Ctrl/Cmd+K), filtro por
  capas, filtro/solo por comunidad, control de profundidad, minimapa y su
  rectángulo de viewport.
- **3D**: perspectiva y profundidad reales (esferas de distinto tamaño
  aparente según distancia), clusters espaciales por comunidad separados en
  el espacio, cámara orbital, vuelo animado de cámara al seleccionar un nodo,
  Bloom selectivo (solo el nodo en foco brilla, confirmado visualmente — el
  resto de la escena no se satura), control de profundidad 1/2/3/Todo
  (confirmado que oculta/muestra nodos sin reiniciar la física — al centrar
  la cámara tras cambiar de profundidad se ve el subconjunto correcto),
  conmutador 2D↔3D sin errores en ninguna dirección, apertura de documento
  vía selección (búsqueda → nodo → documento) y vía doble clic directo sobre
  el canvas (confirmado con clics reales de ~295ms de separación → reconocido
  como doble clic → documento abierto), física perpetua sin congelarse.

## Arquitectura (resumen)

```
src/
  knowledge/     Capa de dominio "Knowledge Index": lee Markdown + graph.json,
                 los normaliza y los combina (nunca la UI lee archivos directo).
  graph/         Lógica pura de grafo: layout de fuerza (d3-force, una sola vez
                 por dataset), profundidad (BFS), Modo Contexto (énfasis).
  store/         Estado compartido entre paneles (Zustand): selección de nodo/
                 documento, filtros, profundidad, Modo Contexto, búsqueda.
  components/
    layout/      AppShell (3 paneles redimensionables), TopBar, RightPanel.
    explorer/    Árbol de documentos por capa, filtro de capas, lista de comunidades.
    graph/       Canvas 2D custom (pan/zoom/click/hover), controles, leyenda, minimapa.
    inspector/   Panel de detalle de nodo + lista de relaciones (contiene/referencia).
    markdown/    Visor de Markdown con soporte de wikilinks [[...]] → navegación real.
    search/      Búsqueda global estilo cmdk (Ctrl/Cmd+K) sobre documentos/nodos/comunidades.
    workspace/   Orquestador que conecta todo lo anterior con /api/knowledge y /api/document.
  app/
    api/knowledge/         GET → payload liviano del índice completo (sin contenido Markdown).
    api/document/[slug]/   GET → contenido completo de un documento bajo demanda.
```

## Extensiones futuras previstas

El diseño deja espacio explícito para IA/RAG/búsqueda semántica: el
"Knowledge Index" (`src/knowledge/`) es la capa intermedia donde encajaría un
endpoint de embeddings/RAG sin tocar la UI, y `buildSearchIndex` (Fuse.js) se
puede sustituir o complementar con búsqueda vectorial sin cambiar los
componentes que la consumen.
#   v i s o r _ b a s e - _ c o n o c i m i e n t o  
 