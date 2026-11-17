# HTML semántico y landmarks (W3C/WAI)

> Fuentes: APG Landmark Regions practice (https://www.w3.org/WAI/ARIA/apg/practices/landmarks/), APG Landmarks pattern (https://www.w3.org/WAI/ARIA/apg/patterns/landmarks/), ARIA in HTML (https://www.w3.org/TR/html-aria/).

## Elementos HTML → rol de landmark implícito (tabla de la fuente)

| Elemento HTML | Landmark implícito |
|---|---|
| `aside` | complementary |
| `footer` (contexto: body) | contentinfo |
| `header` (contexto: body) | banner |
| `main` | main |
| `nav` | navigation |
| `section` (con nombre accesible: `aria-labelledby`/`aria-label`) | region |
| `search` | search |

## Reglas de diseño de landmarks (de la fuente)

1. **Todo el contenido perceptible debe estar dentro de un landmark** — es "one of the most effective ways" de que los usuarios de tecnología de asistencia no pasen por alto información.
2. **Regla de oro: ≤7 landmark regions por página** — su valor disminuye a medida que crece su número.
3. `banner`, `main`, `complementary` y `contentinfo` deben ser landmarks **top-level**; se pueden anidar para relaciones padre/hijo.
4. **Un modal no necesita landmark**: no es perceptible salvo abierto, y el propio modal provee nombre y límites.
5. **Roles repetidos → etiqueta única por instancia**. Si el área empieza con heading (h1-h6), usar `aria-labelledby` hacia él; si no, `aria-label`. **No incluir el rol en la etiqueta**: un nav con label "Site Navigation" se anuncia "Site Navigation Navigation" — el label correcto es "Site".
6. Excepción documentada: instancias **idénticas** de un landmark (ej. dos paginaciones iguales arriba/abajo de una tabla) pueden compartir label ("Search Results").

## Reglas por rol (de la fuente)

- **banner**: `header` en contexto body. Deja de ser banner cuando desciende de `article`, `aside`, `main`, `nav`, `section`. Uno por página. Fallback: `role="banner"`.
- **contentinfo**: `footer` en contexto body (misma excepción de descendencia). Uno por página. Fallback: `role="contentinfo"`.
- **main**: uno por página, top-level. Usar `<main>`. Fallback: `role="main"`.
- **navigation**: `nav`. Si hay varios, etiquetas únicas; dos navs con links idénticos comparten label.
- **region**: `section` con nombre accesible. **Debe tener label** (MUST de la fuente). Útil para áreas que los landmarks nombrados no describen.
- **search**: usar `search` en vez de `form` cuando el formulario busca algo.
- **form**: `form` con nombre accesible. El label **debe ser visible para todos** (ej. h1-h6). No usar `role="form"` para cada campo — es para la región completa. Controles dentro: **semántica nativa** (`button`, `input`, `select`, `textarea`).

## Jerarquía de encabezados

Los encabezados h1–h6 son la estructura de navegación #1 de usuarios de lectores de pantalla (71,6% navega por headings, 88,8% usa los niveles — ver `screenreader-research.md`). Reglas: una jerarquía real sin saltos arbitrarios, sin headings vacíos para "achicar texto", niveles consistentes entre páginas (2.4.5/2.4.6).

## Elementos nativos antes que ARIA (reglas normativas de ARIA in HTML)

- Los autores **MUST NOT** usar `role` y `aria-*` en forma que **conflictúe con la semántica implícita** del elemento HTML (los requisitos evitan que la tecnología de asistencia reporte "nonsensical UI information").
- **NOT RECOMMENDED** setear el rol igual al implícito (`<nav role="navigation">` es redundante).
- "No role" en la tabla de la fuente = **MUST NOT** sobrescribir la semántica nativa del elemento.
- **MUST NOT** `aria-label`/`aria-labelledby` en elementos con roles que prohíben naming.
- Casos puntuales: **MUST NOT** `aria-checked` en `input type=checkbox` nativo; `aria-disabled="false"` junto a `disabled`; `aria-hidden="true"` junto a `hidden`.

## Por qué nativo primero (APG Keyboard Interface)

"Unlike native HTML form elements, browsers do not provide keyboard support for GUI components that are made accessible with ARIA; authors have to provide the keyboard support in their code." Cada widget ARIA es teclado hecho a mano: `<button>`, `<select>`, `<details>` vienen con teclado gratis. Usar ARIA solo cuando HTML no alcanza, e implementar el patrón APG completo (ver `keyboard-and-focus.md`).
