# Influent Package Maker Wiki

## Introducción a Influent Package Maker

**Influent Package Maker** es un entorno de desarrollo integrado (IDE) profesional diseñado para simplificar la creación, empaquetado y distribución de aplicaciones Python. Se distingue por su interfaz moderna, inspirada en Windows 11, y su capacidad para generar paquetes Fluthin (`.iflapp`) multiplataforma. Esta herramienta está pensada para desarrolladores que buscan una solución todo-en-uno para el ciclo de vida completo de sus aplicaciones, desde la codificación hasta la distribución.

## Características Principales

Influent Package Maker ofrece un conjunto robusto de características que facilitan el desarrollo y la gestión de proyectos Python:

*   **Interfaz Moderna Windows 11**: Disfruta de una experiencia de usuario intuitiva con una barra de título personalizada, efectos visuales avanzados (acrílico, mica, blur) y un tema oscuro consistente que sigue las directrices de diseño modernas.
*   **Sistema de Compilación Avanzado**: Automatiza la detección de scripts candidatos, la extracción de clases, la gestión de dependencias y la minificación del código. Incluye integración con `.gitignore` para excluir archivos innecesarios y una limpieza automática de artefactos post-compilación para mantener tu proyecto ordenado.
*   **Métodos de Blindado**: Protege tu código con opciones de empaquetado como **Simple Blind** (empaqueta todo en un `.iflappb`) y **Super Blind** (separa clases por script y aplica encriptación avanzada), ofreciendo diferentes niveles de seguridad.
*   **Multi-Plataforma**: Genera ejecutables para **Windows** (`.exe` con PyInstaller), **Android** (`.apk` vía Buildozer) y **Linux** (AppImage y paquetes nativos con renderizado de iconos mejorado).
*   **Gestión de Proyectos**: Visualiza y gestiona todos tus proyectos locales e instalados desde una interfaz unificada, permitiendo la instalación y desinstalación con un solo clic.
*   **Ejecución de Scripts**: Ejecuta scripts Python directamente desde la interfaz.
*   **SHA Protección SHA256**: Cada proyecto incluye protección mediante hash SHA256 para garantizar la integridad.
*   **Accesos Directos**: Crea accesos directos en Windows automáticamente.

## Novedades en v3.2.7-26.05-20.13

La versión `v3.2.7-26.05-20.13` introduce mejoras significativas en la experiencia de desarrollo y optimizaciones clave:

*   **Más Editores Soportados**: El diálogo "Abrir con" ahora detecta y permite abrir proyectos con una gama más amplia de editores de código, incluyendo **Zed**, **Fleet**, **Emacs**, **Geany**, **Kate** y **Gedit**.
*   **Renderizado de Iconos en Linux**: Mejorada la detección y el renderizado de iconos para editores en entornos Linux, asegurando una visualización correcta.
*   **Exclusión de Archivos con .gitignore**: El proceso de compilación ahora respeta el archivo `.gitignore`, excluyendo automáticamente archivos y directorios como `.git`, `.github`, `.vscode`.
*   **Limpieza Automática de Artefactos de Compilación**: Los directorios `build/`, `dist/` y los archivos `.spec` generados por PyInstaller se eliminan automáticamente después de cada compilación, tanto en la GUI como en la CLI (`compile` y `--buildthis`).
*   **Correcciones y Optimizaciones**: Solucionados errores como `TypeError` en `EditorInfo`, el bug de fondos blancos al maximizar la ventana y gradientes radiales innecesarios en iconos de editores.
