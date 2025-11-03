## Riesgos y Contingencias

El desarrollo e implementación de Inclusive Budget contempla diversos factores internos y externos que podrían influir en su desempeño técnico, comercial y operativo.
El equipo ha identificado, clasificado y previsto estrategias de mitigación para los principales riesgos, garantizando la continuidad del proyecto y su sostenibilidad a largo plazo.



| Tipo de riesgo | Descripción | Probabilidad | Impacto | Estrategias de mitigación |
Fallas en la infraestructura tecnológica | Posibles interrupciones del servicio debido a problemas en AWS, pérdida de conectividad o fallos de configuración en EC2/RDS/S3. | Media | Alta | Implementar respaldos automáticos en S3, monitoreo periódico y planes de contingencia en instancias espejo.
Errores o vulnerabilidades en el código | Bugs no detectados o brechas de seguridad que afecten la integridad de los datos o la disponibilidad del sistema. | Media | Alta | Revisión de código por pares, auditorías técnicas trimestrales y pruebas unitarias/funcionales continuas.
Sobrecarga en la demanda del servidor | Incremento repentino de usuarios que supere la capacidad de la infraestructura inicial. | Baja | Media | Uso de instancias escalables en AWS y optimización del rendimiento del backend y base de datos.
Dependencia de proveedores externos | Dependencia de servicios como AWS, OpenAI o GitHub para operación crítica. | Media | Media | Evaluar proveedores alternativos y mantener copias de respaldo en servicios secundarios (ej. Render, Azure, Hugging Face).
