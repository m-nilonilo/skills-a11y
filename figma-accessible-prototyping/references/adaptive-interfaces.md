# CSS Media Queries Level 5 — Interfaces adaptativas a preferencias del usuario

> Fuente: https://www.w3.org/TR/mediaqueries-5/ (W3C). Sección 12: "User Preference Media Features". Valores y definiciones extraídos de la especificación.

## Las 6 features de preferencia del usuario

| Feature | Valores | Qué detecta (según la fuente) |
|---|---|---|
| `prefers-reduced-motion` | `no-preference \| reduce` | Si el usuario pidió al sistema **minimizar el movimiento no esencial**. `reduce` = prefiere una interfaz que elimina o reemplaza animaciones que provocan incomodidad (sensibilidad vestibular) o distracción (déficits de atención). |
| `prefers-reduced-transparency` | `no-preference \| reduce` | Deseo de reducir la transparencia en la página. |
| `prefers-contrast` | `no-preference \| less \| more \| custom` | Si el usuario pidió **más o menos contraste**: se responde ajustando el ratio de contraste entre colores adyacentes o cuánto destacan los elementos. |
| `forced-colors` | `none \| active` | Modo "Forced Colors" del agente de usuario. |
| `prefers-color-scheme` | `light \| dark` | Preferencia de **tema claro u oscuro**. `light` = texto oscuro sobre fondo claro (default web); `dark` = texto claro sobre fondo oscuro. |
| `prefers-reduced-data` | `no-preference \| reduce` | Deseo de usar menos datos al cargar la página. |

**Advertencia de la fuente sobre `prefers-contrast`:** usar `@media (prefers-contrast)` sin calificar (`more`/`less`) para aplicar estilos de alto contraste es "incorrect and user-hostile" — el uso sin cualificar corresponde a casos específicos (p. ej. combinar con `custom`).

## Cómo se refleja en el prototipo de Figma

1. **Movimiento**: si el flujo tiene animaciones, transiciones o parallax, agregar variante/anotación "reduced-motion" (qué se muestra en su lugar). El criterio WCAG relacionado es 2.3.3 Animation from Interactions (AAA).
2. **Tema claro/oscuro**: si el producto soporta dark mode, definir las variantes de color del sistema para ambos esquemas y verificar contraste en ambos (el contraste que pasa en claro puede fallar en oscuro).
3. **Contraste aumentado**: si hay un modo de alto contraste o el design system lo define, anotarlo como variante y validarlo.
4. En el handoff, listar qué media queries debe contemplar el desarrollo.

## Relación con criterios WCAG

- 2.3.3 Animation from Interactions (AAA): la animación se puede desactivar salvo esencial.
- 1.4.3 / 1.4.11 Contraste: los valores deben cumplirse en todos los esquemas de color definidos.
