# Alcance
- alcance del mvp con respecto a la solución completa planteada

# Dimensiones del sistema
- descripción de tiempos, cantidad de usuarios, peticiones por segundo, medidas sobre el tamaño de los escenarios donde será usado el sistema

# Requisitos no funcionales
- seguridad, accesibilidad, usabilidad, etc

# Modelado del dominio

## Proyecto

Un proyecto representa una obra de construcción. Este es el componente central, sin un Proyecto no existirían las demás cosas.

### Relaciones
- Tiene muchos Presupuestos
- Tiene muchos Trabajadores
- Tiene muchos Calendarios de Avance
- Tiene muchos movimientos en Inventario
- Tiene muchos Dashboards

## Componente

Los componentes los tomamos como un objeto físico ya preedeterminado, como lo son: muro, columna, etc.

### Relaciones
- Pertenece a un Presupuesto
- Usa uno o varios Materiales
- Tiene una Medida
- Puede tener un Proceso Personalizado


## Presupuesto

Mediante el presupuesto estimaremos los costos de la obra, teniendo en cuenta los Componentes, Materiales y Trabajadores. Pueden variar con los cambios en los precios de los Materiales y Trabajadores. Así que por lo mismo pueden haber varias versiones del presupuesto. Es importante destacar que el presupuesto final va a ser generado con la ayuda de IA.

### Relaciones
- Pertenece a un Proyecto
- Tiene muchos Componentes
- Tiene muchas Versiones
- Usa Roles y Procesos Personalizados

## Trabajador

Un trabajador es una persona asignada a un proyecto. Este debe tener un rol especifico.

### Relaciones
- Pertenece a uno o más Proyectos
- Tiene un Rol
- Registra Gastos Diarios
- Se asocia con Dashboards



## Material

Los materiales son objeto físicos usados para la construcción de componentes. Son manejandos en Inventario. Tienen cierta unidad de medida.

### Relaciones
- Se usa en Componentes
- Está en el Inventario
- Tiene una Medida


## Inventario

Mediante un Inventario vamos a poder controlar precismaente todos los Materiales que entran y salen. Esto nos dara una organización y jerarquizaci+on total sobre un proyecto.

### Relaciones
- Pertenece a un Proyecto
- Se relaciona con un Material


## Gasto Diario

Mediante el Gasto Diario podremos evaluar cuanto nos gastamos por día y como eso afecta nuestro prespuesto y avance del proyecto.

### Relaciones
- Relacionado con un Trabajador
- Se puede asociar con el Calendario de Avance


## Calendario de Avance

mediante este Calendario de Avance, podemos tener control total sobre la velocidad del avance y gasto de prespuesto del Proyecto.Podremos analizar si estamos cumpliendo los tiempos prometidos y como el Gasto Diario afecta nuestro presupuesto y avance. Este se encarga de registrar el avance diario del proyecto, para ser auditado si es necesario.

### Relaciones
- Pertenece a un Proyecto
- Se puede relacionar con Gastos Diarios


## Dashboard

Mediante una Dashboard, vamos a facilitar la comprensión y análisis del avance de un Proyecto. La Dashboard puede ser de diferente tipo (lineas, barras, tortas, etc.) para facilitar su comprensión.

### Relaciones
- Pertenece a un Proyecto
- Relacionado con un Trabajador


## RolTrabajador
Aca definiremos los permisos que tiene un trabajador.

### Relaciones
- Se asigna a un Trabajador

## Proceso Personalizado

Son proceso únicos que se pueden usar en componentes. Nos ayudaran a automatizar tareas.

### Relaciones
- Se puede asociar a un Componente o Presupuesto.

## Medida
Aca definimos las unidades de los materiales como metros, litros, etc.

### Relaciones
- Se usa en Materiales y Componentes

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

- diagrama de componentes. Justifique el diseño propuesto, acorde al tipo de aplicación y los requisitos no funcionales prioritarios

