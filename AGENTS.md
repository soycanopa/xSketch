# AGENTS.md: reglas para quien escribe código en xSketch

*Versión 0.1 · 27 de diciembre de 2026 · Aplica a personas y a agentes de código (IA) · Nombre: xSketch*

> Fuente única de verdad del producto: [`docs/xsketch-brief.md`](./docs/xsketch-brief.md). Antes de tocar código lee [PRD](./docs/PRD.md), [TRD](./docs/TRD.md) y la sección de tu tarea en [FLOWS](./docs/FLOWS.md) o [UX-UI](./docs/UX-UI.md). El orden de construcción está en [IMPLEMENTATION](./docs/IMPLEMENTATION.md).
>
> xSketch es un **plugin open source para Sketch en macOS**, de **Carlos Andres Orozco P. (Dosmas Estudio)**. Lee una carpeta de **Elyx Design** (`elyx.json` + `.elyx`) y recrea pantallas, bloques y componentes como **capas nativas editables de Sketch**. El repositorio público es [`soycanopa/xSketch`](https://github.com/soycanopa/xSketch).
>
> **Origen de las reglas:** sigue la convención de AGENTS.md de los otros proyectos de Carlos (Mock, Academia y anteriores), adaptada a un plugin de Sketch y al CLI de Elyx. Carlos revisa y ajusta este archivo.

---

## 1. Reglas de oro

1. **Una tarea = un requisito.** Trabaja contra un ID (`RF-xx` / `RNF-xx`) y una release (`0.x.y`). Si lo que te piden no tiene ID, pregunta.
2. **No inventes.** Nada de funciones, textos de marca, dependencias, licencias o stack que no estén en los documentos. Si falta información, déjala como **[pendiente]** con su `D-xx` y avisa. **No inventes APIs:** revisa la documentación oficial de la API de plugins de Sketch y la del CLI de Elyx antes de usar una API, un flag o un campo del JSON. Si no puedes verificarla, dilo y márcala **[verificar]**. Nunca cites una API "de memoria".
3. **Stack fijado.** Plugin de Sketch con la API JavaScript de Sketch, panel en WebView, y el CLI `elyx` como única vía para leer el árbol resuelto, los tokens y los renders. No escribas un parser propio de `.elyx` salvo que Carlos lo decida. No añadas dependencias fuera del TRD sin su aprobación.
4. **Sketch 2025.2 o posterior.** Frames y Graphics existen desde 2025.1; `stackLayout`, `Group.Frame()` y `Group.Graphic()` están documentados en 2025.2. No uses APIs de versiones anteriores de Artboards como camino principal.
5. **El resultado debe ser editable.** Importar una captura de toda la pantalla no cumple la v1, salvo el fallback documentado de code components (`.tsx`).
6. **No perder trabajo del usuario.** Una importación no borra ni reemplaza capas existentes sin una decisión explícita. La reimportación está **[pendiente D-08]**.
7. **Privacidad por defecto.** Los diseños se quedan en el Mac. Nada de contenido de proyectos, rutas personales ni identificadores en registros que se compartan. Sin telemetría **[pendiente D-14]**.
8. **Pequeño y verificable.** **Commits granulares** y **releases pequeñas por series** con tareas acotadas.
9. **No declares "listo" sin comprobarlo.** Compila el plugin, instálalo en Sketch y prueba la importación con un proyecto Elyx real. Sin evidencia no hay "listo".
10. **No asumas: pregunta a Carlos antes de decidir.** Ante un requisito ambiguo, un dato que falta o una decisión de producto o diseño no cubierta, detente y pregunta. Un supuesto silencioso es un bug de producto.
11. **Las decisiones de producto y de diseño son de Carlos.** El agente propone; Carlos decide alcance, funciones, nombres visibles y prioridades.
12. **La v1 es completa.** `1.0.0` incluye todo el alcance descrito. Las releases dividen el trabajo; no dejan funciones para después de 1.0.0.

## 2. Orquestación de agentes

Estas reglas aplican cuando un orquestador reparte el trabajo de xSketch.

1. **Orquestador preferido: Gemini Neon.**
2. **Subagentes, solo estos dos modelos de las suscripciones de Carlos:** **Muse Ember 1.1** y **DeepSeek V4.1 Flash 1214** (OpenCode). No cambies a modelos DeepSeek más caros de un plan premium o adicional.
3. **Lanza en paralelo todos los subagentes que hagan falta.** No hagas las tareas independientes una por una si se pueden repartir.
4. **Trabaja por partes.** Una release o una tarea acotada a la vez por frente; no mezcles series.
5. **Nunca asumas: pregunta a Carlos antes de decidir.**
6. **Commits granulares.** Un commit, un cambio coherente.
7. El orquestador no publica releases, no cambia la visibilidad del repo y no borra ramas ni archivos sin aprobación explícita de Carlos.

## 3. Estructura y límites de arquitectura

Estructura **propuesta** (TRD §1). Todavía no hay código.

~~~
xSketch/
├─ README.md
├─ AGENTS.md
├─ docs/                      brief, PRD, TRD, UX-UI, FLOWS, IMPLEMENTATION
├─ src/
│  ├─ plugin/                 Comandos de Sketch, menú, ciclo de vida
│  ├─ elyx/                   Descubrimiento de carpeta, elyx.json y CLI; ejecución y lectura de JSON
│  ├─ model/                  Modelo intermedio independiente de Sketch
│  ├─ sketch/                 Creación de capas, estilos, Swatches y Symbols
│  └─ ui/                     Panel WebView
├─ fixtures/                  Proyectos Elyx mínimos para pruebas
└─ scripts/                   Build del .sketchplugin
~~~

**Límites duros**

- `src/model` no depende de la API de Sketch ni del WebView.
- `src/elyx` es el único módulo que ejecuta el CLI y lee el sistema de archivos del proyecto.
- `src/sketch` es el único módulo que crea o modifica capas, Swatches y Symbols.
- La UI solo presenta y envía intenciones; no crea capas.
- Nada de trabajo pesado (varios `elyx render`, árboles grandes) bloqueando la interfaz sin indicar progreso.
- Una responsabilidad por archivo. Nada de archivos "misc", "helpers" o "utils" cajón de sastre.

## 4. Estilo de código

- JavaScript o TypeScript según lo que fije el andamiaje de la serie 0.0 **[verificar]** la herramienta de build del plugin (`skpm` u otra). No la cambies a mitad de camino sin avisar.
- Identificadores en inglés, con nombres que revelen la intención.
- Documentación en español. **[pendiente D-12]** idioma de comentarios y de commits. Provisional: español en commits, como en esta documentación inicial.
- **[pendiente D-04]** idioma de la interfaz del plugin.
- Errores con mensajes accionables. No tragues un fallo del CLI: repórtalo en el panel.
- Todo `TODO` lleva ID: `TODO(RF-12):` o `TODO(D-08):`.
- Comentarios: explican el porqué, un invariante o una trampa de la API.

## 5. Commits (Conventional Commits)

Formato: `tipo(alcance): descripción en imperativo, minúsculas, sin punto`

| Tipo | Uso |
|---|---|
| `feat` | Funcionalidad nueva |
| `fix` | Corrección |
| `refactor` | Cambio interno sin cambiar comportamiento |
| `perf` | Rendimiento |
| `test` | Pruebas |
| `docs` | Documentación |
| `build` / `ci` | Proyecto, dependencias, CI |
| `chore` | Mantenimiento |

**Alcances sugeridos:** `plugin`, `elyx`, `model`, `sketch`, `ui`, `symbols`, `tokens`, `build`, `docs`.

Ejemplos:

~~~
docs: add PRD.md
feat(elyx): detectar elyx.json en la carpeta elegida
fix(sketch): conservar el gap del stack al importar
~~~

Reglas:

- **Commits granulares (obligatorio):** un commit = un cambio coherente. Nada de "wip" ni commits gigantes. Si el mensaje necesita "y además", son dos commits.
- Incluye `Refs: RF-xx` y `Release: 0.x.y` al final cuando aplique.
- Primera línea de 72 caracteres como máximo.
- Revisa la lista de archivos y el diff antes de cada commit.
- No commitees `node_modules/`, `.DS_Store`, builds locales ni proyectos de prueba pesados sin decisión.
- Los primeros commits de documentación se hicieron directo en `main`, por pedido de Carlos. **[pendiente D-13]** si el código posterior entra por PR o directo a `main`, y el método de merge.

## 6. Verificación del plugin y del CLI

Antes de decir que una tarea está lista:

1. El plugin compila y el bundle `.sketchplugin` se genera, cuando ya exista el build.
2. Sketch carga el plugin sin error en la consola.
3. El comando del menú abre el panel, si la tarea toca la UI.
4. `elyx -V` responde en la máquina de prueba, y la tarea usa flags que existen en la ayuda del CLI (`elyx <comando> --help`).
5. `elyx tree`, `elyx tokens`, `elyx render` o `elyx find` se ejecutan contra un fixture y el JSON o PNG se inspecciona. No supongas nombres de campos: cópialos de una salida real y anótalos en el TRD si cambian.
6. Las capas creadas se revisan en Sketch: son editables, conservan jerarquía, texto, estilos y layout según el requisito de la tarea.
7. Si algo solo se puede comprobar en el Mac de Carlos (Sketch instalado, CLI, fuentes), dilo en el reporte en vez de darlo por probado.

Comandos de referencia del CLI, según la documentación de Elyx (21 de diciembre de 2026):

~~~
elyx -V
elyx project-config .
elyx diagnostics
elyx tree archivo.elyx --ref nombre --depth full --context appearance=dark
elyx find archivo.elyx --ref nombre
elyx tokens tokens/colors.elyx
elyx render archivo.elyx --ref nombre --max-size 320 --no-annotations -o salida.png
~~~

## 7. Qué NO tocar sin permiso explícito de Carlos

| Zona | Por qué |
|---|---|
| **Licencia** | Pendiente (D-03). No añadas `LICENSE` ni declares MIT. |
| **Alcance de la v1** | La v1 es la versión final y ya incluye todo lo descrito. No recortes ni agregues funciones en silencio. |
| **Dependencias nuevas** | Requieren aprobación. |
| **Comportamiento de reimportación** | Pendiente (D-08). No borres capas previas. |
| **Idioma de la interfaz** | Pendiente (D-04). |
| **Publicar releases, etiquetas o el plugin** | Solo con aprobación explícita. |
| **Documentos de otros proyectos** | No se modifican. |
| **Secretos** | Nunca en el repositorio. |

## 8. Reglas específicas para agentes de código

1. Lee este archivo y los documentos referenciados **antes** de planear.
2. Declara qué requisito, release y tarea cubres y qué archivos vas a tocar. Si el cambio parece más grande que la tarea, divídela.
3. Si encuentras ambigüedad, **no la resuelvas en silencio**. Si el documento trae una propuesta, úsala, márcala con `TODO(D-xx)` y repórtala. Si no hay propuesta, pregunta.
4. **No amañes las pruebas.**
5. No hagas refactors "de paso".
6. Reporta lo que **no** pudiste verificar.
7. Si la tarea exige una acción irreversible o externa (publicar, crear un release, borrar archivos, cambiar visibilidad), **detente y pide aprobación**.
8. Cuando un documento y el código discrepen, propone un cambio de documentación; no ajustes en silencio.
9. **Pregunta con opciones:** contexto, 2–3 opciones con pros y contras, una recomendación y una pregunta puntual.
10. **No complazcas.** Si una idea contradice la calidad o los documentos, dilo con argumentos.
11. **No entres en bucle.** Si algo falla dos veces, para, escribe qué intentaste y cambia de estrategia o pregunta.
12. **Responde en español.**
13. **Conserva el trabajo sin commitear que no creaste.**
14. **No cambies lo que no te pidieron.**
15. No construyas sobre una decisión **[pendiente]**.

## 9. Glosario rápido

**xSketch**: el plugin · **Elyx**: herramienta de diseño cuyos archivos son `.elyx` · **`elyx.json`**: configuración del proyecto Elyx · **CLI `elyx`**: herramienta de línea de comandos `@elyx-design/cli` · **Árbol resuelto**: salida de `elyx tree` con imports, herencia, overrides, tokens y layout ya resueltos · **Contexto**: eje como `appearance` o `lang` que cambia tokens y variantes · **Code component**: componente React en `.tsx` colocado en Elyx · **Swatch**: nombre de la API de Sketch para una Color Variable · **Symbol**: componente reutilizable de Sketch (`SymbolMaster` / `SymbolInstance`). Definiciones completas: PRD, glosario.

## 10. Fuente de verdad y documentación

1. Los documentos del proyecto son la fuente de verdad.
2. El brief manda sobre los derivados; las decisiones `D-xx` mandan sobre el código.
3. Spec primero: especificación, plan de tareas pequeñas, implementación, pruebas.
4. Si cambias un comportamiento, actualiza la documentación en el mismo cambio, manteniendo IDs.
5. No contradigas en silencio el TRD.

## 11. Releases

1. **No publiques, no etiquetes ni distribuyas sin aprobación explícita de Carlos.**
2. Releases pequeñas por series: `0.0.1`–`0.0.9`, `0.1.0`–`0.1.9`, …, `0.8.0`–`0.8.9`, `1.0.0`.
3. Una release no mezcla temas ni adelanta tareas posteriores.
4. Versionado semántico; `0.x.y` antes de 1.0.

## 12. Seguridad y privacidad

1. Nunca subas secretos al repositorio.
2. Ejecuta solo el binario `elyx` detectado, con argumentos en lista, nunca concatenando la ruta del usuario dentro de un comando de shell.
3. No sigas rutas fuera de la carpeta elegida salvo dependencias que el propio proyecto declare (`elyx_deps/`), y solo para leer.
4. Trata el JSON del CLI y los SVG importados como datos no confiables: valida antes de crear capas.
5. Nada de telemetría sin decisión (D-14).

## 13. Decisiones abiertas que afectan el trabajo

| Tema | Estado |
|---|---|
| Licencia | **[pendiente D-03]** |
| Idioma de la interfaz | **[pendiente D-04]** |
| macOS mínimo e Intel | **[pendiente D-05]** |
| Modo por defecto: Symbols vinculados o capas resueltas | **[pendiente D-06]** |
| Destino por defecto | **[pendiente D-07]** |
| Reimportación | **[pendiente D-08]** |
| Flujo de ramas después de la documentación | **[pendiente D-13]** |

La lista completa está en el Apéndice A del PRD.
