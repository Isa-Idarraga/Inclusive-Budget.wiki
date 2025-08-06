# Alcance
- alcance del mvp con respecto a la solución completa planteada

# Dimensiones del sistema
- descripción de tiempos, cantidad de usuarios, peticiones por segundo, medidas sobre el tamaño de los escenarios donde será usado el sistema

# Requisitos no funcionales
- seguridad, accesibilidad, usabilidad, etc

# Modelado del dominio

## Proyecto

Un proyecto representa una obra de construcción. Este es el componente central, sin un Proyecto no existirían las demás cosas.

## Componente

Los componentes los tomamos como un objeto físico ya preedeterminado, como lo son: muro, columna, etc.


## Presupuesto

Mediante el presupuesto estimaremos los costos de la obra, teniendo en cuenta los Componentes, Materiales y Trabajadores. Pueden variar con los cambios en los precios de los Materiales y Trabajadores. Así que por lo mismo pueden haber varias versiones del presupuesto. Es importante destacar que el presupuesto final va a ser generado con la ayuda de IA.


## Trabajador

Un trabajador es una persona asignada a un proyecto. Este debe tener un rol especifico.


## Material

Los materiales son objeto físicos usados para la construcción de componentes. Son manejandos en Inventario. Tienen cierta unidad de medida.


## Inventario

Mediante un Inventario vamos a poder controlar precismaente todos los Materiales que entran y salen. Esto nos dara una organización y jerarquizaci+on total sobre un proyecto.


## Gasto Diario

Mediante el Gasto Diario podremos evaluar cuanto nos gastamos por día y como eso afecta nuestro prespuesto y avance del proyecto.


## Calendario de Avance

mediante este Calendario de Avance, podemos tener control total sobre la velocidad del avance y gasto de prespuesto del Proyecto.Podremos analizar si estamos cumpliendo los tiempos prometidos y como el Gasto Diario afecta nuestro presupuesto y avance. Este se encarga de registrar el avance diario del proyecto, para ser auditado si es necesario.

## Dashboard

Mediante una Dashboard, vamos a facilitar la comprensión y análisis del avance de un Proyecto. La Dashboard puede ser de diferente tipo (lineas, barras, tortas, etc.) para facilitar su comprensión.

## RolTrabajador
Aca definiremos los permisos que tiene un trabajador.

## Proceso Personalizado

Son proceso únicos que se pueden usar en componentes. Nos ayudaran a automatizar tareas.


## Medida
Aca definimos las unidades de los materiales como metros, litros, etc.

# Diagrama de Clases

<img width="1446" height="823" alt="image" src="https://github.com/user-attachments/assets/8f885071-50e2-444f-b0a2-5b9fab82e59c" />


# Descripción de los componentes

| **Capa**       | **Tecnología Sugerida**                                        |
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


