# Guía de Desarrollo para Influent Package Maker

Esta sección está dirigida a desarrolladores que deseen contribuir al proyecto Influent Package Maker o comprender su arquitectura interna.

## Arquitectura General

Influent Package Maker está construido utilizando **Python 3** y **PyQt6** para la interfaz gráfica. La arquitectura se centra en la modularidad y la extensibilidad, permitiendo la integración de nuevas funcionalidades y el soporte para diferentes plataformas.

### Componentes Principales

*   **`packagemaker.py`**: El punto de entrada principal de la aplicación. Maneja la inicialización de la GUI, el análisis de argumentos de línea de comandos y la orquestación general.
*   **`lib/cliHandler.py`**: Gestiona la interfaz de línea de comandos (CLI), definiendo los comandos, argumentos y opciones disponibles.
*   **`lib/openWithDialog.py`**: Implementa el diálogo "Abrir con", permitiendo a los usuarios seleccionar editores de código externos para abrir sus proyectos.
*   **`updater.py`**: Maneja la lógica de actualización de la aplicación.
*   **`pmCodeEditor.py`**: Un editor de código integrado básico.

## Integración con Leviathan-UI

Packagemaker utiliza **Leviathan-UI** como base para su interfaz gráfica, proporcionando un diseño moderno y consistente. Los componentes clave incluyen:

*   **`CustomTitleBar`**: Una barra de título personalizada que reemplaza la barra de título estándar del sistema operativo, permitiendo una mayor integración visual.
*   **`WipeWindow`**: Proporciona efectos visuales consistentes, como transiciones y animaciones.
*   **`LeviathanProgressBar`**: Indicadores de progreso estilizados.
*   **`InmersiveSplash`**: Pantallas de carga inmersivas al iniciar la aplicación.

## Flujo de Compilación Interno

El proceso de compilación en Packagemaker es complejo y consta de varias etapas:

1.  **Análisis**: El sistema lee los scripts candidatos y detecta las clases definidas en el nivel superior.
2.  **Exclusión de Archivos**: Se aplican los patrones definidos en el archivo `.gitignore` del proyecto para excluir archivos y directorios no deseados del proceso de empaquetado.
3.  **Extracción**: Las clases detectadas se mueven a archivos separados dentro del directorio `lib/_class/ScriptName/`.
4.  **Modificación**: Los scripts originales se actualizan para importar las clases desde su nueva ubicación.
5.  **Generación**: Se crea un archivo `lib/__init__.py` que consolida los imports de las clases extraídas.
6.  **Minificación**: El código se minifica para reducir su tamaño.
7.  **Empaquetado**: Se genera el paquete final, ya sea un `.iflappb` (Simple Blind) o una estructura de directorios separada (Super Blind).
8.  **Firma**: Opcionalmente, el paquete puede ser firmado digitalmente.
9.  **Limpieza**: Se eliminan automáticamente los artefactos de compilación temporales, como los directorios `build/`, `dist/` y los archivos `.spec` generados por PyInstaller.

## Contribución

Si desea contribuir a Influent Package Maker, siga estos pasos:

1.  **Haga un Fork del Repositorio**: Cree una copia del repositorio en su propia cuenta de GitHub.
2.  **Cree una Rama (Branch)**: Cree una nueva rama para su característica o corrección de errores (ej. `git checkout -b feature/nueva-funcionalidad`).
3.  **Realice sus Cambios**: Implemente sus cambios, asegurándose de seguir las convenciones de codificación del proyecto.
4.  **Pruebe sus Cambios**: Verifique que sus cambios funcionen correctamente y no introduzcan nuevos errores.
5.  **Envíe un Pull Request**: Envíe un Pull Request a la rama principal del repositorio original, describiendo detalladamente sus cambios.

---

### Referencias

[1] [README.md del repositorio Packagemaker](https://github.com/JesusQuijada34/packagemaker/blob/main/README.md)
[2] [cliHandler.py del repositorio Packagemaker](https://github.com/JesusQuijada34/packagemaker/blob/main/lib/cliHandler.py)
