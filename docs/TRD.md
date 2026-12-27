# xSketch: TRD (requisitos técnicos)

*Versión 0.1 · 27 de diciembre de 2026 · Borrador para revisión de Carlos*

> Fuente única de verdad: [`xsketch-brief.md`](./xsketch-brief.md). Requisitos: [PRD](./PRD.md). Pantallas: [UX-UI](./UX-UI.md). Flujos: [FLOWS](./FLOWS.md). Plan: [IMPLEMENTATION](./IMPLEMENTATION.md). Reglas: [AGENTS](../AGENTS.md).
>
> Las APIs citadas se contrastaron con documentación pública el 27 de diciembre de 2026: [Elyx CLI](https://elyx.design/docs/ai/elyx-cli) (actualizada el 21 de diciembre de 2026), [lenguaje Elyx](https://elyx.design/docs/reference/elyx-language), [Sketch 2025.1](https://developer.sketch.com/plugins/updates/new-in-sketch-20251), [Sketch 2025.2](https://developer.sketch.com/plugins/updates/new-in-sketch-20252) y la [referencia de la API de Sketch](https://developer.sketch.com/reference/api/). Lo que no quedó comprobado va **[verificar]**.

---

## 1. Arquitectura general

xSketch es un plugin de Sketch. No parsea `.elyx` por su cuenta. Pide al CLI `elyx` el árbol resuelto, los tokens y los PNG, traduce ese resultado a un **modelo intermedio**, y crea capas nativas.

### 1.1 Módulos (propuesta)

| Módulo | Responsabilidad |
|---|---|
| `plugin` | Manifiesto, comandos del menú, apertura del panel |
| `elyx` | Carpeta, `elyx.json`, detección del binario, ejecución del CLI, lectura de JSON y PNG |
| `model` | Modelo intermedio: nodos, estilos, tokens, instancias, diagnósticos |
| `sketch` | Frames, stacks, formas, texto, imágenes, SVG, estilos, Swatches, Symbols |
| `ui` | Panel WebView: catálogo, selección, contexto, destino, modo, progreso y resumen |

### 1.2 Dependencias (propuesta)

| Dependencia | Uso | Estado |
|---|---|---|
| API JavaScript de Sketch | Crear y leer el documento | Requerida, viene con Sketch |
| `sketch-module-web-view` | Panel WebView | Propuesta **[verificar]** compatibilidad con Sketch 2025.2 |
| Ejecución de procesos (`child_process` de skpm o `NSTask`) | Llamar al CLI `elyx` | **[verificar]** cuál funciona dentro del plugin |
| `@elyx-design/cli` | Lo instala el usuario; no se empaqueta dentro del plugin | Requerido en el Mac |
| Herramienta de build del `.sketchplugin` | Empaquetar | **[pendiente D-11]** |

No se añaden dependencias fuera de esta lista sin aprobación de Carlos.

### 1.3 Diagrama

~~~mermaid
flowchart LR
  U[Usuario en Sketch] --> P[Comando xSketch]
  P --> UI[Panel WebView]
  UI --> E[Módulo elyx]
  E --> CLI[CLI elyx local]
  CLI --> E
  E --> M[Modelo intermedio]
  M --> S[Módulo sketch]
  S --> D[Documento de Sketch]
  S --> R[Resumen]
  R --> UI
~~~

### 1.4 Patrones

- El CLI se ejecuta con una lista de argumentos, nunca con una cadena de shell armada con la ruta del usuario.
- El modelo intermedio aísla los nombres de campos del JSON. Si el CLI cambia un campo, se ajusta el adaptador, no cada creador de capas.
- La importación acumula un informe: creados, fallbacks, fuentes faltantes y advertencias.
- Los prototipos de la serie 0.0 pueden vivir aparte y no se importan desde el plugin final.

## 2. Proyecto Elyx y CLI

### 2.1 Proyecto

- Un proyecto Elyx tiene `elyx.json`. `elyx --create` crea ese archivo y un `.gitignore`.
- `elyx project-config .` imprime en JSON la configuración efectiva, después de leer `elyx.json` y ajustes de workspace. Si hay errores, imprime el reporte y sale con código `1`.
- Los comandos que leen archivos aceptan `--workspace` para elegir la carpeta de trabajo.
- `elyx diagnostics` valida archivos o carpetas y reporta en JSON. Sale con `1` si encuentra problemas.
- **[verificar]** la forma exacta de un workspace o monorepo con varios `elyx.json`. La detección anidada (RF-03) se confirma en la serie 0.0 / 0.1 con un repo real.

### 2.2 Instalación y versión del CLI

- npm: `npm install --global @elyx-design/cli`. Pide Node.js 24 o posterior y dependencias opcionales habilitadas, porque ahí está el binario nativo.
- La app de Elyx puede instalar el CLI.
- Plataformas del CLI: macOS en Apple silicon; Linux x64/arm64 con glibc; Windows x64.
- `elyx -V` imprime la versión. `elyx --help` y `elyx <comando> --help` listan opciones.
- **[pendiente D-15]** versión mínima que xSketch acepta.

### 2.3 Detección del binario (RF-04)

Orden propuesto, a confirmar con pruebas:

1. Variable de entorno `ELYX_BINARY`, si el plugin puede leerla **[verificar]**.
2. `elyx` en el `PATH` del proceso. El `PATH` de una app de macOS abierta desde Finder puede no incluir el de la terminal **[verificar]**.
3. Rutas habituales de `@elyx-design/cli` **[verificar]**.
4. Binario dentro del bundle de la app Elyx **[verificar]** la ruta.

Si no hay binario, o `elyx -V` falla, el panel muestra el diagnóstico (RF-05) y no ofrece importar.

### 2.4 Comandos que usa xSketch

| Comando | Para qué |
|---|---|
| `elyx -V` | Versión y prueba de que el binario corre |
| `elyx project-config .` | Configuración efectiva y errores de `elyx.json` |
| `elyx diagnostics` | Avisar si el proyecto tiene errores antes de importar |
| `elyx tree <archivo> --ref <ref> --depth full` | Árbol resuelto de una capa o del tablero si se omite `--ref` |
| `elyx find <archivo> --ref <ref>` | Localizar capas y obtener `target.sourceRef` |
| `elyx tokens <archivo>` | Tokens en JSON: nombre, scope, tipo, valor y contexto |
| `elyx render <archivo> --ref <ref> --max-size 320` | Miniaturas y fallback de code components |

Opciones documentadas de `tree`:

- `--depth`: `shallow` (por defecto), `full` o un número. Controla cuánto se expanden las instancias.
- `--context eje=valor`, repetible: `--context appearance=dark --context lang=fr`.

Opciones documentadas de `render`:

- `--scale`, `--max-size`, `--context` repetible, `--git-ref`, `-o -` para stdout, `--no-connections`, `--no-annotations` / `--annotations`.
- Al renderizar un archivo completo o una capa de primer nivel, Elyx dibuja etiquetas de nombre y leyendas `doc`. Para miniaturas y fallbacks se propone `--no-annotations` y `--no-connections`.

Cada nodo del árbol y cada resultado de `find` trae un `target`. La documentación pide usar `target.sourceRef` como `--ref` y `target.overridePath` como `--override-path`, sin interpretarlos.

La documentación dice que cada nodo del árbol incluye tamaño, posición, layout, estilos, nota `doc`, `meta` y el componente del que es instancia. Los valores ligados a tokens muestran el token y el valor resuelto. **[verificar]** los nombres exactos de esos campos con una salida real antes de fijar el adaptador.

## 3. Contextos y variantes

- Los contextos cambian cómo se resuelve un archivo según tokens y variantes. Ejemplos de la documentación: apariencia o tema, e idioma (`lang`).
- En el archivo, la anotación documentada para mostrar el tablero en un contexto es `@with-context(appearance = "dark")`. El pedido original hablaba de anotaciones `@context(...)`. **[verificar]** el nombre vigente de la anotación y, sobre todo, si algún comando del CLI enumera ejes y valores. Si no los enumera, la serie 0.0 define la fuente: `elyx tokens` (incluye contexto), `project-config` o lectura acotada de archivos de tokens. No se inventa un parser completo del lenguaje.
- Una variante es una instancia directa de un componente base. El base las registra con `@variants(…)`. Los archivos antiguos pueden usar `@variant`.
- Una instancia se escribe con el tipo, `:` y la fuente, por ejemplo `frame : Button.primary-button`.

## 4. Modelo intermedio (propuesta)

El modelo no depende de Sketch. Tipos propuestos:

| Tipo | Contenido |
|---|---|
| `Project` | Ruta, `elyx.json`, lista de archivos, ejes de contexto, versión del CLI |
| `CatalogItem` | Archivo, `sourceRef`, nombre, clase (pantalla, bloque, componente, code component), tamaño |
| `Node` | Id de origen, nombre, tipo, caja, hijos, layout, sizing, estilos, texto, asset, visibilidad |
| `Instance` | Referencia al componente, variante, overrides |
| `Token` | Nombre, tipo, valor resuelto, contexto, si es color |
| `ImportRequest` | Selección, contexto, destino, modo, miniaturas |
| `ImportReport` | Capas, symbols, swatches, fallbacks, fuentes faltantes, advertencias, errores |

Los nombres de tipos son internos y pueden ajustarse. No son API pública.

## 5. API de Sketch

Versión mínima: **Sketch 2025.2**, porque ahí está documentado `stackLayout`. Frames y Graphics llegaron en **2025.1**.

### 5.1 Contenedores

- `Group.Frame()` y `Group.Graphic()` crean Frames y Graphics (2025.2).
- `groupBehavior`, `isFrame` e `isGraphicFrame` distinguen grupo, Frame y Graphic.
- Los contenedores de primer nivel pueden seguir reportando tipo `Artboard` por compatibilidad. No usar solo `type` para distinguirlos.
- `Page.canvasLevelFrames` recorre Frames y Graphics de primer nivel.
- Frames y Graphics admiten fills, bordes, sombras y blur.

### 5.2 Stacks

- `group.stackLayout` indica si un contenedor es stack. `null` lo quita.
- Se puede pasar `stackLayout` al crear el `Group`.
- Propiedades documentadas: `direction` (`Row`, `Column`), `justifyContent` (`Start`, `Center`, `End`, `Between`, `Around`, `Evenly`), `alignItems` (`Start`, `Center`, `End`, `Stretch`, `None`), `gap`, `crossAxisGap`, `padding`, `stackingOrder`.
- Un ítem puede usar `ignoresStackLayout` y `preservesSpaceInStackLayoutWhenHidden`.

### 5.3 Tamaño y pinning

- `horizontalSizing` y `verticalSizing`: `Fixed`, `Fit`, `Fill`, `Relative` (`FlexSizing`).
- `horizontalPins` y `verticalPins`: `None`, `Min`, `Max`, `All`.
- No todas las opciones de sizing aplican a todas las capas.

### 5.4 Formas, esquinas y máscaras

- `ShapePath` para formas.
- Desde 2025.2, `style.corners.radii` acepta un número o una lista, y `style.corners.style` incluye esquinas suaves. Las esquinas concéntricas existen; solo se usan si el árbol de Elyx las expresa **[verificar]**.
- Máscaras: `masksSiblings` y `maskMode`. Se mapean solo si el árbol trae máscaras **[verificar]**.

### 5.5 Texto, imagen y SVG

- `Text` para texto editable. **[verificar]** nombres exactos de peso, interlineado, tracking y modo de tamaño en la versión instalada.
- `Image` para bitmaps.
- SVG: `sketch.createLayerFromData(buffer, 'svg')`, documentado en la referencia de la API. **[verificar]** si el argumento puede ser string o debe ser buffer, y qué pasa con SVG que Sketch no soporta.

### 5.6 Estilos

- `style.fills`, `style.borders`, `style.shadows`.
- En 2025.1, `Style.blur` pasó a `Style.blurs`.
- `Shadow.isInnerShadow` distingue sombra interna.
- Fills de color y degradado: **[verificar]** la forma exacta del degradado en la API instalada antes de implementarlo.

### 5.7 Color Variables

- En la API, un **Swatch** es una Color Variable.
- `document.swatches` es la lista del documento. Se puede añadir con `document.swatches.append({ name, color })`.
- Un swatch debe estar en el documento antes de usarse.
- Se vincula con `swatch.referencingColor`, o pasando el swatch donde la propiedad lo admite.
- Fills, bordes, sombras, stops y color de texto pueden referenciar un swatch.

### 5.8 Symbols

- `document.getSymbols()` devuelve los `SymbolMaster`.
- `document.getSymbolMasterWithID(symbolId)` busca el master de una instancia.
- `SymbolInstance` y sus `overrides` existen en la API. Los overrides no están disponibles hasta que la instancia está en el documento.
- Desde 2025.2, `Override.value` de un color devuelve un string CSS, y existen `colorOverride` y `defaultValue`.
- **[verificar]** el constructor vigente de `SymbolMaster` en 2025.2 y cómo se habilita cada override (texto, instancia anidada, color).
- La página de Symbols es el destino de los masters.

### 5.9 Metadatos

- RF-54 y RF-61 necesitan guardar origen, ruta `.tsx` y props. **[verificar]** si la API permite datos propios en la capa de forma estable, o si se usa el nombre y una nota visible.

## 6. Panel WebView

- El panel es una interfaz web dentro de Sketch (RF-10).
- `sketch-module-web-view` es la librería habitual para eso **[verificar]** que siga funcionando en Sketch 2025.2.
- La comunicación entre panel y plugin lleva mensajes tipados: elegir carpeta, pedir catálogo, pedir miniatura, importar, cancelar, cerrar.
- El panel no ejecuta el CLI ni crea capas.

## 7. Ejecutar el CLI desde el plugin

Riesgo principal. Prototipo en la serie 0.0.

- Candidatos: el paquete `child_process` de skpm (se presenta como reemplazo de `child_process` de Node; su README dice que 0.4 requiere Sketch 54 o posterior) y `NSTask` mediante el puente Objective-C de Sketch **[verificar]** ambos en 2025.2.
- La llamada es asíncrona respecto de la interfaz cuando el trabajo es largo **[verificar]** qué permite el runtime del plugin.
- Se capturan código de salida, stdout y stderr.
- stdout de `render` puede ser un PNG si se usa `-o -`. Para miniaturas también se puede escribir un archivo temporal **[verificar]** dónde puede escribir el plugin.
- Rutas con espacios se pasan como un solo argumento.

## 8. Mapeo de importación

| Origen | Destino | Notas |
|---|---|---|
| Frame / pantalla | `Group.Frame` | Primer nivel o anidado |
| Graphic | `Group.Graphic` | Si el árbol lo distingue |
| Grupo | `Group` | |
| Stack | Contenedor con `stackLayout` | No aplanar a posiciones absolutas si el stack es nativo |
| Forma | `ShapePath` | Radios en `style.corners` |
| Texto | `Text` | Fuente faltante → advertencia |
| Imagen | `Image` | |
| SVG | Capa creada desde SVG | |
| Token de color | Swatch | Valor del contexto activo |
| Componente, modo vinculado | `SymbolMaster` + `SymbolInstance` | Overrides mapeados |
| Componente, modo resuelto | Capas expandidas | `--depth full` |
| Code component | Frame + `Image` | Metadatos de origen |

El orden de creación propuesto: tokens y swatches, masters de symbols, luego pantallas e instancias. Así las instancias encuentran su master.

## 9. Destino y posición

- Página actual, página nueva, o una página por archivo `.elyx` (RF-16).
- Las pantallas importadas se colocan sin tapar contenido existente. Propuesta: a la derecha del contenido de la página, con separación constante. **[pendiente]** confirmar esa colocación si Carlos quiere otra.
- Una página por archivo usa el nombre del archivo como nombre de página, sin la extensión. Propuesta.

## 10. Reimportación

- Las capas importadas guardan archivo, `sourceRef` y contexto (RF-61).
- Al detectar el mismo origen, el plugin informa.
- **[pendiente D-08]** la acción. Hasta entonces no se borra ni se reemplaza lo anterior (RF-62).

## 11. Empaquetado

- El resultado instalable es un bundle `.sketchplugin`.
- El manifiesto declara comandos, menú y versión mínima de Sketch **[verificar]** las claves vigentes del manifiesto.
- GitHub Releases puede adjuntar el bundle. No se publica sin aprobación de Carlos.
- La licencia queda fuera hasta D-03.

## 12. Pruebas técnicas

- Fixtures pequeños: una pantalla con stack, un texto, una forma con radio, un SVG, una imagen, un token de color con contexto, un componente con instancia y override, un code component.
- Pruebas del adaptador JSON → modelo intermedio, sin Sketch, con salidas reales del CLI guardadas como fixture.
- Pruebas manuales en Sketch: jerarquía, edición de texto, stack que se reacomoda, swatch vinculado, instancia con override, fallback de code component.
- Comparación visual contra `elyx render` del mismo `--ref` y contexto.

## 13. Riesgos técnicos

| Riesgo | Mitigación |
|---|---|
| No se puede lanzar un proceso desde el plugin | Prototipo 0.0 antes de construir el catálogo |
| El `PATH` de Sketch no ve `elyx` | Buscar rutas conocidas y permitir indicar el binario **[verificar]** |
| Campos del JSON distintos a lo supuesto | Guardar salidas reales y adaptar |
| Overrides de Sketch no cubren un override de Elyx | Importar valor resuelto y advertir (RF-51) |
| Fuentes ausentes | Advertir; no sustituir en silencio (D-16) |
| SVG parcial | Advertir y, si hace falta, usar PNG renderizado solo para ese nodo, dejándolo dicho |
| WebView incompatible | Prototipo del panel en 0.0 |
