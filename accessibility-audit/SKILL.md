---
name: accessibility-audit
description: >
  Auditar diseños, prototipos e interfaces ya realizados contra criterios de accesibilidad,
  con método oficial WCAG-EM del W3C (alcance, muestra representativa, evaluación, reporte)
  y Easy Checks como primera pasada. Aplica a archivos de Figma, prototipos, HTML/código
  front-end de cualquier framework, sitios publicados, componentes o capturas. Entrega un
  informe con hallazgos por severidad, evidencia, criterio WCAG 2.2 citado con número, pasos para
  reproducir y recomendaciones priorizadas. Usar SIEMPRE que se pida auditar, revisar,
  evaluar, validar o chequear la accesibilidad de algo ya existente ("auditá este diseño",
  "revisá si esta pantalla es accesible", "informe de accesibilidad", "chequear accesibilidad"),
  al preparar un handoff con hallazgos, o para re-auditar después de correcciones.
---

# Auditoría de accesibilidad de diseños existentes

Skill de la serie **figma-a11y**: el método para auditar lo ya diseñado o construido. Orquesta los criterios de las skills hermanas y aplica la metodología oficial de evaluación del W3C.

## Cómo se relaciona con la serie

| En la auditoría se usan... | De la skill |
|---|---|
| Criterios visuales/interacción (contraste, foco, target size, patrones APG) | `figma-accessible-prototyping` |
| Criterios de contenido (COGA, plain language, alt text) | `clear-prototype-content` |
| Criterios de HTML semántico/teclado si el artefacto es código | `accessible-web-frontend` |
| Excepciones aceptadas y trade-offs → registrados como ADR | `a11y-decision-records` |

El método (pasos, muestra, reporte) es de esta skill, basado en WCAG-EM.

## Sobre el entorno

Funciona desde ToqanClaw o Claude Code. El artefacto puede llegar como: **archivo de Figma** (vía MCP de Figma — en ToqanClaw skills `figma-use`, en Claude Code el plugin oficial), **URL publicada**, **código/archivos**, o **capturas/imágenes** (usar las herramientas de visión disponibles). Con capturas el contraste y la estructura visual son evaluables; la semántica y el teclado requieren el archivo o el DOM.

## Flujo de auditoría (WCAG-EM, 5 pasos)

### 1. Definir alcance
Con quién encarga la auditoría: **(1.1)** qué se audita y qué no (sin ambigüedad: pantallas, flujos, estados, versiones), **(1.2)** target de conformidad — por defecto WCAG 2.2 **AA** ("generally accepted and recommended target" según la fuente) —, **(1.3)** baseline de navegadores/tecnología de asistencia si es web.

### 2. Explorar
Vistas comunes (desde el punto de entrada y header/nav/footer), funcionalidad esencial, tipos de muestra (plantillas, componentes, estados), sistema de diseño o stack. Hacer **chequeos exploratorios tempranos** y anotar vistas sospechosas. En Figma: pedir el archivo o el link con acceso; en web: asegurarse de tener datos representativos cargados.

### 3. Seleccionar muestra representativa
**Estructurada** (vistas/plantillas clave) + **aleatoria** (para no auditar solo lo pulido) + **procesos completos** (flujos de punta a punta: checkout, registro, etc.).

### 4. Evaluar
Primera pasada con **Easy Checks** (13 chequeos rápidos — ver referencia), luego evaluación completa por criterio del target: por cada muestra (4.1) y cada proceso completo (4.2). Comparar resultados estructurado vs. aleatorio (4.3): si lo aleatorio revela problemas sistémicos, ampliar la muestra. Documentar mientras se evalúa: descripción, evidencia (captura), cómo reproducir, severidad.

### 4.1. Keyboard Navigation Testing (Solo para artefactos web/código)
Para cualquier artefacto HTML, URL o código: verificar navegación por teclado completa.
- **Tab**: recorrer todos los elementos interactivos en orden lógico (secuencia esperada).
- **Focus visible**: cada elemento debe mostrar indicador de foco claro (no confundir con navegación del navegador).
- **Focus trap**: detectar si el foco queda atrapado (ej. en modales sin cierre, menús infinitos).
- **Shift+Tab**: retroceso funcional.
- **Enter/Espacio**: activación de botones.
- **Flechas**: para componentes complejos (sliders, menúes, tabs — según patrón APG).

Documentar: orden de foco, visibilidad de indicador (contraste, estilo), si hay trampa o desorden, severidad (bloquea flujo = bloqueante).

### 5. Reportar
Informe con la plantilla de `references/audit-report.md`: resumen ejecutivo, alcance y método, hallazgos por severidad (🔴 Bloqueante / 🟠 Alto / 🟡 Medio / 🔵 Bajo) con criterio WCAG citado con número y nivel (A, AA, AAA), conformidad por criterio, problemas repetidos, excepciones → ADRs, próximos pasos priorizados. Al menos un ejemplo por criterio no cumplido; marcar lo repetido.

## Por tipo de artefacto

- **Archivo de Figma**: contraste de fills/texto, jerarquía y nombres de frames (orden de lectura), estados de foco como variants, targets, anotaciones APG/alt existentes, y señales de contenido (COGA/plain language).
- **HTML/código o URL**: todo lo anterior sobre el DOM renderizado + semántica (landmarks, headings, labels), teclado real (pase con Tab), skip link, idioma, zoom.
- **Capturas**: contraste, jerarquía visual, estados, contenido — declarar explícitamente qué NO es auditable sin el archivo (semántica, teclado, nombres accesibles).

## Checklist antes de entregar

- [ ] Alcance explícito: qué entra, qué no, target de conformidad.
- [ ] Muestra definida (estructurada + aleatoria + procesos completos).
- [ ] Easy Checks corrida como primera pasada.
- [ ] **Si es web/código: Keyboard Navigation Testing completado** (Tab, focus visible, focus trap, Shift+Tab, Enter/Espacio, flechas según patrón).
- [ ] Cada hallazgo con: severidad, criterio citado con número, evidencia, pasos, impacto, recomendación.
- [ ] Un ejemplo por criterio no cumplido; problemas repetidos marcados.
- [ ] Excepciones aceptadas registradas como ADR.
- [ ] Resumen ejecutivo con prioridades accionables (quick wins vs. estructurales).
- [ ] Reporte entregado en Google Sheet o Excel con 4 hojas: Hallazgos | Resumen | Patrones | Criterios de severidad.
- [ ] Propuesta de re-auditoría después de las correcciones.

## Referencias

- `references/wcag-em-method.md` — los 5 pasos de WCAG-EM con sus Methodology Requirements.
- `references/easy-checks.md` — los 13 chequeos de primera pasada del W3C (fuente en draft).
- `references/audit-report.md` — severidad, qué documentar (5.1) y plantillas de informe y hallazgo.
- `references/keyboard-navigation-testing.md` — guía completa para Paso 4.1 (Tab, focus visible, focus trap, flechas, Enter/Espacio).
- `references/report-structure-spreadsheet.md` — estructura de Google Sheet / Excel con 4 hojas: Hallazgos | Resumen | Patrones | Criterios.
