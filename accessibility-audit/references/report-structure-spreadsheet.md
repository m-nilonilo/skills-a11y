# Estructura de Reporte en Google Sheet / Excel

## Formato y distribución
Archivo con 4 hojas: **Hallazgos | Resumen | Patrones | Criterios de Severidad**

---

## Hoja 1: Hallazgos

Tabla con las siguientes columnas:

| ID | Severidad | Criterio WCAG 2.2 (nivel) | Pantalla | Componente | Hallazgo | Cómo reproducir | Recomendación | Método de prueba | Patrón repetido | Estado | Responsable | Notas |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| A11Y-001 | 🔴 Bloqueante | 2.1.1 (A) | Login | Input password | Sin indicador de foco visible | Tab a campo password, no se ve borde/cambio | Agregar outline o border en :focus con contraste ≥ 3:1 | Keyboard testing (Tab) | Sí (todos los inputs) | Pendiente | Dev Lead | Afecta acceso |

**Validación de navegación por teclado (si aplica):**
- **Foco visible**: Sí / No / Parcial
- **Orden lógico de Tab**: Correcto / Incorrecto (especificar)
- **Focus trap detectado**: Sí (dónde) / No
- **Componentes con navegación por flechas**: Funcional / Fallando (cuál)

---

## Hoja 2: Resumen

### Subsección 2a: Por severidad y estado

Tabla pivot:

| Severidad | Total | Pendiente | En curso | Corregido | Aceptado |
|---|---|---|---|---|---|
| 🔴 Bloqueante | 3 | 2 | 1 | 0 | 0 |
| 🟠 Alto | 7 | 5 | 1 | 1 | 0 |
| 🟡 Medio | 12 | 10 | 2 | 0 | 0 |
| 🔵 Bajo | 8 | 8 | 0 | 0 | 0 |
| **TOTAL** | **30** | **25** | **4** | **1** | **0** |

### Subsección 2b: Por pantalla y severidad

Tabla:

| Pantalla | Bloqueante | Alto | Medio | Bajo | Total |
|---|---|---|---|---|---|
| Login | 1 | 2 | 3 | 1 | 7 |
| Dashboard | 1 | 2 | 4 | 2 | 9 |
| Producto | 1 | 3 | 5 | 5 | 14 |
| **TOTAL** | **3** | **7** | **12** | **8** | **30** |

---

## Hoja 3: Patrones repetidos

Tabla identificando problemas sistémicos:

| Patrón | Criterio WCAG | Frecuencia | Pantallas afectadas | Recomendación | Prioridad |
|---|---|---|---|---|---|
| Sin foco visible en inputs | 2.4.7 (AA) | 15 occurrencias | Login, Checkout, Perfil | Agregar :focus-visible global en componentes | 🔴 Alta |
| Alt text faltante en imágenes decorativas | 1.1.1 (A) | 8 occurrencias | Home, Producto, Blog | Usar alt="" para decorativas | 🟡 Media |
| Orden de Tab incorrecto | 2.4.3 (A) | 4 occurrencias | Checkout, Pago | Revisar tabindex, ajustar orden DOM | 🔴 Alta |
| Contraste insuficiente en hints | 1.4.3 (AA) | 12 occurrencias | Formularios | Aumentar ratio a ≥ 4.5:1 | 🟠 Alta |

---

## Hoja 4: Criterios de severidad

Referencia de clasificación:

| Nivel | Icono | Criterio de clasificación | Ejemplo | Criterios WCAG típicos |
|---|---|---|---|---|
| **Bloqueante** | 🔴 | Impide completar la tarea a un grupo de usuarios. Sin teclado, sin foco visible, sin nombre accesible en control esencial, CAPTCHA sin alternativa. | Usuario sin ratón no puede activar botón principal | 2.1.1 (A), 2.4.7 (AA), 1.1.1 (A), 3.3.4 (AA) |
| **Alto** | 🟠 | Dificulta seriamente o hace propenso a errores. Contraste muy bajo en texto clave, errores de formulario sin mensaje correctivo, targets imposibles de acertar. | Leer descripción de producto requiere lupa (contraste < 3:1) | 1.4.3 (AA), 3.3.1 (A), 2.5.5 (AAA) |
| **Medio** | 🟡 | Genera fricción o excluye parcialmente. Jerarquía de headings inconsistente, alt text pobre en imágenes informativas, sin variante reduced-motion. | Usuario con baja visión necesita zoom extremo en tabla | 1.3.1 (A), 1.1.1 (A), 2.3.3 (AAA) |
| **Bajo** | 🔵 | Mejora la calidad general. Landmark sin label único, minúsculas sostenidas, énfasis visual de más. | Falta label de región en footer | 1.3.1 (A), 3.3.5 (AAA) |

**Criterio de clasificación:** Impacto en el usuario > Nivel WCAG. Un fallo de nivel A puede ser Bajo si no afecta funcionalidad esencial.

---

## Instrucciones de generación

1. **Al auditador**: Completar Hallazgos con un registro por problema encontrado.
2. **Script/herramienta**: Generar automáticamente:
   - Hoja Resumen: pivot tables desde Hallazgos (agrupar por Severidad + Estado, Pantalla + Severidad).
   - Hoja Patrones: agrupar Hallazgos por `Patrón repetido`, contar ocurrencias.
   - Hoja Criterios: copiar tabla de referencia (no cambia).

3. **Post-auditoría**: Actualizar Estado en Hallazgos; las pivots se actualizan automáticamente.
