# Architecture Decision Records (ADR) — Definiciones y plantillas

> Fuente: https://adr.github.io/ y https://adr.github.io/adr-templates/.

## Qué es un ADR (definición de la fuente)

- Una **Decisión Arquitectónica (AD)** es "a justified design choice that addresses a functional or non-functional requirement that is architecturally significant" (una elección de diseño justificada que responde a un requisito).
- Un **ADR** captura una única AD con su racional: ayuda a entender las razones de una decisión, junto con sus trade-offs y consecuencias.
- La colección de ADRs de un proyecto constituye su **decision log** (registro de decisiones). El sitio de la fuente extiende el uso de ADR a decisiones de diseño y otras ("any decision record") — base de esta skill para decisiones de accesibilidad.

## Plantillas existentes (según la fuente)

### 1. Nygard ADR
"An ADR consists of **title, status, context, decision, and consequences**" según "Documenting Architecture Decisions" de Michael Nygard (2011), la publicación que popularizó el concepto.

### 2. MADR (Markdown Architectural Decision Records)
Incluye **las opciones consideradas con sus pros y contras** ("the considered options with their pros and cons are crucial to understand the reasons for choosing a particular design") y metadatos como **decision makers y confirmación**, además del estado de la decisión. Hay versión full y minimal, anotada y bare.

### 3. Y-Statement
Forma corta (verbatim de la fuente):
> "In the context of <use case/user story>, facing <concern> we decided for <option> to achieve <quality>, accepting <downside>."

Forma larga: agrega "and neglected <other options>… accepting <downside/undesired consequences>, **because** <additional rationale>".

## Plantilla adaptada para decisiones de accesibilidad (adaptación de las anteriores)

⚠️ Esta plantilla es una **adaptación** de los formatos anteriores (estructura Nygard + opciones al estilo MADR), extendida para decisiones de accesibilidad en prototipos. No pertenece a la fuente original.

```markdown
# ADR-NNN: [Título de la decisión]

- **Fecha:** AAAA-MM-DD
- **Estado:** [Propuesta | Aceptada | Reemplazada por ADR-XXX | Desestimada]
- **Decisores:** [quién participó]
- **Contexto del prototipo:** [archivo de Figma, pantalla/flujo afectado]
- **Requisito o criterio aplicable:** [ej. WCAG 2.2 1.4.3 Contrast (Minimum) AA; COGA Objetivo 4; patron APG Tabs]
- **Opciones consideradas:** [opción A — pros/contras · opción B — pros/contras]
- **Decisión:** [qué se decidió]
- **Justificación:** [por qué, con referencia al criterio o a la investigación]
- **Consecuencias:** [qué gana, qué cede, qué queda pendiente, cómo se testea]
```

Numeración monótona (ADR-001, ADR-002…) — nunca reutilizar un número; una decisión reemplazada se marca "Reemplazada por ADR-NNN" (práctica estándar del ecosistema ADR).

## Ejemplo (ilustrativo)

# ADR-004: Botón "Reservar" con target 40px en móvil

- **Fecha:** (ejemplo)
- **Estado:** Aceptada (ejemplo)
- **Contexto:** checkout del prototipo X.
- **Criterio:** WCAG 2.2 2.5.8 Target Size (Minimum) AA (24×24 CSS px mínimo).
- **Opciones:** 24px mínimo (cumple AA) vs. 40px (recomendación móvil más generosa).
- **Decisión:** 40px.
- **Justificación:** cumple AA con margen; reduce errores de toque (COGA Objetivo 4).
- **Consecuencias:** más espacio en layouts densos; testear en pantallas pequeñas.

*(El contenido del ejemplo es ilustrativo, no una decisión real.)*
