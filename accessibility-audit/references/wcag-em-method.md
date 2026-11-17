# WCAG-EM: metodología oficial de evaluación de accesibilidad

> Fuente: WCAG Evaluation Methodology (WCAG-EM) 2.0, https://www.w3.org/TR/WCAG-EM/ (W3C/WAI). Define 5 pasos con "Methodology Requirements". En esta skill se aplica a cualquier artefacto digital (diseños en Figma, HTML, sitios publicados, apps): la fuente habla de "digital product" y "views" — acá "views" = pantallas/estados del diseño.

## Paso 1 — Definir el alcance de la evaluación

- **1.1 Alcance del producto**: definir el target sin ambigüedad — que para cada vista sea inequívoco si está dentro o fuera del alcance. Documentar terceros (contenido de otros), versiones móviles/idiomas, y partes no obvias (ej. una tienda con otra URL que sigue siendo parte del producto).
- **1.2 Target de conformidad**: elegir nivel WCAG (A, AA o AAA). Nota de la fuente: **"WCAG 2 Level AA is the generally accepted and recommended target"**. Evaluar por encima del target puntualmente y documentarlo ayuda a planificar mejoras.
- **1.3 Baseline de soporte de accesibilidad**: definir las combinaciones mínimas de OS + navegador + tecnología de asistencia con las que el producto debe funcionar (en consultas con quien encarga la evaluación).
- **1.4 Requisitos adicionales** (opcional).

## Paso 2 — Explorar el producto a evaluar

- **2.1 Vistas comunes**: típicamente las accesibles desde el punto de entrada (home, pantalla inicial) y enlazadas desde header/nav/footer.
- **2.2 Funcionalidad esencial**: lista de lo que los usuarios pueden hacer (comprar, registrarse, completar formularios). No exhaustiva: lo esencial al propósito del producto.
- **2.3 Variedad de tipos de muestra** (plantillas, componentes, estados).
- **2.4 Tecnologías en las que se confía** (en diseño: sistema de diseño usado; en web: stack front-end).
- **2.5 Otras muestras relevantes**.
- Notas de la fuente: hacer **chequeos exploratorios tempranos** (ej. vistas con falta de contraste o estructura → anotarlas para evaluación detallada); tener **acceso a todas las partes** (cuentas creadas, datos representativos cargados).

## Paso 3 — Seleccionar una muestra representativa

Muestra **estructurada** (vistas clave, plantillas principales) + muestra **aleatoria** (para no auditar solo lo pulido) + **procesos completos** (flujos de punta a punta, ej. checkout íntegro).

## Paso 4 — Evaluar la muestra seleccionada

- **4.1** Chequear todas las muestras iniciales contra los criterios del target de conformidad.
- **4.2** Chequear todos los procesos completos.
- **4.3** Comparar resultados de muestras estructuradas vs. aleatorias (si las aleatorias revelan problemas sistémicos, ampliar la muestra).

## Paso 5 — Reportar los hallazgos (ver `audit-report.md`)

Documentar mientras se evalúa (no al final), con al menos: evaluador, comisionante, fecha, alcance, target de conformidad, baseline, muestra evaluada, y resultados por muestra y proceso. La fuente recomienda incluir **"clear issue descriptions, steps to reproduce, severity of the findings, screenshots and/or videos"**, al menos **un ejemplo por cada criterio de éxito no cumplido**, e **indicar los problemas repetidos**.
