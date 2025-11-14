# Resultados de Pruebas — InclusiveBudget

Este documento consolida los resultados obtenidos durante las diferentes fases de validación del sistema **InclusiveBudget**, incluyendo **pruebas unitarias manuales**, **pruebas automáticas** y **pruebas de usabilidad con usuarios reales** en tres roles distintos: Jefe/Cliente, Comercial y Arquitecto/Constructor.  
El objetivo principal fue garantizar la calidad funcional, técnica y experiencial de la aplicación antes de su entrega final.

---

# 1. Pruebas Unitarias Manuales

Durante el desarrollo del sistema se elaboró un stack de **83 pruebas unitarias manuales**, construidas por los desarrolladores responsables de cada módulo.

Estas pruebas abarcaron funcionalidades clave como:

- Gestión de proyectos  
- Flujo de presupuestación (rápido y detallado)  
- Gestión de materiales, precios y proveedores  
- Exportes a Excel  
- Cálculo y registro de gastos  
- Gestión de usuarios y roles  
- Dashboard y filtros  

### Resultados generales

- **Pruebas exitosas:** Aprox. **75** pruebas fueron exitosas.  
- **Pruebas fallidas:** Cerca de **8** casos arrojaron errores menores:
  - Validaciones incorrectas  
  - Cálculos incompletos  
  - Inconsistencias en validación de UI  
  - Desajustes menores en flujos específicos

### Corrección de incidencias

Todos los defectos detectados fueron corregidos por el equipo antes de la entrega final.  
Una vez corregidos, las funcionalidades afectadas fueron verificadas nuevamente.

---

# 2. Pruebas Automáticas

Se desarrollaron pruebas automáticas (unitarias e integradas) para **10 historias de usuario seleccionadas** (podran encontar las otras 27 mas detalladas en la pagina de Pruebas Automatizadas finales) por su relevancia dentro del proyecto.

Estas pruebas validaron:

- Cálculo matemático en ítems del presupuesto  
- Generación de Excel con estructura real  
- Filtrado y ordenamiento de datos  
- Respuestas de endpoints según permisos  
- Integración front–backend para flujos críticos  
- Generación de presupuestos con IA
- Generación de presupuestos detallados

### Resultados

- **100% de los tests automáticos aprobados satisfactoriamente.**  
- No se identificaron fallos en este conjunto.

---

# 3. Pruebas de Usabilidad

Se realizaron pruebas con **usuarios reales** en tres roles distintos, evaluando eficiencia, claridad, facilidad de uso y satisfacción percibida.

---

## 3.1 Jefe / Cliente

Las pruebas se realizaron en un entorno moderado, en el salón 27-301. El participante realizó tareas como iniciar un proyecto con el Chatbot, generar presupuesto detallado y editar ítems.

### Hallazgos principales

- Interacción con el Chatbot fluida; solicitó ejemplos visibles.  
- Flujo de presupuesto detallado funcional, pero extenso.  
- Dudas en algunos cálculos por dimensiones.  
- Exportes Excel muy bien valorados.  
- Confusión entre presupuesto rápido vs detallado.

### Evaluaciones promedio

- Satisfacción general: **8.5/10**  
- Facilidad de uso: **9/10**  
- Utilidad: **8.8/10**  
- Intención de uso a futuro: **9/10**

### Solicitudes destacadas

- Editar porcentaje de administración  
- Unificar algunas secciones del presupuesto  
- Añadir opción “Otro” en materiales  
- Añadir botón “AÑADIR CONSUMOS”  
- Mejorar consistencia visual  

---

## 3.2 Comercial

Se evaluó la herramienta desde la perspectiva de un vendedor al presentar presupuestos y usar filtros o exportes.

### Hallazgos principales

- Navegación sencilla pero con necesidad de más consistencia de nombres.  
- Uso de filtros cómodo; espera orden cronológico por defecto.  
- Solicita vista “Resumen para cliente” más visual.  
- Chatbot útil pero pide ejemplos visibles.  
- Exportes funcionales.

### Evaluaciones promedio

- Satisfacción general: **8.5/10**  
- Facilidad de uso: **9/10**  
- Utilidad: **9.3/10**

### Solicitudes destacadas

- Exportar resumen visual (PDF o Excel).  
- Hover con información rápida en proyectos.  
- Ejemplo de Chatbot visible.

---

## 3.3 Arquitecto / Constructor

El enfoque se centró en exactitud técnica, cálculos dimensionales, creación de materiales, edición de ítems y restricciones por rol.

### Hallazgos principales

- Chatbot intuitivo; pidió ejemplos de respuesta.  
- Flujo detallado útil pero requiere mejoras en cálculos dimensionales.  
- Detectó errores en multiplicación en secciones 10, 11 y 14.  
- Necesidad de agrupar secciones para vistas preliminares.  
- Materiales usables; sugiere autocompletar más campos.  
- Gestión de usuarios comprendida; pide ocultar opciones administrativas.

### Evaluaciones promedio

- Satisfacción general: **8/10**  
- Facilidad de uso: **9/10**  
- Utilidad: **9/10**

### Solicitudes destacadas

- Duplicar proyectos  
- Mejorar preguntas de dimensión  
- Campos adicionales en trabajadores  
- Claridad visual y orden cronológico  

---

# 4. Conclusiones Generales

1. **La aplicación es estable y funcional.**  
   Los pocos errores detectados en pruebas manuales fueron corregidos antes de la entrega final.

2. **El sistema presenta un modelo de usabilidad fuerte**, con tiempos de aprendizaje bajos y alta eficiencia en tareas críticas.

3. **Los niveles de satisfacción se mantuvieron entre 8/10 y 10/10**, lo cual indica que los usuarios consideran que la herramienta cumple adecuadamente su propósito.

4. **Existen oportunidades de mejora**, especialmente en:
   - Claridad entre flujos de presupuesto rápido vs detallado  
   - Cálculos por dimensiones en secciones específicas  
   - Consistencia visual  
   - Exportes más visuales para clientes  
   - Agregar campos y opciones solicitadas  

5. **El sistema está listo para producción**, requiriendo únicamente mejoras incrementales que ya han sido identificadas.

---

# 5. ¿Para qué sirvieron las pruebas aplicadas al proyecto?

Todas las pruebas llevadas a cabo durante el desarrollo de cada sprint y el periodo de validación de los mismos, fueron indispensables para la identificación de errores y/o oportunidades de mejora en el aplicativo que se venía desarrollando. El equipo de trabajo aprendió que cada tipo de prueba tiene algo que aportar al proceso y por ello es importante saber qué tipo de prueba aplicar dependiendo de lo que se quiera obtener como resultado. De cada uno de los 3 tipos diferentes de pruebas que fueron aplicados en el proyecto Inclusive Budget se extrajo información valiosa que nos ayudó a la mejora del aplicativo, integrando soluciones a cada una de las "fallas" de prueba encontradas por el equipo de testing, por las validaciones de las pruebas automáticas y por la retroalimentación y datos obtenidos por parte de las pruebas con usuarios finales.

Concluyendo, Inclusive Budget ha quedado como un aplicativo muy completo gracias a la correcta identificación temprana de posibles oportunidades a mejorar o problemas a solucionar, lo cual permitió finalizar con la mejor implementación posible.



---
