# xSketch

**Importa diseños de Elyx a Sketch como capas nativas y editables.**

xSketch es un plugin **open source para Sketch en macOS**. Lee una carpeta o repositorio de [Elyx Design](https://elyx.design) (`elyx.json` y archivos `.elyx`), muestra en un panel dentro de Sketch las pantallas, bloques y componentes del proyecto, y recrea lo que elijas como **Frames, Stacks, textos, formas, imágenes, SVG, Color Variables y Symbols** que puedes seguir editando en Sketch.

> Estado: **documentación inicial**. Todavía no hay código ni una versión instalable. El plan de construcción está en [docs/IMPLEMENTATION.md](./docs/IMPLEMENTATION.md).

## Qué hace

1. Eliges la carpeta del proyecto Elyx desde Sketch.
2. xSketch detecta `elyx.json` (también en workspaces anidados) y el CLI local `elyx`.
3. Un panel dentro de Sketch lista los archivos y sus elementos visuales, con búsqueda, filtros y miniaturas opcionales.
4. Seleccionas qué importar y, si el proyecto los define, el contexto (`appearance`, `lang` u otros ejes).
5. xSketch recrea la selección como capas nativas de Sketch, en la página actual, en una página nueva o en una página por archivo.
6. Al terminar, un resumen muestra lo importado, los Symbols y Swatches creados, los code components que entraron como imagen y las advertencias (por ejemplo, fuentes que faltan).

## Qué importa

| Desde Elyx | En Sketch |
|---|---|
| Frames y contenedores anidados | `Group.Frame` y `Group.Graphic` |
| Stacks (`layout`) | `stackLayout` nativo: dirección, alineación, gap, padding y tamaño |
| Rectángulos, óvalos y trazados | `ShapePath`, con radios de esquina |
| Texto | `Text` editable: familia, peso, tamaño, interlineado, tracking, alineación y color |
| Imágenes | Capas `Image` |
| Iconos y assets SVG | Capas vectoriales con la importación nativa de SVG |
| Fills sólidos y degradados, bordes, sombras, opacidad y blur | Estilos nativos de capa |
| Tokens (`elyx tokens`) | Color Variables (`Swatches`) y estilos compartidos cuando aplica |
| Componentes, instancias y variantes | `SymbolMaster` y `SymbolInstance` con overrides, o capas resueltas si prefieres desvincular |
| Code components (React `.tsx`) | Imagen renderizada dentro de un Frame etiquetado, con la ruta del `.tsx` y sus props en los metadatos |

Los code components no tienen capas vectoriales internas en el árbol de Elyx. Por eso entran como imagen, no como vectores editables.

## Requisitos

- **macOS** con **Sketch 2025.2 o posterior**. Esa versión expone `stackLayout` en la API de plugins; Frames y Graphics llegaron en 2025.1. **[pendiente D-05]** versión mínima de macOS y soporte de Mac Intel.
- **Elyx CLI** (`@elyx-design/cli`) instalado en el mismo Mac. El paquete de npm pide Node.js 24 o posterior. También puede instalarse desde la app de Elyx.
- Un proyecto de Elyx con `elyx.json` y archivos `.elyx`.

xSketch no incluye el CLI de Elyx y no envía tus diseños a ningún servidor: lee la carpeta local y llama al CLI local.

## Inicio rápido

Cuando exista la primera versión instalable, el flujo previsto es este. Hoy es solo la especificación.

1. Instala el CLI: `npm install --global @elyx-design/cli` (o desde la app de Elyx). Comprueba con `elyx -V`.
2. Descarga `xSketch.sketchplugin` desde GitHub Releases **[pendiente: todavía no hay releases]**.
3. Abre el `.sketchplugin` para instalarlo en Sketch.
4. En Sketch, abre **Plugins → xSketch** y elige la carpeta de tu proyecto Elyx.
5. Marca las pantallas o componentes, elige contexto, destino y modo, e importa.

La guía de instalación se completa en la serie de empaquetado. Ver [docs/IMPLEMENTATION.md](./docs/IMPLEMENTATION.md).

## Estructura del repositorio

```
xSketch/
├─ README.md              Este archivo
├─ AGENTS.md              Reglas para personas y agentes que escriben código
└─ docs/
   ├─ xsketch-brief.md    Brief maestro y fuente de verdad del producto
   ├─ PRD.md              Requisitos de producto
   ├─ TRD.md              Requisitos técnicos y arquitectura
   ├─ UX-UI.md            Panel, estados e interacciones
   ├─ FLOWS.md            Flujos de uso paso a paso
   └─ IMPLEMENTATION.md   Plan por series de versiones hasta 1.0.0
```

| Documento | Para qué sirve |
|---|---|
| [docs/xsketch-brief.md](./docs/xsketch-brief.md) | Visión, alcance de la v1 y decisiones |
| [docs/PRD.md](./docs/PRD.md) | Requisitos funcionales y no funcionales |
| [docs/TRD.md](./docs/TRD.md) | CLI de Elyx, API de Sketch, modelo intermedio y empaquetado |
| [docs/UX-UI.md](./docs/UX-UI.md) | Pantallas del panel y estados |
| [docs/FLOWS.md](./docs/FLOWS.md) | Recorridos y casos límite |
| [docs/IMPLEMENTATION.md](./docs/IMPLEMENTATION.md) | Releases pequeñas desde `0.0.1` hasta `1.0.0` |
| [AGENTS.md](./AGENTS.md) | Cómo trabajar en el repo sin inventar decisiones |

## Roadmap

La **v1.0.0 es la versión final** e incluye todo el alcance: descubrimiento de proyecto y CLI, selector visual, recreación editable completa, Symbols con overrides, tokens, fallback de code components, resumen posterior, reimportación y distribución open source. Las releases intermedias dividen el trabajo; no recortan funciones.

| Serie | Tema |
|---|---|
| `0.0.1`–`0.0.9` | Cimientos del plugin y prototipos de riesgo |
| `0.1.0`–`0.1.9` | Descubrimiento de la carpeta, `elyx.json` y el CLI |
| `0.2.0`–`0.2.9` | Catálogo y selector visual |
| `0.3.0`–`0.3.9` | Frames, Stacks y formas |
| `0.4.0`–`0.4.9` | Texto, estilos, imágenes y SVG |
| `0.5.0`–`0.5.9` | Tokens a Color Variables y estilos compartidos |
| `0.6.0`–`0.6.9` | Symbols, variantes y overrides |
| `0.7.0`–`0.7.9` | Code components, contextos y destino de importación |
| `0.8.0`–`0.8.9` | Resumen, reimportación, diagnóstico y empaquetado |
| `1.0.0` | Lanzamiento de la v1 |

## Contribuir

Lee [AGENTS.md](./AGENTS.md) antes de proponer un cambio. Trabaja contra un requisito (`RF-xx` / `RNF-xx`) y una release del plan. No des por decidido lo que está marcado **[pendiente]**.

Las reglas de ramas, revisión y guía de contribución para terceros se cierran con Carlos **[pendiente D-13]**.

## Licencia

**[pendiente D-03]** Carlos todavía no confirmó la licencia de xSketch. Hasta esa decisión, este repositorio no incluye un archivo `LICENSE` y no debe asumirse MIT ni otra licencia.

## Autor

Carlos Andres Orozco P. · [Dosmas Estudio](https://github.com/soycanopa)
