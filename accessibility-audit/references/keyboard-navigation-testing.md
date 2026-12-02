# Keyboard Navigation Testing — Chequeo completo de navegación por teclado

Referencia para Paso 4.1 de la auditoría. **Aplica solo a artefactos web/código** (HTML, URL, aplicaciones front-end). No aplica a Figma o capturas.

---

## Qué se prueba

| Aspecto | WCAG Criterio | Qué validar |
|---|---|---|
| Acceso por teclado | 2.1.1 (A) | Todos los elementos interactivos son activables sin ratón |
| Orden de Tab | 2.4.3 (A) | El orden de tabulación es lógico y predecible (izq→der, arr→abj, o por prioridad funcional) |
| Foco visible | 2.4.7 (AA) | Indicador claro (outline, border, cambio de color) dónde está el foco |
| Focus trap | 2.4.3 (A) | Foco no queda atrapado en subcomponentes (modales, menúes, diálogos) |
| Componentes complejos | 2.1.1 (A) + patrón APG | Sliders, tabs, menúes anidados: flechas arriba/abajo/izq/der funcionan |
| Escape / Cerrar | 2.1.1 (A) | Modales/diálogos: Escape devuelve foco al disparador |

---

## Pasos de testing

### 1. Recorrido completo con Tab

**Cómo**: 
1. Recargar página limpia (sin sesión previa, sin historial de foco).
2. Presionar **Tab** reiteradamente.
3. Anotar orden en que se iluminan elementos.

**Qué buscar**:
- ¿Todos los botones, links, inputs, dropdowns son alcanzables?
- ¿El orden es: izquierda → derecha, arriba → abajo?
- ¿Hay elementos ocultos/deshabilitados que no deberían recibir foco?
- ¿Hay elementos visibles/interactivos que no reciben foco?

**Red flags**:
- Botón importante no alcanzable (focus skip).
- Orden: botón de abajo → botón de arriba (nonsense).
- Foco "desaparece" (arrastrado a elemento offscreen).

**WCAG**: 2.4.3 (A) Focus Order.

---

### 2. Visibilidad del indicador de foco

**Cómo**:
1. Hacer Tab hasta un elemento.
2. Observar sin mover el ratón: ¿Se ve dónde está el foco?

**Qué buscar**:
- Outline, border, cambio de color, sombra, fondo.
- Contraste del indicador vs. fondo: ¿≥ 3:1 (mínimo)?
- Espacio visual (no confundir con hover).

**Red flags**:
- Ningún cambio visual (foco invisible).
- Indicador muy tenue (outline: 1px gray en gris).
- Confundido con hover (usuario no sabe si está enfocado o solo pasando el ratón).

**WCAG**: 2.4.7 (AA) Focus Visible.

**Test**: Zoom a 200% — ¿aún visible? Zoom a 400% — ¿sin desaparecer?

---

### 3. Detección de Focus Trap

**Cómo**:
1. Abrir modal/diálogo.
2. Presionar Tab repeatedly hasta el final.
3. Anotar: ¿Qué ocurre cuando Tab alcanza el último elemento?

**Qué buscar**:
- Foco avanza al siguiente elemento dentro del modal (correcto).
- Foco "salta" afuera del modal (incorrecto).
- Foco queda atrapado en el último elemento (no vuelve al primero con Tab).

**Escenarios comunes**:
- Modal sin cerrar visible.
- Menú desplegable infinito.
- Popup con Tab deshabilitado (trampa deliberada pero incorrecta).

**Red flags**:
- Tab final → foco desaparece.
- Shift+Tab inicial → foco no retrocede.
- Foco "atrapado" sin forma de escapar (excepto Escape).

**WCAG**: 2.4.3 (A) Focus Order.

**Patrón APG**: [Dialog (Modal)](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/) — focus debe ciclar dentro del diálogo.

---

### 4. Navegación con Shift+Tab (retroceso)

**Cómo**:
1. Presionar Tab hasta el final.
2. Presionar **Shift+Tab** reiteradamente.

**Qué buscar**:
- ¿Foco retrocede en orden inverso?
- ¿Llega al primer elemento?

**Red flags**:
- Shift+Tab no funciona (componente personalizado).
- Orden inverso incorrecto (raro, pero ocurre en JS mal escrito).

---

### 5. Activación con Enter / Espacio

**Cómo**:
1. Tab a un botón, link, o checkbox.
2. Presionar **Enter** o **Espacio** (según tipo).

**Qué buscar**:
- ¿Botón: se activa (click)?
- ¿Link: navega (href)?
- ¿Checkbox: se marca?
- ¿Input texto: se puede escribir?

**Red flags**:
- Enter no funciona.
- Espacio desplaza la página en vez de activar (mal wiring).
- Componente personalizado requiere "Enter solamente" (incorrecto).

**WCAG**: 2.1.1 (A) Keyboard.

---

### 6. Navegación con flechas (componentes complejos)

**Aplica a**: Sliders, tabs, menúes anidados, árboles, listas combobox.

**Cómo**:
1. Tab a componente.
2. Presionar **Flecha arriba/abajo** o **Flecha izq/der** (según patrón).

**Qué buscar**:
- ¿Foco se mueve entre opciones?
- ¿Orden es correcto (1→2→3 o 3→2→1)?
- ¿Home/End funcionan (ir a primero/último)?

**Patrón APG (ejemplos)**:
- **Tabs**: Flecha izq/der para cambiar tab.
- **Combobox**: Flecha arriba/abajo para abrir/navegar lista.
- **Slider**: Flecha izq/der o arriba/abajo para ajustar valor.
- **Treegrid**: Flecha arriba/abajo/izq/der para navegar árbol.

**Red flags**:
- Flechas no funcionan (componente no implementa patrón).
- Orden incorrecto.
- Home/End no existe.

**WCAG**: 2.1.1 (A) Keyboard + patrón APG específico.

---

## Documentación de hallazgos de keyboard

### Formato: Tabla de entrada para Hoja de Hallazgos

```markdown
| ID | Severidad | Criterio | Pantalla | Componente | Hallazgo | Cómo reproducir | Recomendación | Método |
|----|-----------|----------|----------|-----------|----------|-----------------|---------------|--------|
| A11Y-005 | 🔴 | 2.4.7 (AA) | Checkout | Input CC | Sin foco visible | 1. Tab a campo CC. 2. Observar: No hay outline. | Agregar :focus { outline: 2px solid #0066cc; } | Keyboard - Focus Visible |
| A11Y-006 | 🔴 | 2.4.3 (A) | Pago | Modal de confirmación | Focus trap: Shift+Tab en primer elemento no retrocede fuera | 1. Abrir modal. 2. Presionar Tab 5 veces. 3. Shift+Tab: foco queda atrapado. | Implementar focus cycling: último elemento Tab → foco → primer elemento. | Keyboard - Focus Trap |
| A11Y-007 | 🟠 | 2.1.1 (A) | Carrito | Botón "Eliminar artículo" | No se puede activar con Enter (requiere Espacio) | 1. Tab a botón. 2. Presionar Enter: no ocurre nada. 3. Presionar Espacio: funciona. | Replicar Enter como Enter & Espacio en JS: `addEventListener('keydown', e => { if (e.key === 'Enter' || e.key === ' ') { ... } })` | Keyboard - Enter/Space |
```

---

## Checklist rápido (5 min testing)

- [ ] Tab: ¿Todos los botones, links, inputs son alcanzables? ¿Orden lógico?
- [ ] Focus visible: ¿Hay outline/indicador claro (contraste ≥ 3:1)?
- [ ] Focus trap: ¿En modales, Tab en último elemento cicla de vuelta?
- [ ] Shift+Tab: ¿Retrocede en orden inverso?
- [ ] Enter/Espacio: ¿Botones y checkboxes se activan?
- [ ] Flechas (si aplica): ¿Componentes complejos responden?

---

## Referencias

- [WCAG 2.4.3 Focus Order](https://www.w3.org/WAI/WCAG22/Understanding/focus-order)
- [WCAG 2.4.7 Focus Visible](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible)
- [WCAG 2.1.1 Keyboard](https://www.w3.org/WAI/WCAG22/Understanding/keyboard)
- [APG Dialog Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/)
- [APG Tabs Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/tabs/)
- [APG Combobox Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/combobox/)
