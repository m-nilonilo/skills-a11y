# Teclado y manejo de foco (W3C/WAI)

> Fuente: APG Developing a Keyboard Interface (https://www.w3.org/WAI/ARIA/apg/practices/keyboard-interface/), complementado con Landmark Regions (skip links). Criterios WCAG citados con número en `wcag22-web-checklist.md`.

## Convención fundamental (de la fuente)

- **Tab / Shift+Tab** mueven el foco **entre componentes** (tab sequence o "tab ring").
- **Flechas** (y otras teclas) mueven el foco **dentro de componentes** con múltiples elementos focusables.
- Ejemplo de la fuente: un radio group tiene varios radios focusables, pero **solo uno está en la tab sequence**; Tab llega al grupo, flechas se mueven dentro, Tab sale.
- ARIA llama a estos componentes **composite widgets**: combobox, grid, listbox, menu and menubar, radio group, tabs, toolbar, treegrid, tree view. Manejar el foco dentro de un composite se llama **focus management**.

## Foco visible (2.4.7 AA)

- "Users need to be able to easily distinguish the keyboard focus indicator from other features of the visual design."
- La fuente aconseja: **confiar en los indicadores de foco por defecto del navegador**. Si se sobreescriben, considerar que "Colors and gradients can disappear in high contrast modes".
- No remover `outline` sin reemplazo visible equivalente.
- Distinguir **foco vs. selección** (estado dual perceptible), especialmente cuando el elemento seleccionado no contiene el foco.

## Persistencia del foco

- Debe **siempre** haber un elemento activo: `document.activeElement` no nulo ni `body`.
- Si una acción oculta o elimina el elemento activo (cerrar un dialog, borrar un ítem de una lista) **asignar el foco explícitamente**: al botón que abrió el dialog, o al ítem siguiente del borrado. Si no, el navegador manda el foco a `body` y "is effectively causing a loss of focus within the user interface".
- En SPAs (React/Vue/Angular/etc.): manejar el foco en cada cambio de ruta (la fuente cubre eventos que afectan el elemento activo).

## Skip links (2.4.1 A)

- "Landmark regions can also be used as targets for skip links" — el primer enlace de la página saltar al `main`; visible al recibir foco.

## Atajos de teclado

- Asignar y **revelar** atajos; evitar conflictos con comandos de tecnología de asistencia, navegador y OS (guía de la fuente).

## Probar antes de entregar

Pase completo **solo con teclado** del flujo: cada acción alcanzable, foco siempre visible, nunca perdido, orden lógico (2.1.1 A, 2.4.3 A, 2.4.7 AA, 2.4.11 AA).
