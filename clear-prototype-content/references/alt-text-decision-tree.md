# W3C Alt Text Decision Tree — Texto alternativo para imágenes

> Fuente: W3C/WAI Images Tutorial, "An alt Decision Tree", https://www.w3.org/WAI/tutorials/images/decision-tree/. Describe cómo usar el atributo `alt` de `<img>`. Para imágenes decorativas hay alternativas (CSS background); para texto como imagen, web fonts.

## El árbol de decisión (según la fuente)

**1. ¿La imagen contiene texto?**
- **Sí, y el texto también aparece como texto real cerca** → `alt` vacío (imagen decorativa).
- **Sí, y el texto se muestra solo por efecto visual** → `alt` vacío (decorativa).
- **Sí, y el texto cumple una función específica (ej. es un ícono)** → el `alt` comunica la **función** de la imagen.
- **Sí, y el texto de la imagen no está presente de otra forma** → el `alt` incluye **el texto de la imagen**.

**2. ¿La imagen está en un link o botón, y sería difícil o imposible entender qué hace el link/botón sin ella?**
- **Sí** → el `alt` comunica el **destino del link o la acción** que dispara.
- **No** → continuar.

**3. ¿La imagen aporta significado a la página o contexto actual?**
- **Sí, gráfico simple o fotografía** → descripción breve que transmita ese significado.
- **Sí, gráfico o información compleja** → incluir la información en otro lugar de la página (no solo en la imagen).
- **Sí, contenido redundante con texto real cercano** → `alt` vacío.

**4. ¿La imagen es puramente decorativa o no está destinada a los usuarios?**
- **Sí** → `alt` vacío (no "foto de..." ni espacios: vacío).
- **No** → continuar.

**5. ¿El uso de la imagen no está listado arriba o no está claro qué alt text proveer?**
- El árbol no cubre todos los casos; para más detalle, ver el Images Tutorial de la fuente.

## Cómo se aplica en el prototipo de Figma

- Anotar sobre cada imagen del prototipo: **qué es** (decorativa / funcional / informativa / compleja / de texto) y **el alt text propuesto** (o "alt vacío").
- Imágenes de texto: reemplazar por texto real con web font siempre que sea posible (recomendación de la fuente).
- Para imágenes complejas (gráficos, infografías): además del alt breve, la fuente exige que la información completa exista como texto en otro lugar de la página — anotar dónde.
