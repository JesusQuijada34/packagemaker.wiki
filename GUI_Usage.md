# Uso de la Interfaz Gráfica (GUI)

Influent Package Maker ofrece una interfaz gráfica de usuario (GUI) intuitiva y moderna, diseñada para facilitar la creación, gestión y compilación de proyectos Python. La GUI se organiza en varias pestañas principales, cada una dedicada a una funcionalidad específica.

## Pestañas Principales de la GUI

### 1. Crear Proyecto

Esta pestaña permite iniciar un nuevo proyecto desde cero. Deberá proporcionar la siguiente información:

*   **Nombre de la Empresa**: El nombre de la organización o desarrollador principal.
*   **Nombre Interno (Sin espacios)**: Un identificador único para el proyecto, sin espacios ni caracteres especiales.
*   **Nombre Visual del Producto**: El nombre que se mostrará al usuario final.
*   **Versión Inicial**: La versión inicial de su aplicación (ej. `1.0`).
*   **Autor (GitHub Username)**: Su nombre de usuario de GitHub. Esto es crucial para la verificación y futuras actualizaciones.
*   **Icono del Proyecto**: La ruta a un archivo `.ico` local o una URL de imagen para el icono de su aplicación.
*   **Plataforma Objetivo**: Seleccione la plataforma para la cual está creando el proyecto: `Windows`, `Linux` o `Multiplataforma`.

Una vez completados los campos, haga clic en el botón "Crear Proyecto" para generar la estructura inicial de su aplicación.

### 2. Construir Paquete

La pestaña "Construir Paquete" es donde se configuran y ejecutan los procesos de compilación y empaquetado de su proyecto. Aquí puede definir cómo se generará su `.iflapp`.

*   **Fabricante**: Nombre del fabricante de la aplicación.
*   **Nombre Interno**: El nombre interno del proyecto.
*   **Versión**: La versión actual del proyecto.
*   **Entorno de Compilación**: La plataforma objetivo para la compilación (ej. `Windows`, `Linux`).
*   **Modo**: Seleccione entre `Portable (All-in-one)` para un único ejecutable o `Lite (Single File)` para una versión más ligera.
*   **Carpeta Externa (Opcional)**: Permite especificar una carpeta externa para incluir recursos adicionales en el paquete.

Finalmente, haga clic en "Construir paquete .iflapp" para iniciar el proceso de compilación.

### 3. Gestor de Proyectos

Esta sección proporciona una visión general y herramientas de gestión para sus proyectos. Se divide en dos paneles:

*   **Proyectos Locales**: Muestra una lista de todos los proyectos de Influent Package Maker detectados en su sistema. Desde aquí puede acceder rápidamente a ellos.
*   **Apps Instaladas**: Lista las aplicaciones que han sido instaladas a través de Packagemaker. Permite refrescar las listas, instalar nuevos paquetes o desinstalar aplicaciones existentes.

### 4. Acerca de

La pestaña "Acerca de" proporciona información general sobre Influent Package Maker, incluyendo la versión actual, características principales, información técnica y detalles de licencia. Es un buen lugar para revisar las capacidades de la herramienta y los créditos de desarrollo.

---

### Referencias

[1] [README.md del repositorio Packagemaker](https://github.com/JesusQuijada34/packagemaker/blob/main/README.md)
[2] [FAQ.md del repositorio Packagemaker](https://github.com/JesusQuijada34/packagemaker/blob/main/FAQ.md)
