---
name: accessible-web-frontend
description: >
  Maquetar interfaces web accesibles con HTML semántico claro, sin importar el lenguaje,
  framework o librería: HTML/CSS/JS puro, React, Vue, Angular, Svelte, Astro, Next.js, PHP,
  Laravel, Django, Rails, templates de WordPress, emails o cualquier stack que renderice
  HTML. Cubre landmarks y elementos de sección, jerarquía de encabezados, elementos nativos
  antes que ARIA, nombres accesibles, teclado y foco, formularios, CSS adaptativo
  (prefers-reduced-motion, contraste, tema claro/oscuro) y criterios WCAG 2.2. Usar SIEMPRE
  que se maquete, codee, genere o revise una interfaz web — componentes, páginas, flujos,
  formularios o templates — aunque el pedido no mencione "accesibilidad". También al migrar
  un diseño de Figma a código o al auditar HTML existente.
---

# Maquetado web accesible (HTML semántico, agnóstico del stack)

Skill de la serie **figma-a11y**: lleva los criterios de accesibilidad al código front-end. El diseño viene de `figma-accessible-prototyping`, el copy de `clear-prototype-content`, y las decisiones significativas se registran con `a11y-decision-records` (en `docs/adr/` del repositorio).

## Principio base: el contrato es el DOM renderizado

Todo stack termina renderizando HTML: el criterio se aplica sobre **lo que el navegador produce**, no sobre el código fuente. Por eso esta skill es agnóstica: funciona igual en React, Vue, Angular, Svelte, PHP, Rails, Django o HTML estático.

Reglas que se derivan:
1. **Semántica primero, estilo después**: el elemento se elige por su significado (`<nav>`, `<button>`, `<label>`); la apariencia se ajusta con CSS después.
2. **Elementos nativos antes que ARIA**: traen teclado, roles y estados gratis; cada widget ARIA obliga a codear el teclado a mano (ver `references/semantic-html.md`).
3. **Verificar el DOM renderizado**, no el JSX/Vue/template: inspeccionar elementos del navegador o el HTML generado al armar componentes.
4. Los componentes de librerías UI (MUI, Bootstrap, etc.) **no garantizan accesibilidad por defecto**: validar el DOM que producen con estos mismos criterios.

Auditar HTML/código ya existente: usar la skill `accessibility-audit` (método WCAG-EM + informe con severidades).

## Flujo de trabajo

1. **Estructura**: armar landmarks con elementos de sección (`header` en body → banner, `nav`, `main` único, `footer` → contentinfo, `aside` → complementary) y jerarquía real de headings h1–h6. Regla de oro: ≤7 landmarks por página; todo el contenido dentro de uno.
2. **Componentes nativos**: `<button>` para acciones, `<a href>` para navegación, `<select>`/`<input>`/`<textarea>` con `<label>`, `<fieldset><legend>` para grupos, `<details>` para disclosures. ARIA solo donde HTML no alcanza — y entonces implementar el patrón APG completo (28 patrones en la skill hermana `figma-accessible-prototyping`).
3. **Nombres accesibles**: todo lo interactivo nombrado; técnicas y reglas en `references/accessible-names.md`. Label visible incluido en el nombre (2.5.3).
4. **Teclado y foco**: Tab entre componentes, flechas dentro de composites; foco siempre visible y nunca perdido (diálogos, borrados, cambios de ruta en SPAs). Detalle en `references/keyboard-and-focus.md`.
5. **Formularios**: labels visibles, errores que dicen qué pasó y cómo corregir (3.3.1/3.3.2), sin re-ingresar datos (3.3.7), login sin puzzle cognitivo (3.3.8).
6. **CSS adaptativo**: respetar `prefers-reduced-motion` (animaciones no esenciales desactivables), `prefers-color-scheme` (contraste validado en ambos temas), `prefers-contrast`; no remover outlines de foco; unidades relativas y reflow a 320px (1.4.4, 1.4.10, 1.4.12, 2.3.3).
7. **Verificar**: checklist de abajo; probar el flujo completo solo con teclado.
8. **Documentar**: decisiones significativas como ADRs en `docs/adr/` (skill `a11y-decision-records`).

## Criterios núcleo para front-end (WCAG 2.2 — meta: A + AA)

| # | Criterio | Qué significa en el código |
|---|---|---|
| 1 | 1.3.1 Info and Relationships A | La estructura (headings, listas, tablas, labels) existe en el DOM, no solo visualmente. |
| 2 | 2.1.1 Keyboard A | Todo operable con teclado, sin excepciones ni trampas de foco (2.1.2). |
| 3 | 2.4.1 Bypass Blocks A | Skip link al `main` como primer elemento focusable. |
| 4 | 2.4.3 Focus Order A | Orden de foco = orden de lectura/DOM; no manipular con `tabindex` > 0. |
| 5 | 2.4.7 Focus Visible AA | Indicador de foco visible; nunca `outline: none` sin reemplazo. |
| 6 | 2.5.3 Label in Name A | El texto visible del control está dentro del nombre accesible. |
| 7 | 4.1.2 Name, Role, Value A | Nombre, rol y estado determinables programáticamente. |
| 8 | 1.4.3 + 1.4.11 Contraste AA | Ratios ≥ 4,5:1 texto / ≥ 3:1 componentes; en todos los temas. |
| 9 | 1.4.10 Reflow AA / 1.4.12 Text Spacing AA | Contenido usable a 320px y con espaciado aumentado. |
| 10 | 2.5.8 Target Size AA 🆕 | Targets ≥ 24×24 CSS px. |
| 11 | 2.4.11 Focus Not Obscured AA 🆕 | Sticky headers/overlays no tapan el elemento con foco. |
| 12 | 2.5.7 Dragging AA 🆕 | Alternativa sin drag para operaciones de arrastre. |
| 13 | 3.3.1 + 3.3.2 Errores A | Identificar el error en texto + sugerir la corrección. |
| 14 | 3.3.7 Redundant Entry A 🆕 / 3.3.8 Accessible Authentication AA 🆕 | No re-pedir lo mismo; login sin test cognitivo. |

🆕 = nuevo en WCAG 2.2. Texto completo de estos y los 86 criterios: `references/wcag22-web-checklist.md`.

## Checklist antes de entregar

- [ ] Landmarks correctos (≤7; main único; todo el contenido dentro de uno).
- [ ] Jerarquía de headings real, sin saltos ni headings decorativos.
- [ ] Botones son `<button>`, links son `<a href>` — nada de divs clickeables.
- [ ] Todo input con `<label>` asociado; grupos con `<legend>`.
- [ ] Todo lo interactivo tiene nombre accesible (y 2.5.3 Label in Name).
- [ ] Pase de teclado completo: todo alcanzable, foco visible y nunca perdido.
- [ ] Widgets custom = patrón APG completo (rol + teclas + estados), no solo visual.
- [ ] Contraste validado en todos los temas/estados.
- [ ] Animaciones respetan `prefers-reduced-motion`.
- [ ] Imágenes: alt según árbol de decisión (skill `clear-prototype-content`).
- [ ] DOM renderizado verificado (no el template).
- [ ] ADRs para decisiones significativas en `docs/adr/`.

## Referencias

- `references/semantic-html.md` — tabla elemento HTML → landmark, reglas por rol, reglas normativas de ARIA in HTML.
- `references/keyboard-and-focus.md` — convenciones Tab/flechas, foco visible y persistente, skip links, composites.
- `references/accessible-names.md` — técnicas de naming, descripciones, reglas MUST NOT.
- `references/wcag22-web-checklist.md` — criterios front-end con texto completo + los 86 de WCAG 2.2.
- `references/screenreader-research.md` — datos de campo (WebAIM #10, OMS) para priorizar.
