# tkinter
## ✅ ¿Qué es Tkinter?

- Tkinter es la biblioteca estándar de Python para crear interfaces gráficas de usuario (GUI). Se basa en la biblioteca Tk y proporciona una forma rápida y sencilla de construir ventanas, botones, cuadros de texto, menús, etc.

## 📋 Requerimientos Funcionales de Tkinter

- Los requerimientos funcionales de una biblioteca como Tkinter pueden definirse en términos de capacidades que ofrece al desarrollador para implementar interfaces gráficas. Aquí te dejo una lista estructurada:

### 1. Creación de Ventanas

- Permite crear ventanas principales (Tk()) y ventanas secundarias (Toplevel()).

- Personalización de título, tamaño, posición, íconos y comportamiento (resizable, fullscreen, etc.).

### 2. Gestión de Widgets

- Permite crear y gestionar widgets (elementos gráficos), incluyendo:

- Label (etiquetas)

- Button (botones)

- Entry (campos de texto)

- Text (áreas de texto)

- Checkbutton (casillas)

 - Radiobutton (botones de opción)

- Listbox (listas)

- Canvas (zona de dibujo)

- Frame (contenedores)

- Menu (menús desplegables)

- Scale, Spinbox, Scrollbar, etc.

### 3. Manejo de Eventos

- Permite asociar funciones a eventos como:

-C lic de ratón (<Button-1>, etc.)

- Teclado (<Key>)
 
- Movimiento del ratón, etc.

- Soporte para command= en botones y otros widgets interactivos.

### +4. Gestión de Diseño (Layout)

- Soporte para tres gestores de geometría:

.pack()
 
.grid()

.place()

- Permite organizar widgets de forma jerárquica y adaptable.

### 5. Soporte para Archivos

- Diálogos para abrir/guardar archivos usando tkinter.filedialog.

- Diálogos de mensaje (messagebox): información, advertencias, errores.

### 6. Dibujo y Gráficos

- Permite dibujo personalizado con el widget Canvas:

- Líneas, óvalos, rectángulos, texto, imágenes.

### 7. Internacionalización

- Soporte básico para diferentes idiomas mediante archivos externos o lógica personalizada.

### 8. Temas y Estilos (ttk)

- Biblioteca ttk (Themed Tkinter Widgets) para widgets con estilos modernos.

- Soporte para temas personalizados y estilos por widget.

### 9. Compatibilidad Multiplataforma

- Funciona en Windows, macOS y Linux sin cambios en el código base.

### 10. Actualización Dinámica

- Permite actualizar la GUI en tiempo real (con .after(), .update()).

- Ejemplo de Aplicación y Requerimientos Funcionales Básicos

- Si estás escribiendo los requerimientos funcionales de un sistema hecho con Tkinter, podrías hacerlo así:

## 🎯 Ejemplo: Aplicación de Agenda Personal (Hecha con Tkinter)

- Requerimientos funcionales:

- El sistema debe permitir al usuario agregar un contacto con nombre, teléfono y correo electrónico.

- El sistema debe permitir visualizar los contactos en una lista.

- El sistema debe permitir eliminar contactos seleccionados.

- El sistema debe mostrar mensajes de confirmación al guardar o eliminar.

- El sistema debe tener una ventana principal con botones: "Agregar", "Eliminar", "Salir".
