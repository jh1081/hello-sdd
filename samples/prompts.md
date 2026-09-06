## Prompts por fase

|Fase|Prompt esencial|
|---|---|
|Constitución|"Proponme la constitución de este proyecto: N principios cortos y verificables sobre stack, calidad, tests y límites. Máx. 15 líneas. Espera mi aprobación. Proponme un docs/constitution.md con 6 principios innegociables, corto y verificables, que cubran: simplicidad del stack, relación entre spec y separación entre lógica e interfaz, política de tests, persistencia de e idioma del código y los mensajes. Máximo 15 líneas. Espera mi aprobacion"|
|Spec (entrevista)|"NO escribas código. Hazme preguntas de una en una (máx. 6) sobre casos límite, errores y alcance, y después genera spec.md con RF numerados en EARS, fuera de alcance, manejo de errores y criterios de finalización. Solo el QUÉ y el POR QUÉ."|
|Clarificación|"Revisa la spec como un QA profesional: ambigüedades, contradicciones, casos límite ausentes, conflictos con la constitución. Solo detecta, no resuelvas."|
|Plan|"Lee constitución y spec. Sin código: genera plan.md con módulos, modelo de datos, decisiones justificadas (con la alternativa descartada) y estrategia de tests. Indica qué RF cubre cada parte."|
|Tareas|"Divide el plan en tareas de <30 min, ordenadas por dependencia, cada una con sus RF y una línea 'Hecho cuando:' verificable. Con checkboxes."|
|Implementación|"Implementa SOLO la tarea Tn. Tests primero. Ejecuta la suite y muéstrame el resultado. Marca Tn como hecha y PÁRATE."|
|Validación|"Recorre la spec RF (Requisito Funcional) por RF: qué test cubre cada uno y su resultado. Veredicto final: ¿spec cumplida?"|
|Cambio|"Nuevo requisito: <X>. NO toques código: actualiza primero la spec y muéstrame el diff."|

Actúa como un Arquitecto de APIs senior y especialista en Spec-Driven Development (SDD).

Tu tarea es compilar la siguiente especificación técnica (SPEC) en un contrato formal ejecutable.

--- ESPECIFICACIÓN TÉCNICA (SPEC) ---
[Pega aquí el contenido de tu SPEC.md]
-------------------------------------

Requisitos del Contrato:
1. Formato de salida: Genera únicamente el contrato en [elegir: OpenAPI 3.1 en YAML / Esquemas de Pydantic v2 en Python / Esquemas de Zod en TypeScript].
2. Cobertura estricta:
   - Modela todos los campos de entrada y salida con sus tipos exactos.
   - Traduce todas las restricciones numéricas y de tamaño (ej. minItems, minimum, maximum, regex) directamente a las validaciones del contrato.
   - Modela los códigos de error HTTP y las respuestas de error estructuradas según las reglas ERR y EDGE definidas en la SPEC.
3. Prohibiciones:
   - NO implementes lógica de negocio, controladores, ni funciones de cálculo.
   - NO omitas propiedades ni uses comodines flexibles como `any` u objetos genéricos no tipados.
   - NO inventes campos que no estén mencionados en la sección de contratos de datos de la SPEC.
4. Salida: Devuelve exclusivamente el bloque de código del contrato, listo para ser guardado en un archivo sin explicaciones introductorias ni conclusiones.

   -------------------------------------------------------------------------------------------------------------
   Para las tareas:
   Actúa como Tech Lead de CondoCore y genera el archivo de tareas (PLAN.md / tareas.md) a partir de la SPEC técnica adjunta.

Debes alinearte estrictamente a la Constitución de CondoCore:
1. Stack y Arquitectura:
   - Solo FastAPI, React 18 (Vite) y MariaDB directo (sin ORMs pesados ni librerías adicionales innecesarias).
   - Separación estricta: lógica financiera, cálculos y transacciones en services de backend; la UI solo captura y renderiza.
   - Schemas Pydantic mandan como contrato único de datos.
   - Mensajes de error y respuestas al usuario 100% en español.

2. Reglas de Desglose de Tareas:
   - Duración: Cada tarea debe tomar <= 30 minutos.
   - Orden secuencial estricto por dependencias: Base de Datos -> Schemas Pydantic -> Services (Lógica) -> Endpoints -> Frontend -> Verificación Integral.
   - Checkboxes de Markdown (- [ ]).

3. Estructura Obligatoria por Tarea:
   - **Título y Dependencia:** Ej. `T3 — Backend: Servicio Centralizado (...)` y `Depende de: T2`.
   - **Requerimientos cubiertos:** Listar los RFs atendidos.
   - **Archivos Involucrados (File Scope):** Rutas exactas a crear o modificar. Prohibido tocar módulos fuera de ese alcance.
   - **Hacer:** Pasos concretos.
     * En endpoints/services: garantizar filtrado estricto por `company_id` y `SELECT ... FOR UPDATE` si maneja concurrencia financiera o correlativos.
   - **Hecho cuando (Verificación estricta según Art. 4):**
     * Cero tests decorativos.
     * En Backend/BD: Verificación mediante comprobación concreta en base de datos (queries MariaDB) o llamadas HTTP reproducibles (usando la empresa de prueba: "Residencias Las Palmas").
     * En Frontend: El criterio debe incluir que `npm --prefix frontend run build` finalice con código de salida 0.

Salida esperada:
Genera únicamente el documento Markdown de tareas sin introducciones ni comentarios adicionales.
-----------------------------------------------------------------------------------------------------------------------------------------
### Tareas Delta ###
Paso C: Crear "Tareas Delta" en tareas.mdNo modifiques tareas pasadas que ya están marcadas como [x] (T1 a T13). Agrega tareas incrementales al final del archivo:  
