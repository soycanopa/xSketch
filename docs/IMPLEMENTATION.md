# xSketch: IMPLEMENTATION (plan de construcción)

*Versión 0.1 · 27 de diciembre de 2026 · Borrador para revisión de Carlos*

> Fuente única de verdad: [`xsketch-brief.md`](./xsketch-brief.md). Requisitos: [PRD](./PRD.md). Arquitectura: [TRD](./TRD.md). Reglas de trabajo: [AGENTS](../AGENTS.md).
>
> **Sin fechas.** No hay calendario ni capacidad definidos **[pendiente D-25]**. El plan se ordena por **releases pequeñas** agrupadas en **series**, cada una con **tareas acotadas** y **criterios de salida**.
>
> **v1 completa:** Carlos pidió meter todo en v1, que es la versión final. Todas las releases hasta `1.0.0` forman esa v1. Las releases pequeñas mantienen enfocados a los agentes; no recortan funciones.
>
> **xSketch empieza de cero.** Todavía no hay código.

---

## 1. Principios de construcción

1. **Series y releases.** Primer ciclo `0.0.1`–`0.0.9`; después `0.1.0`–`0.1.9`, `0.2.0`–`0.2.9`, y así hasta `0.8.9`; cierre en `1.0.0`.
2. **Tareas acotadas.** Cada tarea cubre un requisito o una parte verificable, cabe en un cambio pequeño y se cierra con **commits granulares**.
3. **Primero lo que más riesgo tiene.** Ejecutar el CLI desde Sketch, leer el JSON real de `elyx tree` y abrir el panel WebView se prueban en la serie 0.0.
4. **El CLI es la fuente.** No se escribe un parser completo de `.elyx`.
5. **No se construye sobre decisiones pendientes.** Si una tarea depende de una `D-xx` abierta o de algo `[verificar]`, se hace solo la parte independiente o se pregunta a Carlos.
6. **Editable.** Salvo el fallback de code components, una release no da por buena una importación que solo pega una imagen.
7. **No destruir el documento.** Ninguna release borra capas previas mientras D-08 siga pendiente.

## 2. Releases

### Serie 0.0 · Cimientos y prototipos de riesgo

#### 0.0.1 · Plugin base

| Tarea | Acotada a |
|---|---|
| 0.0.1-T1 | Crear el andamiaje del plugin y el manifiesto con un comando de menú |
| 0.0.1-T2 | Añadir `.gitignore` y el script mínimo que produce un `.sketchplugin` |
| 0.0.1-T3 | Anotar la herramienta de build usada, sin cerrar D-11 si sigue abierta |

**Criterios de salida:** Sketch carga el plugin y el comando aparece en el menú.

#### 0.0.2 · Prototipo: ejecutar el CLI desde Sketch

| Tarea | Acotada a |
|---|---|
| 0.0.2-T1 | Spike: lanzar `elyx -V` desde el plugin con un mecanismo candidato |
| 0.0.2-T2 | Spike: probar el otro candidato si el primero falla (`child_process` de skpm o `NSTask`) |
| 0.0.2-T3 | Comprobar una ruta con espacios y capturar stdout, stderr y código de salida |

**Criterios de salida:** informe "funciona / funciona con límites / no funciona" y el mecanismo que se propone usar. **[verificar]**

#### 0.0.3 · Prototipo: encontrar proyecto y binario

| Tarea | Acotada a |
|---|---|
| 0.0.3-T1 | Spike: abrir `NSOpenPanel` y devolver la carpeta elegida |
| 0.0.3-T2 | Spike: encontrar `elyx.json` en la carpeta y en subcarpetas |
| 0.0.3-T3 | Spike: localizar el binario `elyx` desde el proceso de Sketch |

**Criterios de salida:** informe con rutas reales encontradas y con el `PATH` que ve Sketch.

#### 0.0.4 · Prototipo: árbol resuelto

| Tarea | Acotada a |
|---|---|
| 0.0.4-T1 | Ejecutar `elyx tree --depth full` sobre un fixture y guardar el JSON |
| 0.0.4-T2 | Anotar campos reales de tamaño, posición, layout, estilos, texto, instancia y `target` |
| 0.0.4-T3 | Repetir con `--context` y anotar diferencias |

**Criterios de salida:** fixture JSON guardado y lista de campos verificados. No se inventan nombres.

#### 0.0.5 · Prototipo: panel WebView

| Tarea | Acotada a |
|---|---|
| 0.0.5-T1 | Spike: abrir un WebView desde el comando del plugin |
| 0.0.5-T2 | Spike: enviar un mensaje del panel al plugin y devolver una respuesta |

**Criterios de salida:** el panel abre, se comunica y se cierra en Sketch 2025.2.

#### 0.0.6 · Prototipo: Frame y stack

| Tarea | Acotada a |
|---|---|
| 0.0.6-T1 | Spike: crear un `Group.Frame` con un Frame anidado |
| 0.0.6-T2 | Spike: crear un stack con dirección, gap, padding y alineación |
| 0.0.6-T3 | Spike: sizing `Fixed`, `Fit` y `Fill` en un hijo del stack |

**Criterios de salida:** las capas se ven y el stack se reacomoda al editar un hijo.

#### 0.0.7 · Prototipo: SVG, imagen y texto

| Tarea | Acotada a |
|---|---|
| 0.0.7-T1 | Spike: crear una capa desde SVG con `createLayerFromData` |
| 0.0.7-T2 | Spike: crear una capa `Image` desde un PNG de `elyx render` |
| 0.0.7-T3 | Spike: crear un `Text` editable y detectar una fuente ausente |

**Criterios de salida:** informe de qué quedó editable y qué falló.

#### 0.0.8 · Prototipo: Swatches y Symbols

| Tarea | Acotada a |
|---|---|
| 0.0.8-T1 | Spike: crear un Swatch y vincular un fill |
| 0.0.8-T2 | Spike: crear un `SymbolMaster` y una `SymbolInstance` |
| 0.0.8-T3 | Spike: aplicar un override de texto en la instancia |

**Criterios de salida:** informe con la API que funcionó en la versión instalada.

#### 0.0.9 · Modelo intermedio y fixtures

| Tarea | Acotada a |
|---|---|
| 0.0.9-T1 | Definir los tipos del modelo intermedio (TRD §4) |
| 0.0.9-T2 | Armar fixtures Elyx mínimos: stack, texto, forma, SVG, imagen, token, componente, code component |
| 0.0.9-T3 | Guardar las salidas reales del CLI de esos fixtures |

**Criterios de salida:** modelo escrito y fixtures listos para las series siguientes. Los prototipos no se importan desde el plugin final.

### Serie 0.1 · Descubrimiento de proyecto y CLI

#### 0.1.0 · Selector de carpeta

| Tarea | Acotada a |
|---|---|
| 0.1.0-T1 | Comando que abre el selector de carpeta |
| 0.1.0-T2 | Cancelar sin tocar el documento |

**Requisitos:** RF-01.
**Criterios de salida:** se puede elegir o cancelar una carpeta.

#### 0.1.1 · Detectar `elyx.json`

| Tarea | Acotada a |
|---|---|
| 0.1.1-T1 | Reconocer `elyx.json` en la carpeta elegida |
| 0.1.1-T2 | Mensaje si no existe |

**Requisitos:** RF-02.
**Criterios de salida:** un proyecto válido se reconoce y una carpeta cualquiera se rechaza con mensaje.

#### 0.1.2 · Proyectos anidados

| Tarea | Acotada a |
|---|---|
| 0.1.2-T1 | Buscar `elyx.json` en subcarpetas |
| 0.1.2-T2 | Devolver la lista cuando hay más de uno |

**Requisitos:** RF-03.
**Criterios de salida:** un monorepo de prueba lista sus proyectos. **[verificar]** workspaces de Elyx.

#### 0.1.3 · Detectar el binario

| Tarea | Acotada a |
|---|---|
| 0.1.3-T1 | Buscar `ELYX_BINARY`, `PATH`, instalación npm y bundle de la app, en el orden del TRD |
| 0.1.3-T2 | Informar cuál se eligió y de dónde salió |

**Requisitos:** RF-04.
**Criterios de salida:** con el CLI instalado, el plugin encuentra un binario y dice el origen.

#### 0.1.4 · Versión y diagnóstico del CLI

| Tarea | Acotada a |
|---|---|
| 0.1.4-T1 | Ejecutar `elyx -V` y guardar la versión |
| 0.1.4-T2 | Distinguir ausente, no ejecuta y desactualizado |

**Requisitos:** RF-05.
**Criterios de salida:** cada fallo tiene mensaje propio. La versión mínima sigue **[pendiente D-15]**; hasta entonces solo se detecta que el binario responde.

#### 0.1.5 · Configuración del proyecto

| Tarea | Acotada a |
|---|---|
| 0.1.5-T1 | Llamar `elyx project-config` sobre el proyecto elegido |
| 0.1.5-T2 | Tratar código de salida `1` como error visible |

**Requisitos:** RF-06.
**Criterios de salida:** una configuración inválida no se trata como válida.

#### 0.1.6 · Diagnósticos del proyecto

| Tarea | Acotada a |
|---|---|
| 0.1.6-T1 | Ejecutar `elyx diagnostics` y leer el JSON |
| 0.1.6-T2 | Separar avisos de errores que impiden leer |

**Requisitos:** RF-05, RF-63.
**Criterios de salida:** los diagnósticos llegan al estado del plugin. **[verificar]** cuáles bloquean.

#### 0.1.7 · Recordar la última carpeta

| Tarea | Acotada a |
|---|---|
| 0.1.7-T1 | Guardar la última carpeta válida |
| 0.1.7-T2 | Ofrecerla al reabrir, con opción de cambiarla |

**Requisitos:** RF-07.
**Criterios de salida:** reabrir el plugin recuerda la carpeta.

#### 0.1.8 · Ejecución segura del CLI

| Tarea | Acotada a |
|---|---|
| 0.1.8-T1 | Pasar argumentos como lista |
| 0.1.8-T2 | Cubrir rutas con espacios y caracteres especiales |

**Requisitos:** RNF-07.
**Criterios de salida:** una ruta con espacios funciona y no se interpreta como otro comando.

#### 0.1.9 · Cierre de descubrimiento

| Tarea | Acotada a |
|---|---|
| 0.1.9-T1 | Unir carpeta, proyecto, binario y diagnósticos en un solo resultado |
| 0.1.9-T2 | Prueba manual con un proyecto real, por ejemplo el repo de Mock si está en Elyx |

**Requisitos:** RF-01 a RF-07.
**Criterios de salida:** el plugin sabe qué proyecto y qué CLI usará, o por qué no puede.

### Serie 0.2 · Catálogo y selector visual

#### 0.2.0 · Panel base

| Tarea | Acotada a |
|---|---|
| 0.2.0-T1 | Abrir el panel desde el menú |
| 0.2.0-T2 | Estados sin carpeta y diagnóstico, todavía simples |

**Requisitos:** RF-10.
**Criterios de salida:** el panel abre y cierra dentro de Sketch.

#### 0.2.1 · Listar archivos `.elyx`

| Tarea | Acotada a |
|---|---|
| 0.2.1-T1 | Enumerar archivos `.elyx` del proyecto |
| 0.2.1-T2 | Mostrarlos agrupados en el panel |

**Requisitos:** RF-11.
**Criterios de salida:** los archivos del fixture aparecen por nombre.

#### 0.2.2 · Listar elementos de cada archivo

| Tarea | Acotada a |
|---|---|
| 0.2.2-T1 | Obtener pantallas, bloques y componentes |
| 0.2.2-T2 | Guardar `sourceRef` de cada uno |

**Requisitos:** RF-11.
**Criterios de salida:** cada elemento importable tiene referencia estable. **[verificar]** cómo se clasifican.

#### 0.2.3 · Búsqueda y filtros

| Tarea | Acotada a |
|---|---|
| 0.2.3-T1 | Buscar por nombre y archivo |
| 0.2.3-T2 | Filtrar por tipo |

**Requisitos:** RF-12.
**Criterios de salida:** filtrar no pierde la selección oculta.

#### 0.2.4 · Selección

| Tarea | Acotada a |
|---|---|
| 0.2.4-T1 | Casilla por elemento |
| 0.2.4-T2 | Seleccionar por archivo, con estado intermedio |
| 0.2.4-T3 | Seleccionar todo y contador |

**Requisitos:** RF-13.
**Criterios de salida:** las tres formas de selección funcionan juntas.

#### 0.2.5 · Ejes de contexto

| Tarea | Acotada a |
|---|---|
| 0.2.5-T1 | Descubrir ejes y valores con la fuente confirmada en 0.0.4 |
| 0.2.5-T2 | Mostrar un control por eje |

**Requisitos:** RF-14.
**Criterios de salida:** un fixture con `appearance` y otro con `lang` muestran esos ejes. Si no hay ejes, no se muestra la sección.

#### 0.2.6 · Miniaturas

| Tarea | Acotada a |
|---|---|
| 0.2.6-T1 | Renderizar `elyx render --ref --max-size 320` |
| 0.2.6-T2 | Interruptor para mostrarlas u ocultarlas |
| 0.2.6-T3 | Fallo de una miniatura sin bloquear |

**Requisitos:** RF-15.
**Criterios de salida:** las miniaturas aparecen cuando se activan. El valor por defecto sigue **[pendiente D-19]**.

#### 0.2.7 · Destino y modo en el panel

| Tarea | Acotada a |
|---|---|
| 0.2.7-T1 | Controles de destino |
| 0.2.7-T2 | Controles de modo |

**Requisitos:** RF-16, RF-17.
**Criterios de salida:** la elección llega a la solicitud de importación. No se fija un defecto como decisión (D-06, D-07).

#### 0.2.8 · Bloqueos de importar

| Tarea | Acotada a |
|---|---|
| 0.2.8-T1 | Deshabilitar importar sin selección |
| 0.2.8-T2 | Deshabilitar importar si el CLI no está listo, con el motivo visible |

**Requisitos:** RF-18.
**Criterios de salida:** no se puede lanzar una importación inválida.

#### 0.2.9 · Cierre del selector

| Tarea | Acotada a |
|---|---|
| 0.2.9-T1 | Unir catálogo, selección, contexto, destino y modo en `ImportRequest` |
| 0.2.9-T2 | Prueba manual del panel completo sin crear capas todavía |

**Requisitos:** RF-10 a RF-18.
**Criterios de salida:** la solicitud de importación queda completa y revisable.

### Serie 0.3 · Frames, Stacks y formas

#### 0.3.0 · Adaptador de árbol a modelo

| Tarea | Acotada a |
|---|---|
| 0.3.0-T1 | Convertir el JSON real de `elyx tree` al modelo intermedio |
| 0.3.0-T2 | Pruebas del adaptador con los fixtures de 0.0.9 |

**Requisitos:** RF-25, RF-26.
**Criterios de salida:** los fixtures producen nodos con nombre, caja e hijos.

#### 0.3.1 · Frames de primer nivel

| Tarea | Acotada a |
|---|---|
| 0.3.1-T1 | Crear un `Group.Frame` por pantalla seleccionada |
| 0.3.1-T2 | Aplicar nombre, tamaño y posición |

**Requisitos:** RF-20, RF-25, RF-26.
**Criterios de salida:** la pantalla aparece como Frame editable.

#### 0.3.2 · Frames anidados, Graphics y grupos

| Tarea | Acotada a |
|---|---|
| 0.3.2-T1 | Crear Frames anidados |
| 0.3.2-T2 | Crear `Group.Graphic` y `Group` cuando el nodo lo indique |

**Requisitos:** RF-20, RF-21.
**Criterios de salida:** la jerarquía del fixture se conserva.

#### 0.3.3 · Dirección y alineación del stack

| Tarea | Acotada a |
|---|---|
| 0.3.3-T1 | Mapear dirección horizontal y vertical |
| 0.3.3-T2 | Mapear alineación y justificación |

**Requisitos:** RF-22.
**Criterios de salida:** un stack en fila y uno en columna quedan como stacks nativos.

#### 0.3.4 · Gap y padding

| Tarea | Acotada a |
|---|---|
| 0.3.4-T1 | Mapear gap, incluido gap entre líneas si existe |
| 0.3.4-T2 | Mapear padding por lado |

**Requisitos:** RF-22.
**Criterios de salida:** las separaciones coinciden con el árbol resuelto.

#### 0.3.5 · Sizing

| Tarea | Acotada a |
|---|---|
| 0.3.5-T1 | Mapear fijo, ajustar, llenar y relativo |
| 0.3.5-T2 | Mapear pinning cuando el nodo lo traiga |

**Requisitos:** RF-23.
**Criterios de salida:** cambiar el tamaño del contenedor reacomoda a los hijos como en el diseño.

#### 0.3.6 · Recorte, visibilidad y orden

| Tarea | Acotada a |
|---|---|
| 0.3.6-T1 | Aplicar recorte del contenedor |
| 0.3.6-T2 | Conservar visibilidad y orden de capas |

**Requisitos:** RF-24, RF-25.
**Criterios de salida:** un frame con recorte oculta lo que sale, y el orden coincide.

#### 0.3.7 · Formas básicas

| Tarea | Acotada a |
|---|---|
| 0.3.7-T1 | Rectángulos y óvalos como `ShapePath` |
| 0.3.7-T2 | Tamaño y posición resueltos |

**Requisitos:** RF-30, RF-26.
**Criterios de salida:** las formas se editan por puntos.

#### 0.3.8 · Trazados y radios

| Tarea | Acotada a |
|---|---|
| 0.3.8-T1 | Trazados personalizados |
| 0.3.8-T2 | Radios uniformes y por esquina |

**Requisitos:** RF-30, RF-31.
**Criterios de salida:** los radios coinciden con el fixture.

#### 0.3.9 · Cierre de estructura

| Tarea | Acotada a |
|---|---|
| 0.3.9-T1 | Importar una pantalla con frames, stacks y formas |
| 0.3.9-T2 | Comparar medidas con `elyx render` |

**Requisitos:** RF-20 a RF-26, RF-30, RF-31.
**Criterios de salida:** la estructura es editable y coincide con el render de referencia.

### Serie 0.4 · Texto, estilos, imágenes y SVG

#### 0.4.0 · Texto básico

| Tarea | Acotada a |
|---|---|
| 0.4.0-T1 | Crear `Text` con el contenido |
| 0.4.0-T2 | Familia, peso y tamaño |

**Requisitos:** RF-32.
**Criterios de salida:** el texto se edita y conserva esos atributos.

#### 0.4.1 · Detalle tipográfico

| Tarea | Acotada a |
|---|---|
| 0.4.1-T1 | Interlineado, tracking y alineación |
| 0.4.1-T2 | Color del texto |

**Requisitos:** RF-32.
**Criterios de salida:** el fixture tipográfico coincide.

#### 0.4.2 · Caja de texto

| Tarea | Acotada a |
|---|---|
| 0.4.2-T1 | Tamaño automático |
| 0.4.2-T2 | Tamaño fijo |

**Requisitos:** RF-33.
**Criterios de salida:** ambos modos se distinguen en Sketch.

#### 0.4.3 · Fuentes faltantes

| Tarea | Acotada a |
|---|---|
| 0.4.3-T1 | Detectar si la familia está instalada |
| 0.4.3-T2 | Importar igual y registrar la advertencia |

**Requisitos:** RF-34.
**Criterios de salida:** el informe nombra la fuente. No se elige reemplazo mientras D-16 siga pendiente.

#### 0.4.4 · Fills

| Tarea | Acotada a |
|---|---|
| 0.4.4-T1 | Fill sólido |
| 0.4.4-T2 | Degradados que el árbol traiga |

**Requisitos:** RF-38.
**Criterios de salida:** los fills del fixture se ven en la capa.

#### 0.4.5 · Bordes, sombras, opacidad y blur

| Tarea | Acotada a |
|---|---|
| 0.4.5-T1 | Bordes y opacidad |
| 0.4.5-T2 | Sombras externas e internas, y blur |

**Requisitos:** RF-38, RF-39.
**Criterios de salida:** cada estilo presente en el fixture aparece en Sketch.

#### 0.4.6 · Imágenes

| Tarea | Acotada a |
|---|---|
| 0.4.6-T1 | Resolver la ruta del asset de imagen |
| 0.4.6-T2 | Crear la capa `Image` |

**Requisitos:** RF-35.
**Criterios de salida:** la imagen se ve en su caja.

#### 0.4.7 · SVG

| Tarea | Acotada a |
|---|---|
| 0.4.7-T1 | Leer el SVG del proyecto |
| 0.4.7-T2 | Crear capas vectoriales con `createLayerFromData` |

**Requisitos:** RF-36.
**Criterios de salida:** el icono queda editable como vectores.

#### 0.4.8 · Assets que fallan

| Tarea | Acotada a |
|---|---|
| 0.4.8-T1 | Marcador cuando falta o no se lee un asset |
| 0.4.8-T2 | Advertencia sin abortar el resto |

**Requisitos:** RF-37, RNF-05.
**Criterios de salida:** un asset roto no cancela la pantalla.

#### 0.4.9 · Cierre visual

| Tarea | Acotada a |
|---|---|
| 0.4.9-T1 | Importar una pantalla con texto, estilos, imagen y SVG |
| 0.4.9-T2 | Comparar con `elyx render` del mismo contexto |

**Requisitos:** RF-32 a RF-39.
**Criterios de salida:** la pantalla se puede editar y se parece al render de Elyx.

### Serie 0.5 · Tokens a Color Variables

#### 0.5.0 · Leer tokens

| Tarea | Acotada a |
|---|---|
| 0.5.0-T1 | Ejecutar `elyx tokens` y leer el JSON |
| 0.5.0-T2 | Anotar nombre, tipo, valor y contexto reales |

**Requisitos:** RF-44.
**Criterios de salida:** lista de tokens del fixture, con campos verificados.

#### 0.5.1 · Swatches de color

| Tarea | Acotada a |
|---|---|
| 0.5.1-T1 | Crear un Swatch por token de color |
| 0.5.1-T2 | Conservar el nombre del token |

**Requisitos:** RF-45.
**Criterios de salida:** los swatches aparecen en el documento con esos nombres.

#### 0.5.2 · Valor del contexto activo

| Tarea | Acotada a |
|---|---|
| 0.5.2-T1 | Elegir el valor según el contexto de la importación |
| 0.5.2-T2 | Cubrir un token que cambia entre claro y oscuro |

**Requisitos:** RF-46.
**Criterios de salida:** importar en oscuro usa el color oscuro.

#### 0.5.3 · Vincular fills

| Tarea | Acotada a |
|---|---|
| 0.5.3-T1 | Vincular el fill al swatch cuando el nodo usa ese token |
| 0.5.3-T2 | Comprobar que cambiar el swatch actualiza la capa |

**Requisitos:** RF-47.
**Criterios de salida:** el vínculo existe, no solo el color copiado.

#### 0.5.4 · Vincular bordes, sombras y texto

| Tarea | Acotada a |
|---|---|
| 0.5.4-T1 | Vincular borde y sombra |
| 0.5.4-T2 | Vincular color de texto |

**Requisitos:** RF-47.
**Criterios de salida:** esos estilos siguen al swatch.

#### 0.5.5 · Estilos compartidos

| Tarea | Acotada a |
|---|---|
| 0.5.5-T1 | Crear estilo compartido solo donde el TRD y D-17 lo permitan |
| 0.5.5-T2 | No duplicar estilos idénticos |

**Requisitos:** RF-48.
**Criterios de salida:** si D-17 sigue pendiente, se deja la parte de color en swatches y se pregunta antes de crear estilos compartidos de texto o sombra.

#### 0.5.6 · Swatches existentes

| Tarea | Acotada a |
|---|---|
| 0.5.6-T1 | Reutilizar un swatch con el mismo nombre y el mismo valor |
| 0.5.6-T2 | Si el valor difiere, no pisarlo y reportarlo |

**Requisitos:** RF-49.
**Criterios de salida:** no hay swatches duplicados ni valores pisados.

#### 0.5.7 · Tokens que no son color

| Tarea | Acotada a |
|---|---|
| 0.5.7-T1 | Conservar en el modelo los tokens de longitud y texto |
| 0.5.7-T2 | Aplicar su valor resuelto a la capa, sin inventar un swatch de color |

**Requisitos:** RF-44, RF-48.
**Criterios de salida:** un gap o un texto ligado a token usa el valor resuelto.

#### 0.5.8 · Informe de tokens

| Tarea | Acotada a |
|---|---|
| 0.5.8-T1 | Contar swatches creados y reutilizados |
| 0.5.8-T2 | Registrar conflictos |

**Requisitos:** RF-60.
**Criterios de salida:** el informe interno tiene esos conteos.

#### 0.5.9 · Cierre de tokens

| Tarea | Acotada a |
|---|---|
| 0.5.9-T1 | Importar un fixture con tokens en dos contextos |
| 0.5.9-T2 | Revisar vínculos en Sketch |

**Requisitos:** RF-44 a RF-49.
**Criterios de salida:** nombres, valores y vínculos correctos en cada contexto.

### Serie 0.6 · Symbols, variantes y overrides

#### 0.6.0 · Detectar componentes e instancias

| Tarea | Acotada a |
|---|---|
| 0.6.0-T1 | Leer del árbol qué nodo es instancia y de qué componente |
| 0.6.0-T2 | Separar definición e instancia en el modelo |

**Requisitos:** RF-40, RF-41.
**Criterios de salida:** el fixture de componente queda clasificado.

#### 0.6.1 · Crear masters

| Tarea | Acotada a |
|---|---|
| 0.6.1-T1 | Crear `SymbolMaster` en la página de Symbols |
| 0.6.1-T2 | No duplicar el master del mismo componente en la misma importación |

**Requisitos:** RF-40.
**Criterios de salida:** el master existe y su contenido es editable.

#### 0.6.2 · Crear instancias

| Tarea | Acotada a |
|---|---|
| 0.6.2-T1 | Crear `SymbolInstance` en el lugar de la instancia |
| 0.6.2-T2 | Conservar tamaño y posición |

**Requisitos:** RF-41.
**Criterios de salida:** la instancia apunta a su master.

#### 0.6.3 · Overrides de texto

| Tarea | Acotada a |
|---|---|
| 0.6.3-T1 | Mapear un override de texto |
| 0.6.3-T2 | Comprobar que sigue siendo override |

**Requisitos:** RF-42.
**Criterios de salida:** el texto cambiado se ve solo en esa instancia.

#### 0.6.4 · Overrides anidados y de estilo

| Tarea | Acotada a |
|---|---|
| 0.6.4-T1 | Override de symbol anidado |
| 0.6.4-T2 | Override de color o estilo |

**Requisitos:** RF-42.
**Criterios de salida:** ambos tipos se ven y siguen vinculados al master.

#### 0.6.5 · Overrides que no se pueden mapear

| Tarea | Acotada a |
|---|---|
| 0.6.5-T1 | Detectar el override no soportado |
| 0.6.5-T2 | Aplicar el valor resuelto y advertir |

**Requisitos:** RF-51.
**Criterios de salida:** el aspecto se conserva y el resumen interno lo registra.

#### 0.6.6 · Modo resuelto

| Tarea | Acotada a |
|---|---|
| 0.6.6-T1 | Importar instancias expandidas como capas sueltas |
| 0.6.6-T2 | No crear masters en ese modo |

**Requisitos:** RF-43.
**Criterios de salida:** el resultado se edita sin afectar otras copias.

#### 0.6.7 · Desvincular

| Tarea | Acotada a |
|---|---|
| 0.6.7-T1 | Ofrecer el modo resuelto como forma de no dejar vínculo |
| 0.6.7-T2 | Comprobar que no quedan instancias ligadas |

**Requisitos:** RF-43.
**Criterios de salida:** desvinculado equivale a capas sueltas editables.

#### 0.6.8 · Variantes

| Tarea | Acotada a |
|---|---|
| 0.6.8-T1 | Detectar variantes registradas |
| 0.6.8-T2 | Crear symbols distinguibles por nombre |

**Requisitos:** RF-50.
**Criterios de salida:** cada variante usada se identifica. La agrupación final sigue **[pendiente D-18]**.

#### 0.6.9 · Cierre de componentes

| Tarea | Acotada a |
|---|---|
| 0.6.9-T1 | Importar el fixture en modo vinculado y en modo resuelto |
| 0.6.9-T2 | Revisar masters, instancias y overrides |

**Requisitos:** RF-40 a RF-43, RF-50, RF-51.
**Criterios de salida:** los dos modos cumplen su criterio.

### Serie 0.7 · Code components, contextos y destino

#### 0.7.0 · Detectar code components

| Tarea | Acotada a |
|---|---|
| 0.7.0-T1 | Reconocer una instancia de code component en el árbol o el catálogo |
| 0.7.0-T2 | Marcarla en el selector |

**Requisitos:** RF-52.
**Criterios de salida:** el fixture `.tsx` se distingue de un componente Elyx.

#### 0.7.1 · Render del code component

| Tarea | Acotada a |
|---|---|
| 0.7.1-T1 | Renderizar con `elyx render --ref` y el contexto activo |
| 0.7.1-T2 | Obtener un PNG del tamaño de la instancia |

**Requisitos:** RF-53.
**Criterios de salida:** el PNG corresponde a esa instancia.

#### 0.7.2 · Frame etiquetado

| Tarea | Acotada a |
|---|---|
| 0.7.2-T1 | Crear el Frame con nombre que indique code component |
| 0.7.2-T2 | Insertar la imagen dentro |

**Requisitos:** RF-53.
**Criterios de salida:** el fallback queda agrupado y reconocible.

#### 0.7.3 · Metadatos del code component

| Tarea | Acotada a |
|---|---|
| 0.7.3-T1 | Guardar ruta del `.tsx` y props |
| 0.7.3-T2 | Si no hay metadatos estables, usar nombre o nota y dejarlo dicho |

**Requisitos:** RF-54.
**Criterios de salida:** el origen se puede recuperar después. **[verificar]**

#### 0.7.4 · Contexto en toda la importación

| Tarea | Acotada a |
|---|---|
| 0.7.4-T1 | Pasar el contexto elegido a `tree`, `tokens` y `render` |
| 0.7.4-T2 | Comprobar una pantalla en dos contextos |

**Requisitos:** RF-14, RF-46.
**Criterios de salida:** el resultado cambia con el contexto igual que en Elyx.

#### 0.7.5 · Destino: página actual

| Tarea | Acotada a |
|---|---|
| 0.7.5-T1 | Insertar en la página actual |
| 0.7.5-T2 | Colocar sin tapar contenido existente |

**Requisitos:** RF-16.
**Criterios de salida:** las capas nuevas quedan en esa página y no encima de lo anterior.

#### 0.7.6 · Destino: página nueva

| Tarea | Acotada a |
|---|---|
| 0.7.6-T1 | Crear una página |
| 0.7.6-T2 | Insertar ahí la selección |

**Requisitos:** RF-16.
**Criterios de salida:** la página nueva contiene lo importado.

#### 0.7.7 · Destino: una página por archivo

| Tarea | Acotada a |
|---|---|
| 0.7.7-T1 | Crear una página por cada `.elyx` de la selección |
| 0.7.7-T2 | Poner en cada página solo los elementos de ese archivo |

**Requisitos:** RF-16.
**Criterios de salida:** dos archivos producen dos páginas.

#### 0.7.8 · Progreso y cancelación

| Tarea | Acotada a |
|---|---|
| 0.7.8-T1 | Informar avance por elemento |
| 0.7.8-T2 | Cancelar y registrar lo que alcanzó a entrar |

**Requisitos:** RF-64, RNF-06.
**Criterios de salida:** cancelar no deja un estado mudo.

#### 0.7.9 · Cierre de contextos, destino y fallbacks

| Tarea | Acotada a |
|---|---|
| 0.7.9-T1 | Importar una selección mixta con code component |
| 0.7.9-T2 | Probar los tres destinos |

**Requisitos:** RF-16, RF-52 a RF-55.
**Criterios de salida:** destinos correctos y fallback listado.

### Serie 0.8 · Resumen, reimportación, diagnóstico y empaquetado

#### 0.8.0 · Resumen en el panel

| Tarea | Acotada a |
|---|---|
| 0.8.0-T1 | Mostrar pantallas y capas importadas |
| 0.8.0-T2 | Mostrar Symbols y Swatches creados o reutilizados |

**Requisitos:** RF-60.
**Criterios de salida:** el resumen aparece al terminar.

#### 0.8.1 · Advertencias del resumen

| Tarea | Acotada a |
|---|---|
| 0.8.1-T1 | Listar fallbacks de code components |
| 0.8.1-T2 | Listar fuentes faltantes, advertencias y errores |

**Requisitos:** RF-55, RF-60, RF-63.
**Criterios de salida:** cada tipo de aviso tiene su sección.

#### 0.8.2 · Marca de origen

| Tarea | Acotada a |
|---|---|
| 0.8.2-T1 | Guardar archivo, `sourceRef` y contexto en lo importado |
| 0.8.2-T2 | Leer esa marca después |

**Requisitos:** RF-61.
**Criterios de salida:** se puede saber de dónde vino una capa importada.

#### 0.8.3 · Detectar reimportación

| Tarea | Acotada a |
|---|---|
| 0.8.3-T1 | Comparar la selección con marcas existentes |
| 0.8.3-T2 | Avisar sin borrar ni reemplazar |

**Requisitos:** RF-61, RF-62.
**Criterios de salida:** la segunda importación se detecta. La acción final sigue **[pendiente D-08]**.

#### 0.8.4 · Errores accionables

| Tarea | Acotada a |
|---|---|
| 0.8.4-T1 | Mensajes de CLI, lectura y creación de capas |
| 0.8.4-T2 | Errores parciales separados de éxitos |

**Requisitos:** RF-63, RNF-05.
**Criterios de salida:** un fallo de un nodo no oculta lo que sí se importó.

#### 0.8.5 · Build del bundle

| Tarea | Acotada a |
|---|---|
| 0.8.5-T1 | Generar `.sketchplugin` reproducible |
| 0.8.5-T2 | Instalarlo abriéndolo en Sketch |

**Requisitos:** RF-70.
**Criterios de salida:** el bundle instalado abre el panel.

#### 0.8.6 · Guía de instalación

| Tarea | Acotada a |
|---|---|
| 0.8.6-T1 | Documentar instalación del CLI y del plugin |
| 0.8.6-T2 | Documentar requisitos: Sketch 2025.2+ y CLI de Elyx |

**Requisitos:** RF-71.
**Criterios de salida:** la guía está en el repo y coincide con el build.

#### 0.8.7 · Empaquetado para GitHub Releases

| Tarea | Acotada a |
|---|---|
| 0.8.7-T1 | Preparar el artefacto de release |
| 0.8.7-T2 | No publicar el release |

**Requisitos:** RF-72.
**Criterios de salida:** el artefacto existe localmente o en el flujo preparado. Publicar requiere aprobación de Carlos.

#### 0.8.8 · Guía para contribuir

| Tarea | Acotada a |
|---|---|
| 0.8.8-T1 | Guía que remite a AGENTS.md y a este plan |
| 0.8.8-T2 | No fijar flujo de PR si D-13 sigue pendiente |

**Requisitos:** RF-73.
**Criterios de salida:** una persona nueva sabe qué leer antes de cambiar código.

#### 0.8.9 · Endurecimiento y prueba con proyecto real

| Tarea | Acotada a |
|---|---|
| 0.8.9-T1 | Recorrer los flujos FL-01 a FL-11 con un proyecto Elyx real |
| 0.8.9-T2 | Corregir solo defectos de ese recorrido, en commits separados |
| 0.8.9-T3 | Dejar la licencia sin archivo mientras D-03 siga pendiente |

**Requisitos:** RNF-01 a RNF-10, RF-74.
**Criterios de salida:** lista de defectos cerrados y lista de pendientes que bloquean 1.0.0.

### 1.0.0 · Lanzamiento

| Tarea | Acotada a |
|---|---|
| 1.0.0-T1 | Comprobar que el alcance completo de la v1 está en `main` |
| 1.0.0-T2 | Revisar decisiones pendientes que impidan publicar |
| 1.0.0-T3 | Preparar notas de la versión, sin publicar |

**Criterios de salida:** Carlos revisa y aprueba. No se publica, etiqueta ni distribuye sin su aprobación explícita. La licencia tiene que estar decidida antes de presentar el repo como open source con términos claros (D-03).

## 3. Mapa requisitos → releases

| Requisito | Releases |
|---|---|
| RF-01 | 0.0.3, 0.1.0 |
| RF-02 | 0.1.1 |
| RF-03 | 0.1.2 |
| RF-04 | 0.0.3, 0.1.3 |
| RF-05 | 0.1.4, 0.1.6 |
| RF-06 | 0.1.5 |
| RF-07 | 0.1.7 |
| RF-10 | 0.0.5, 0.2.0 |
| RF-11 | 0.2.1, 0.2.2 |
| RF-12 | 0.2.3 |
| RF-13 | 0.2.4 |
| RF-14 | 0.2.5, 0.7.4 |
| RF-15 | 0.2.6 |
| RF-16 | 0.2.7, 0.7.5, 0.7.6, 0.7.7 |
| RF-17 | 0.2.7, 0.6.6 |
| RF-18 | 0.2.8 |
| RF-20 | 0.0.6, 0.3.1, 0.3.2 |
| RF-21 | 0.3.2 |
| RF-22 | 0.0.6, 0.3.3, 0.3.4 |
| RF-23 | 0.3.5 |
| RF-24 | 0.3.6 |
| RF-25 | 0.3.0, 0.3.1, 0.3.6 |
| RF-26 | 0.3.0, 0.3.1, 0.3.7 |
| RF-30 | 0.3.7, 0.3.8 |
| RF-31 | 0.3.8 |
| RF-32 | 0.4.0, 0.4.1 |
| RF-33 | 0.4.2 |
| RF-34 | 0.0.7, 0.4.3 |
| RF-35 | 0.0.7, 0.4.6 |
| RF-36 | 0.0.7, 0.4.7 |
| RF-37 | 0.4.8 |
| RF-38 | 0.4.4, 0.4.5 |
| RF-39 | 0.4.5 |
| RF-40 | 0.0.8, 0.6.0, 0.6.1 |
| RF-41 | 0.6.2 |
| RF-42 | 0.0.8, 0.6.3, 0.6.4 |
| RF-43 | 0.6.6, 0.6.7 |
| RF-44 | 0.5.0, 0.5.7 |
| RF-45 | 0.0.8, 0.5.1 |
| RF-46 | 0.5.2, 0.7.4 |
| RF-47 | 0.5.3, 0.5.4 |
| RF-48 | 0.5.5, 0.5.7 |
| RF-49 | 0.5.6 |
| RF-50 | 0.6.8 |
| RF-51 | 0.6.5 |
| RF-52 | 0.7.0 |
| RF-53 | 0.7.1, 0.7.2 |
| RF-54 | 0.7.3 |
| RF-55 | 0.7.9, 0.8.1 |
| RF-60 | 0.8.0, 0.8.1 |
| RF-61 | 0.8.2, 0.8.3 |
| RF-62 | 0.8.3 |
| RF-63 | 0.1.6, 0.8.4 |
| RF-64 | 0.7.8 |
| RF-70 | 0.0.1, 0.8.5 |
| RF-71 | 0.8.6 |
| RF-72 | 0.8.7 |
| RF-73 | 0.8.8 |
| RF-74 | 0.8.9, 1.0.0 |
| RNF-05 | 0.4.8, 0.8.4 |
| RNF-06 | 0.7.8 |
| RNF-07 | 0.0.2, 0.1.8 |

## 4. Estrategia de pruebas

### 4.1 Pirámide

- Pruebas del adaptador JSON → modelo, sin Sketch.
- Pruebas de descubrimiento de carpeta y binario, con fixtures de carpetas.
- Pruebas manuales dentro de Sketch para capas, stacks, swatches y symbols.
- Comparación visual contra `elyx render`.

### 4.2 Reglas

- Una salida real del CLI vale más que un campo supuesto.
- No se marca lista una release de importación sin abrir el resultado en Sketch.
- Si Sketch o el CLI no están en la máquina donde se trabaja, se reporta qué quedó sin verificar.

### 4.3 Matriz manual

| Prueba | Serie |
|---|---|
| El plugin ejecuta `elyx -V` | 0.0 |
| Carpeta, `elyx.json` y diagnóstico | 0.1 |
| Selección, búsqueda, contexto y miniaturas | 0.2 |
| Frame, stack y forma editables | 0.3 |
| Texto, estilo, imagen y SVG | 0.4 |
| Swatch vinculado en claro y oscuro | 0.5 |
| Symbol con override y modo resuelto | 0.6 |
| Code component como imagen y tres destinos | 0.7 |
| Resumen, reimportación avisada y bundle instalable | 0.8 |

## 5. Riesgos y planes B

| Riesgo | Plan B |
|---|---|
| El plugin no puede lanzar procesos | Detenerse en 0.0.2 y preguntar a Carlos antes de cambiar la arquitectura |
| Sketch no ve el `PATH` del CLI | Buscar rutas conocidas; si hace falta, permitir indicar el binario, preguntando antes |
| El JSON no trae un dato necesario | Ver si otro comando del CLI lo da; no parsear todo el lenguaje sin decisión |
| Un override no existe en Sketch | Valor resuelto y advertencia |
| SVG no editable | Advertir; fallback de imagen solo para ese nodo, dicho en el resumen |

## 6. Lista de lanzamiento

- Alcance de RF-01 a RF-74 cubierto.
- Bundle instalable.
- Guía de instalación y guía para contribuir.
- Resumen fiel, incluida la lista de fallbacks.
- Decisiones que bloquean publicación revisadas con Carlos: licencia (D-03), idioma de la interfaz (D-04), y las de comportamiento por defecto si siguen abiertas.
- Sin publicación sin aprobación explícita.

## 7. Roles

- **Carlos** decide producto, diseño, licencia y publicación.
- **Orquestador preferido:** Gemini Neon.
- **Subagentes:** solo Muse Ember 1.1 y DeepSeek V4.1 Flash 1214, en paralelo cuando las tareas sean independientes.
- Nadie asume una decisión pendiente.
