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

A continuación se presenta una captura del resultado de las pruebas exitosas ejecutadas sobre el sistema para la funcionalidad de Calculo de Presupuesto, Dashboard con reporte de KPIs, Chatbot, Roles, Calendario de Consumo, Inventario de Proyectos y Exportación de Excel:


***Pruebas Automáticas - Cálculo Presupuesto***

![Imagen de WhatsApp 2025-10-11 a las 14 28 10_2e67dc0c](https://github.com/user-attachments/assets/1fc9a959-7714-41eb-9b86-5877e9fea742)
![Imagen de WhatsApp 2025-10-11 a las 14 28 11_51480d5a](https://github.com/user-attachments/assets/ed903c50-2250-4512-9359-39e6c7018f17)
![Imagen de WhatsApp 2025-10-11 a las 14 28 11_254e0160](https://github.com/user-attachments/assets/c2c2b67d-5b38-475c-9ba6-8500e7b014f3)

---

***Pruebas Automáticas - Dashboard y Reporte de KPIs***

![Imagen de WhatsApp 2025-10-12 a las 20 38 00_302cc9a7](https://github.com/user-attachments/assets/e9d3fbfa-6f86-46a2-8c63-0b42bf7ad272)

---

***Pruebas Automáticas - Exportación de Excel***

![Imagen de WhatsApp 2025-10-18 a las 17 52 42_2ae07b06](https://github.com/user-attachments/assets/fbff9246-a6b7-4eb8-a08c-9e5c3cf3659c)
![Imagen de WhatsApp 2025-10-18 a las 17 53 00_1c70e1ca](https://github.com/user-attachments/assets/b82892dc-1b9c-462c-8cf5-14043118603c)
![Imagen de WhatsApp 2025-10-18 a las 17 53 14_377a1704](https://github.com/user-attachments/assets/d1d51b2f-b65e-4aaf-a442-1a79fe698309)
![Imagen de WhatsApp 2025-10-18 a las 17 53 29_5615fb02](https://github.com/user-attachments/assets/2cf79fb1-e687-4db3-8753-8d17566bc35d)

---

***Pruebas Automáticas - Chatbot***

![Imagen de WhatsApp 2025-10-18 a las 19 20 04_11b0c536](https://github.com/user-attachments/assets/60a117bb-3bac-4cf0-962b-1fea6cbe6600)


---

***Pruebas Automáticas - Roles, Calendario de Consumo e Inventario de Proyectos***

![Imagen de WhatsApp 2025-10-18 a las 22 34 15_b3851bba](https://github.com/user-attachments/assets/43f09966-27d4-4d06-80fd-4420fbaea224)
![Imagen de WhatsApp 2025-10-18 a las 22 37 57_a8639508](https://github.com/user-attachments/assets/98d08ca7-150b-4b7e-baf9-44083f8e871a)
![Imagen de WhatsApp 2025-10-18 a las 22 42 35_b4c67956](https://github.com/user-attachments/assets/904801be-d919-4ee6-8ae2-4a6ed4ea08f8)


---

***Pruebas Automáticas - Avance de proyecto por etapas del presupuesto***

![Imagen de WhatsApp 2025-11-06 a las 23 20 41_00d74c21](https://github.com/user-attachments/assets/9edc8d30-bce1-4e92-b953-e169efabe46e)
![Imagen de WhatsApp 2025-11-06 a las 23 21 02_3101a84d](https://github.com/user-attachments/assets/1edd122c-0f25-4b35-80cd-fdf630ec95b2)


> ✅ *Todas las funcionalidades entregadas están cubiertas por al menos una prueba automática. Esto garantiza que las principales operaciones del sistema han sido validadas mediante ejecución automatizada, asegurando calidad y estabilidad.*
