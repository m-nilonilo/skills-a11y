# Teoría de la Carga Cognitiva (John Sweller)

> Fuente: https://en.wikipedia.org/wiki/Cognitive_load. Sweller la desarrolló a fines de los años 80 a partir de estudios de resolución de problemas; argumentó que el diseño instruccional puede reducir la carga cognitiva del aprendiz.

## Los tres tipos de carga (definiciones de la fuente)

| Tipo | Definición | Quién la controla |
|---|---|---|
| **Intrínseca** | El esfuerzo asociado a un tema específico; la dificultad inherente del contenido (ej. calcular 2+2 vs. resolver una ecuación diferencial). No puede alterarse directamente, pero puede dividirse en sub-esquemas y enseñarse por partes. | El dominio |
| **Extrínseca** | La generada por **cómo se presenta** la información o tarea al usuario. Recursos usados en procesar la carga extrínseca se restan de los disponibles para lo esencial. Cuando lo intrínseco es difícil, **el material debe diseñarse para reducir la carga extrínseca**. | **El diseño** ← acá actúa el UX |
| **Germen/germana** | El trabajo dedicado a crear esquemas (almacenamiento permanente de conocimiento). No es una fuente independiente: aumenta si lo extrínseco es bajo, disminuye si lo extrínseco aumenta. | El usuario |

Nota de la fuente: la aditividad de los tres tipos fue cuestionada; hoy se considera que se influyen circularmente entre sí.

La **memoria de trabajo** está severamente limitada en capacidad y duración; los adultos mayores, estudiantes y niños experimentan cargas distintas (a menudo más altas).

## Aplicación al contenido de un prototipo

1. **Reducir la carga extrínseca es responsabilidad del diseño**: cada elemento que el usuario debe procesar sin aportar a su tarea (decoración ruidosa, instrucciones desordenadas, texto redundante, formatos inconsistentes) roba recursos de lo que importa.
2. **Manejar la carga intrínseca por partes**: dividir tareas complejas en pasos; un concepto por pantalla/paso (ver COGA Objetivo 1: "Make Each Step Clear").
3. **La redundancia resta**: si un ícono + label + tooltip repiten lo mismo, el usuario procesa tres veces lo mismo.
4. **Ejemplo de la fuente sobre medios**: describir un cuadrado verbalmente lleva más esfuerzo que **mostrarlo** — elegir el medio que no cargue innecesariamente al usuario.
5. **No confundir "menos carga" con "menos información"**: la meta es minimizar lo extrínseco para que los recursos vayan al contenido esencial (carga germena).
