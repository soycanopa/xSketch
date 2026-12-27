# xSketch: brief maestro del proyecto

*Versión 0.1 · 27 de diciembre de 2026 · Autor: Carlos Andres Orozco P. (Dosmas Estudio) · Estado: borrador para revisión*

> Este documento es la **fuente única de verdad** del proyecto. Los demás documentos lo desarrollan y no lo contradicen: [PRD](./PRD.md) · [TRD](./TRD.md) · [UX-UI](./UX-UI.md) · [FLOWS](./FLOWS.md) · [IMPLEMENTATION](./IMPLEMENTATION.md) · [AGENTS](../AGENTS.md) · [README](../README.md).
>
> Todo lo que Carlos no ha decidido aparece como **propuesta**, marcado con **[pendiente]** y un ID de decisión (`D-xx`). La lista completa está en el Apéndice A del PRD. Lo técnico que no se ha comprobado contra documentación oficial o contra una salida real va marcado **[verificar]**.

---

## 1. El nombre

**xSketch**, decidido por Carlos el 27 de diciembre de 2026 (D-01 resuelta). Es un plugin de Sketch, no una app independiente.

**[pendiente D-10]** nombre visible en el menú de Plugins, ícono y posible conflicto del nombre.

## 2. Visión del producto

xSketch es un plugin **open source** para Sketch en macOS que lee un proyecto de **Elyx Design** y lo recrea dentro de Sketch como **capas nativas y editables**. La persona elige la carpeta del repositorio, ve las pantallas, bloques y componentes, selecciona lo que necesita y lo importa sin redibujar.

**[pendiente D-20]** validar este párrafo de visión con palabras de Carlos.

## 3. El problema

Carlos diseña en Elyx y también trabaja en Sketch. Pasar un diseño de Elyx a Sketch a mano implica reconstruir frames, stacks, textos, estilos y componentes. Una exportación a PNG sirve para mirar, no para editar: la documentación de Elyx describe la exportación visual como PNG.

**[pendiente D-21]** problema descrito con palabras de Carlos.

## 4. La propuesta de valor

- **Editable de verdad:** el resultado son capas de Sketch, no una imagen plana, salvo el fallback documentado de los code components.
- **Selección visual:** se importa lo que se necesita, no el proyecto entero a ciegas.
- **Fiel al diseño resuelto:** se parte del árbol que ya resuelve el CLI de Elyx (imports, herencia, overrides, tokens y layout), no de una reinterpretación del texto fuente.
- **Local:** la carpeta y el CLI viven en el Mac.
- **Abierto:** el proyecto es open source y su documentación vive en `soycanopa/xSketch`.

## 5. El concepto central

El usuario abre xSketch en Sketch, elige la **carpeta del proyecto Elyx**, revisa el **catálogo** agrupado por archivo, pantalla, bloque y componente, ajusta el **contexto** si el proyecto lo tiene, elige **destino** y **modo**, e importa. xSketch crea las capas y muestra un **resumen**.

## 6. Plataformas

- **v1: plugin de Sketch para macOS**, Sketch **2025.2 o posterior**.
- Depende del **CLI de Elyx** instalado en el mismo Mac.
- **[pendiente D-05]** versión mínima de macOS y si se soportan Mac con Intel. La documentación del CLI de Elyx indica que el CLI corre en macOS con Apple silicon.

## 7. Capacidades de la v1

Carlos pidió meter **todo en v1**, que es la versión final a la que se llegaría (27 de diciembre de 2026, D-02 resuelta).

1. **Descubrimiento:** selector de carpeta, detección de `elyx.json` (incluidos workspaces o monorepos anidados), detección del binario `elyx` (`ELYX_BINARY`, `PATH`, `@elyx-design/cli`, bundle de la app Elyx) y diagnóstico si falta o está desactualizado.
2. **Selector visual** dentro de Sketch: árbol agrupado, búsqueda, filtros, casillas individuales, selección por archivo y selección de todo, ejes de contexto, miniaturas opcionales, destino y modo.
3. **Recreación nativa:** Frames anidados, Graphics, grupos, stacks, formas, texto, imágenes, SVG, fills, bordes, sombras, opacidad y blur.
4. **Tokens** hacia Color Variables (`Swatches`) y estilos compartidos cuando aplica, conservando nombres y el valor del contexto activo.
5. **Componentes, variantes y overrides:** Symbols vinculados, con opción de desvincular o dejar capas resueltas.
6. **Code components:** imagen renderizada dentro de un Frame etiquetado, con metadatos del `.tsx` y sus props.
7. **Resumen posterior, conciencia de reimportación y diagnósticos.**
8. **Empaquetado open source:** bundle `.sketchplugin`, guía de instalación, GitHub Releases y guía para contribuir.

## 8. Principios (propuesta)

1. **Editable antes que parecido.** Una imagen solo reemplaza capas cuando Elyx no entrega capas internas.
2. **El CLI de Elyx es la fuente del diseño resuelto.** No se reimplementa el lenguaje `.elyx`.
3. **No destruir lo que ya está en el documento.**
4. **Decir qué no se pudo traducir.** El resumen nombra fallbacks, fuentes faltantes y advertencias.
5. **Releases pequeñas.** Cada release entrega algo que se puede probar dentro de Sketch.
6. **No inventar decisiones.** Lo abierto queda **[pendiente]**.

## 9. Audiencia

Diseñadores y desarrolladores que diseñan en Elyx y necesitan el resultado editable en Sketch. Carlos es el primer usuario: necesita este plugin. **[pendiente D-22]** perfil más detallado y si el público open source incluye equipos que ya tienen librerías en Sketch.

## 10. Modelo y licencia

- El proyecto es **open source** (D-02).
- **[pendiente D-03]** licencia. El repositorio público `soycanopa/circulo` incluye un archivo `LICENSE` con licencia MIT, pero Carlos no confirmó una licencia para xSketch. No se asume MIT.
- No hay modelo de pago planteado.

## 11. Privacidad

- Los archivos Elyx y el documento de Sketch se quedan en el Mac.
- xSketch llama al CLI local. No necesita cuenta.
- **[pendiente D-14]** telemetría: ninguna decidida. Propuesta: no incluirla.

## 12. Lo que no es

- No es un exportador de Sketch hacia Elyx.
- No es un editor de Elyx dentro de Sketch.
- No convierte code components de React en vectores editables.
- No promete sincronización en vivo entre el archivo `.elyx` y Sketch. La reimportación, si existe, es una acción del usuario **[pendiente D-08]**.
- **[pendiente D-23]** otras exclusiones.

## 13. Estado actual

- 27 de diciembre de 2026: Carlos describió la idea de un plugin de Sketch que lea la carpeta o el diseño hecho en Elyx y lo recree editable. Pidió cuajarla porque la necesita, definirla como los otros proyectos, meter todo en v1, hacerla open source y crear el repositorio `soycanopa/xSketch` con la documentación ordenada: `README.md` y `AGENTS.md` en la raíz, el resto en `docs/`, con commits granulares en `main`.
- No hay código todavía.

## 14. Riesgos principales

- **Ejecutar el CLI desde un plugin de Sketch.** Hay que comprobar qué mecanismo funciona en Sketch 2025.2 (por ejemplo `child_process` de skpm o `NSTask`) **[verificar]**.
- **Forma real del JSON** de `elyx tree` y `elyx tokens`: los nombres de campos se confirman con salidas reales **[verificar]**.
- **Fidelidad de stacks, texto y overrides** al pasarlos a la API de Sketch.
- **Symbols y variantes:** reconstruir la relación de instancia sin perder overrides.
- **Code components:** solo pueden entrar como imagen.
- **Licencia sin decidir** (D-03).

## 15. Próximos pasos sugeridos

1. Revisar esta documentación y cerrar D-03 (licencia), D-04 (idioma de la interfaz) y D-06 a D-08 (modo, destino y reimportación).
2. Empezar por la serie 0.0.x con los prototipos de riesgo, en especial ejecutar el CLI desde Sketch y leer `elyx tree`.
