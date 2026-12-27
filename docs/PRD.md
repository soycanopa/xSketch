# xSketch: PRD (requisitos de producto)

*Versión 0.1 · 27 de diciembre de 2026 · Autor: Carlos Andres Orozco P. (Dosmas Estudio) · Estado: borrador para revisión*

> **Fuente única de verdad:** [`xsketch-brief.md`](./xsketch-brief.md). Este documento la desarrolla, no la contradice. Todo lo que no está decidido por Carlos y aparece aquí es una **propuesta** y va marcado con **[pendiente]** y un ID de decisión (`D-xx`). La lista completa está en el Apéndice A.
>
> Documentos hermanos: [TRD](./TRD.md) · [UX-UI](./UX-UI.md) · [FLOWS](./FLOWS.md) · [IMPLEMENTATION](./IMPLEMENTATION.md) · [AGENTS](../AGENTS.md) · [README](../README.md).
>
> Nombre: **xSketch** (D-01). Proyecto **open source** (D-02). La **v1.0.0 es la versión final** e incluye todo el alcance de este documento.

---

## 1. Visión

Un plugin de Sketch que importa un proyecto de Elyx como capas nativas editables, eligiendo en un panel qué pantallas, bloques y componentes traer. **[pendiente D-20]** validar la visión.

## 2. Problema

Un diseño hecho en Elyx no llega a Sketch como capas editables. Reconstruirlo a mano es lento, y un PNG no se puede editar. **[pendiente D-21]** problema con palabras de Carlos.

## 3. Propuesta de valor

- Importación editable dentro de Sketch.
- Selector visual de lo que se importa.
- Fidelidad al árbol ya resuelto por el CLI de Elyx.
- Trabajo local, sin cuenta.
- Código y documentación abiertos.

## 4. Usuarios objetivo

Carlos, que diseña en Elyx y necesita llevar esos diseños a Sketch. Después, otras personas que usen Elyx y Sketch. **[pendiente D-22]** perfil detallado.

## 5. Alcance de la v1 y prioridades

- **La v1 es completa:** todo el alcance funcional de este documento entra en `1.0.0` y se construye en releases pequeñas por series (`0.0.1` … `0.8.9`, `1.0.0`).
- **P0:** necesario para que la importación editable exista. **P1:** incluido en la v1, puede llegar en series tardías.
- Las prioridades internas son una **propuesta [pendiente D-24]**. No sacan nada de la v1.

## 6. Requisitos funcionales

### 6.1 Descubrimiento del proyecto y del CLI

| ID | Requisito | Prio. | Criterio de aceptación |
|---|---|---|---|
| **RF-01** | Abrir un **selector de carpeta** (`NSOpenPanel`) para elegir cualquier repositorio o carpeta. | P0 | El usuario puede elegir una carpeta y cancelar sin cambiar el documento. |
| **RF-02** | **Detectar `elyx.json`** en la carpeta elegida. | P0 | Si está, el proyecto se reconoce. Si no está, el panel lo dice y no inventa un proyecto. |
| **RF-03** | Detectar **`elyx.json` anidados** en workspaces o monorepos. | P0 | Si hay más de un proyecto, el usuario elige cuál usar. **[verificar]** cómo Elyx declara un workspace. |
| **RF-04** | **Detectar el binario `elyx`** en este orden propuesto: `ELYX_BINARY`, `PATH`, instalación de `@elyx-design/cli`, bundle de la app Elyx. | P0 | El panel muestra qué binario se usará y de dónde salió. El orden es propuesta **[verificar]**. |
| **RF-05** | **Diagnosticar** CLI ausente, que no ejecuta, o desactualizado. | P0 | El mensaje dice qué falta y qué comando o instalación revisar. No falla en silencio. **[pendiente D-15]** versión mínima del CLI. |
| **RF-06** | Leer la configuración efectiva del proyecto con `elyx project-config` cuando haga falta. | P1 | Un `elyx.json` con errores se reporta; no se sigue como si estuviera bien. |
| **RF-07** | Recordar la última carpeta usada en ese Mac. | P1 | Al reabrir el plugin se ofrece la última carpeta, y se puede elegir otra. **[verificar]** API de preferencias del plugin. |

### 6.2 Selector visual

| ID | Requisito | Prio. | Criterio de aceptación |
|---|---|---|---|
| **RF-10** | Mostrar un **panel WebView** dentro de Sketch. | P0 | El panel abre desde el menú del plugin y se puede cerrar. |
| **RF-11** | Listar **archivos `.elyx`** y, dentro, pantallas, bloques y componentes. | P0 | El listado queda agrupado por archivo y por tipo de elemento. **[verificar]** cómo distinguir pantalla, bloque y componente en la salida del CLI. |
| **RF-12** | **Buscar y filtrar** por nombre, archivo y tipo. | P0 | Escribir en el buscador reduce la lista sin perder la selección. |
| **RF-13** | **Casillas** por elemento, **seleccionar por archivo** y **seleccionar todo**. | P0 | La selección parcial de un archivo se ve como estado intermedio. |
| **RF-14** | **Ejes de contexto** descubiertos en el proyecto, por ejemplo `appearance=light\|dark` o `lang`. | P0 | Solo aparecen ejes que el proyecto define. El valor elegido se usa al leer el árbol y al renderizar. **[verificar]** de dónde se enumeran los ejes y sus valores. |
| **RF-15** | **Miniaturas opcionales** con `elyx render --ref … --max-size 320`. | P1 | Se pueden activar o dejar apagadas. Una miniatura que falla no bloquea la importación. |
| **RF-16** | Elegir **destino**: página actual, página nueva, o una página por archivo `.elyx`. | P0 | Las capas quedan en el destino elegido. **[pendiente D-07]** destino por defecto. |
| **RF-17** | Elegir **modo**: Symbols vinculados, o capas resueltas / desvinculadas. | P0 | El modo cambia el resultado como describe RF-40 y RF-43. **[pendiente D-06]** modo por defecto. |
| **RF-18** | Impedir importar si no hay nada seleccionado o si el CLI no está disponible. | P0 | El botón de importar queda deshabilitado y el motivo es visible. |

### 6.3 Contenedores y layout

| ID | Requisito | Prio. | Criterio de aceptación |
|---|---|---|---|
| **RF-20** | Crear **Frames** de primer nivel y **Frames anidados** con `Group.Frame`. | P0 | Una pantalla es un Frame y sus frames internos siguen anidados. |
| **RF-21** | Crear **Graphics** (`Group.Graphic`) y **grupos** (`Group`) cuando el nodo de Elyx corresponda. | P1 | El tipo de contenedor se conserva cuando Elyx lo distingue. **[verificar]** cómo el árbol nombra esos tipos. |
| **RF-22** | Traducir stacks a **`stackLayout`** nativo: dirección, alineación, justificación, gap, padding y orden. | P0 | Un stack importado se comporta como stack en Sketch, no como capas sueltas posicionadas a mano. |
| **RF-23** | Traducir **tamaño y restricciones**: fijo, ajustar al contenido, llenar, relativo, y pinning cuando aplique. | P0 | `horizontalSizing` / `verticalSizing` reflejan el tamaño resuelto. **[verificar]** el vocabulario de sizing en el JSON de Elyx. |
| **RF-24** | Respetar **recorte** (clip) del contenedor. | P1 | Un frame que recorta en Elyx recorta en Sketch. **[verificar]** la propiedad de clipping en la API de Sketch. |
| **RF-25** | Conservar **nombre**, visibilidad y orden de capas. | P0 | El panel de capas de Sketch muestra los nombres de Elyx y el mismo orden visual. |
| **RF-26** | Conservar posición y tamaño resueltos de cada nodo. | P0 | Las medidas coinciden con las del árbol resuelto, dentro de una tolerancia de redondeo. |

### 6.4 Primitivas, texto y medios

| ID | Requisito | Prio. | Criterio de aceptación |
|---|---|---|---|
| **RF-30** | Crear **rectángulos, óvalos y trazados** como `ShapePath`. | P0 | La forma se puede editar por puntos en Sketch. |
| **RF-31** | Traducir **radios de esquina**, incluidos radios distintos por esquina si Elyx los trae. | P0 | `style.corners.radii` coincide con el diseño. |
| **RF-32** | Crear **texto editable** con familia, peso, tamaño, interlineado, tracking, alineación y color. | P0 | El texto se puede editar y conserva esos atributos. |
| **RF-33** | Respetar **tamaño automático o fijo** del texto. | P1 | Un texto que se ajusta al contenido no queda con caja fija incorrecta, y viceversa. |
| **RF-34** | Si la **fuente no está instalada**, importar igual y avisarlo en el resumen. | P0 | El resumen nombra la fuente faltante. No se sustituye en silencio sin dejar rastro. **[pendiente D-16]** si se permite una fuente de reemplazo. |
| **RF-35** | Importar **imágenes** como capas `Image`. | P0 | La imagen se ve y la capa es una imagen de Sketch. |
| **RF-36** | Importar **SVG** como capas vectoriales con `sketch.createLayerFromData(data, 'svg')`. | P0 | Un icono SVG queda como vectores editables, no como bitmap, cuando Sketch puede interpretarlo. |
| **RF-37** | Si un SVG o una imagen no se puede leer, dejar un marcador y una advertencia. | P1 | La importación del resto continúa. |

### 6.5 Estilos

| ID | Requisito | Prio. | Criterio de aceptación |
|---|---|---|---|
| **RF-38** | Traducir **fills sólidos y degradados**, **bordes**, **sombras**, **opacidad** y **blur**. | P0 | Cada estilo presente en el nodo resuelto aparece en la capa de Sketch. |
| **RF-39** | Conservar sombras internas y externas cuando el árbol las distinga. | P1 | `Shadow.isInnerShadow` se usa si la sombra es interna. |

### 6.6 Tokens

| ID | Requisito | Prio. | Criterio de aceptación |
|---|---|---|---|
| **RF-44** | Leer tokens con `elyx tokens`. | P0 | Se obtienen nombre, tipo, valor y contexto. |
| **RF-45** | Crear **Color Variables** (`Swatches`) para tokens de color, conservando el nombre del token. | P0 | El documento de Sketch muestra el swatch con el nombre del token. |
| **RF-46** | Usar el **valor del contexto activo** al crear o actualizar el color del swatch en esa importación. | P0 | Importar en `appearance=dark` usa el color oscuro resuelto. |
| **RF-47** | Vincular fills, bordes, sombras y color de texto al swatch cuando el nodo está ligado a ese token. | P0 | Cambiar el swatch actualiza las capas vinculadas. |
| **RF-48** | Crear **estilos compartidos** cuando un token o un estilo repetido lo justifique. | P1 | No se duplican estilos idénticos sin necesidad. **[pendiente D-17]** qué tokens que no son color pasan a estilos compartidos (texto, sombras). |
| **RF-49** | No duplicar un swatch que ya existe con el mismo nombre de token, salvo conflicto de valor. | P1 | El conflicto se reporta. **[pendiente D-08]** qué hacer si el valor existente difiere. |

### 6.7 Componentes, variantes y overrides

| ID | Requisito | Prio. | Criterio de aceptación |
|---|---|---|---|
| **RF-40** | En modo vinculado, crear un **`SymbolMaster`** por componente usado, en la página de Symbols. | P0 | El master existe una sola vez por componente y contexto de definición acordado. |
| **RF-41** | Crear **`SymbolInstance`** donde el árbol indica una instancia. | P0 | La instancia apunta a su master. |
| **RF-42** | Mapear **overrides** de texto, de symbols anidados y de color o estilo. | P0 | Un override visible en Elyx se ve en la instancia de Sketch y sigue siendo un override. |
| **RF-43** | En modo resuelto, o al pedir desvincular, importar **capas sueltas editables** sin vínculo al master. | P0 | El resultado se edita sin afectar otras instancias. |
| **RF-50** | Representar **variantes** (`@variants` / `@variant` legado) como masters distinguibles. | P1 | Cada variante usada queda identificable por nombre. **[pendiente D-18]** si las variantes se agrupan como un solo componente con estados o como symbols separados. |
| **RF-51** | Si un override no se puede mapear, importar el valor resuelto y avisarlo. | P1 | No se pierde el aspecto; se pierde solo el vínculo, y el resumen lo dice. |

### 6.8 Code components

| ID | Requisito | Prio. | Criterio de aceptación |
|---|---|---|---|
| **RF-52** | Detectar instancias de **code components** (`.tsx`). | P0 | Se distinguen de los componentes Elyx con capas. **[verificar]** cómo aparecen en `elyx tree`. |
| **RF-53** | Renderizarlos con `elyx render --ref …` e insertar la imagen dentro de un **Frame etiquetado**. | P0 | El frame tiene el tamaño de la instancia y un nombre que indica que es un code component. |
| **RF-54** | Guardar en metadatos la ruta del `.tsx` y las props usadas. | P1 | Esos datos se pueden leer después desde el plugin o quedan en el nombre y la nota de la capa si la API no ofrece metadatos estables. **[verificar]** dónde guardar metadatos en una capa. |
| **RF-55** | Listar esos fallbacks en el resumen. | P0 | El resumen dice cuáles entraron como imagen. |

### 6.9 Resumen, reimportación y diagnóstico

| ID | Requisito | Prio. | Criterio de aceptación |
|---|---|---|---|
| **RF-60** | Mostrar un **resumen** al terminar: pantallas y capas importadas, Symbols y Swatches creados, fallbacks de code components, fuentes faltantes y advertencias. | P0 | El resumen aparece en el panel y permite volver al selector. |
| **RF-61** | Marcar las capas importadas con el origen (archivo, referencia y contexto) para **reconocer una reimportación**. | P1 | Una segunda importación del mismo origen se detecta y se informa. |
| **RF-62** | No reemplazar ni borrar una importación anterior hasta que Carlos defina la reimportación. | P0 | Por defecto se informa y se importa aparte, o se detiene a preguntar. **[pendiente D-08]**. |
| **RF-63** | Mostrar errores del CLI, de lectura y de creación de capas con un mensaje accionable. | P0 | El usuario sabe qué falló y qué puede revisar. |
| **RF-64** | Permitir cancelar una importación larga sin dejar el documento a medias sin aviso. | P1 | Si se cancela, el resumen dice qué alcanzó a entrar. **[verificar]** si la creación de capas se puede agrupar para deshacer. |

### 6.10 Empaquetado y distribución

| ID | Requisito | Prio. | Criterio de aceptación |
|---|---|---|---|
| **RF-70** | Generar el bundle **`.sketchplugin`**. | P0 | El bundle se instala abriéndolo en Sketch. |
| **RF-71** | Incluir **guía de instalación**. | P0 | Una persona puede instalar el CLI y el plugin siguiendo la guía. |
| **RF-72** | Preparar el **empaquetado para GitHub Releases**. | P1 | El artefacto de release es el `.sketchplugin`. Publicar requiere aprobación de Carlos. |
| **RF-73** | Incluir **guía para contribuir**. | P1 | La guía remite a AGENTS.md y al plan de releases. **[pendiente D-13]** flujo de contribución. |
| **RF-74** | Declarar la licencia solo cuando Carlos la decida. | P0 | No hay `LICENSE` inventado. **[pendiente D-03]**. |

## 7. Requisitos no funcionales

| ID | Requisito | Criterio |
|---|---|---|
| **RNF-01** | **Sketch 2025.2+** en macOS. | El plugin declara esa versión mínima. |
| **RNF-02** | **Local.** No sube diseños a un servidor. | No hay llamadas de red propias del plugin para importar. |
| **RNF-03** | **Editable.** Salvo code components y assets que Sketch no pueda vectorizar. | Las capas importadas se pueden seleccionar y editar. |
| **RNF-04** | **Fidelidad.** Medidas, jerarquía, texto y estilos siguen el árbol resuelto. | Comparación visual contra `elyx render` del mismo nodo y contexto. |
| **RNF-05** | **Errores parciales.** Un nodo que falla no aborta todo si el resto se puede importar. | El resumen separa éxitos y advertencias. |
| **RNF-06** | **Progreso.** Listados, miniaturas e importaciones largas muestran avance. | El panel no parece congelado. |
| **RNF-07** | **Seguridad al ejecutar el CLI.** Argumentos separados, sin interpolar rutas en un shell. | Una ruta con espacios o caracteres especiales no rompe ni ejecuta otra cosa. |
| **RNF-08** | **Sin telemetría** mientras D-14 siga pendiente. | El plugin no envía datos de uso. |
| **RNF-09** | **Documentación en español.** | Los documentos del repo están en español neutro LATAM. |
| **RNF-10** | **Commits granulares.** | Un cambio coherente por commit. |

## 8. Privacidad y seguridad

- La carpeta elegida se lee en el Mac.
- El plugin ejecuta el CLI local `elyx`.
- No se registran rutas personales en salidas pensadas para compartirse.
- **[pendiente D-14]** telemetría.

## 9. Fuera de alcance de la v1

- Exportar de Sketch a Elyx.
- Editar archivos `.elyx` desde Sketch.
- Convertir code components en capas vectoriales.
- Sincronización automática al guardar en Elyx.
- **[pendiente D-23]** otras exclusiones.

## 10. Glosario

| Término | Significado |
|---|---|
| **Proyecto Elyx** | Carpeta con `elyx.json` y archivos `.elyx`. |
| **Árbol resuelto** | JSON de `elyx tree` con imports, herencia, overrides, tokens y layout resueltos. |
| **`--ref`** | Referencia de origen de una capa, usada por `tree`, `find` y `render`. |
| **Contexto** | Eje con valores, como apariencia o idioma, que cambia tokens y variantes. |
| **Instancia** | Uso de un componente. En Elyx se escribe con `:` hacia la fuente. En el árbol, la documentación del CLI dice que el nodo incluye el componente del que es instancia. |
| **Variante** | Instancia de un componente base registrada en `@variants(…)`. Los archivos antiguos pueden usar `@variant`. |
| **Code component** | Componente React en `.tsx` colocado en el lienzo de Elyx. |
| **Swatch** | Color Variable de Sketch, en la API. |
| **Modo vinculado** | Importar componentes como Symbol masters e instancias. |
| **Modo resuelto** | Importar el árbol ya expandido como capas sueltas. |
| **Fallback** | Imagen renderizada cuando no hay capas internas que recrear. |

## 11. Riesgos de producto

- Que el usuario espere vectores editables de un code component.
- Que una reimportación pise trabajo hecho en Sketch.
- Que falten fuentes y el texto cambie de métrica.
- Que la licencia quede sin definir en un repo público.

## Apéndice A. Decisiones de Carlos

| ID | Decisión | Estado |
|---|---|---|
| D-01 | Nombre del proyecto. | [resuelta: xSketch] |
| D-02 | Proyecto open source, repo público `soycanopa/xSketch`, documentación en `docs/` salvo README y AGENTS.md, v1 completa como versión final. | [resuelta] |
| D-03 | Licencia. | [pendiente] |
| D-04 | Idioma de la interfaz del plugin. | [pendiente] |
| D-05 | Versión mínima de macOS y soporte de Mac Intel. | [pendiente] |
| D-06 | Modo por defecto: Symbols vinculados o capas resueltas. | [pendiente] |
| D-07 | Destino por defecto: página actual, página nueva o una página por archivo. | [pendiente] |
| D-08 | Reimportación: avisar, duplicar, reemplazar o preguntar cada vez. | [pendiente] |
| D-09 | Atajo de teclado del comando del plugin. | [pendiente] |
| D-10 | Nombre visible en el menú, ícono y posibles conflictos de nombre. | [pendiente] |
| D-11 | Identificador del plugin y herramienta de build. | [pendiente] |
| D-12 | Idioma de commits y comentarios. | [pendiente] |
| D-13 | Flujo de ramas, revisión y guía de contribución después de la documentación inicial. | [pendiente] |
| D-14 | Telemetría. | [pendiente] |
| D-15 | Versión mínima del CLI de Elyx. | [pendiente] |
| D-16 | Fuente de reemplazo cuando falta la fuente original. | [pendiente] |
| D-17 | Tokens que no son color y estilos compartidos. | [pendiente] |
| D-18 | Variantes como symbols separados o agrupadas. | [pendiente] |
| D-19 | Miniaturas activadas o apagadas por defecto. | [pendiente] |
| D-20 | Validar el párrafo de visión. | [pendiente] |
| D-21 | Problema con palabras de Carlos. | [pendiente] |
| D-22 | Perfil de usuario detallado. | [pendiente] |
| D-23 | Otras exclusiones. | [pendiente] |
| D-24 | Prioridades internas P0/P1. | [pendiente] |
| D-25 | Calendario de trabajo. | [pendiente] |
