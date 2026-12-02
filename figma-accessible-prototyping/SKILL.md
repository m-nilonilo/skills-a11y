---
name: figma-accessible-prototyping
description: >
  Criterios de accesibilidad visual y de interacción para crear, revisar o auditar pantallas,
  prototipos y flujos en Figma, basados en WCAG 2.2, WAI-ARIA Authoring Practices y CSS Media
  Queries Level 5: contraste, estados de foco, tamaño de targets, orden de lectura, patrones de
  teclado, movimiento reducido y temas claro/oscuro. Usar SIEMPRE que se pida diseñar, maquetar,
  armar, actualizar o revisar pantallas, mockups, prototipos de alta o baja fidelidad, flujos o
  handoffs de diseño en Figma, aunque el pedido no mencione "accesibilidad". También al validar
  un diseño existente contra criterios de accesibilidad o al preparar anotaciones para desarrollo.
---

# Prototipado accesible en Figma

Skill de la serie **figma-a11y**: define los criterios de accesibilidad visual e interacción que debe cumplir un prototipo armado en Figma, y cómo se materializan en el archivo. La contraparte de contenido es `clear-prototype-content`; el registro de decisiones es `a11y-decision-records`; al pasar el prototipo a código, usar `accessible-web-frontend`.

Auditorías sistemáticas de diseños ya realizados: usar la skill `accessibility-audit` (método WCAG-EM + informe con severidades).

## Sobre el entorno

Esta skill no depende de un entorno específico (funciona desde ToqanClaw o Claude Code). Requiere que el agente tenga acceso a Figma vía el MCP de Figma del entorno:

- **ToqanClaw**: usar las skills companion de Figma ya instaladas (`figma-use`, `figma-create-new-file`, `figma-generate-design`) y las herramientas del MCP de Figma que el entorno provea.
- **Claude Code**: el plugin oficial de Figma instala el servidor MCP (`claude plugin install figma@claude-plugins-official` o `claude mcp add --transport http figma https://mcp.figma.com/mcp`) y trae sus propias skills de Figma.

Si no hay conexión a Figma, aplicar igual estos criterios sobre el material existente (imagen, descripción o HTML) y entregar el informe de ajustes.

## Flujo de trabajo

1. **Encuadrar**: identificar tipo de pantalla(s), plataforma, sistema de diseño disponible y qué criterios aplican.
2. **Construir con criterios**: aplicar los criterios núcleo (abajo) al armar cada pantalla.
3. **Anotar**: cada componente interactivo con su patrón APG, cada imagen con su decisión de alt text, cada animación con su variante reduced-motion.
4. **Verificar**: recorrer la checklist final antes de entregar.
5. **Documentar**: registrar las decisiones significativas con la skill `a11y-decision-records`; el copy y textos con `clear-prototype-content`.

## Criterios núcleo (WCAG 2.2 — meta de referencia: A + AA)

| # | Criterio | Qué significa en el prototipo |
|---|---|---|
| 1 | 1.4.3 Contrast (Minimum) AA | Contraste ≥ 4,5:1 texto normal; ≥ 3:1 texto grande y componentes gráficos (1.4.11). Validar en TODOS los esquemas de color definidos (claro/oscuro). |
| 2 | 2.4.7 Focus Visible AA + 2.4.11 Focus Not Obscured AA | Todo lo interactivo tiene estado de foco visible y no queda tapado por elementos sticky/overlay. Modelar el foco como variante del componente, junto a hover/selected. |
| 3 | 2.5.8 Target Size (Minimum) AA 🆕 | Targets ≥ 24×24 CSS px; separar targets adyacentes. En móvil, tender a 44–48px. |
| 4 | 1.3.1 Info and Relationships A / 1.3.2 Meaningful Sequence A | Jerarquía real: marcar H1/H2/H3 en el prototipo y su orden. El orden de capas del frame = orden de lectura del lector de pantalla. Nombrar frames y capas por su función, no "Rectangle 47". | Marcado de landmark: Tener un header, main, footer marcados en la capa y en las anotaciones del handoff. Si hay otros elementos dentro de los landmark también marcarlos. Ejemplo: Main: Aside, article o search si es que los hubiese. 
| 5 | 1.4.1 Use of Color A | Nunca depender solo del color para transmitir estado (error, obligatorio, deshabilitado): sumar ícono, texto, subrayado o label. |
| 6 | 2.4.6 Headings and Labels AA | Encabezados y labels descriptivos, no genéricos. La navegación por encabezados es el método predominante de los usuarios de lectores de pantalla (71,6%). |
| 7 | 3.3.7 Redundant Entry A 🆕 / 3.3.8 Accessible Authentication AA 🆕 | No pedir re-ingresar datos ya dados en el mismo proceso; login sin test cognitivo (alternativa a CAPTCHA: CAPTCHA es el ítem más problemático según la investigación). |
| 8 | 2.5.7 Dragging Movements AA 🆕 | Operaciones de arrastre con alternativa de un solo punto (tap/click); no depender solo de drag. |
| 9 | 1.4.10 Reflow AA / 1.4.12 Text Spacing AA | Definir comportamiento a 320px de ancho; el contenido no se corta con espaciado de texto aumentado. |
| 10 | 2.3.3 Animation from Interactions AAA | Movimiento no esencial desactivable: anotar variante `prefers-reduced-motion` para toda animación. |

🆕 = nuevos en WCAG 2.2. Texto completo de cada criterio en `references/wcag22-checklist.md` (incluye los 86 criterios de WCAG 2.2).

## Patrones de interacción (WAI-ARIA APG)

Cada componente interactivo debe corresponder a un patrón APG (28 patrones: accordion, button, dialog, tabs, combobox, etc.). Anotar en el prototipo: patrón, rol, teclas esperadas y estados. Catálogo completo en `references/aria-interaction-patterns.md`.

## Preferencias del usuario (Media Queries Level 5)

Definir para el prototipo: variante de tema claro/oscuro (`prefers-color-scheme`), versión de movimiento reducido (`prefers-reduced-motion`), y si aplica alto contraste (`prefers-contrast`). Valores y advertencias en `references/adaptive-interfaces.md`.

## Checklist antes de entregar

- [ ] Contraste validado en todos los esquemas de color definidos.
- [ ] Estados de foco diseñados en cada componente interactivo.
- [ ] Targets ≥ 24×24 con espacio entre adyacentes.
- [ ] Jerarquía de encabezados marcada (H1–H3) y descriptiva.
- [ ] Landmarks de página indicados (header, nav, main, footer, aside).
- [ ] Cada control con label visible y nombre accesible.
- [ ] Estados no dependen solo del color.
- [ ] Cada componente interactivo anotado con patrón APG.
- [ ] Cada imagen clasificada (decorativa/funcional/informativa/compleja) con alt text o alt vacío.
- [ ] Animaciones con variante reduced-motion.
- [ ] Formularios: feedback de error claro, corrección fácil, sin timeouts con pérdida de datos.
- [ ] Decisiones significativas registradas como ADR.

## Referencias

- `references/wcag22-checklist.md` — texto de los criterios clave + listado completo de WCAG 2.2.
- `references/aria-interaction-patterns.md` — catálogo de 28 patrones APG con definiciones.
- `references/adaptive-interfaces.md` — 6 media queries de preferencia de usuario y cómo anotarlas.
- `references/screenreader-research.md` — WebAIM Survey #10 (2024) y OMS: datos de campo para priorizar.
