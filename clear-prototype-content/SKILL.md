---
name: clear-prototype-content
description: >
  Redacción de contenido cognitivamente accesible para pantallas, prototipos y productos
  digitales: copy de UI, microcopy, mensajes de error, ayuda, formularios, textos alternativos
  y contenido para tests de usabilidad. Basada en COGA (los 8 objetivos de accesibilidad
  cognitiva del W3C), Plain Language Guidelines (digital.gov), teoría de la carga cognitiva de
  Sweller y el árbol de decisión de alt text del W3C. Usar SIEMPRE que se escriba o revise
  texto de interfaz en un diseño o prototipo — títulos, labels, botones, mensajes, tooltips,
  instrucciones, encuestas — y cuando se pida "contenido claro", "fácil de leer", "simplificar
  este texto" o preparar textos para usuarios no expertos.
---

# Contenido cognitivamente accesible

Skill de la serie **figma-a11y**: define cómo se escribe y jerarquiza el contenido de una pantalla para que sea fácil de consumir. Complementa a `figma-accessible-prototyping` (criterios visuales/interacción) y `a11y-decision-records` (registro de decisiones). Aplica igual en Figma, documentos de specs o cualquier entregable de UX.

## Principio base: tres cargas, una es tuya

De los tres tipos de carga cognitiva (Sweller), solo la **extrínseca** — la que genera cómo se presenta la información — está bajo control del diseño. Regla de oro: **cada elemento que el usuario procesa sin aportar a su tarea le roba recursos a lo que importa.** (Detalles y definiciones: `references/cognitive-load.md`.)

## Los 8 objetivos COGA como filtro

Recorrer las pantallas contra los 8 objetivos del W3C:

1. **Entender qué es cada cosa y cómo se usa** — labels claros, patrones e íconos familiares y consistentes.
2. **Encontrar lo que se necesita** — jerarquía clara, lo importante a la vista, búsqueda si el sitio es grande.
3. **Contenido claro y comprensible** — ver reglas de redacción abajo.
4. **Evitar y corregir errores** — formularios que previenen errores, feedback inmediato, siempre poder volver atrás, sin timeouts con pérdida de datos.
5. **Mantener el foco** — sin interrupciones ni contenido innecesario; indicar al inicio qué conviene preparar.
6. **Procesos que no dependan de memoria** — memoria de trabajo afectada ≈ 1–4 ítems simultáneos: nada de "recordá el código del paso anterior".
7. **Ayuda y soporte** — canales de ayuda humana, resúmenes de contenido largo, alternativas para números.
8. **Adaptación y personalización** — el usuario controla cuándo el contenido se mueve o cambia; no deshabilitar extensiones de asistencia.

Resúmenes y patrones por objetivo: `references/coga-objectives.md`.

## Reglas de redacción (Plain Language)

- **Escribir para la audiencia** — su lenguaje, su nivel de conocimiento. No es "escribir como para niños", es no poner barreras.
- **Voz activa**: quién hace qué. Pasiva oculta al responsable.
- **Tiempo presente**: la forma más simple del verbo; otros tiempos solo si la exactitud lo exige.
- **Oraciones cortas; bloques cortos de texto; palabras cortas.**
- **Sin verbos ocultos**: "Confirmamos tu reserva", no "Se realiza la confirmación de la reserva".
- **Sin dobles negativas ni cláusulas anidadas; lenguaje literal** (sin metáforas ni sarcasmo en UI).
- **Una instrucción por paso**, separada (flujos y formularios).
- **Oración temática** que organiza el contenido de cada bloque; **resumir documentos largos al inicio**.
- **Alternativas para conceptos numéricos** cuando el número no es lo esencial.

Guía completa con ejemplos: `references/plain-language-guidelines.md`.

## Reglas de estructura visual del contenido

- **Información clave arriba** de cada pantalla/bloque.
- **Encabezados descriptivos** y jerarquía consistente (H1→H3); son el método de navegación #1 de usuarios de lectores de pantalla (71,6%).
- **Listas para escanear**; tablas solo si hay relaciones complejas reales.
- **Negrita/cursiva** para enfatizar; **nunca mayúsculas sostenidas** ni subrayado (se confunde con link).
- **Espaciado en blanco** entre bloques; el fondo no compite con el contenido (COGA 4.4.10/4.4.11).

## Alt text para cada imagen

Clasificar cada imagen y definir su texto alternativo con el árbol de decisión del W3C: ¿contiene texto? ¿está en un link/botón? ¿aporta significado? ¿es decorativa? → alt con función / destino / descripción breve / alt vacío. Detalle completo: `references/alt-text-decision-tree.md`.

## Testear el contenido

- Testear **temprano y al menos dos veces** (iterar), no al final.
- **Paraphrase testing** para pantallas cortas y preguntas de encuesta; **usability testing** para flujos, formularios y búsqueda de información.
- Los focus groups miden actitudes, no comprensión: usarlos antes de escribir.

## Checklist antes de entregar

- [ ] Copy en voz activa, tiempo presente, oraciones cortas.
- [ ] Labels y botones describen la acción concreta.
- [ ] Mensajes de error dicen qué pasó Y cómo corregirlo.
- [ ] Una instrucción por paso; lo que el usuario debe preparar está avisado al inicio.
- [ ] Jerarquía de encabezados descriptiva y consistente.
- [ ] Nada depende de memoria del usuario entre pasos.
- [ ] Ayuda alcanzable desde donde surge el problema.
- [ ] Toda imagen clasificada con alt text definido.
- [ ] El contenido fue (o puede ser) puesto a test con paraphrase/usability testing.
