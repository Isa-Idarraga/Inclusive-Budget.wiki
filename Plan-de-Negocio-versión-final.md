## 1. Riesgos y Contingencias

El desarrollo e implementación de **Inclusive Budget** contempla diversos factores internos y externos que podrían influir en su desempeño técnico, comercial y operativo.  
El equipo ha identificado, clasificado y previsto estrategias de mitigación para los principales riesgos, garantizando la continuidad del proyecto y su sostenibilidad a largo plazo.

---

### 1.1 Riesgos técnicos y operativos

| Tipo de riesgo | Descripción | Probabilidad | Impacto | Estrategias de mitigación |
| --- | --- | --- | --- | --- |
| **Fallas en la infraestructura tecnológica** | Posibles interrupciones del servicio debido a problemas en AWS, pérdida de conectividad o fallos de configuración en EC2/RDS/S3. | Media | Alta | Implementar respaldos automáticos en S3, monitoreo periódico y planes de contingencia en instancias espejo. |
| **Errores o vulnerabilidades en el código** | Bugs no detectados o brechas de seguridad que afecten la integridad de los datos o la disponibilidad del sistema. | Media | Alta | Revisión de código por pares, auditorías técnicas periódicas y pruebas unitarias/funcionales continuas. |
| **Sobrecarga en la demanda del servidor** | Incremento repentino de usuarios que supere la capacidad de la infraestructura inicial. | Baja | Media | Uso de instancias escalables en AWS y optimización del rendimiento del backend y base de datos. |
| **Dependencia de proveedores externos** | Dependencia de servicios como AWS, OpenAI o GitHub para operación crítica. | Media | Media | Evaluar proveedores alternativos y mantener copias de respaldo en servicios secundarios (ej. Render, Azure, Hugging Face). |

---

### 1.2 Riesgos financieros

| Tipo de riesgo | Descripción | Probabilidad | Impacto | Estrategias de mitigación |
| --- | --- | --- | --- | --- |
| **Falta de capital para escalar operaciones** | Dificultad para financiar nuevas funcionalidades, marketing o soporte técnico tras la fase universitaria. | Media | Alta | Buscar convocatorias de emprendimiento, fondos semilla y acuerdos con incubadoras universitarias. |
| **Ingresos menores a lo proyectado** | Conversión lenta de usuarios gratuitos a pagos o demoras en acuerdos comerciales. | Media | Media | Ajustar precios, fortalecer retención y lanzar pilotos pagados para validar valor percibido. |
| **Aumento en costos de servicios digitales** | Variaciones en tarifas de AWS, OpenAI u otras plataformas de nube. | Baja | Media | Monitoreo mensual de consumo y optimización del uso de tokens, almacenamiento y servidores. |

---

### 1.3 Riesgos comerciales y de adopción

| Tipo de riesgo | Descripción | Probabilidad | Impacto | Estrategias de mitigación |
| --- | --- | --- | --- | --- |
| **Baja adopción por parte de PYMEs** | Resistencia al cambio en empresas constructoras que aún usan hojas de cálculo. | Alta | Alta | Estrategia de educación y acompañamiento: demostraciones, capacitaciones cortas y soporte personalizado. |
| **Competencia con software extranjero** | Ingreso de competidores internacionales con mayor capital o funcionalidades avanzadas. | Media | Alta | Diferenciar mediante localización (precios, lenguaje, normatividad) y cercanía al cliente. |
| **Pérdida de visibilidad digital** | Dificultad para posicionar la marca o mantener presencia en redes por falta de recursos publicitarios. | Media | Media | Fortalecer marketing orgánico (SEO, alianzas y referidos) y planificar microcampañas focalizadas. |

---

### 1.4 Riesgos humanos y de gestión

| Tipo de riesgo | Descripción | Probabilidad | Impacto | Estrategias de mitigación |
| --- | --- | --- | --- | --- |
| **Rotación o desvinculación de integrantes clave** | Pérdida temporal de conocimiento técnico o de liderazgo dentro del equipo. | Media | Alta | Documentación exhaustiva del código, manuales de procesos y planes de transferencia de conocimiento. |
| **Sobrecarga de trabajo del equipo** | Exceso de tareas en periodos de entrega o pruebas intensivas. | Alta | Media | Planificación ágil con sprints equilibrados, reuniones de seguimiento y priorización realista de tareas. |
| **Falta de experiencia empresarial** | Riesgo de decisiones financieras o comerciales ineficientes. | Media | Media | Asesoría externa mediante consultores y mentores especializados en emprendimiento tecnológico. |

---

### 1.5 Contingencias previstas

Para garantizar la continuidad del proyecto frente a imprevistos, se han diseñado medidas de contingencia en tres frentes:

1. **Contingencia técnica:**  
   - Copias de seguridad automáticas semanales.  
   - Accesos compartidos y documentación centralizada en GitHub.  
   - Uso de herramientas multiplataforma para evitar dependencia de entornos locales.  

2. **Contingencia operativa:**  
   - Redistribución temporal de funciones entre miembros del equipo ante ausencias.  
   - Manuales técnicos y de usuario para garantizar la continuidad.  
   - Pruebas de recuperación ante fallos de despliegue en AWS.  

3. **Contingencia financiera:**  
   - Fondo de reserva mensual (5–10% de ingresos o aportes) destinado a imprevistos.  
   - Plan de reducción temporal de costos (suspensión de campañas y escalamiento de instancias).  
   - Activación de programas universitarios o institucionales de apoyo en caso de déficit operativo.

---

### 1.6 Conclusión

El análisis de riesgos de **Inclusive Budget** evidencia una comprensión integral de los posibles factores que podrían afectar su éxito.  
El proyecto mantiene **una estructura de mitigación preventiva, flexible y adaptativa**, apoyada en documentación técnica sólida, control presupuestal estricto y una cultura de mejora continua.  

Gracias a estas medidas, el equipo cuenta con un marco de respuesta eficaz ante contingencias, reduciendo la probabilidad de disrupciones graves y fortaleciendo la viabilidad del proyecto en el corto y mediano plazo.
