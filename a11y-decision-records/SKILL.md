---
name: a11y-decision-records
description: >
  Documentar decisiones de diseño y accesibilidad con formato ADR (Architecture Decision
  Records) dentro del archivo de Figma o junto al prototipo: contexto, criterio aplicado,
  opciones consideradas, decisión, justificación y consecuencias. Usar cuando se tome una
  decisión de accesibilidad significativa (excepciones a criterios, trade-offs de contraste,
  tamaño de target, uso de movimiento, orden de foco, patrones de interacción), al preparar
  un handoff que deba justificar criterios, al auditar un diseño existente, o cuando el
  usuario pida "documentar las decisiones", "dejar registro del criterio", "justificar por
  qué" o "que quede el porqué del diseño".
---

# Decisiones de accesibilidad documentadas (ADR)

Skill de la serie **figma-a11y**: define cuándo y cómo registrar decisiones de accesibilidad y diseño con formato ADR. Una decisión no documentada se pierde en el handoff: el ADR es el registro que permite a desarrollo, QA y UX saber qué se decidió, por qué y con qué consecuencias.

## Qué es un ADR

Una **Decisión Arquitectónica (AD)** es una elección de diseño justificada que responde a un requisito significativo; un **ADR** captura una única decisión con su racional, y la colección de ADRs de un proyecto es su **decision log** (registro de decisiones). El ecosistema ADR extiende el formato a decisiones de diseño en general — esta skill lo aplica a accesibilidad.

## Cuándo documentar

Registrar un ADR cuando la decisión es **significativa**:

- Se acepta no cumplir (o cumplir parcialmente) un criterio de accesibilidad, con justificación.
- Trade-offs: contraste vs. identidad visual de marca, tamaño de target vs. densidad, movimiento vs. performance.
- Elección de patrón de interacción no obvio (p. ej. tabs vs. accordion, drag con alternativa de un punto).
- Excepciones a estándares del sistema de diseño.
- Cambios de rumbo: un ADR nuevo reemplaza al anterior (nunca reescribir historia).

No documentar micro-decisiones evidentes ni alineadas con el sistema de diseño.

## Dónde va en Figma

- Crear una página **"ADR"** en el archivo de Figma del proyecto (o "docs/adr/" del repositorio si el flujo es de código).
- Un frame por ADR, numerados **monótonamente**: ADR-001, ADR-002… Nunca reutilizar números; el reemplazo se marca "Estado: Reemplazada por ADR-NNN".
- Desde el diseño, referenciar el ADR en la anotación del elemento afectado ("target 40px → ADR-004").

## Plantilla

Estructura Nygard (title, status, context, decision, consequences) + opciones al estilo MADR, adaptada a accesibilidad:

```markdown
# ADR-NNN: [Título]

- Fecha: AAAA-MM-DD
- Estado: [Propuesta | Aceptada | Reemplazada por ADR-XXX | Desestimada]
- Decisores: [quiénes]
- Contexto del prototipo: [archivo/pantalla/flujo]
- Criterio aplicable: [WCAG 2.2 x.x.x (nivel); COGA objetivo N; patrón APG]
- Opciones consideradas: [opción A — pros/contras · opción B — pros/contras]
- Decisión: [qué se decidió]
- Justificación: [por qué, con referencia al criterio o investigación]
- Consecuencias: [qué gana, qué cede, qué queda pendiente, cómo se testea]
```

Plantillas originales (Nygard, MADR, Y-statement), definiciones de la fuente y un ejemplo ilustrativo: `references/adr-templates.md`.

## Reglas de calidad

- **Una decisión por ADR**: si aparecen dos, separar.
- El **criterio aplicable se cita con número** (WCAG 2.2 1.4.3 AA), no genérico ("cumple accesibilidad").
- Las opciones consideradas son obligatorias en decisiones de trade-off: el "por qué no" es la mitad del valor del registro.
- Las consecuencias incluyen **qué queda pendiente y cómo se testea**.
- Mantener los ADRs escritos en el idioma de trabajo del equipo.

## Flujo con las otras skills de la serie

1. `figma-accessible-prototyping` y `clear-prototype-content` definen los criterios a aplicar.
2. Cuando una decisión significativa surge al aplicarlos, registrarla con esta skill.
3. Al final, el archivo queda con el prototipo + ADRs + anotaciones: handoff completo.
