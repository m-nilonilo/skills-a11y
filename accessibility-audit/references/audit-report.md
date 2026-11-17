# Reporte de auditoría: severidad y plantilla

> Base: WCAG-EM Paso 5 (qué documentar — requerido y opcional), https://www.w3.org/TR/WCAG-EM/. La escala de severidad es **propuesta de esta skill**: WCAG-EM exige documentar "severity of the findings" y al menos un ejemplo por criterio no cumplido, pero la fuente no define una escala.

## Severidad (propuesta de la skill)

| Nivel | Criterio de clasificación |
|---|---|
| 🔴 **Bloqueante** | Impide completar la tarea a un grupo de usuarios (ej. sin teclado, sin foco visible, sin nombre accesible en un control esencial, CAPTCHA sin alternativa) |
| 🟠 **Alto** | Dificulta seriamente o hace propenso a errores (ej. contraste muy bajo en texto clave, errores de formulario sin mensaje correctivo, targets imposibles de acertar) |
| 🟡 **Medio** | Genera fricción o excluye parcialmente (ej. jerarquía de headings inconsistente, alt text pobre en imágenes informativas, sin variante reduced-motion) |
| 🔵 **Bajo** | Mejora la calidad general (ej. un landmark sin label único, minúsculas sostenidas, énfasis visual de más) |

Clasificar por **impacto en el usuario** primero, y anotar el criterio WCAG afectado con número y nivel (ej. 1.4.3 AA). Un fallo de nivel A suele tener más impacto — pero el criterio de severidad es el usuario, no el nivel.

## Qué documentar (requerido por WCAG-EM 5.1)

1. **Sobre la evaluación**: evaluador, comisionante, fecha (o período), versión/ID, responsable del producto.
2. **Alcance**: alcance del producto (1.1), target de conformidad (1.2), baseline de soporte (1.3), requisitos adicionales (1.4).
3. **Exploración**: tecnologías en las que se confía; vistas comunes; funcionalidad esencial.
4. **Muestra**: páginas/vistas estructuradas, aleatorias y procesos completos seleccionados (y método de selección).
5. **Resultados**: por muestra (4.1) y por proceso completo (4.2), con **descripción clara del problema, pasos para reproducirlo, severidad, capturas**; comparación estructurado vs. aleatorio (4.3).
6. Al menos **un ejemplo por criterio de éxito no cumplido** + **marcar los problemas repetidos**.
7. Opcionales de la fuente: statement de evaluación, score agregado, reporte machine-readable.

## Plantilla de informe

```markdown
# Auditoría de accesibilidad — [producto/flujo evaluado]

1. **Resumen ejecutivo** — alcance, target (default: WCAG 2.2 AA), muestra, 
   resultado por severidad (nº Bloqueante / Alto / Medio / Bajo), criterios no 
   cumplidos, top 5 prioridades.
2. **Alcance y método** — qué se auditó y qué no, tipo de artefacto (Figma/HTML/sitio), 
   sample set y por qué, herramientas/entorno.
3. **Hallazgos** — tabla: ID | Severidad | Criterio WCAG (nº + nivel) | Dónde (vista/pantalla) | 
   Evidencia (captura/referencia) | Cómo reproducir | Recomendación.
4. **Conformidad por criterio** — lista de criterios del target: cumplido / no cumplido / no aplicable.
5. **Problemas repetidos** — patrones sistémicos (ej. "ningún componente tiene estado de foco").
6. **Excepciones aceptadas** — decisiones documentadas como ADR (skill a11y-decision-records).
7. **Próximos pasos** — correcciones priorizadas (quick wins vs. estructurales), propuesta de re-auditoría.
```

## Plantilla de hallazgo individual

- **ID**: A11Y-0NN
- **Severidad**: 🔴/🟠/🟡/🔵
- **Criterio**: WCAG 2.2 x.x.x (nivel) / COGA Objetivo N / patrón APG
- **Dónde**: vista/pantalla/frame/componente
- **Evidencia**: captura + referencia al elemento
- **Reproducir**: pasos concretos
- **Impacto**: qué le pasa a la persona usuaria
- **Recomendación**: corrección sugerida + alternativa si hay trade-off (→ ADR)
