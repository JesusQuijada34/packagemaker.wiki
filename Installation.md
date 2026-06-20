# Instalación de Influent Package Maker

Para comenzar a utilizar Influent Package Maker, es fundamental asegurarse de que su entorno cumpla con los requisitos mínimos y seguir los pasos de instalación adecuados. Esta guía le proporcionará las instrucciones necesarias para configurar la herramienta en su sistema.

## Requisitos del Sistema

Antes de proceder con la instalación, verifique que su sistema cumpla con los siguientes requisitos:

*   **Python**: Versión 3.8 o superior. Puede descargar la última versión desde el sitio web oficial de Python.
*   **PyQt6**: Versión 6.5 o superior. Este framework es esencial para la interfaz gráfica de usuario de Packagemaker.
*   **Memoria RAM**: Se recomiendan 8 GB de RAM para un rendimiento óptimo, especialmente al trabajar con proyectos de gran tamaño. El mínimo aceptable es de 4 GB.
*   **Sistema Operativo**: Packagemaker está optimizado para **Windows 10/11**. Aunque las funciones básicas pueden operar en **Linux** y **macOS**, es importante tener en cuenta que la funcionalidad puede ser limitada en estas plataformas. Por ejemplo, la compilación a archivos `.exe` no está disponible en sistemas que no sean Windows, y algunos efectos visuales pueden no renderizarse de la misma manera. Para un desarrollo multiplataforma completo, se sugiere el uso de una máquina virtual con Windows.

## Pasos de Instalación Rápida

Siga estos pasos para una instalación rápida de Influent Package Maker:

1.  **Clonar el Repositorio**: Abra una terminal o línea de comandos y clone el repositorio de GitHub utilizando el siguiente comando:

    ```bash
    git clone https://github.com/JesusQuijada34/packagemaker.git
    ```

2.  **Navegar al Directorio del Proyecto**: Una vez clonado, acceda al directorio del proyecto:

    ```bash
    cd packagemaker
    ```

3.  **Instalar Dependencias**: Instale todas las dependencias necesarias utilizando `pip`. Es recomendable hacerlo dentro de un entorno virtual para evitar conflictos con otras instalaciones de Python:

    ```bash
    pip install -r requirements.txt
    ```

    *Nota: Si encuentra problemas con `PyQt6`, asegúrese de tener las librerías de desarrollo de Qt6 instaladas en su sistema operativo. En sistemas basados en Debian/Ubuntu, puede que necesite instalar paquetes como `python3-pyqt6` y sus dependencias.* [1]

4.  **Ejecutar el IDE**: Finalmente, inicie la aplicación ejecutando el script principal:

    ```bash
    python packagemaker.py
    ```

    Esto abrirá la interfaz gráfica de Influent Package Maker, lista para ser utilizada.

## Solución de Problemas Comunes durante la Instalación

*   **`ModuleNotFoundError: No module named 'PyQt6'`**: Asegúrese de haber ejecutado `pip install -r requirements.txt` y de que la instalación de PyQt6 se haya completado sin errores. Verifique también que está utilizando la versión de Python correcta.
*   **Problemas de Renderizado en Linux/macOS**: Como se mencionó, Packagemaker está optimizado para Windows. Si experimenta problemas visuales en otros sistemas operativos, considere usar una máquina virtual Windows o acepte las limitaciones visuales en estas plataformas.

---

### Referencias

[1] [PyQt6 Installation Guide](https://pypi.org/project/PyQt6/)
