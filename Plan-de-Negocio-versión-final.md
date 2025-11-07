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

## 2. Conclusión y Viabilidad

El análisis técnico, económico y operativo realizado permite concluir que **Inclusive Budget** es **viable y sostenible** dentro del contexto académico y de aplicación profesional al que está orientado.  
El proyecto combina un diseño modular con tecnologías de alta disponibilidad, escalabilidad en la nube y un enfoque centrado en la automatización de procesos constructivos y presupuestales.

---

### 2.1 Viabilidad técnica

La arquitectura propuesta (Django + PostgreSQL + AWS) cumple con los estándares de calidad, seguridad y mantenibilidad requeridos para un sistema web moderno.  
El uso de herramientas de código abierto, servicios escalables y entornos virtualizados facilita la expansión del proyecto sin depender de infraestructura costosa.  
El equipo cuenta con las competencias necesarias en **desarrollo backend, frontend, integración de IA y despliegue en la nube**, garantizando la continuidad técnica del producto.

---

### 2.2 Viabilidad económica

El modelo de costos se basa en una estructura inicial **de bajo presupuesto** gracias al uso de recursos educativos, infraestructura gratuita o subvencionada (GitHub Student Pack, AWS Educate, Render, etc.) y licencias open source.  
El plan financiero proyecta **una rentabilidad positiva a mediano plazo**, sustentada en estrategias de monetización progresiva:

- Suscripción mensual básica para pequeñas constructoras.  
- Plan profesional con funciones de IA avanzada y reportes automatizados.  
- Alianzas con instituciones educativas o entidades de fomento empresarial.  

Esto permite que el flujo de ingresos potencial cubra los costos operativos y permita la reinversión continua en desarrollo y marketing.

---

### 2.3 Viabilidad operativa

La organización del equipo sigue una estructura ágil con roles definidos (gestión, desarrollo, QA y documentación), reuniones periódicas y herramientas colaborativas como **Trello, GitHub y Notion**.  
Este modelo favorece la comunicación continua, el seguimiento del progreso y la rápida respuesta ante cambios o incidentes.  
El proyecto también dispone de documentación técnica completa, protocolos de despliegue y manuales de usuario, lo que asegura su mantenibilidad a largo plazo.

---

### 2.4 Conclusión general

**Inclusive Budget** demuestra ser un proyecto **técnicamente sólido, económicamente factible y operativamente viable**.  
La identificación temprana de riesgos, las estrategias de mitigación y el enfoque de desarrollo iterativo fortalecen su potencial de implementación real en el sector de la construcción.  
En síntesis, el proyecto no solo es viable, sino que también **posee capacidad de evolución y escalabilidad**, pudiendo convertirse en una herramienta digital de impacto para la gestión eficiente de presupuestos e inventarios en obras civiles.
