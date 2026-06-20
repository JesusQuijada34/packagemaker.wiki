# Preguntas Frecuentes (FAQ) de Influent Package Maker

Esta sección aborda las preguntas más comunes sobre Influent Package Maker, desde la instalación hasta la compilación y solución de problemas.

## 🚀 Instalación y Compatibilidad

### ¿Cuáles son los requisitos mínimos para ejecutar Packagemaker?

Necesitará **Python 3.8+**, **PyQt6 6.5+** y al menos **4GB de RAM** (8GB recomendados para proyectos grandes). El sistema operativo principal soportado es **Windows 10/11**, con soporte parcial para Linux y macOS.

### ¿Packagemaker funciona en Linux o macOS?

Sí, Packagemaker puede ejecutarse en Linux y macOS, pero con **funcionalidad limitada**. La interfaz gráfica puede no renderizar todos los efectos visuales de la misma manera que en Windows, y la compilación a ejecutables `.exe` solo es posible en Windows. Para un desarrollo multiplataforma completo, se recomienda usar una máquina virtual con Windows.

### ¿Cómo instalo las dependencias de PyQt6 en Linux?

En sistemas basados en Debian/Ubuntu, es posible que necesite instalar paquetes como `python3-pyqt6` y sus dependencias a través de su gestor de paquetes, además de las instalaciones de `pip`.

## 📦 Compilación y Empaquetado

### ¿Qué es un "script candidato"?

Un script candidato es un archivo Python que Packagemaker identifica como un posible punto de entrada principal para su aplicación. Para ser detectado, el script debe contener el bloque estándar de Python:

```python
if __name__ == '__main__':
    main()
```

### ¿Cómo funciona la "extracción de clases"?

Packagemaker analiza el Árbol de Sintaxis Abstracta (AST) de su código. Si detecta clases definidas en el nivel superior de un script, las mueve a archivos separados dentro de la estructura `lib/_class/ScriptName/`. Luego, actualiza el script original para importar estas clases desde su nueva ubicación y genera un archivo `lib/__init__.py` con los imports consolidados.

### ¿Cuál es la diferencia entre "Simple Blind" y "Super Blind"?

Estos son métodos de blindado para proteger su código:

| Característica    | Simple Blind                               | Super Blind                                     |
|-------------------|--------------------------------------------|-------------------------------------------------|
| **Estructura**    | Un único archivo `.iflappb`                | Múltiples carpetas organizadas                  |
| **Seguridad**     | Estándar (dificulta la descompilación)     | Alta (clases separadas + encriptación avanzada) |
| **Descompilación**| Difícil                                    | Muy difícil                                     |
| **Compatibilidad**| Universal (más fácil de distribuir)        | Requiere un instalador especial                 |
| **Uso Recomendado**| Aplicaciones simples, prototipos           | Aplicaciones empresariales, proyectos críticos  |

### ¿Por qué mi paquete compilado no se ejecuta o falla?

Verifique los siguientes puntos:

1.  **Clases Extraídas**: Asegúrese de que la carpeta `lib/_class/` exista y contenga los archivos de clase esperados.
2.  **Imports**: Confirme que `lib/__init__.py` se generó correctamente y contiene los imports necesarios.
3.  **Dependencias**: Todas las librerías utilizadas deben estar listadas en `requirements.txt` y correctamente instaladas.
4.  **Script Principal**: El punto de entrada de su aplicación debe estar correctamente definido en el archivo `manifest.yaml` del proyecto.
5.  **Errores de Consola**: Ejecute su aplicación desde la terminal para ver si hay mensajes de error que puedan indicar la causa del fallo.

## 🛠️ Solución de Problemas Comunes

### "No se detectan scripts candidatos"

**Causa**: Sus scripts principales no tienen el bloque `if __name__ == '__main__':` al final.
**Solución**: Agregue este bloque a su script principal para que Packagemaker pueda identificarlo como un punto de entrada.

### "Error: 'lib' no encontrado al ejecutar"

**Causa**: La estructura de carpetas generada durante la extracción de clases podría haberse corrompido o no se generó correctamente.
**Solución**: Verifique la existencia de `lib/_class/` y el contenido de `lib/__init__.py`. Intente recompilar el proyecto desde cero utilizando la opción de limpieza y reconstrucción si está disponible en la GUI, o eliminando manualmente los directorios `build/`, `dist/` y los archivos `.spec` antes de recompilar.

### "La compilación se congela o tarda demasiado"

**Causa**: Proyectos muy grandes, dependencias circulares o un gran número de archivos a procesar.
**Solución**: Considere dividir su proyecto en módulos más pequeños, eliminar dependencias circulares y optimizar sus assets. Para proyectos grandes, la compilación puede llevar tiempo; asegúrese de que su sistema tenga suficientes recursos.

### "Errores de importación después de compilar"

**Causa**: Problemas con imports relativos o rutas incorrectas después de la extracción de clases.
**Solución**: Utilice imports absolutos (ej. `from lib.mi_modulo import X`) y evite el uso de imports con `*` en las clases que serán extraídas por Packagemaker.

## 💡 Mejores Prácticas

### Estructura de Proyecto Recomendada

Para optimizar el uso de Packagemaker, se sugiere la siguiente estructura de proyecto:

```
mi-proyecto/
├── app/
│   ├── __init__.py
│   └── main.py           # Script candidato principal
├── lib/                  # Código de soporte (módulos, utilidades, etc.)
│   └── utils.py
├── assets/
│   └── icon.ico          # Iconos, imágenes, etc.
├── requirements.txt      # Dependencias del proyecto
└── manifest.yaml         # Archivo de configuración del proyecto (generado por Packagemaker)
```

### Optimización de la Compilación

*   **Excluir Archivos Innecesarios**: Utilice un archivo `.gitignore` (o `.pmignore` si es soportado) para especificar archivos y directorios que no deben incluirse en el paquete final.
*   **Minificar Assets**: Comprima imágenes y otros recursos antes de la compilación para reducir el tamaño del paquete.
*   **Modo Simple Blind**: Para aplicaciones más pequeñas y menos críticas, el modo Simple Blind es más rápido y suficiente.
*   **Caché de Análisis**: Si la herramienta lo permite, habilite la caché de análisis para acelerar las recompilaciones incrementales.

---

### Referencias

[1] [README.md del repositorio Packagemaker](https://github.com/JesusQuijada34/packagemaker/blob/main/README.md)
[2] [cliHandler.py del repositorio Packagemaker](https://github.com/JesusQuijada34/packagemaker/blob/main/lib/cliHandler.py)
