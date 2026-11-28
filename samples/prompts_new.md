Aquí tienes la adaptación de cada instrucción. El objetivo principal es indicarle a la IA que **no empiece desde cero**, sino que tome como base los archivos existentes (`spec.md`, `plan.md`, `tasks.md`), preserve lo que ya funciona y realice una **actualización viva** integrando las nuevas funciones o correcciones sin generar duplicados.

---

### 1. Spec (Entrevista y Actualización)
> **Prompt adaptado:**  
> *"NO escribas código. Lee el **`spec-consolidado.md`** actual y el nuevo requerimiento/cambio que te proporciono. Hazme preguntas de una en una (máx. 6) enfocadas en: impacto sobre el comportamiento existente, casos límite de la nueva funcionalidad, posibles regresiones y alcance. Tras mis respuestas, **actualiza `spec-consolidado.md`** integrando los cambios: mantén o ajusta los Requerimientos Funcionales (RF) existentes numerados en sintaxis EARS, agrega los nuevos RF, actualiza el 'fuera de alcance', el manejo de errores y los criterios de aceptación. Solo el QUÉ y el POR QUÉ, manteniendo una única fuente de la verdad."*

* **Por qué funciona:** Obliga al modelo a evaluar el impacto cruzado con lo que ya estaba especificado y le prohíbe reescribir todo ignorando el contexto anterior.

---

### 2. Clarificación (QA de la especificación actualizada)
> **Prompt adaptado:**  
> *"Revisa el `spec-consolidado.md` actualizado actuando como un QA profesional senior: busca ambigüedades, contradicciones entre los requerimientos antiguos y los nuevos, casos límite no contemplados, vacíos que puedan causar regresiones en lo ya implementado y posibles conflictos con la constitución/reglas base del proyecto. detecta e informa de los hallazgos con su impacto; resuelve y si es necesario realizame preguntas."*

* **Por qué funciona:** Pone foco crítico en la **consistencia** (que lo nuevo no rompa o contradiga lo viejo).

---

### 3. Plan (Actualización de arquitectura e impacto técnico)
> **Prompt adaptado:**  
> *"Lee la constitución/reglas base y el `spec-consolidado.md` actualizado. Sin escribir código de implementación: **actualiza `plan-consolidado.md`**. Identifica qué partes de la arquitectura, módulos existentes o modelos de datos se modifican y cuáles se añaden. Documenta las nuevas decisiones técnicas justificadas (incluyendo la alternativa descartada), la estrategia de pruebas para la nueva funcionalidad y los tests de regresión necesarios para lo ya construido. Mapea explícitamente qué RF cubre cada cambio."*

* **Por qué funciona:** Exige diferenciar entre "código nuevo" y "refactor/modificación de código existente", forzando a contemplar pruebas de regresión.

---

### 4. Tareas (Descomposición de cambios y nuevas tareas)
> **Prompt adaptado:**  
> *"Lee el `plan-consolidado.md` actualizado y el estado actual de `tareas-consolidado.md`. Sin tocar las tareas ya completadas, **actualiza la lista de tareas**: inserta las nuevas tareas y ajusta o reordena las pendientes según sus dependencias técnicas. Cada tarea debe durar <30 min, estar vinculada a sus respectivos RF e incluir una condición 'Hecho cuando:' verificable (incluyendo validación de no regresión). Usa formato con checkboxes `[ ]`."*

* **Por qué funciona:** Protege el historial de lo que ya se completó y evita que la IA regenere una lista que te haga rehacer trabajo ya validado.
