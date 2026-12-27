# xSketch: FLOWS (flujos de usuario)

*Versión 0.1 · 27 de diciembre de 2026 · Borrador para revisión de Carlos*

> Fuente única de verdad: [`xsketch-brief.md`](./xsketch-brief.md). Requisitos: [PRD](./PRD.md) (`RF-xx`). Pantallas: [UX-UI](./UX-UI.md) (`PA-xx`). Técnica: [TRD](./TRD.md).
>
> Los diagramas están en Mermaid. Las partes sin definir llevan **[pendiente]** y su ID `D-xx`.

## Índice

| ID | Flujo | Requisitos | Pantallas |
|---|---|---|---|
| FL-01 | Abrir el plugin y elegir carpeta | RF-01, RF-07, RF-10 | PA-01, PA-02, PA-03 |
| FL-02 | Reconocer el proyecto y el CLI | RF-02, RF-03, RF-04, RF-05, RF-06 | PA-04, PA-05 |
| FL-03 | Explorar y seleccionar | RF-11, RF-12, RF-13, RF-15 | PA-06 |
| FL-04 | Elegir contexto, destino y modo | RF-14, RF-16, RF-17 | PA-07 |
| FL-05 | Importar capas resueltas | RF-20 a RF-39, RF-43 | PA-08, PA-09 |
| FL-06 | Importar con Symbols vinculados | RF-40, RF-41, RF-42, RF-50, RF-51 | PA-08, PA-09 |
| FL-07 | Importar tokens | RF-44 a RF-49 | PA-09 |
| FL-08 | Code components | RF-52 a RF-55 | PA-06, PA-09 |
| FL-09 | Ver el resumen | RF-60, RF-63 | PA-09 |
| FL-10 | Reimportar | RF-61, RF-62 | PA-10 |
| FL-11 | Cancelar | RF-01, RF-64 | PA-03, PA-08 |
| FL-12 | Instalar el plugin | RF-70, RF-71 | — |

---

## FL-01 · Abrir el plugin y elegir carpeta

~~~mermaid
flowchart TD
  A[Plugins, xSketch] --> B[Panel]
  B --> C{¿Hay carpeta recordada?}
  C -- Sí --> D[Ofrecer la última carpeta u otra]
  C -- No --> E[Elegir carpeta]
  D --> F[Selector de carpeta]
  E --> F
  F -- Cancela --> B
  F -- Elige --> G[Reconocer proyecto]
~~~

1. El usuario abre el comando del plugin.
2. Si hay una carpeta recordada, puede usarla o elegir otra.
3. El selector solo acepta carpetas.
4. Cancelar no cambia el documento.

## FL-02 · Reconocer el proyecto y el CLI

~~~mermaid
flowchart TD
  A[Carpeta elegida] --> B{¿elyx.json aquí o anidado?}
  B -- No --> C[Diagnóstico: no es un proyecto]
  B -- Varios --> D[Elegir proyecto]
  B -- Uno --> E[Detectar CLI]
  D --> E
  E --> F{¿CLI usable?}
  F -- No --> G[Diagnóstico del CLI]
  F -- Sí --> H[Leer catálogo]
~~~

1. Buscar `elyx.json` en la carpeta y en subcarpetas.
2. Si hay varios, pedir cuál.
3. Detectar el binario y leer `elyx -V`.
4. Si falta o no sirve, mostrar el diagnóstico y no continuar a importar.
5. Si el proyecto tiene errores de configuración, mostrarlos.

## FL-03 · Explorar y seleccionar

1. El panel lista archivos y sus elementos.
2. El usuario busca o filtra.
3. Marca elementos, un archivo o todo.
4. Si activa miniaturas, el plugin pide `elyx render` por elemento visible, con el contexto actual.
5. Una miniatura fallida deja un hueco y no bloquea.

## FL-04 · Elegir contexto, destino y modo

1. Si hay ejes de contexto, el usuario elige un valor por eje.
2. Elige destino: página actual, página nueva o una página por archivo.
3. Elige modo: Symbols vinculados o capas resueltas.
4. Mientras D-06 y D-07 estén pendientes, la importación no asume un valor por defecto como si Carlos lo hubiera decidido. Propuesta: exigir la elección si no hay valor guardado de una sesión anterior. **[pendiente]**

## FL-05 · Importar capas resueltas

~~~mermaid
flowchart TD
  A[Importar] --> B[elyx tree depth full con contexto]
  B --> C[Modelo intermedio]
  C --> D[Crear destino]
  D --> E[Crear contenedores y stacks]
  E --> F[Crear formas, texto, imágenes y SVG]
  F --> G[Aplicar estilos]
  G --> H[Resumen]
~~~

1. Por cada elemento seleccionado se pide el árbol con `--depth full` y el contexto elegido.
2. Se crea el destino.
3. Se recrean jerarquía, layout, primitivas y estilos.
4. Un nodo que falla se anota y se sigue con el resto (RNF-05).

## FL-06 · Importar con Symbols vinculados

1. Se identifican componentes usados por la selección.
2. Se crean masters en la página de Symbols, una vez por componente.
3. Las instancias se crean como `SymbolInstance`.
4. Se aplican overrides de texto, symbols anidados y color o estilo.
5. Si un override no se puede mapear, se usa el valor resuelto y se advierte.
6. Las variantes siguen D-18 cuando se defina; mientras tanto se registran como symbols distinguibles por nombre, marcado como propuesta.

## FL-07 · Importar tokens

1. Se leen los tokens del proyecto.
2. Los tokens de color pasan a Swatches con el nombre del token y el valor del contexto activo.
3. Las capas ligadas a ese token quedan vinculadas al swatch.
4. Si ya existe un swatch con ese nombre y otro valor, se reporta y no se pisa (D-08 / RF-49).

## FL-08 · Code components

1. El catálogo marca los code components.
2. Al importar, se renderiza la instancia con `elyx render --ref`.
3. Se crea un Frame etiquetado y dentro la imagen.
4. Se guardan ruta del `.tsx` y props cuando haya dónde hacerlo.
5. El resumen los lista como fallback.

## FL-09 · Ver el resumen

1. Al terminar, el panel muestra el resumen.
2. El usuario puede volver al catálogo, con la misma carpeta, o cerrar.
3. Si hubo errores parciales, el resumen los separa de lo importado.

## FL-10 · Reimportar

~~~mermaid
flowchart TD
  A[Importar selección] --> B{¿Ese origen ya está en el documento?}
  B -- No --> C[Importar]
  B -- Sí --> D[Avisar]
  D --> E{D-08 pendiente}
  E --> F[Importar aparte o cancelar]
  C --> G[Resumen]
  F --> G
~~~

No se borra la importación anterior mientras D-08 siga abierta.

## FL-11 · Cancelar

- Cancelar el selector de carpeta vuelve atrás sin cambios.
- Cancelar una importación detiene el trabajo pendiente y el resumen dice qué alcanzó a crearse (RF-64).
- Cerrar el panel durante la importación pide confirmación. Propuesta.

## FL-12 · Instalar el plugin

1. Instalar el CLI de Elyx y comprobar `elyx -V`.
2. Obtener `xSketch.sketchplugin` desde GitHub Releases cuando exista.
3. Abrirlo para instalarlo en Sketch.
4. Abrir un documento y lanzar el comando.

La guía pública se escribe en la serie 0.8. Publicar el release requiere aprobación de Carlos.

## Casos límite transversales

| Caso | Comportamiento |
|---|---|
| Carpeta sin `elyx.json` | Diagnóstico, sin importar |
| Varios `elyx.json` | El usuario elige |
| CLI ausente o roto | Diagnóstico, importar deshabilitado |
| Ruta con espacios | Se pasa como argumento único |
| Proyecto con errores de Elyx | Se muestran; **[verificar]** cuáles bloquean |
| Selección vacía | Importar deshabilitado |
| Miniatura fallida | Hueco en la fila; se puede importar |
| Fuente faltante | Se importa y se avisa |
| SVG no interpretable | Marcador y advertencia |
| Code component | Imagen en Frame etiquetado |
| Override no mapeable | Valor resuelto y advertencia |
| Swatch existente con otro valor | No se pisa; se reporta |
| Origen ya importado | Aviso; no se borra lo anterior |
| Cancelación a mitad | Resumen de lo que sí entró |
| Archivo `.elyx` sin elementos visuales | Aparece vacío o no aparece; **[verificar]** |
