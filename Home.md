> Bienvenido a la wiki del Presupuestador-Inclusive!

![Logo inclusive](./fotos/Logo%20Inclusive.png.PNG)



# Presupuestador - inclusive
descripcion proyecto

# Tabla de contenido
- [Personas y roles](#personas-y-roles)
- [Descripción del Problema](#descripción-del-problema)
- [Solución](#solución)
- [Aplicaciones Similares](#aplicaciones-similares)
- [Publico Objetivo y Contexto](#aplicaciones-similares)
- [Proceso de Interacción ](#proceso-de-interacción)
- [Story Mapping](#story-mapping)
- [Backlog](#backlog)



# Personas y roles

| Nombre                | Correo institucional           | Rol en el proyecto                    |
|-----------------------|--------------------------------|----------------------------------------|
| Isabella Idárraga     | iidarragab@eafit.edu.co | Scrum Master / UX                     |
| Juan José Rodríguez   | jjrodrigur@eafit.edu.co     | Arquitectura / Tester                 |
| Juan Esteban Alzate   | jealzateo@eafit.edu.co        | Programador / Pruebas                 |
| Thomas Buitrago       | tbuitragou@eafit.edu.co    | Programador / Bases de Datos          |
| Samuel Deossa         | sdeossag@eafit.edu.co      | Diseñador / UX                        |

# Descripción del Problema
descripcionsita 

# Solución 
solucion planteada

# Aplicaciones Similares 
al menos 3

# Publico Objetivo y Contexto


# Proceso de Interacción 
diagrama de flujo

# Story Mapping
en miro o canva

# Diseño de la Arquitectura

## Modelado del dominio

### Proyecto

Un proyecto representa una obra de construcción. Este es el componente central, sin un Proyecto no existirían las demás cosas.

### Atributos
- id_proyecto: int
- nombre: string
- ubicación: string
- fecha_inicio: date
- fecha_fin: date
- estado: string
- características: string

### Métodos
- crearProyecto()
- definirCaracteristicas()
- consultarHistorialAvance()
- asignarTrabajador(trabajador)
- verDashboard()

### Relaciones
- Tiene muchos Presupuestos
- Tiene muchos Trabajadores
- Tiene muchos Calendarios de Avance
- Tiene muchos movimientos en Inventario
- Tiene muchos Dashboards

### Componente

Los componentes los tomamos como un objeto físico ya preedeterinado, como lo son: muro, columna, etc.

### Atributos
- id_componente: int
- nombre: string
- tipo: string
- cantidad: float
- es_personalizado: bool

### Métodos
- agregarComponente()
- editarComponente()
- eliminarComponente()

### Relaciones
- Pertenece a un Presupuesto
- Usa uno o varios Materiales
- Tiene una Medida
- Puede tener un Proceso Personalizado


### Presupuesto

Mediante el presupuesto estimaremos los costos de la obra, teniendo en cuenta los Componentes, Materiales y Trabajadores.

### Atributos
- id_presupuesto: int
- id_proyecto: int
- fecha_creacion: date
- total_estimado: float
- detalle_componente: string
- versión: string
- tipo_sugerencia: string
- presupuesto_estimado_ia: float
- material_recomendado_ia: string
- contenido_sugerido_ia: string
- fecha_sugerencia_ia: date

### Métodos
- generarPresupuesto()
- calcularTotal()
- obtenerRecomendacionesIA()
- editarPresupuesto()
- guardarVersion()

### Relaciones
- Pertenece a un Proyecto
- Tiene muchos Componentes
- Tiene muchas Versiones
- Usa Roles y Procesos Personalizados
- Recibe recomendaciones de IA


### Trabajador

Un trabajador es una persona asignada a un proyecto. Este debe tener un rol especifico.

### Atributos
- id_usuario: int
- nombre_usuario: string
- apellido_usuario: string
- email_usuario: string
- contrasena_usuario: string
- salario_diario: float
- disponibilidad: string
- fecha_contratacion: date

### Métodos
- iniciarSesion()
- consultarRol()
- registrarGasto(gasto)
- consultarAsignaciones()

### Relaciones
- Pertenece a uno o más Proyectos
- Tiene un Rol
- Registra Gastos Diarios
- Se asocia con Dashboards



### Material

Los materiales son objeto físicos usados en obra. Son diferentes a los componentes. 

### Atributos
- id_material: int
- nombre_material: string
- precio_unitario: float
- stock: float
- proveedor: string
- foto: string
- categoria: string

### Métodos
- actualizarStock()
- consultarPrecio()

### Relaciones
- Se usa en Componentes
- Está en el Inventario
- Tiene una Medida


### Inventario

Mediante un Inventario vamos a poder controlar precismaente todos los Materiales que entran y salen. Esto nos dara una organización y jerarquizaci+on total sobre un proyecto.

### Atributos
- id_movimiento: int
- tipo_movimiento: string
- fecha: date
- cantidad: float
- id_material: int
- comprobante: string

### Métodos
- registrarMovimiento()
- consultarStock()
- validarDisponibilidad(material)

### Relaciones
- Pertenece a un Proyecto
- Se relaciona con un Material


### Gasto Diario

Mediante el Gasto Diario podremos evaluar cuanto nos gastamos por día y como eso afecta nuestro prespuesto y avance del proyecto.

### Atributos
- id_gasto_diario: int
- fecha: date
- material_usado: string
- cantidad_usada: float
- comentarios: string

### Métodos
- registrarGasto()
- verGastosPorFecha(fecha)

### Relaciones
- Relacionado con un Trabajador
- Se puede asociar con el Calendario de Avance


### Calendario de Avance

mediante este Calendario de Avance, podemos tener control total sobre la velocidad del avance y gasto de prespuesto del Proyecto.Podremos analizar si estamos cumpliendo los tiempos prometidos y como el Gasto Diario afecta nuestro presupuesto y avance. Este se encarga de registrar el avance diario del proyecto, para ser auditado si es necesario.

### Atributos
- id_calendario: int
- fecha: date
- actividad: string
- estado: string
- porcentaje_avance: float

### Métodos
- registrarActividad()
- actualizarEstado()
- calcularProgreso()

### Relaciones
- Pertenece a un Proyecto
- Se puede relacionar con Gastos Diarios


### Dashboard

Mediante una Dashboard, vamos a facilitar la comprensión y análisis del avance de un Proyecto.

### Atributos
- id_dashboard: int
- tipo_dashboard: string
- descripción: string
- fecha_creación: date

### Métodos
- generarDashboard()
- actualizarDashboard()
- consultarDashboard()

### Relaciones
- Pertenece a un Proyecto
- Relacionado con un Trabajador


### RolTrabajador

Aca definiremos los permisos que tiene un trabajador.

### Atributos
- id_rol: int
- nombre_rol: string
- descripción: string

### Métodos
- definirRol()
- asignarPermisos()

### Relaciones
- Se asigna a un Trabajador


### Proceso Personalizado

Son proceso únicos que se pueden usar en componentes. Nos ayudaran a automatizar tareas.

### Atributos
- id_proceso: int
- nombre: string
- descripción: string
- duración_estimado: int

### Métodos
- agregarProceso()
- consultarCostoEstimado()

### Relaciones
- Se puede asociar a un Componente o Presupuesto


### Medida

Aca definimos las unidades de los materiales como metros, litros, etc.

### Atributos
- id_medida: int
- nombre: string
- tipo: string
- unidad: string

### Métodos
- definirUnidad()

### Relaciones
- Se usa en Materiales y Componentes

# Diagrama de Clases





## Descripción de los componentes

| **Capa**       | **Tecnología Sugerida**                                        |
|----------------|----------------------------------------------------------------|
| **FrontEnd**   | React y Next.js + Bootstrap                                    |
| **BackEnd**    | Django REST                                                    |
| **BD**         | PostgreSQL                                                     |
| **IA**         | Python + OpenAI                                                |
| **Seguridad**  | DRF + Django SimpleJWT, RBAC (Control de acceso Basado en Roles|
| **Dashboards** | Django                                                         |
| **Auditorías** | Excel                                                          |
| **Despliegue** | AWS                                                            |


# Backlog
link

