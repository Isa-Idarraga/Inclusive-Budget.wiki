# Alcance
## Alcance del MVP vs. Solución Completa

El **MVP** está pensado como la base funcional del sistema de gestión de obras, con las herramientas mínimas necesarias para que la empresa pueda trabajar de forma operativa desde el primer día.  
La idea es validar procesos, recibir retroalimentación de los usuarios y detectar ajustes antes de escalar a la solución final.

### Alcance del MVP
- **Gestión de proyectos**: creación, seguimiento y cierre de obras con datos básicos (fechas, estado, responsable).
- **Inventario**: control de entradas y salidas de materiales, con stock disponible en tiempo real.
- **Presupuestos y cotizaciones**: cálculo de costos por obra y generación de cotizaciones simples.
- **Mano de obra**: registro básico de personal asignado a cada proyecto.
- **Control de gastos**: registro y categorización de gastos asociados a cada obra.
- **Reportes iniciales**: informes simples sobre inventario, costos y estado de proyectos.
- **Accesibilidad web**: acceso desde cualquier dispositivo con conexión a internet.
- **Seguridad básica**: autenticación de usuarios y roles limitados (admin y usuario estándar).

### Solución Completa
La versión final incorporará funcionalidades avanzadas, integraciones y optimizaciones que expanden el alcance inicial:
- **IA y analítica avanzada**: estimaciones de costos, predicción de sobrecostos y optimización de recursos.
- **Dashboards personalizables**: métricas clave adaptadas a cada rol de usuario.
- **Gestión avanzada de roles y permisos**: control granular para diferentes perfiles.
- **Módulo de auditorías**: registro detallado de cambios, con trazabilidad completa.
- **Alertas y notificaciones inteligentes**: recordatorios y avisos basados en eventos y KPIs.

**En resumen:** el MVP se enfoca en operar de manera segura y funcional con lo básico, mientras que la solución completa busca llevar la gestión de obras al siguiente nivel con inteligencia, automatización e integración total.


# Dimensiones del sistema

El sistema de gestión de obras está diseñado para una sola sede operativa que actualmente gestiona un promedio de 5 proyectos por semestre, con picos de hasta 8 o 10 proyectos simultáneos.

- **Cantidad estimada de usuarios:** Entre **15 y 30 usuarios registrados**, incluyendo Jefes de obra, Gestores de Inventario y Administradores.
- **Usuarios concurrentes:** Hasta **10 usuarios simultáneos** durante jornadas laborales.
- **Peticiones esperadas por segundo:** Entre **5 y 10** peticiones por segundo en momentos de alta actividad.
- **Volumen de datos anual estimado:** Entre **2.000 y 5.000 registros**, incluyendo presupuestos, proyectos, movimientos de inventario y registros de mano de obra.
- **Tiempos de respuesta esperados:**
  - **Vistas principales (dashboard, presupuestos, proyectos):** < 3 segundos.
  - **Formularios de ingreso y edición:** < 2 segundos.
  - **Exportaciones o reportes:** < 5 segundos.

Estas dimensiones garantizan que el sistema responda de forma fluida durante el uso regular descrito en las historias de usuario, especialmente al realizar tareas como:

- **Generar presupuestos detallados** (HU5, HU6)
- **Registrar mano de obra** (HU7, HU8, HU9)
- **Registrar entradas y salidas de materiales** (HU11, HU12)
- **Exportar reportes y consultar dashboards visuales** (HU18, HU19, HU20)


# Requisitos no funcionales

El sistema también considera requerimientos clave que complementan las funcionalidades descritas. A continuación, se enumeran los principales:

[RNF01 – Validación de datos vacíos o inconsistentes](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/19)
- Todos los formularios incluyen campos obligatorios y validaciones automáticas.
- Si un usuario intenta guardar datos incompletos o erróneos (ej. medidas negativas, campos vacíos), el sistema impide la acción y muestra mensajes de error claros.
- **Relacionado con:** HU5, HU8, HU16

[RNF02 – Autenticación segura de usuarios](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/21)
- Cada usuario accede al sistema mediante un login con usuario y contraseña, garantizando que solo personal autorizado pueda ingresar.
- Las contraseñas se almacenan encriptadas.
- Si las credenciales son incorrectas, el sistema bloquea el acceso e informa al usuario.
- **Relacionado con:** HU21

[RNF03 – Control de acceso por roles](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/22)
- Según su rol (Administrador, Jefe de Obra o Gestor de Inventario), los usuarios acceden únicamente a los módulos que les corresponde.
- Las funciones del sistema se ocultan o bloquean automáticamente si no están permitidas, previniendo accesos indebidos.
- **Relacionado con:** HU3, HU13, HU16

[RNF04 – Carga rápida del sistema](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/23)
- Las vistas principales deben cargar en menos de 3 segundos, incluso con gran volumen de datos.
- Esto mejora la experiencia del usuario al consultar dashboards (HU20), exportar a Excel (HU19) o navegar presupuestos complejos (HU6).



[RNF02 – Autenticación segura de usuarios](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/21)
- Cada usuario accede al sistema mediante un login con usuario y contraseña, garantizando que solo personal autorizado pueda ingresar.
- Las contraseñas se almacenan encriptadas.
- Si las credenciales son incorrectas, el sistema bloquea el acceso e informa al usuario.
- **Relacionado con:** HU21

[RNF03 – Control de acceso por roles](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/22)
- Según su rol (Administrador, Jefe de Obra o Gestor de Inventario), los usuarios acceden únicamente a los módulos que les corresponde.
- Las funciones del sistema se ocultan o bloquean automáticamente si no están permitidas, previniendo accesos indebidos.
- **Relacionado con:** HU3, HU13, HU16

[RNF04 – Carga rápida del sistema](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/23)
- Las vistas principales deben cargar en menos de 3 segundos, incluso con gran volumen de datos.
- Esto mejora la experiencia del usuario al consultar dashboards (HU20), exportar a Excel (HU19) o navegar presupuestos complejos (HU6).




# Modelado del dominio

**Proyecto**

Un proyecto representa una obra de construcción. Este es el componente central, sin un Proyecto no existirían las demás cosas.

**Componente**

Los componentes los tomamos como un objeto físico ya preedeterminado, como lo son: muro, columna, etc.


**Presupuesto**

Mediante el presupuesto estimaremos los costos de la obra, teniendo en cuenta los Componentes, Materiales y Trabajadores. Pueden variar con los cambios en los precios de los Materiales y Trabajadores. Así que por lo mismo pueden haber varias versiones del presupuesto. Es importante destacar que el presupuesto final va a ser generado con la ayuda de IA.


**Trabajador**

Un trabajador es una persona asignada a un proyecto. Este debe tener un rol especifico.


**Material**

Los materiales son objeto físicos usados para la construcción de componentes. Son manejandos en Inventario. Tienen cierta unidad de medida.


**Inventario**

Mediante un Inventario vamos a poder controlar precismaente todos los Materiales que entran y salen. Esto nos dara una organización y jerarquizaci+on total sobre un proyecto.


**Gasto Diario**

Mediante el Gasto Diario podremos evaluar cuanto nos gastamos por día y como eso afecta nuestro prespuesto y avance del proyecto.


**Calendario de Avance**

mediante este Calendario de Avance, podemos tener control total sobre la velocidad del avance y gasto de prespuesto del Proyecto.Podremos analizar si estamos cumpliendo los tiempos prometidos y como el Gasto Diario afecta nuestro presupuesto y avance. Este se encarga de registrar el avance diario del proyecto, para ser auditado si es necesario.

**Dashboard**

Mediante una Dashboard, vamos a facilitar la comprensión y análisis del avance de un Proyecto. La Dashboard puede ser de diferente tipo (lineas, barras, tortas, etc.) para facilitar su comprensión.

**RolTrabajador**
Aca definiremos los permisos que tiene un trabajador.

**Proceso Personalizado**

Son proceso únicos que se pueden usar en componentes. Nos ayudaran a automatizar tareas.


**Medida**
Aca definimos las unidades de los materiales como metros, litros, etc.

# Diagrama de Clases

<img width="1446" height="823" alt="image" src="https://github.com/user-attachments/assets/29e3e894-4303-4140-85a4-af76e7abe651" />



# Descripción de los componentes

| **Capa**       | **Tecnología Usada**                                         |
|----------------|----------------------------------------------------------------|
| **Interfaz Web**| HTML + CSS                                                |
| **FrontEnd**   | React y Next.js + Bootstrap                                    |
| **BackEnd**    | Django REST                                                    |
| **BD**         | PostgreSQL                                                     |
| **IA**         | Python + OpenAI                                                |
| **Seguridad**  | DRF + Django SimpleJWT, RBAC (Control de acceso Basado en Roles|
| **Dashboards** | Django                                                         |
| **Auditorías** | Excel                                                          |
| **Despliegue** | AWS                                                            |


# Diagrama de componentes 
<img width="1584" height="1287" alt="image" src="https://github.com/user-attachments/assets/87ca74fe-117a-4013-9d02-874c27c9c4d9" />

