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
- [Dimensiones del Sistema y Requisitos No Funcionales](#Dimensiones-del-Sistema-y-Requisitos-No-Funcionales)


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

![inclusive-Storymapping](https://github.com/user-attachments/assets/2700cf7a-8f57-4e61-ae08-8cb9df9a3e96)


Link directo al miro: https://miro.com/welcomeonboard/WFd5NGZNYVBkaWtmWkFtN0lkdEtUTGNTcEMxOHVUU2pERmFNYm1uS1lXM0xSOVBUZE9naStDQ1pXcHdRcFNQN1Rsem9hRWFwc0tNTmhrWWtaYk5uTjJjY2YxU2xzTnJ2MlhyQ25VcWpzTkt2QWcvNGhhblU0RjQ5M2hBN0NqSUNyVmtkMG5hNDA3dVlncnBvRVB2ZXBnPT0hdjE=?share_link_id=712840645933

# Backlog
link

# Dimensiones del Sistema y Requisitos No Funcionales

El sistema de gestión de obras está diseñado para una sola sede operativa que actualmente gestiona un promedio de 5 proyectos por semestre, con picos de hasta 8 o 10 proyectos simultáneos.

### Dimensiones del sistema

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

---

### Requisitos No Funcionales

El sistema también considera requerimientos clave que complementan las funcionalidades descritas. A continuación, se enumeran los principales:

#### [RNF01 – Validación de datos vacíos o inconsistentes](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/19)
- Todos los formularios incluyen campos obligatorios y validaciones automáticas.
- Si un usuario intenta guardar datos incompletos o erróneos (ej. medidas negativas, campos vacíos), el sistema impide la acción y muestra mensajes de error claros.
- **Relacionado con:** HU5, HU8, HU16

#### [RNF02 – Autenticación segura de usuarios](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/21)
- Cada usuario accede al sistema mediante un login con usuario y contraseña, garantizando que solo personal autorizado pueda ingresar.
- Las contraseñas se almacenan encriptadas.
- Si las credenciales son incorrectas, el sistema bloquea el acceso e informa al usuario.
- **Relacionado con:** HU21

#### [RNF03 – Control de acceso por roles](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/22)
- Según su rol (Administrador, Jefe de Obra o Gestor de Inventario), los usuarios acceden únicamente a los módulos que les corresponde.
- Las funciones del sistema se ocultan o bloquean automáticamente si no están permitidas, previniendo accesos indebidos.
- **Relacionado con:** HU3, HU13, HU16

#### [RNF04 – Carga rápida del sistema](https://github.com/Isa-Idarraga/Inclusive-Budget/issues/23)
- Las vistas principales deben cargar en menos de 3 segundos, incluso con gran volumen de datos.
- Esto mejora la experiencia del usuario al consultar dashboards (HU20), exportar a Excel (HU19) o navegar presupuestos complejos (HU6).


