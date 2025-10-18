El sistema implementa una estrategia de pruebas automáticas para garantizar la calidad y correcto funcionamiento de las funcionalidades entregadas. Se han cubierto funcionalidades críticas de análisis, interacción y procesamiento, aplicando pruebas unitarias, de integración y de estructura de datos puras, según el caso.

A continuación se documenta la estrategia:

| **Funcionalidad** | **Tipo de Prueba** | **Justificación** |
|-------------------|--------------------|--------------------|
| **Dashboard KPIs**: Visualización de presupuesto, gasto real y avance general | Unitarias e integración | Pruebas para validar cálculos exactos y estructura del JSON generado por la vista `/kpis/data/`. |
| **Detección de proyectos con desviación significativa** | Unitarias e integración | Se simulan proyectos con sobrecostos para confirmar que se detecten correctamente cuando superan el umbral. |
| **Identificación de materiales con bajo stock** | Unitarias e integración | Se valida que el sistema detecte correctamente materiales con stock menor o igual al umbral definido. |
| **Cálculo de avance total entre varios proyectos** | Unitarias puras (sin DB) | Se verifican los porcentajes globales calculados con estructuras simuladas sin acceso a la base de datos. |
| **Chatbot: Generación de presupuesto simple** | Unitarias | Se prueban rutas básicas del chatbot para asegurar respuestas válidas y coherentes ante inputs simples. |
| **Chatbot: Generación de presupuesto detallado por áreas** | Escenarios + integración | Se simula una conversación completa paso a paso, verificando que se guarden los datos y cálculos correctos. |
| **Validación del payload estructurado para gráficas** | Unitarias | Confirma que las estructuras de datos enviadas al frontend respeten el formato esperado. |
| **Respuesta del endpoint /kpis/data/** | Integración (RequestFactory) | Se testea que el endpoint entregue todos los campos esperados para renderizar el dashboard correctamente. |
| **Creación de proyectos por usuarios autenticados** | Unitarias e integración | Pruebas para validar el formulario, validaciones de campos y persistencia de datos. |

---

### Evidencia de Ejecución Exitosa

A continuación se presenta una captura del resultado de las pruebas exitosas ejecutadas sobre el sistema para la funcionalidad de Calculo de Presupuesto y Dashboard con reporte de KPIs:

![Imagen de WhatsApp 2025-10-11 a las 14 28 10_2e67dc0c](https://github.com/user-attachments/assets/1fc9a959-7714-41eb-9b86-5877e9fea742)
![Imagen de WhatsApp 2025-10-11 a las 14 28 11_51480d5a](https://github.com/user-attachments/assets/ed903c50-2250-4512-9359-39e6c7018f17)
![Imagen de WhatsApp 2025-10-11 a las 14 28 11_254e0160](https://github.com/user-attachments/assets/c2c2b67d-5b38-475c-9ba6-8500e7b014f3)
![Imagen de WhatsApp 2025-10-12 a las 20 38 00_302cc9a7](https://github.com/user-attachments/assets/e9d3fbfa-6f86-46a2-8c63-0b42bf7ad272)


> ✅ *Todas las funcionalidades entregadas están cubiertas por al menos una prueba automática. Esto garantiza que las principales operaciones del sistema han sido validadas mediante ejecución automatizada, asegurando calidad y estabilidad.*
