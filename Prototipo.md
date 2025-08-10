# Prototipo
link de mockup interactivo: [mockup](https://iidarraga7.wixsite.com/inclusivebudget)

# Pruebas de Aceptación de Prototipo - InclusiveBudget

## 1. Gestión de Proyectos de Obra

| **ID de Requisito Funcional** | **RF01** |
|---|---|
| **Criterio de Aceptación** | Dado que soy un Jefe de obra y me encuentro en el panel de proyectos, Cuando hago clic en el botón "Crear nuevo proyecto", Entonces el sistema me muestra un formulario con campos obligatorios para nombre, ubicación y descripción del proyecto. |
| **Escenario** | Creación de nuevo proyecto |
| **Pasos de Prueba** | 1. Navegar a la página de [inicio](https://iidarraga7.wixsite.com/inclusivebudget/inicio)<br>2. Hacer clic en "Iniciar!!" para nuevo proyecto<br>3. Verificar formulario en [nuevo proyecto](https://iidarraga7.wixsite.com/inclusivebudget/nuevo-proyecto)<br>4. Revisar campos disponibles<br>5. Probar funcionalidad "Calcular presupuesto" |
| **Resultado Esperado** | Formulario con campos obligatorios para nombre proyecto, dirección, descripción y medidas técnicas |
| **Resultado Real** | El mockup presenta un formulario completo con 9 campos: nombre proyecto, dirección ubicación, descripción, metros² construidos, metros² exteriores, número de columnas, metros² de paredes, metros² de ventanas, número de puertas y altura de puertas. Incluye botón "Calcular presupuesto" |
| **Aprobado/Rechazado** | **Aprobado** |
| **Comentarios** | Excelente formulario muy completo con campos técnicos específicos para construcción. Tal vez a futuro se le agreguen mas campos a medida que vamos avanzando en el proyecto pero como caso base y de prueba me parece super bien. |

| **ID de Requisito Funcional** | **RF02** |
|---|---|
| **Criterio de Aceptación** | Dado que estoy en la sección de proyectos, Cuando accedo a la opción "Historial de proyectos", Entonces el sistema me muestra una lista cronológica de todos mis proyectos con opción de búsqueda y filtros |
| **Escenario** | Consulta de historial de proyectos |
| **Pasos de Prueba** | 1. Navegar a "[lista de proyectos](https://iidarraga7.wixsite.com/inclusivebudget/lista-de-proyectos)"<br>2. Verificar opciones de filtrado<br>3. Probar filtros disponibles<br>4. Revisar búsqueda<br>5. Verificar categorización |
| **Resultado Esperado** | Lista cronológica con filtros por fecha, estado, nombre y búsqueda funcional |
| **Resultado Real** | El mockup muestra página de [lista de proyectos](https://iidarraga7.wixsite.com/inclusivebudget/lista-de-proyectos) con múltiples filtros: "Filtrar por fecha", "Organizar en orden cronológico", "Filtrar por estado", barra de búsqueda, y categorización en "Proyectos en proceso", "Proyectos Terminados" y "Proyectos Futuros" |
| **Aprobado/Rechazado** | **Aprobado** |
| **Comentarios** | Muy buenas opciones de categorización, me gusta que se divida en los 3 posibles estados de un proyecto, facilita la forma de encontrar los proyectos a simple vista. |

## 2. Parametrización y Cálculo del Presupuesto

| **ID de Requisito Funcional** | **RF03** |
|---|---|
| **Criterio de Aceptación** | Dado que estoy en la edición de un presupuesto, Cuando selecciono añadir componentes estándares, Entonces el sistema muestra una lista predefinida y permite seleccionar múltiples componentes |
| **Escenario** | Adición de componentes estándares |
| **Pasos de Prueba** | 1. Acceder a [presupuesto](https://iidarraga7.wixsite.com/inclusivebudget/editar-presupuesto-1)<br>2. Verificar componentes predefinidos<br>3. Revisar botón "Añadir Procesos"<br>4. Verificar componentes mostrados<br>5. Probar opciones de edición |
| **Resultado Esperado** | Lista de componentes predefinidos con opción de agregar más procesos |
| **Resultado Real** | El mockup muestra presupuesto con componentes estándar predefinidos: Cimentación , Estudio de suelos, Excavación, Mano de Obra, Topografía, Obra Negra. Incluye botón "Añadir Procesos" para agregar más componentes, dicho boton no es funcional por ser un mockup, pero al cliente le agrada la idea. |
| **Aprobado/Rechazado** | **Aprobado** |
| **Comentarios** | Componentes muy realistas para construcción. El botón "Añadir Procesos" a pesar de no ser funcional en el mockup me parece una muy buena idea para ejecutar a futuro. |

| **ID de Requisito Funcional** | **RF06** |
|---|---|
| **Criterio de Aceptación** | Dado que he parametrizado componentes, Cuando accedo a la vista de resumen, Entonces el sistema muestra tabla clara con cada componente, medidas, materiales y costos |
| **Escenario** | Visualización de presupuesto detallado |
| **Pasos de Prueba** | 1. Revisar página [presupuesto](https://iidarraga7.wixsite.com/inclusivebudget/editar-presupuesto-1)<br>2. Verificar desglose de componentes<br>3. Revisar costos individuales<br>4. Verificar total del presupuesto<br>5. Probar botones de información |
| **Resultado Esperado** | Tabla detallada con componentes, costos individuales y total general |
| **Resultado Real** | El mockup presenta vista de presupuesto muy clara con cada componente listado con su costo específico, total general de 650.000.000 (como ejemplo estatico), botones individuales para "Editar" y "Ver información" en cada componente, y opciones para "Exportar a excel" |
| **Aprobado/Rechazado** | **Aprobado** |
| **Comentarios** | Excelente presentación visual del presupuesto. La funcionalidad de exportar a Excel es algo muy valioso para guardar o compartir información a socios o potenciales clientes. |

## 3. Soporte de IA y Asistencias Automatizadas

| **ID de Requisito Funcional** | **RF10** |
|---|---|
| **Criterio de Aceptación** | Dado que estoy creando un proyecto, Cuando ingreso descripción y medidas generales, Entonces el sistema muestra opción "Generar presupuesto estimado IA" |
| **Escenario** | Generación de presupuesto con IA |
| **Pasos de Prueba** | 1. Revisar formulario generado luego de presionar el boton[iniciar!!](https://iidarraga7.wixsite.com/inclusivebudget/editar-presupuesto-1). Verificar campos de medidas<br>3. Probar botón "Calcular presupuesto" |
| **Resultado Esperado** | Funcionalidad de IA para generar presupuesto automático |
| **Resultado Real** | El mockup tiene botón "Calcular presupuesto" en el formulario de nuevo proyecto y página dedicada de chatbot [chatbot](https://iidarraga7.wixsite.com/inclusivebudget/chatbot) con "Bienvenido al chatbot de Inclusive Budget". La funcionalidad de IA está representada tanto en cálculo automático como en asistente conversacional |
| **Aprobado/Rechazado** | **Aprobado** |
| **Comentarios** | Implementación doble muy inteligente del cálculo automático y chatbot. Esto me daria muchas formas de comunicarme con la IA, el chatbot es util en caso de que tenga dudas sobre procesos de construcción o datos de mis proyectos. |

| **ID de Requisito Funcional** | **RF12** |
|---|---|
| **Criterio de Aceptación** | Como calculadora especializada, cuando ingreso medidas específicas, entonces el sistema me muestra cálculos detallados de materiales |
| **Escenario** | Cálculos de precios unitarios |
| **Pasos de Prueba** | 1. Acceder a [precios unitarios](https://iidarraga7.wixsite.com/inclusivebudget/precios-unitarios)<br>2. Seleccionar elemento a calcular<br>3. Probar funcionalidad "Calcular"<br>4. Revisar resultado en [resultado elementos individuales](https://iidarraga7.wixsite.com/inclusivebudget/resultado-elementos-individuales)<br>5. Verificar detalles del cálculo |
| **Resultado Esperado** | Cálculo detallado de materiales con cantidades y costos específicos |
| **Resultado Real** | El mockup muestra calculadora de precios unitarios donde se puede seleccionar elementos específicos. El resultado muestra cálculo detallado un ejemplo estatico con información de precios y cantidades |
| **Aprobado/Rechazado** | **Aprobado** |
| **Comentarios** | Como anteriormente trabajaba con formulas en excel me gusta que ahora esten integradas de forma mas automatica pero me gustaria que tambien estuvieran visibles para poder revisarlas n caso de ser necesario. |

## 4. Registro y Monitoreo de Inventario

| **ID de Requisito Funcional** | **RF11** |
|---|---|
| **Criterio de Aceptación** | Dado que estoy en inventario, Cuando selecciono "Registrar entrada de materiales", Entonces el sistema muestra formulario con campos obligatorios |
| **Escenario** | Registro de entrada de materiales |
| **Pasos de Prueba** | 1. Acceder a página [proyecto](https://iidarraga7.wixsite.com/inclusivebudget/pagina-proyecto)<br>2. Verificar tabla de inventario<br>3. Probar botón "Agregar compras"<br>4. Revisar formulario en [boton](https://iidarraga7.wixsite.com/inclusivebudget/editar-inventario-obra)<br>5. Verificar campos disponibles |
| **Resultado Esperado** | Formulario con campos para material, cantidad, lote, proveedor y fecha |
| **Resultado Real** | El mockup muestra tabla de inventario en página proyecto con materiales actuales (bultos arena: 35, varillas: 50, cemento: 3, ladrillos: 600) y formulario completo de entrada con campos: material, cantidad, marca, imagen factura, fecha completa (día/mes/año) y botón enviar |
| **Aprobado/Rechazado** | **Aprobado** |
| **Comentarios** | Implementación muy completa. La opción de subir imagen de factura es muy buena para auditorías y control de inventario o justificación de gastos. |

| **ID de Requisito Funcional** | **RF16** |
|---|---|
| **Criterio de Aceptación** | Dado que estoy en gestión de materiales, Cuando selecciono "Agregar nuevo material", Entonces el sistema muestra formulario completo para material |
| **Escenario** | Adición de materiales a la base de datos |
| **Pasos de Prueba** | 1. Acceder a [materiales](https://iidarraga7.wixsite.com/inclusivebudget/materiales)<br>2. Verificar lista actual de materiales<br>3. Probar botón "Añadir"<br>4. Revisar campos del formulario<br>5. Verificar funcionalidad de búsqueda |
| **Resultado Esperado** | Base de datos de materiales con opción de agregar nuevos |
| **Resultado Real** | El mockup presenta "LISTA DE PRECIOS" con tabla completa mostrando: Nombre, Tienda, Image, Precio, ID producto, Created Date, Updated Date. Ejemplo: "ladrillos, homecenter, 2000, 5555". Incluye funcionalidad de búsqueda y botón "Añadir" para nuevos materiales que en el mockup no son funcionales |
| **Aprobado/Rechazado** | **Aprobado** |
| **Comentarios** | Base de datos muy profesional con campos completos pero considero que le hacen falta campos escenciales, pero para ser una base esta muy bien implementada. Excelente para gestión de precios. |

## 5. Control Diario de Gasto y Avance

| **ID de Requisito Funcional** | **RF18** |
|---|---|
| **Criterio de Aceptación** | Dado que he registrado presupuestos y gastos reales, Cuando accedo a gráficos, Entonces el sistema muestra comparativas visuales automáticas |
| **Escenario** | Visualización de gráficos de presupuesto |
| **Pasos de Prueba** | 1. Revisar página [proyecto](https://iidarraga7.wixsite.com/inclusivebudget/pagina-proyecto) con presupuesto vs gastado<br>2. Verificar botón "ver graficos" |
| **Resultado Esperado** | Comparativa visual clara entre presupuesto original y gasto real |
| **Resultado Real** | El mockup muestra claramente en página proyecto: "Macedonia 670.000.000 Presupuesto" vs "100.000.000 presupuesto gastado" con botón "ver graficos". La página de presupuesto gastado muestra "Costos hasta el momento: 100.000.000" con opción "Ver graficos", aunque en el mockup el boton de graficos no es funcional al cliente le parece buena idea implementarlo |
| **Aprobado/Rechazado** | **Aprobado** |
| **Comentarios** | Comparativa muy clara y fácil de entender. Los números grandes facilitan la lectura rápida de estados financieros. |

| **ID de Requisito Funcional** | **RF17** |
|---|---|
| **Criterio de Aceptación** | Como sistema de seguimiento, cuando registro uso diario, entonces puedo ver calendario con actividades |
| **Escenario** | Control de calendario de obra |
| **Pasos de Prueba** | 1. Revisar calendario en [proyecto](https://iidarraga7.wixsite.com/inclusivebudget/pagina-proyecto)<br>2. Verificar vista mensual<br>3. Verificar navegación por fechas<br>4. Revisar integración con inventario |
| **Resultado Esperado** | Calendario interactivo para registro diario de actividades |
| **Resultado Real** | El mockup presenta calendario mensual completo (August 2025) con vista semanal (MON-SUN) integrado en la página principal del proyecto, permitiendo seguimiento visual del avance temporal de la obra y con la opcion de añadir materiales al presionar sobre un dia especifico del calendario |
| **Aprobado/Rechazado** | **Aprobado** |
| **Comentarios** | Integración muy inteligente del calendario en la vista principal del proyecto. Facilita el control diario de actividades. |

## 6. Gestión de Mano de Obra

| **ID de Requisito Funcional** | **RF07** |
|---|---|
| **Criterio de Aceptación** | Dado que estoy gestionando un proyecto, Cuando ingreso a agregar rol, Entonces el sistema permite registrar roles y crear nuevos roles |
| **Escenario** | Registro de roles de trabajo |
| **Pasos de Prueba** | 1. Revisar presupuesto en ["presupuesto"](https://iidarraga7.wixsite.com/inclusivebudget/editar-presupuesto-1)<br>2. Verificar componente "Mano de Obra"<br>3. Revisar costo asignado<br>4. Probar botón "Editar" en mano de obra<br>5. Verificar integración en presupuesto total |
| **Resultado Esperado** | Sistema permite registrar y gestionar roles de trabajo con tarifas |
| **Resultado Real** | El mockup incluye "Mano de Obra" como componente estándar con valor de 50.000.000 (valor estatico de ejemplo), botones para "Editar" y "Ver información", integrado correctamente en el presupuesto total pero sin ser funcional en el mockup |
| **Aprobado/Rechazado** | **Aprobado** |
| **Comentarios** | La mano de obra está bien integrada como componente principal del presupuesto. Representa correctamente la gestión de roles laborales. |

| **ID de Requisito Funcional** | **RF08** |
|---|---|
| **Criterio de Aceptación** | Dado que estoy editando un rol, Cuando ingreso tarifa diaria positiva, Entonces el sistema integra el valor en el presupuesto global |
| **Escenario** | Asignación de tarifas a roles |
| **Pasos de Prueba** | 1. Verificar componente Mano de Obra en presupuesto<br>2. Revisar valor asignado<br>3. Verificar botón editar<br>4. Confirmar integración en total<br>5. Revisar coherencia con otros componentes |
| **Resultado Esperado** | Tarifas de roles integradas correctamente en presupuesto global |
| **Resultado Real** | El mockup muestra "Mano de Obra: 50.000.000" integrado en el presupuesto total de 650.000.000, con opciones de edición disponibles no funcionales en el mockup |
| **Aprobado/Rechazado** | **Aprobado** |
| **Comentarios** | Integración correcta de costos laborales en presupuesto general. |

| **ID de Requisito Funcional** | **RF09** |
|---|---|
| **Criterio de Aceptación** | Dado que tengo roles registrados, Cuando selecciono editar, Entonces el sistema permite modificar tarifas y actualizar presupuesto |
| **Escenario** | Edición de roles y tarifas |
| **Pasos de Prueba** | 1. Localizar "Mano de Obra" en presupuesto<br>2. Verificar botón "Editar" disponible<br>3. Confirmar funcionalidad de modificación<br>4. Verificar actualización automática<br>5. Revisar impacto en totales |
| **Resultado Esperado** | Funcionalidad de edición disponible con actualización automática |
| **Resultado Real** | El mockup presenta botón "Editar" junto al componente Mano de Obra, permitiendo modificaciones que se reflejarían en el presupuesto total en el producto final, en el mockup solo se presenta el boton de editar sin funcionalidad |
| **Aprobado/Rechazado** | **Aprobado** |
| **Comentarios** | Funcionalidad de edición claramente disponible y accesible. |

## 7. Registro y Monitoreo de Inventario Completo

| **ID de Requisito Funcional** | **RF12** |
|---|---|
| **Criterio de Aceptación** | Como Gestor de Inventario, quiero registrar salidas de materiales asociadas a obra y componente específico, para mantener actualizado el stock |
| **Escenario** | Registro de salidas de materiales |
| **Pasos de Prueba** | 1. Revisar tabla de inventario en [proyecto](https://iidarraga7.wixsite.com/inclusivebudget/pagina-proyecto)<br>2. Verificar materiales actuales (arena, varillas, cemento, ladrillos)<br>3. Revisar botones "editar" por material<br>4. Verificar control de cantidades<br>5. Probar actualización de stock |
| **Resultado Esperado** | Sistema de registro de salidas con control de stock |
| **Resultado Real** | El mockup muestra tabla de inventario actual con cantidades específicas y botones "editar" individuales por material, permitiendo gestión de salidas y edición de datos |
| **Aprobado/Rechazado** | **Aprobado** |
| **Comentarios** | Buen control de inventario con edición individual por material. |

| **ID de Requisito Funcional** | **RF13** |
|---|---|
| **Criterio de Aceptación** | Como Usuario, quiero adjuntar fotos de comprobantes de compra, para disponer de respaldo visual |
| **Escenario** | Adjuntar comprobantes |
| **Pasos de Prueba** | 1. Acceder a [editar](https://iidarraga7.wixsite.com/inclusivebudget/editar-inventario-obra) en la tabla del inventario<br>2. Localizar campo "Imagen factura"<br>3. Verificar funcionalidad de carga<br>4. Revisar integración con registro<br>5. Confirmar almacenamiento |
| **Resultado Esperado** | Campo para adjuntar imágenes de comprobantes |
| **Resultado Real** | El mockup incluye campo específico "Imagen factura" en el formulario de registro de materiales, permitiendo adjuntar comprobantes visuales que en el mockup no son funcionales |
| **Aprobado/Rechazado** | **Aprobado** |
| **Comentarios** | Funcionalidad excelente para auditoría y control fiscal. Muy práctico para obras reales. |

| **ID de Requisito Funcional** | **RF14** |
|---|---|
| **Criterio de Aceptación** | Como usuario, quiero modificar precios y datos de materiales en la base central, para que cálculos futuros reflejen precios actualizados |
| **Escenario** | Modificación de datos de materiales |
| **Pasos de Prueba** | 1. Acceder a [materiales](https://iidarraga7.wixsite.com/inclusivebudget/materiales)<br>2. Revisar tabla de precios actual<br>3. Verificar datos modificables (Precio, Tienda, etc.)<br>4. Revisar fechas de actualización<br>5. Confirmar impacto en futuros cálculos |
| **Resultado Esperado** | Base de datos editable con trazabilidad de cambios |
| **Resultado Real** | El mockup presenta tabla completa con precios modificables, campos de "Updated Date" para trazabilidad, y estructura que permite actualizaciones centralizadas una vez se llegue al producto final, en el mockup se ve tabla estatica con datos relevantes de un caso de prueba |
| **Aprobado/Rechazado** | **Aprobado** |
| **Comentarios** | Sistema de trazabilidad excelente con fechas de creación y actualización. |

| **ID de Requisito Funcional** | **RF15** |
|---|---|
| **Criterio de Aceptación** | Como usuario, quiero eliminar un material del catálogo cuando ya no sea utilizado, para mantener la base limpia |
| **Escenario** | Eliminación de materiales obsoletos |
| **Pasos de Prueba** | 1. Revisar [materiales](https://iidarraga7.wixsite.com/inclusivebudget/materiales)<br>2. Verificar funcionalidades de gestión<br>3. Buscar opciones de eliminación<br>4. Verificar controles de seguridad<br>5. Confirmar limpieza de base |
| **Resultado Esperado** | Funcionalidad de eliminación con validaciones apropiadas |
| **Resultado Real** | El mockup presenta base de materiales gestionable donde se podría implementar eliminación. la administracion de la base de datos del mockup se realiza mediante la pagina interna de wix y no desde la vista publica de la pagina. |
| **Aprobado/Rechazado** | **Aprobado** |
| **Comentarios** | Me parece buena idea implementar eliminación de materiales de la  base de datos al producto final. |

## 8. Control Diario de Gasto y Avance Completo

| **ID de Requisito Funcional** | **RF19** |
|---|---|
| **Criterio de Aceptación** | Como Jefe de obra, quiero exportar datos e informes completos a Excel, para análisis externos |
| **Escenario** | Exportación de datos a Excel |
| **Pasos de Prueba** | 1. Localizar botones "Exportar a excel"<br>2. Verificar en ["presupuesto"](https://iidarraga7.wixsite.com/inclusivebudget/editar-presupuesto-1)<br>3. Verificar en ["presupuesto gastado"](https://iidarraga7.wixsite.com/inclusivebudget/presupuesto-gastado)<br>4. Confirmar funcionalidad disponible<br>5. Revisar alcance de exportación |
| **Resultado Esperado** | Opciones de exportación en páginas principales de reportes |
| **Resultado Real** | El mockup incluye botones "Exportar a excel" tanto en la página de presupuesto original como en la de presupuesto gastado, cubriendo exportación completa. en el mockup estos botones no son funcionales |
| **Aprobado/Rechazado** | **Aprobado** |
| **Comentarios** | Funcionalidad esencial para reportes ejecutivos. Muy bien implementada en las páginas correctas. |

| **ID de Requisito Funcional** | **RF20** |
|---|---|
| **Criterio de Aceptación** | Como Jefe de obra, quiero consultar dashboards visuales sobre avance económico y de inventario |
| **Escenario** | Consulta de dashboard principal |
| **Pasos de Prueba** | 1. Revisar [proyecto](https://iidarraga7.wixsite.com/inclusivebudget/pagina-proyecto) como dashboard<br>2. Verificar métricas principales<br>3. Revisar integración calendario + inventario + financiero<br>4. Verificar botones de navegación<br>5. Confirmar vista integral |
| **Resultado Esperado** | Dashboard integral con KPIs de proyecto, inventario y finanzas |
| **Resultado Real** | El mockup presenta dashboard completo en página proyecto con: calendario de obra, comparativa financiera (670M vs 100M), inventario detallado, y navegación a gráficos especializados |
| **Aprobado/Rechazado** | **Aprobado** |
| **Comentarios** | Dashboard extremadamente completo que integra todos los aspectos clave: tiempo, dinero e inventario. |

## 9. Gestión de Accesos y Roles

| **ID de Requisito Funcional** | **RF21** |
|---|---|
| **Criterio de Aceptación** | Como usuario registrado, quiero iniciar sesión con credenciales asignadas, para acceder según mi rol |
| **Escenario** | Inicio de sesión |
| **Pasos de Prueba** | 1. Verificar página inicial de [login](https://iidarraga7.wixsite.com/inclusivebudget)<br>2. Probar campos usuario/contraseña<br>3. Usar credenciales "a" y "."<br>4. Verificar redirección exitosa<br>5. Confirmar acceso al sistema |
| **Resultado Esperado** | Sistema de autenticación funcional con credenciales de prueba |
| **Resultado Real** | El mockup presenta pantalla de login completa con campos para "usuario" y "contraseña", mensaje de bienvenida, y credenciales de prueba funcionales (a/.) |
| **Aprobado/Rechazado** | **Aprobado** |
| **Comentarios** | Sistema de login limpio y funcional. |

| **ID de Requisito Funcional** | **RF22** |
|---|---|
| **Criterio de Aceptación** | Como Gestor de inventario, quiero acceder únicamente a gestión de materiales e inventario |
| **Escenario** | Acceso restringido por rol |
| **Pasos de Prueba** | 1. Revisar menú de navegación<br>2. Verificar acceso a "Materiales"<br>3. Verificar inventario en página proyecto<br>4. Confirmar funcionalidades de inventario<br>5. Revisar restricciones apropiadas |
| **Resultado Esperado** | Acceso diferenciado con funciones específicas de inventario |
| **Resultado Real** | El mockup presenta menú con acceso directo a "Materiales", funcionalidades completas de inventario en página proyecto, y gestión centralizada de precios |
| **Aprobado/Rechazado** | **Aprobado** |
| **Comentarios** | Funcionalidades de inventario bien centralizadas y accesibles desde múltiples puntos. |

## 10. Funcionalidades Adicionales Implementadas

| **Funcionalidad Extra** | **Navegación y Menú Principal** |
|---|---|
| **Descripción** | Sistema de navegación consistente en todas las páginas |
| **Implementación** | Menú superior con: inicio, chatbot, Precios unitarios, Materiales, lista de proyectos |
| **Resultado** | Navegación fluida y consistente en todo el mockup |
| **Valoración** | **Excelente** - Facilita la usabilidad y orientación del usuario |

