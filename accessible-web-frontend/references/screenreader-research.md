# Investigación de campo: usuarios de lectores de pantalla

*(Referencia compartida con `figma-accessible-prototyping`; justifica prioridades de front-end.)*
*(Nota: la navegación por encabezados 71,6% aplica directo al DOM: jerarquía h1-h6 real.)*
*(Landmarks: 31,8% los usa siempre o a menudo; regla de oro de la fuente: ≤7 por página.)*
*(CAPTCHA: ítem más problemático — ver 3.3.8 Accessible Authentication.)*

## Datos

> Fuentes: WebAIM Screen Reader User Survey #10 (2024), https://webaim.org/projects/screenreadersurvey10/ — y OMS/World Bank, World report on disability, https://www.who.int/publications/i/item/9789241564182

## Dimension (por qué priorizar accesibilidad)

- OMS/Banco Mundial (*World report on disability*): "more than a billion people in the world today experience disability". La OMS señala además que esa población tiene en general peor salud, menos logros educativos y menos oportunidades económicas, en gran parte por falta de servicios y barreras.
- WebAIM #10: 1539 respuestas válidas (encuesta realizada entre diciembre 2023 y enero 2024); 76,6% reporta ceguera, 19,9% baja visión; 89,9% usa lectores de pantalla por discapacidad.

## Lectores de pantalla: cuáles se usan

**Principal (primario):**
- JAWS 40,5% · NVDA 37,7% · VoiceOver 9,7%
- Con diferencias regionales fuertes: en Norteamérica JAWS 55,5% vs NVDA 24,0%; en Asia NVDA 70,8% vs JAWS 22,9%.

**De uso común (no solo primario):** NVDA 65,6% · JAWS 60,5% · VoiceOver 43,9%. El 71,6% usa más de un lector de pantalla.

**Combinaciones lector+navegador más comunes:** JAWS con Chrome 24,7% · NVDA con Chrome 21,3% · JAWS con Edge 11,4% · NVDA con Firefox 10,0% · VoiceOver con Safari 7,0%.

## Cómo navegan (impacto directo en cómo se arma el prototipo)

- **Navegación por encabezados: 71,6%** — "it remains the predominant method" para encontrar información. Los usuarios avanzados lo usan aún más (78%).
- **Niveles de encabezado** ("Heading 1", "Heading 2"): 88,8% los encuentra muy o algo útiles.
- **Landmarks/regiones**: 31,8% los usa siempre o a menudo (en aumento desde 25,6% en 2021), pero solo 3,7% como método principal.
- **Ítems más problemáticos** (estables en los últimos 14 años): **CAPTCHA es el más problemático por margen notable**; "missing or improper headings" entre los más citados. Las personas con discapacidad rankean CAPTCHA como problemático el doble que el resto.

## Traducción al diseño en Figma

1. **Jerarquía de encabezados real**: definir en el prototipo qué texto es H1/H2/H3 (anotarlo). Es el método de navegación #1.
2. **Landmarks**: indicar regiones (header, nav, main, footer, aside).
3. **Evitar CAPTCHA salvo inevitable**; si existe, proveer alternativa accesible.
4. **Probar en las combinaciones más usadas** (JAWS+Chrome, NVDA+Chrome) cuando el prototipo llegue a código.
5. Nombres accesibles en todo control: el lector anuncia el nombre, no el ícono.
