# figma-a11y — Serie de skills: prototipos en Figma con criterios de accesibilidad y contenido fácil de consumir


| Skill | Qué hace |
|---|---|
| **figma-accessible-prototyping** | Criterios de accesibilidad visual e interacción para diseñar/revisar pantallas en Figma: WCAG 2.2 (contraste, foco, target size, orden de lectura), patrones WAI-ARIA APG (roles, teclado, estados) y preferencias de usuario de CSS Media Queries Level 5 (reduced-motion, contraste, tema claro/oscuro). |
| **clear-prototype-content** | Contenido cognitivamente accesible: los 8 objetivos COGA del W3C, reglas de Plain Language (digital.gov), teoría de la carga cognitiva (Sweller) y el árbol de decisión de alt text del W3C. |
| **a11y-decision-records** | Registro de decisiones de accesibilidad con formato ADR (adr.github.io): contexto, criterio aplicado, opciones, decisión y consecuencias. |
| **accessible-web-frontend** | Maquetado web accesible con HTML semántico claro, agnóstico del stack (React, Vue, Angular, Svelte, PHP, Rails, Django, HTML estático): landmarks y elementos de sección, jerarquía de headings, elementos nativos antes que ARIA, nombres accesibles, teclado y foco, formularios, CSS adaptativo. |
| **accessibility-audit** | Auditoría de diseños, prototipos e interfaces ya realizados con el método oficial WCAG-EM (alcance, muestra representativa, evaluación, reporte) y Easy Checks de primera pasada: informe con hallazgos por severidad, criterio WCAG citado, evidencia y prioridades. |

Las cinco se activan en cadena: al prototipar en Figma (skill 1), el copy (skill 2) y las decisiones (skill 3) quedan aplicados y registrados; al pasar a código, la skill 4 lleva los mismos criterios al HTML renderizado; y la skill 5 audita cualquier diseño o interfaz ya realizada con el mismo set de criterios.

## Fuentes (todo el contenido de las referencias se extrajo de estas)

| Fuente | URL | Aporta |
|---|---|---|
| WCAG 2.2 (W3C) | https://www.w3.org/TR/WCAG22/ | Criterios de éxito de accesibilidad visual, interacción y contenido |
| COGA: Making Content Usable (W3C) | https://www.w3.org/TR/coga-usable/ | Los 8 objetivos de diseño para accesibilidad cognitiva |
| WAI-ARIA Authoring Practices (W3C) | https://www.w3.org/WAI/ARIA/apg/ | Patrones de teclado, roles y estados para componentes; prácticas: Landmark Regions, Keyboard Interface, Accessible Names |
| ARIA in HTML (W3C) | https://www.w3.org/TR/html-aria/ | Reglas normativas: cuándo NO usar role/aria-* sobre semántica nativa |
| WCAG Evaluation Methodology (WCAG-EM) 2.0 (W3C) | https://www.w3.org/TR/WCAG-EM/ | Método oficial de auditoría: alcance, muestra, evaluación, reporte |
| Easy Checks – A First Review (W3C, draft) | https://www.w3.org/WAI/test-evaluate/easy-checks/ | 13 chequeos de primera pasada |
| CSS Media Queries Level 5 (W3C) | https://www.w3.org/TR/mediaqueries-5/ | prefers-reduced-motion, prefers-contrast, prefers-color-scheme |
| Plain Language (US Gov / digital.gov) | https://digital.gov/guides/plain-language | Legibilidad y simplificación de contenido |
| Cognitive Load Theory (Sweller) | https://en.wikipedia.org/wiki/Cognitive_load | Carga intrínseca, extrínseca y germena |
| Architecture Decision Records | https://adr.github.io/ | Estructura para documentar decisiones con contexto y racional |
| W3C Alt Text Decision Tree | https://www.w3.org/WAI/tutorials/images/decision-tree/ | Estrategia para elegir texto alternativo |
| WebAIM Screen Reader Survey #10 | https://webaim.org/projects/screenreadersurvey10/ | Investigación: uso real de lectores de pantalla (2024) |
| OMS/World Bank, World report on disability | https://www.who.int/publications/i/item/9789241564182 | Dimensión global de la discapacidad |

## Estructura

```
figma-accessible-prototyping/
  SKILL.md
  references/  (wcag22-checklist, aria-interaction-patterns, adaptive-interfaces, screenreader-research)
clear-prototype-content/
  SKILL.md
  references/  (coga-objectives, plain-language-guidelines, cognitive-load, alt-text-decision-tree)
a11y-decision-records/
  SKILL.md
  references/  (adr-templates)
accessible-web-frontend/
  SKILL.md
  references/  (semantic-html, keyboard-and-focus, accessible-names, wcag22-web-checklist, screenreader-research)
accessibility-audit/
  SKILL.md
  references/  (wcag-em-method, easy-checks, audit-report)
evals/          (casos de prueba de la serie)
```

## Cómo instalar

### ToqanClaw

Desde el workspace del agente (el repo debe estar publicado en GitHub):

```bash
npx skills add <owner>/<repo> --skill figma-accessible-prototyping --agent '*' --yes --copy
npx skills add <owner>/<repo> --skill clear-prototype-content --agent '*' --yes --copy
npx skills add <owner>/<repo> --skill a11y-decision-records --agent '*' --yes --copy
npx skills add <owner>/<repo> --skill accessible-web-frontend --agent '*' --yes --copy
npx skills add <owner>/<repo> --skill accessibility-audit --agent '*' --yes --copy
```

Quedan en `skills/` del workspace e indexadas en `SKILLS.md`. Para actualizar: `npx skills update`.

### Claude Code

```bash
# personal (todas tus máquinas/proyectos)
git clone https://github.com/<owner>/<repo>.git /tmp/figma-a11y
cp -r /tmp/figma-a11y/figma-accessible-prototyping /tmp/figma-a11y/clear-prototype-content /tmp/figma-a11y/a11y-decision-records ~/.claude/skills/

# o a nivel proyecto (compartido con el squad vía el repo del proyecto)
cp -r /tmp/figma-a11y/*-*/ .claude/skills/
```

Más la conexión a Figma (una vez): `claude plugin install figma@claude-plugins-official` (recomendado; trae el MCP y las skills oficiales de Figma) o `claude mcp add --transport http figma https://mcp.figma.com/mcp`.

### Claude App

Descargando los archivos, comprimis la carpeta y la cargas dentro de la app de Claude como Skill personalizada siguiendo la ruta: Configuración>Personalización>Skills> + Agregar > Subir Skill



## Licencias y atribución

Las referencias de este repo resumen y citan material de terceros: documentos W3C (WCAG 2.2, COGA, WAI-ARIA APG, Media Queries 5, Images Tutorial), digital.gov / PlainLanguage.gov (contenido de gobierno de EE. UU.), Wikipedia (CC BY-SA, artículo Cognitive load), adr.github.io (CC BY 4.0), WebAIM Survey #10 y la publicación de la OMS (citada/enlazada). Verificar la licencia de cada fuente antes de redistribuir.
