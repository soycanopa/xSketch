# xSketch: UX-UI (panel, estados e interacciones)

*Versión 0.1 · 27 de diciembre de 2026 · Borrador para revisión de Carlos*

> Fuente única de verdad: [`xsketch-brief.md`](./xsketch-brief.md). Requisitos: [PRD](./PRD.md). Flujos: [FLOWS](./FLOWS.md).
>
> xSketch vive **dentro de Sketch**, en un panel. No tiene ventana propia fuera de Sketch. El diseño visual del panel es de Carlos. **[pendiente D-04]** idioma de la interfaz. **[pendiente D-10]** ícono y nombre visible en el menú.
>
> Los textos de esta especificación están en español para definir el contenido. No fijan el idioma final de la UI.

---

## 1. Principios de diseño

1. **Pocos pasos:** elegir carpeta, elegir qué importar, importar.
2. **Se ve lo que se va a traer:** nombres claros y miniaturas opcionales.
3. **El estado del CLI es visible** antes de importar.
4. **Nada destructivo en silencio.**
5. **El resumen dice la verdad**, incluidos los fallbacks.

## 2. Fundamentos visuales

### 2.1 Color, tipografía y espaciado

**[pendiente]** tokens visuales del panel. Propuesta: seguir la apariencia clara y oscura de Sketch, con controles nativos de macOS cuando el WebView lo permita, sin inventar una marca aparte.

### 2.2 Iconografía

Iconos simples para archivo, pantalla, bloque, componente y code component. **[pendiente D-10]** ícono del plugin.

### 2.3 Movimiento

Sin animaciones decorativas. Un indicador de progreso basta mientras corre el CLI.

### 2.4 Modo claro y oscuro

El panel sigue el tema de Sketch. **[verificar]** cómo leer ese tema desde el plugin.

## 3. Mapa de pantallas

| ID | Pantalla | Requisitos |
|---|---|---|
| PA-01 | Entrada desde el menú Plugins | RF-10 |
| PA-02 | Estado inicial: sin carpeta | RF-01 |
| PA-03 | Selector de carpeta del sistema | RF-01 |
| PA-04 | Diagnóstico del CLI o del proyecto | RF-02, RF-03, RF-05 |
| PA-05 | Selector de proyecto, si hay varios `elyx.json` | RF-03 |
| PA-06 | Catálogo y selección | RF-11, RF-12, RF-13, RF-15 |
| PA-07 | Contextos, destino y modo | RF-14, RF-16, RF-17 |
| PA-08 | Progreso de importación | RNF-06, RF-64 |
| PA-09 | Resumen | RF-60, RF-61, RF-63 |
| PA-10 | Reimportación detectada | RF-61, RF-62 |

## 4. Pantallas

### PA-01 · Entrada desde el menú

- Comando en **Plugins → xSketch**. Nombre visible **[pendiente D-10]**.
- Atajo **[pendiente D-09]**.
- Abre el panel. No modifica el documento.

### PA-02 · Sin carpeta

- Acción principal: **Elegir carpeta…**
- Si hay una carpeta recordada (RF-07), se ofrece abrirla o elegir otra.
- Texto breve: el plugin lee un proyecto de Elyx y crea capas editables.

### PA-03 · Selector de carpeta

- Diálogo del sistema para carpetas (`NSOpenPanel`).
- Cancelar vuelve a PA-02 o al catálogo anterior, sin cambios.

### PA-04 · Diagnóstico

Estados:

| Estado | Qué se muestra | Qué puede hacer el usuario |
|---|---|---|
| No hay `elyx.json` | La carpeta no parece un proyecto Elyx | Elegir otra carpeta |
| `elyx.json` con errores | El error que reporta el CLI | Elegir otra carpeta o corregir el proyecto fuera del plugin |
| CLI no encontrado | Dónde se buscó | Ver la indicación de instalación y reintentar |
| CLI no ejecuta | Código o mensaje | Reintentar |
| CLI desactualizado | Versión encontrada y mínima cuando D-15 esté decidida | Actualizar el CLI y reintentar |
| Proyecto con diagnósticos | Lista resumida | Continuar si los errores no impiden leer, o detenerse si impiden. **[verificar]** qué diagnósticos bloquean |

### PA-05 · Varios proyectos

- Lista de proyectos encontrados, con ruta relativa.
- El usuario elige uno.
- Si solo hay uno, esta pantalla no aparece.

### PA-06 · Catálogo

- Lista o árbol agrupado por archivo.
- Dentro de cada archivo: pantallas, bloques y componentes, con una marca distinta para code components.
- Buscador arriba.
- Filtros por tipo.
- Casilla por elemento, casilla por archivo y **Seleccionar todo**.
- La casilla de archivo tiene estado intermedio si solo hay parte seleccionada.
- Miniaturas opcionales. **[pendiente D-19]** si empiezan activadas.
- Contador de seleccionados.
- Acción **Importar**, deshabilitada si no hay selección o el CLI no está listo (RF-18).
- Acción para cambiar de carpeta.

### PA-07 · Opciones de importación

Puede ser una columna del mismo panel, no una ventana aparte. Propuesta.

- **Contexto:** un control por eje descubierto. Si el proyecto no define ejes, no se muestra la sección.
- **Destino:** página actual, página nueva, una página por archivo. Sin valor preseleccionado presentado como decisión de Carlos mientras D-07 siga pendiente. La UI puede dejar la elección obligatoria.
- **Modo:** Symbols vinculados, o capas resueltas. Igual criterio con D-06.

### PA-08 · Progreso

- Qué se está haciendo: leyendo, renderizando miniaturas, creando capas.
- Avance por elemento cuando se pueda contar.
- **Cancelar** (RF-64).
- El panel no se cierra solo al terminar: pasa al resumen.

### PA-09 · Resumen

Secciones, solo si tienen contenido:

- Importado: pantallas y cantidad de capas.
- Symbols creados o reutilizados.
- Swatches creados o reutilizados.
- Code components importados como imagen.
- Fuentes faltantes.
- Advertencias.
- Errores.

Acciones: **Volver al catálogo** y **Cerrar**.

### PA-10 · Reimportación detectada

- Avisa que ese origen ya se importó, con archivo, referencia y contexto.
- Mientras D-08 esté pendiente, no ofrece reemplazar ni borrar. Ofrece importar como copia aparte o cancelar, y deja dicho que la regla final está pendiente. Si Carlos prefiere otra salida provisional, se ajusta.

## 5. Componentes del panel

| Componente | Uso |
|---|---|
| Botón principal | Elegir carpeta, importar |
| Botón secundario | Cambiar carpeta, volver, cerrar, cancelar |
| Buscador | Filtrar el catálogo |
| Filtro de tipo | Pantallas, bloques, componentes, code components |
| Fila de archivo | Nombre, casilla, conteo |
| Fila de elemento | Casilla, nombre, tipo, miniatura opcional |
| Selector de contexto | Un eje, sus valores |
| Grupo de destino | Tres opciones |
| Grupo de modo | Dos opciones |
| Barra de progreso | Importación y miniaturas |
| Aviso | Diagnóstico o advertencia |
| Lista de resumen | Conteos y detalles |

## 6. Interacciones clave

- Buscar no borra la selección de elementos que quedan ocultos. El contador sigue contando lo seleccionado.
- Cambiar un contexto actualiza miniaturas si están visibles, y se usa en la importación.
- Cambiar de carpeta limpia el catálogo y la selección.
- Cerrar el panel durante una importación pide confirmación. Propuesta.
- El documento de Sketch no cambia hasta que empieza la importación.

## 7. Textos

Tono claro y directo. Ejemplos de contenido, no de idioma final:

- "Elige la carpeta del proyecto de Elyx."
- "No encontré elyx.json en esta carpeta."
- "No encontré el CLI de Elyx. Instala @elyx-design/cli y vuelve a intentar."
- "3 code components se importaron como imagen."
- "Falta la fuente Inter. El texto se importó igual."

## 8. Atajos

**[pendiente D-09]** atajo para abrir el plugin. Dentro del panel, propuesta: Escape cierra si no hay importación en curso, y Enter no importa si no hay selección.

## 9. Accesibilidad

- Casillas y botones con nombre accesible.
- Foco visible.
- El estado intermedio de una casilla se anuncia.
- El progreso y los errores no dependen solo del color.
- Contraste suficiente en tema claro y oscuro.

## 10. Pendientes de diseño

- Idioma de la interfaz (D-04).
- Ícono y nombre en el menú (D-10).
- Valores por defecto de modo, destino y miniaturas (D-06, D-07, D-19).
- Diseño visual definitivo del panel.
