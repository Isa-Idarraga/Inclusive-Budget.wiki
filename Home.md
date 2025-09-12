> Bienvenido a la wiki de Inclusive-Budget!

![Logo inclusive](./fotos/Logo%20Inclusive.png.PNG)



# Inclusive-Budget
Inclusive-Budget es un portal web para estimar los costos de una construcción civil tipo casa con base en procesos típicos constructivos y su análisis de precios unitarios.

Su uso esta dirigido principalmente a constructores, ingenieros civiles, arquitectos, técnicos en construcción y afines.


# Tabla de contenido
- [Personas y roles](#personas-y-roles)
- [Descripción del Problema](#descripción-del-problema)
- [Solución](#solución)
- [Glosario](#Glosario)
- [Aplicaciones Similares](#aplicaciones-similares)
- [Publico Objetivo y Contexto](#aplicaciones-similares)
- [Proceso de Interacción ](#proceso-de-interacción)
- [Story Mapping](#story-mapping)
- [Historias de usuario](#Historias-de-usuario)
- [Backlog](#backlog)
- [Pitch](Pitch-de-Inclusive-Budget+)

# Pitch de Inclusive Budget+

> **“Inclusive Budget+: construyendo con inteligencia, presupuestando con precisión.”**

En Colombia, cerca del **70% de los constructores independientes aún realizan sus presupuestos manualmente**, ya sea en hojas de cálculo básicas o incluso a papel y lápiz, sin herramientas que les permitan visualizar claramente costos, materiales o el avance de sus obras.  
Según el **DANE** y datos de **Camacol**, esto contribuye a que más del **30% de los proyectos de construcción tipo vivienda presenten sobrecostos, retrasos o mala planificación**.

Por eso nace **Inclusive Budget+**, un **aplicativo web** diseñado especialmente para estimar los costos de una obra de construcción tipo casa, utilizando procesos típicos constructivos y análisis de precios unitarios.

---

## ¿Qué permite Inclusive Budget+?

- Crear presupuestos automáticos con ayuda de **inteligencia artificial**.
- Gestionar materiales con un control organizado del **inventario**.
- Registrar el avance diario de la obra y los gastos reales.
- Visualizar **dashboards** con métricas claras del proyecto.

Y todo esto desde cualquier dispositivo con acceso a internet, sin depender de instalaciones locales ni conocimientos técnicos avanzados.

---

## ¿Qué nos diferencia?

La mayoría de soluciones actuales en el mercado, como **Quercusoft** o **Arquisoft Plus**, están pensadas para grandes firmas y perfiles técnicos. Requieren infraestructura, conocimiento especializado e incluso redes locales para operar.

**Inclusive Budget+**, en cambio, está pensado para ser una herramienta **ágil, amigable y adaptable**. Nos diferenciamos porque no solo hacemos más fácil el trabajo, **hacemos más inteligente el proceso constructivo**:

- Estimamos el costo con IA sin partir desde cero.
- Permitimos visualizar cómo se comporta el presupuesto frente al avance real.
- Automatizamos tareas y personalizamos procesos típicos de obra.
- Creamos un sistema donde el constructor puede enfocarse en construir, y no en hacer cálculos.

---

**Inclusive Budget+ democratiza el presupuesto de obra**, permitiendo que ingenieros, arquitectos, técnicos y constructores puedan tomar decisiones basadas en datos, sin complicaciones, sin errores, y con una herramienta que crece con su obra.


# Personas y roles

| Nombre                | Correo institucional           | Rol en el proyecto                    |
|-----------------------|--------------------------------|----------------------------------------|
| Isabella Idárraga     | iidarragab@eafit.edu.co | Scrum Master / UX                     |
| Juan José Rodríguez   | jjrodrigur@eafit.edu.co     | Arquitectura / Tester                 |
| Juan Esteban Alzate   | jealzateo@eafit.edu.co        | Programador / Pruebas                 |
| Thomas Buitrago       | tbuitragou@eafit.edu.co    | Programador / Bases de Datos          |
| Samuel Deossa         | sdeossag@eafit.edu.co      | Diseñador / UX                        |

# Descripción del Problema

En el sector de la construcción, especialmente en obras pequeñas y medianas, la gestión de presupuestos generalmente se hace de forma manual, desorganizada y sin trazabilidad real entre lo planeado y lo ejecutado. Los jefes de obra y encargados de presupuesto dependen de hojas de Excel, cálculos aproximados o experiencia pura para estimar y calcular costos y materiales, lo cual puede generar:

- Falta de precisión en los presupuestos iniciales.

- Dificultades para justificar o identificar compras, sobrecostos o ajustes.

- Falta de control entre el presupuesto teórico y el gasto real en obra.

- Ausencia de visualización clara del avance económico por etapa.

Todo esto contribuye a desvíos financieros, mala planificación y pérdida de control operativo durante el desarrollo de la obra.

# Solución 

Inclusive-Budget es una plataforma web diseñada para digitalizar y automatizar el proceso de presupuestación, control de materiales y seguimiento económico en obras de construcción, enfocándose en casas, hasta la etapa de obra negra.

La plataforma permite:

- Crear proyectos de obra con datos básicos y generar automáticamente un presupuesto estimado, con la ayuda de la IA y algunos cálculos matemáticos, basado en metrajes y descripciones generales.

- Parametrizar componentes estándar o personalizados (muros, columnas, placas, etc.) y calcular automáticamente los materiales requeridos.

- Registrar el uso diario de materiales desde un calendario interactivo, asociando cada movimiento al componente correspondiente.

- Comparar el gasto real contra el presupuesto proyectado, visualizando diferencias mediante gráficos por etapa y globales.

- Actualizar precios de materiales de forma manual o mediante IA, manteniendo el sistema alineado con el mercado.

- Exportar presupuestos y reportes completos a Excel, con toda la trazabilidad necesaria para análisis externo o reuniones técnicas.

Inclusive-Budget busca ayudar al jefe de obra con una herramienta simple, automatizada y útil para tomar mejores decisiones financieras, reducir errores y mantener el control total de los recursos desde el primer día.

# Glosario

| Termino | Definición |
| --- | --- |
| **Presupuestos Automáticos** | Funcionalidad que permite generar estimaciones de costos de construcción de manera inmediata, usando IA y cálculos preconfigurados basados en metrajes y componentes estándar. |
| **Gestión de Inventario** | Módulo para registrar, organizar y controlar la entrada y salida de materiales en cada proyecto, con trazabilidad por componente y etapa. |
| **Registro de Avance** | Herramienta que documenta el progreso diario de la obra, asociando actividades y gastos reales para comparar contra el presupuesto inicial. |
| **Dashboards Interactivos** | Visualizaciones gráficas que muestran métricas clave del proyecto, incluyendo comparaciones de costos, consumo de materiales y avance por etapa. |
| **Administrador** | Usuario con acceso total al sistema, encargado de gestionar usuarios, roles, parametrización y mantenimiento general del aplicativo. |
| **Jefe de Obra** | Usuario encargado de la gestión operativa del proyecto, incluyendo creación de presupuestos, control de inventario y registro del avance diario. |
| **Gestor de Inventario** | Usuario responsable de registrar las entradas y salidas de materiales, mantener actualizados los niveles de stock y reportar necesidades de abastecimiento. |
| **Autenticación Segura** | Sistema de acceso mediante usuario y contraseña encriptada, garantizando que solo personal autorizado pueda ingresar. |
| **Control por Roles** | Restricciones de acceso que permiten a cada usuario ver y usar solo las funciones correspondientes a su rol en el sistema. |
| **Exportación de Reportes** | Funcionalidad que permite descargar presupuestos, inventarios y avances en formatos como Excel para análisis externo o reuniones técnicas. |
| **Respaldo y Recuperación** | Mecanismo que realiza copias de seguridad automáticas y permite restaurar datos en caso de fallos o errores. |
| **Acceso Multiplataforma** | Posibilidad de usar el sistema desde PC, tablet o dispositivos móviles mediante un navegador web. |
| **API (Interfaz de Programación de Aplicaciones)** | Conjunto de reglas y definiciones que permiten que diferentes sistemas o aplicaciones se comuniquen entre sí. |
| **Frontend** | Parte visible y con la que interactúa el usuario en una aplicación web. |
| **Backend** | Lógica y operaciones que se ejecutan en el servidor, gestionando datos y reglas del negocio. |
| **Base de Datos** | Conjunto estructurado de datos que se almacena y gestiona digitalmente para su consulta y modificación. |
| **SQL (Structured Query Language)** | Lenguaje para gestionar y consultar bases de datos relacionales. |
| **NoSQL** | Tipo de base de datos no relacional, utilizada para almacenar datos no estructurados o con estructuras flexibles. |
| **PostgreSQL** | Sistema de gestión de bases de datos relacional, de código abierto, conocido por su robustez y capacidad de manejar consultas complejas. |
| **Next.js** | Framework de React para construir aplicaciones web optimizadas y renderizadas en el servidor. |
| **React** | Biblioteca de JavaScript para construir interfaces de usuario interactivas y reactivas. |
| **HTML (HyperText Markup Language)** | Lenguaje de marcado estándar para la creación de páginas web. |
| **CSS (Cascading Style Sheets)** | Lenguaje para describir la apariencia y formato de un documento HTML. |
| **Cloud Service (Servicio en la Nube)** | Recursos informáticos y de almacenamiento accesibles a través de internet. |
| **Mockup** | Representación visual de la interfaz de usuario, que muestra el diseño y la disposición de elementos. |
| **Prototipo** | Versión preliminar de un sistema o producto para probar funcionalidades y usabilidad. |
| **Historia de Usuario** | Descripción breve de una funcionalidad desde el punto de vista del usuario final. |
| **Backlog** | Lista priorizada de todas las tareas o funcionalidades pendientes en el desarrollo del sistema. |
| **Sprint** | Periodo de tiempo definido (generalmente de 1 a 4 semanas) en el que el equipo desarrolla y entrega un conjunto de funcionalidades. |
| **Scrum** | Metodología ágil de gestión de proyectos enfocada en entregas incrementales y colaborativas. |
| **Product Owner** | Persona responsable de definir y priorizar las funcionalidades que debe desarrollar el equipo. |
| **Scrum Master** | Rol encargado de garantizar que se sigan las prácticas ágiles y facilitar el trabajo del equipo. |
| **Tester** | Persona encargada de verificar que el sistema funciona correctamente y no tiene errores. |
| **Arquitecto de Software** | Persona que diseña la estructura técnica del sistema, asegurando escalabilidad, seguridad y eficiencia. |

# Aplicaciones Similares

**1. STACK**

- **🌐 Sitio web oficial**: [https://www.stackct.com](https://www.stackct.com)
- **Tipo de software**: SaaS basado en la nube
- **Descripción general**:  
  STACK es una plataforma que permite realizar mediciones digitales (*takeoffs*) directamente desde planos en PDF o CAD, calcular cantidades de materiales y generar presupuestos rápidos y precisos con integración de catálogos de precios.

- **Público objetivo**:  
  Contratistas generales, subcontratistas, empresas de estimación de EE. UU. y Canadá, desde medianas hasta grandes.

- **Modelo de precios**:  
  Suscripción anual desde ~US $2 000, con escalabilidad por usuario y funciones.

- **Tecnologías utilizadas (estimado)**:  
  Aplicación web, tecnologías modernas frontend (React o similar), backend en la nube, carga de planos PDF, visualización vectorial.

- **🟨 Diferenciador frente a nuestro sistema**:  
  STACK se centra en la **digitalización y medición automática de planos** (takeoff digital), mientras que nuestro sistema se basa en **costos unitarios predefinidos** y control operativo de presupuestos por obra, sin análisis gráfico de planos.

<img  alt="Captura de pantalla 2025-08-06 130558" src="https://github.com/user-attachments/assets/84d93a41-b217-4ea3-83ea-ebb4c67fa847" />

---

**2. Procore – Estimating Módulo**

- **🌐 Sitio web oficial**: [https://www.procore.com](https://www.procore.com)
- **Tipo de software**: Plataforma ERP para construcción (modular)
- **Descripción general**:  
  Procore ofrece una suite completa para la gestión de proyectos de construcción, incluyendo planificación, presupuesto, compras, documentación, control de calidad y comunicación entre equipos. Su módulo de estimación permite crear presupuestos conectados a todo el ciclo de vida del proyecto.

- **Público objetivo**:  
  Grandes constructoras, empresas con proyectos complejos o múltiples frentes de obra simultáneos.

- **Modelo de precios**:  
  Precios personalizados según tamaño de la empresa y uso. Altamente escalable pero costoso para pymes.

- **Tecnologías utilizadas (estimado)**:  
  Backend robusto multi-módulo, acceso vía navegador, integraciones con ERPs contables, herramientas móviles y APIs.

- **🟨 Diferenciador frente a nuestro sistema**:  
  Procore es una **plataforma integral tipo ERP**, mientras que nuestro sistema se centra exclusivamente en **presupuestación técnica y control por obra**, siendo mucho más liviano y enfocado para empresas constructoras pequeñas o medianas.

<img alt="Captura de pantalla 2025-08-06 130737" src="https://github.com/user-attachments/assets/8762a40c-858e-4c83-b7d2-9b98960de5b4" />

---

**3. Planyard**

- **🌐 Sitio web oficial**: [https://planyard.com](https://planyard.com)
- **Tipo de software**: SaaS orientado a gestión de costos y proveedores
- **Descripción general**:  
  Planyard permite gestionar el presupuesto financiero de proyectos constructivos, controlando el avance real contra lo estimado, con flujos de aprobación de gastos, integración de facturas, proveedores y control de pagos.

- **Público objetivo**:  
  Contratistas generales de pequeña y mediana escala, particularmente en Europa.

- **Modelo de precios**:  
  Planes con prueba gratuita de 14 días. Tarifas accesibles, menores que plataformas ERP.

- **Tecnologías utilizadas (estimado)**:  
  Web moderna (probablemente React + Node o Django), acceso vía navegador, soporte para integración contable.

- **🟨 Diferenciador frente a nuestro sistema**:  
  Planyard se enfoca en el **control financiero y flujo de pagos**, mientras que nuestro sistema está enfocado en el **cálculo técnico del presupuesto** con base en **precios unitarios por actividad** y gestión de datos técnicos de obra.

<img alt="Captura de pantalla 2025-08-06 130826" src="https://github.com/user-attachments/assets/1039f71a-fae9-4777-9de0-34a9e64752e2" />

---

## Comparación General

| Aplicación   | Enfoque principal                              | Público objetivo            | Diferenciador frente a nuestro sistema |
|--------------|------------------------------------------------|-----------------------------|----------------------------------------|
| **STACK**    | Takeoff digital y estimaciones automáticas     | Subcontratistas, estimadores| Procesa planos digitalmente            |
| **Procore**  | ERP completo para gestión de proyectos         | Grandes constructoras       | Módulo de presupuestos vinculado a ERP |
| **Planyard** | Gestión financiera y control de gastos         | Contratistas pequeños/medios| Orientado a proveedores y facturación  |
| **Nuestro sistema** | Presupuestos técnicos por costos unitarios | Constructoras medianas      | Ligero, técnico y enfocado en obra     |

---

# Publico Objetivo y Contexto

<img width="463" height="794" alt="image" src="https://github.com/user-attachments/assets/eebcab9b-a028-4b83-a0ec-b0dbaa38ee19" />

## Público objetivo
El sistema está diseñado principalmente para dos tipos de usuarios con roles claramente diferenciados:

### Jefe de obra (Administrador):
Usuario principal y cliente final, responsable de la gestión integral de los proyectos de construcción. Supervisa la creación y parametrización de presupuestos, asignación de mano de obra, control del gasto diario y avance de obra, así como la validación y análisis de reportes. Este perfil requiere acceso total al sistema para administrar y supervisar todas las áreas funcionales.

### Gestor de Inventario:
Especialista en la gestión y control de materiales e inventarios. Se encarga de registrar entradas y salidas de materiales, actualización de stocks y precios, y manejo de comprobantes físicos y digitales relacionados con compras y consumos. Su acceso se limita exclusivamente a la gestión de inventarios para mantener el enfoque en sus funciones y preservar la seguridad de la información.

Ambos perfiles colaboran para asegurar un manejo eficiente, preciso y controlado de los recursos y procesos de cada proyecto.

## Sistemas de software y hardware que interactuarán
### Sistemas de software:

- Aplicación web construida sobre el framework Django, que provee el sistema de autenticación, gestión segura de usuarios y control de acceso con cuentas creadas y administradas directamente por el equipo de desarrollo.

- Base de datos relacional para almacenar toda la información relacionada con proyectos, materiales, presupuestos, mano de obra e inventarios.

- Integración con APIs de inteligencia artificial (probablemente OpenAI u otras similares) para la generación automática de presupuestos preliminares, sugerencias inteligentes de componentes y comparativas de materiales.

- Módulos para exportación de datos en formatos compatibles con herramientas externas, como archivos Excel, que facilitan el análisis y presentación de información.

### Sistemas de hardware:

- Equipos de escritorio, laptops o tablets con acceso a un navegador web moderno que permitan a los usuarios (Jefe de obra y Gestor de Inventario) operar el sistema desde diferentes ubicaciones.

- Dispositivos móviles o cámaras para la toma y carga de imágenes de comprobantes y documentaciones necesarias para respaldos y auditorías.

- Infraestructura de servidores, ya sea en la nube o locales, que alojan y garantizan la disponibilidad, seguridad y desempeño del aplicativo y su base de datos.

# Proceso de Interacción 
[Link Diagrama de flujo](https://drive.google.com/file/d/1juzq-AurHfOrQw8X2maO2fyUkZmfvm0z/view?usp=sharing)

<img alt="inclusive budget diagrama de flujo" src="https://github.com/user-attachments/assets/01ba9139-41d4-4cad-aa34-d0bf8ce94d79" />


# Story Mapping


![inclusive-Storymapping](https://github.com/user-attachments/assets/02b559a4-abc9-4276-884e-f6ff3fccd603)


Link directo al [miro](https://miro.com/welcomeonboard/WFd5NGZNYVBkaWtmWkFtN0lkdEtUTGNTcEMxOHVUU2pERmFNYm1uS1lXM0xSOVBUZE9naStDQ1pXcHdRcFNQN1Rsem9hRWFwc0tNTmhrWWtaYk5uTjJjY2YxU2xzTnJ2MlhyQ25VcWpzTkt2QWcvNGhhblU0RjQ5M2hBN0NqSUNyVmtkMG5hNDA3dVlncnBvRVB2ZXBnPT0hdjE=?share_link_id=712840645933)

# Historias de usuario

| Código | Historia de Usuario |
|--------|----------------------------------------------------------------------------------------------------------|
| HU01A | [Crear un nuevo proyecto](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/1) |
| HU01B | [Editar Proyecto Existente](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/42) |
| HU01C | [Eliminar Proyecto](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/43) |
| HU02A | [Listar Proyectos (Orden Cronológico)](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/2) |
| HU02B | [Filtrar y Buscar en el historial de proyectos](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/128) |
| HU02C | [Filtros del dashboard](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/129) |
| HU03 | [Añadir componentes estándares al presupuesto](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/3) |
| HU04 | [Crear procesos personalizados dentro del presupuesto](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/4) |
| HU05 | [Ingresar las medidas exactas de cada componente](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/5) |
| HU06 | [Visualizar el presupuesto detallado por componente y por etapa](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/6) |
| HU07A | [Crear nuevos roles de trabajo](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/53) |
| HU07B | [Asignar roles a un proyecto específico](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/54) |
| HU07C | [Visualizar roles vinculados a un proyecto](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/55) |
| HU08A | [Asignar tarifa diaria a un rol](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/56) |
| HU08B | [Validar valor de salario base por día al guardar](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/57) |
| HU08C | [Calcular el costo total de mano de obra en el presupuesto](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/58) |
| HU09 | [Editar roles y tarifas](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/9) |
| HU09B | [Visualizar Roles y Tarifas](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/107) |
| HU09C | [Eliminar Roles y Tarifas](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/108) |
| HU10 | [Generar presupuesto estimado con IA](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/10) |
| HU10A | [Ingreso de datos básicos para presupuesto con IA](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/110) |
| HU10B | [Generación de presupuesto preliminar con IA](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/111) |
| HU10C | [Visualización y acciones sobre presupuesto generado por IA](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/112) |
| HU10D | [Confirmación y edición completa del presupuesto generado](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/113) |
| HU11 | [Registrar entrada de materiales](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/11) |
| HU11B | [Actualizar stock con nueva entrada](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/121) |
| HU11C | [Validación de entradas inválidas](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/122) |
| HU12 | [Acceder a gestión de inventario](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/12) |
| HU12A | [Formulario de registro de salida de materiales](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/13) |
| HU12B | [Validación de stock disponible](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/86) |
| HU12C | [Procesamiento y registro de salida](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/87) |
| HU12D | [Validación de stock insuficiente](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/85) |
| HU13 | [Adjuntar comprobantes](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/15) |
| HU14 | [Autenticación básica de usuarios](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/14) |
| HU15 | [Eliminar materiales de la base de datos](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/26) |
| HU16 | [Agregar materiales a la base de datos](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/25) |
| HU17 | [Modificar datos de materiales](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/17) |
| HU17A | [Registro básico de consumo diario](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/20) |
| HU17B | [Actualización automática de stock y gastos](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/83) |
| HU17C | [Indicadores visuales en calendario](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/84) |
| HU18 | [Ver gráficos de presupuesto](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/24) |
| HU18B | [Manejo de credenciales incorrectas](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/88) |
| HU19A | [Exportar presupuestos a Excel](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/18) |
| HU19B | [Exportar Gastos Diarios a Excel](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/105) |
| HU19C | [Exportar Comparativo Presupuesto vs Gasto Real a Excel](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/106) |
| HU20A | [Visualizar dashboard con KPIs](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/16) |
| HU21A | [Control de permisos por rol](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/89) |
| HU21C | [Control de acceso por roles](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/22) |
| HU22 | [Autenticación segura de usuarios](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/21) |
| HU23 | [Ver proveedores](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/65) |
| HU24 | [Editar proveedor](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/66) |
| HU25 | [Eliminar proveedor](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/67) |
| HU26 | [Agregar proveedor](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/68) |
| HU27 | [Gestión de Proyectos de Obra](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/27) |
| HU28 | [Parametrización y Cálculo del Presupuesto](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/28) |
| HU29 | [Gestión de Mano de Obra](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/29) |
| HU30 | [Soporte de IA y Asistencias Automatizadas](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/30) |
| HU31 | [Registro y Monitoreo de Inventario](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/31) |
| HU32 | [Control Diario de Gasto y Avance](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/32) |
| HU33 | [Gestión de Accesos y Roles](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/33) |
| HU34 | [Carga rápida del sistema](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/23) |
| HU35 | [Validación de datos vacíos o inconsistentes](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/19) |
| HU36 | [Gestión de Proveedores](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/64) |

## Elicitación de historias de requerimientos
El proceso que llevamos a cabo para la elicitación de requisitos se centró principalmente en la interacción directa (mediante entrevista) con el Jefe de Obra, quien es el usuario principal y “todopoderoso” del aplicativo, además del cliente final. A través de entrevistas detalladas con él, pudimos captar con precisión su visión, necesidades, prioridades y expectativas para el sistema, asegurando que el diseño y funcionalidades respondieran fielmente a los objetivos reales y particulares del proyecto. Esta comunicación directa con quien tiene el conocimiento exacto permitió definir un marco claro y enfocado para el desarrollo.

<img alt="image" src="https://github.com/user-attachments/assets/167f273d-75ee-4376-a1dc-e538c2b64f93" />

Por otro lado, la base metodológica complementaria fue la observación del proceso actual que utilizan para elaborar presupuestos, realizado mediante hojas de cálculo de Excel. Esta observación nos permitió comprender el flujo actual, identificar limitaciones y puntos de dolor, y así justificar y orientar las mejoras y automatizaciones que el nuevo sistema debía incluir. Al combinar la perspectiva experta del Jefe de Obra con la evidencia práctica del método vigente, logramos un conjunto de requisitos coherente y alineado con la realidad operativa del cliente final.

## Estimación de tamaño y esfuerzo
Para la gestión y planificación del trabajo, realizamos una clasificación detallada de las tareas asignándoles un "Size" basado en la estimación de horas de trabajo requeridas para su desarrollo. Nuestro pivote fue 1 hora, por lo que cada número asignado a una tarea representa la cantidad de horas aproximadas que estimamos que tardaría en completarse ese requerimiento. Esta medida nos permitió dimensionar el esfuerzo de manera clara y homogénea, facilitando una distribución equilibrada de las actividades en el cronograma del proyecto. Para asegurar la precisión y consenso en estas estimaciones, utilizamos la técnica de Poker Planning, que mediante la participación colaborativa del equipo permitió valorar cada historia de usuario o tarea y llegar a acuerdos fundamentados en la experiencia y conocimiento colectivo, reduciendo incertidumbres y mejorando la predictibilidad del proyecto.

<img  alt="image" src="https://github.com/user-attachments/assets/72a9e2d9-ebb4-4d67-b10d-68c0039240c7" />
<img alt="image" src="https://github.com/user-attachments/assets/62815279-61b7-475b-9979-352de50ca753" />
<img alt="image" src="https://github.com/user-attachments/assets/90d98f11-40fd-48e6-a611-786b0329d2b5" />


# Backlog
Link al [Backlog](https://github.com/users/Isa-Idarraga/projects/2)
