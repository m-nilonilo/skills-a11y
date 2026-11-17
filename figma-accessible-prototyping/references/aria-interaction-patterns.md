# WAI-ARIA Authoring Practices Guide (APG) — Patrones de interacción

> Fuente: https://www.w3.org/WAI/ARIA/apg/ y https://www.w3.org/WAI/ARIA/apg/patterns/ (W3C/WAI).
> El APG describe cómo aplicar semántica de accesibilidad a patrones de diseño comunes: **roles, estados y propiedades ARIA + soporte de teclado**, con ejemplos funcionales.

## Para qué sirve en un prototipo de Figma

Cada componente interactivo del prototipo debe anotarse con el patrón APG al que corresponde. Así el desarrollo implementa los roles, estados y el comportamiento de teclado correctos sin inventar. Para cada componente anotá: **(1)** nombre del patrón APG, **(2)** rol ARIA principal, **(3)** teclas esperadas, **(4)** estados con nombre accesible.

## Catálogo de patrones (28, con la definición de la fuente)

| Patrón APG | Qué es (según la fuente) |
|---|---|
| Accordion (Sections With Show/Hide) | Conjunto vertical de encabezados interactivos que contienen título, fragmento de contenido o miniatura de una sección. |
| Alert | Elemento que muestra un mensaje breve e importante sin interrumpir la tarea del usuario. |
| Alert and Message Dialogs | Diálogo modal que interrumpe el flujo para comunicar un mensaje importante y obtener una respuesta. |
| Breadcrumb | Lista de enlaces a las páginas padre de la página actual, en orden jerárquico. |
| Button | Widget que dispara una acción o evento: enviar un formulario, abrir un diálogo, cancelar, eliminar. |
| Carousel (Slide Show or Image Rotator) | Presenta un conjunto de ítems ("slides") mostrando secuencialmente un subconjunto. |
| Checkbox | Dual-state (checked/not checked) o tri-state (permite "partially checked"). |
| Combobox | Widget de entrada con un popup asociado. |
| Dialog (Modal) | Ventana superpuesta sobre la ventana principal u otro diálogo. |
| Disclosure (Show/Hide) | Widget que permite colapsar (ocultar) o expandir (mostrar) contenido. |
| Feed | Sección de página que carga nuevas secciones de contenido al hacer scroll. |
| Grid | Contenedor navegable con teclas direccionales (flechas, Home, End). |
| Landmarks | Conjunto de **ocho roles** que identifican las secciones principales de una página. |
| Link | Referencia interactiva a un recurso. |
| Listbox | Lista de opciones donde se puede seleccionar una o varias. |
| Menu and Menubar | Widget que ofrece una lista de elecciones (acciones o funciones). |
| Menu Button | Botón que abre un menú. |
| Meter | Display gráfico de un valor numérico dentro de un rango. |
| Radio Group | Conjunto de botones checkables donde solo uno puede estar marcado. |
| Slider | Entrada donde se selecciona un valor dentro de un rango. |
| Slider (Multi-Thumb) | Slider con dos o más "pulgares", a menudo en un mismo riel. |
| Spinbutton | Entrada que restringe el valor a un conjunto o rango de valores discretos. |
| Switch | Entrada que permite elegir entre dos valores: on u off. |
| Table | Estructura tabular estática de filas y celdas; no es un widget interactivo. |
| Tabs | Conjunto de secciones de contenido superpuestas ("tab panels") que muestra un panel a la vez. |
| Toolbar | Contenedor que agrupa un conjunto de controles (botones, menubuttons, checkboxes). |
| Tooltip | Popup con información relacionada al elemento cuando recibe foco de teclado o hover del mouse. |
| Tree View | Lista jerárquica. |
| Treegrid | Grilla jerárquica de datos tabulares editables o interactivos. |
| Window Splitter | Separador movible entre dos secciones/paneles de una ventana. |

*(29 filas: "Menu Button" y "Menu and Menubar" se listan por separado en la fuente.)*

## Prácticas fundamentales del APG

- **Landmarks**: usar los roles de landmark para que la estructura de la página sea comprensible para usuarios de tecnología de asistencia (8 roles).
- **Nombres y descripciones accesibles**: dar a cada elemento un nombre accesible es "one of the most important responsibilities authors have" (APG). En el prototipo: cada componente interactivo debe tener su label visible y su nombre accesible definido (anotalo).
- **Teclado**: cada patrón del APG define teclas y comportamiento esperado; la página de cada patrón (https://www.w3.org/WAI/ARIA/apg/patterns/) detalla "Keyboard Interaction", "Roles, States, and Properties" y ejemplos.

## Datos de apoyo (WebAIM Survey #10, 2024)

Ver `screenreader-research.md`: la navegación por encabezados es el método predominante (71,6%) y los landmarks se usan con frecuencia creciente.
