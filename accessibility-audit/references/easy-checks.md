# W3C Easy Checks — primera pasada rápida

> Fuente: **[Draft]** "Easy Checks – A First Review of Web Accessibility", https://www.w3.org/WAI/test-evaluate/easy-checks/ (W3C/WAI). Es un borrador: citarlo como tal.

**Advertencia de la fuente:** estos chequeos son rápidos, no exhaustivos — una página puede pasarlos y aún tener barreras significativas ("more extensive assessment is needed"). Sirven como primera pasada; la evaluación completa es el método WCAG-EM.

## Los 13 chequeos (qué revisa y por qué, según la fuente)

| Check | Qué es | Por qué importa |
|---|---|---|
| **Alt text de imágenes** | Descripción corta que transmite el propósito de la imagen | La usan quienes no ven la imagen |
| **Título de página** | Se muestra en la barra/tab del navegador | Es lo primero que leen los lectores de pantalla; ubica a la persona |
| **Encabezados** | Comunican la organización del contenido, como un índice | Los usuarios de lectores de pantalla navegan con headings |
| **Contraste de color** | Diferencia entre colores adyacentes (texto-fondo, elementos interactivos, gráficos) | Sin contraste suficiente, hay gente que no puede leer ni encontrar elementos |
| **Skip link** | Primer elemento interactivo de la página | Permite saltar al contenido principal a teclado y lectores |
| **Foco de teclado visible** | Indicador visible de qué elemento tiene foco al tabular | Quienes usan teclado necesitan saber dónde están |
| **Idioma de la página** | Identificar el idioma primario | La tecnología de asistencia pronuncia correctamente |
| **Zoom** | Ampliar texto e imágenes | Al agrandar, el contenido debe seguir legible y usable |
| **Subtítulos (captions)** | Versión textual del habla y audio del video | Necesarios para personas sordas o con pérdida auditiva |
| **Transcripciones** | Versión textual del audio, separada del video | Para sordos, hipoacúsicos o dificultad para procesar audio |
| **Descripción de audio** | Describe la información visual del video | Para personas ciegas o que no ven bien el video |
| **Labels de formularios** | Texto junto a los campos que dice qué ingresar | Todos los necesitan para entender el formulario |
| **Campos requeridos** | Marcar qué campos son obligatorios | Facilita completar el formulario a cualquiera |

## Uso en la skill

Correr esta pasada primero sobre cada vista de la muestra (en Figma: título/nombres de frames, jerarquía, contraste, estados de foco, labels; en web: además skip link, idioma, zoom). Anotar lo fallado y pasar después a la evaluación completa por criterio (WCAG-EM Paso 4).
