# Manual de Usuario – Inclusive Budget

## Resumen
- **Link en pagina desplegada:** http://3.131.159.77:8000/manual/
- **Ruta de acceso:** `/manual/`  
- **Vista:** `manual.views.manual_view`  
- **Template:** `templates/manual/manual.html`  
- **Objetivo:** Guiar a usuarios finales en todas las funcionalidades mediante un índice, descripciones y videos de YouTube.  
- **Paleta:** Verde (primario), gris y blanco. El verde es el color protagónico.

---

## Cómo acceder
- **Desde la barra de navegación:** botón **“Manual”**.  
- **Directo:** `/manual/` *(requiere sesión iniciada)*.

---

## Estructura del manual
- Índice lateral con todas las secciones.  
- Tarjetas por sección con:
  - Título numerado  
  - Breve descripción  
  - Miniatura del video y botón de reproducción  
  - Botón **“Volver arriba”**  
- Realce automático de la sección activa al hacer scroll.

---

## Secciones incluidas
1. **Inicio de Sesión** – Video: `MzEUeBOv-e0`
2. **Proyectos** – Lista, detalle, historial
3. **Registrar Entrada de Materiales** – Video: `b15pJrq30Zs`
4. **Registrar Consumo de Materiales** – Video: `7UNWjgSHsvc`
5. **Presupuesto Detallado** – Video: `pbhGMbvlBnY`
6. **Chatbot – Generar Presupuesto con IA** – Video: `dFs9rbwZr3s`
7. **Gestión de Presupuesto** – Video: `75FtPV0adcc`
8. **Otras funciones clave del sistema** – Total aproximado: *17 tarjetas*

> **Nota:**  
> Se eliminó la sección **“Crear Proyecto”** y se renumeraron las restantes.  
> La tarjeta de **Chatbot** está como sección 06 con título actualizado.

---

## Comportamiento de videos y miniaturas
- Las miniaturas usan la URL de YouTube con fallback:  
  - `hqdefault.jpg` → si falla, usa `sddefault.jpg`.  
- **Estilos CSS:**  
  - `object-fit: cover`  
  - `aspect-ratio: 16/9`  
  - `min-height: 200px`  
- Si una miniatura no carga, se muestra un fondo oscuro con el botón de reproducción visible.

---

## Diseño y estilos
- Variables CSS centralizadas para los colores:  
  - Verde principal  
  - Verde neón de acento  
  - Grises y blanco  
- Mayor separación en encabezados de tarjetas (`gap: 20px`)  
- Padding superior en la página para separar del navbar  
- Se eliminó un *snippet* oscuro en la sección “Inicio de Sesión”  
- Línea separadora decorativa verde bajo el navbar en la página del manual

---

## Permisos
- **Requiere autenticación:** `@login_required`  
- **Visible para:** todos los roles (`JEFE`, `CONSTRUCTOR`, `COMERCIAL`) una vez autenticados.
