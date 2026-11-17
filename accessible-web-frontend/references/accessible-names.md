# Nombres y descripciones accesibles (W3C/WAI)

> Fuentes: APG Providing Accessible Names and Descriptions (https://www.w3.org/WAI/ARIA/apg/practices/names-and-descriptions/), ARIA in HTML (https://www.w3.org/TR/html-aria/), WCAG 2.2 2.5.3.

## Qué es un nombre accesible (definición de la fuente)

- String corto, **típicamente 1 a 3 palabras**, asociado a un elemento como etiqueta para tecnología de asistencia ("User ID", "Submit").
- Dos propósitos: **(1)** transmitir propósito/intención del elemento, **(2)** distinguirlo de otros elementos de la página.
- **Quién necesita nombre**: todos los elementos focusables/interactivos (WAI-ARIA y WCAG lo requieren); además dialogs y contenedores estructurales como **tablas y regions**. Nombrar otros elementos depende del contexto.

## Técnicas de naming (de la fuente)

1. **Contenido hijo** (texto dentro del elemento).
2. **`aria-label`** (string directo).
3. **`aria-labelledby`** (referencia a contenido existente).
4. **Elemento `label`** para controles de formulario.
5. **`legend`** para fieldsets.
6. **`caption`** para tablas y figures.
7. Fallback: `title` y `placeholder` (inferior a todo lo anterior).

## Descripciones (de la fuente)

- **`aria-describedby`** para información adicional (instrucciones, formato requerido).
- `caption` y `title` también describen.
- Los lectores presentan **nombre primero, luego rol, luego estado, y la descripción al final** (a veces tras una demora; algunos lectores no la anuncian por defecto y avisan que existe).
- Ejemplo de la fuente: un switch "Mute Conversation" off se anuncia "Mute Conversation switch button off"; con descripción: "...off, Silences alerts and notifications...".

## Reglas duras (ARIA in HTML — normativas)

- **MUST NOT** `aria-label`/`aria-labelledby` en elementos con roles implícitos que prohíben naming.
- **MUST NOT** `aria-checked` en checkbox nativos, `aria-disabled="false"` con `disabled`, `aria-hidden="true"` con `hidden`.
- **MUST NOT** roles que conflicten con la semántica implícita del elemento.

## Label in Name (2.5.3 A)

El texto del label **visible** debe estar incluido en el nombre accesible — los usuarios de reconocimiento de voz dicen lo que ven. Si el botón dice "Reservá", el nombre accesible debe empezar por "Reservá" (puede agregar más después).

## Traducción a código por stack

| Necesidad | Primera opción nativa |
|---|---|
| Nombrar un input | `<label for>` |
| Nombrar un grupo de radios | `<fieldset><legend>` |
| Nombrar una tabla/figure | `<caption>` / `<figcaption>` |
| Nombrar una sección | `<section aria-labelledby="id-del-heading">` |
| Botón solo-ícono | `aria-label` con la acción concreta ("Cerrar", no "X") |
