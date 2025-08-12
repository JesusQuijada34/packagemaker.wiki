# Wiki: Influent Package Maker (IPM) - Documentación Completa

![Banner IPM](assets/screenshots/gui-1.png)

## 📖 Tabla de Contenidos
1. [Introducción](#-introducción)
2. [Características Principales](#-características-principales)
3. [Requisitos del Sistema](#-requisitos-del-sistema)
4. [Instalación](#-instalación)
5. [Guía de Uso](#-guía-de-uso)
6. [Estructura de Paquetes](#-estructura-de-paquetes)
7. [Solución de Problemas](#-solución-de-problemas)
8. [FAQ](#-preguntas-frecuentes)
9. [Soporte](#-soporte)
10. [Roadmap](#-roadmap)
11. [Contribuir](#-contribuir)

---

## 🌟 Introducción

**Influent Package Maker (IPM)** es un sistema modular de gestión y empaquetado de aplicaciones creado por **Jesús Quijada (@JesusQuijada34)**. Diseñado para simplificar el desarrollo de software distribuible, especialmente en entornos Linux como Zorin OS, IPM combina:

- 🎨 **Enfoque estético** en interfaces
- 🧩 **Modularidad** extrema
- 🔒 **Protección** con hash SHA256
- 💻 **Compatibilidad multiplataforma** (Linux/Windows)

> 📌 **Filosofía**: "Organización creativa y técnica para desarrolladores autónomos"

---

## ✨ Características Principales

### 🔧 Funcionalidades Clave
| Función | Descripción |
|---------|-------------|
| **Interfaz Dual** | GUI (PyQt5) + Terminal interactiva con colores ANSI |
| **Formatos** | `.iflapp` (normal) y `.iflappb` (bundle) |
| **Gestión Completa** | Crear, construir, instalar/desinstalar paquetes |
| **Metadatos Automáticos** | Genera `details.xml` con versión, fabricante y hash |
| **Protección** | Firma SHA256 contra modificaciones no autorizadas |

### 🖼️ Visuales
![Interfaz GUI](assets/screenshots/gui-1.png)  
*Interfaz principal para creación de proyectos*

---

## 💻 Requisitos del Sistema

### 📋 Requisitos Mínimos
- **SO**: Linux (Ubuntu/Debian/Zorin) o Windows 10+
- **Python**: 3.10 o superior
- **RAM**: 2GB (4GB recomendado)
- **Espacio**: 200MB libres

### 📦 Dependencias
```bash
# Instalar dependencias básicas
pip install -r ./lib/requirements.txt
```

---

## 📥 Instalación

### Método 1: Desde GitHub
```bash
git clone https://github.com/jesusquijada34/packagemaker.git
cd packagemaker
python3 packagemaker.py  # Ejecutar interfaz gráfica
```

### Método 2: Instalador Automático (Linux)
```bash
wget https://github.com/jesusquijada34/packagemaker/raw/main/autorun
chmod +x ./autorun
./autorun
```

---

## 🛠️ Guía de Uso

### 1. Crear un Nuevo Proyecto
**En GUI**:
1. Seleccionar "Crear Proyecto"
2. Rellenar:
   - Fabricante (ej: `influent`)
   - Nombre interno (ej: `camera`)
   - Versión (ej: `1`, lo demás se completa dependiendo del entorno gráfico)
   - Tener en cuenta lo siguiente:
     - Danenone (hecho en linux)
     - Knosthalij (hecho en Windows)

**En Terminal**:
```bash
# Seleccionar opción 1 (MAKE NEW PROJECT)
$ python3 packagemaker-term.py
```

### 2. Construir Paquete
![Construcción](assets/screenshots/gui-2.png)
- Elige entre `.iflapp` o `.iflappb`
- Genera automáticamente:
  - `details.xml` con metadatos
  - `LICENSE` (GPL por defecto)
  - Estructura de carpetas estándar

### 3. Instalar/Desinstalar
- Utiliza el Flatr Handler para asociar los paquetes al registro e instalarlos como una app (requiere python)
- o (alternativa si no usas windows)
- Utiliza la tienda, allí se gestiona mejor el Instalar o Desinstalar

---

## 📦 Estructura de Paquetes

Cada paquete sigue esta estructura:
```
influent.[appname].[version]-[date]-danenone/
├── app/
│   ├── app-icon.ico
│   ├── .app-container
├── assets/
│   ├── .assets-container
├── config/
│   ├── .config-container
├── docs/
│   ├── .docs-container
├── lib/
│   ├── .lib-container
│   ├── requirements.txt
├── source/
│   ├── .source-container
├── details.xml  # Metadatos con hash SHA256
├── LICENSE
├── .storedetail # hash inicial de la tienda
└── [appname].py  # Script principal
```

Ejemplo de `details.xml`:
```xml
<app>
  <publisher>influent</publisher>
  <app>camera</app>
  <name>Influent Camera</name>
  <version>v1-25.08-14.05-danenone</version>
  <with>linux</with>
  <danenone>25.08-14.06</danenone>
  <correlationid>b8539a2301cc1d392ba692b914b6417decb240b9ae167c7a4fa392ad4faae68e</correlationid>
  <rate>Todas las edades</rate>
</app>
```

---

## 🚨 Solución de Problemas

### Problema 1: Error al instalar PyQt5
```bash
# Solución para Linux:
sudo apt-get install python3-pyqt5
```
```
REM Solución para Windows:
pip install PyQt5 --pre
```

### Problema 2: Hash SHA256 no coincide
1. Verifica que `details.xml` y `.storedetail` coincidan
2. Reconstruye el paquete ejecutando la app en modo interfaz si tu sistema es compatible con QT5, de lo contrario ejecutalo en modo terminal.
3. Vuelve a comparar el hash y si es igual, el paquete es seguro en la nube y en cualquier dispositivo, sino, se trata de un spyware

### Problema 3: La GUI no se abre
Ejecuta en modo debug:
```bash
python packagemaker-term.py --debug
```
Los resultados envialos a mi (cuenta de Telegram)[t.me/JesusQuijada34]

---

## ❓ Preguntas Frecuentes

**Q: ¿Cómo actualizo IPM?**  
Desde la tienda, allí se comparan las versiones y se descargan con tu consentimiento

**Q: ¿Puedo usar IPM para paquetes comerciales?**  
✅ Sí, pero debes incluir la licencia GPL.

**Q: ¿Dónde se instalan los paquetes?**  
- Linux: `~/Documentos/Flatr Apps/`
- Windows: `<perfil>\My Documents\Flatr Apps`

---

## 📞 Soporte

¿Necesitas ayuda? Contáctame en:
- **Telegram**: [@JesusQuijada34](https://t.me/JesusQuijada34)
- **GitHub Issues**: [Reportar problema](https://github.com/jesusquijada34/packagemaker/issues)

---

## 🚀 Roadmap

### Próximas Funcionalidades
- 🔄 **Integración con Flatr Store** (Tienda de apps)
- 📱 **Soporte para Android** (Terminal mode)
- 🤖 **Asistente por voz** con Gabo AI

---

## 🤝 Contribuir

1. Haz fork del repositorio
2. Crea una rama (`git checkout -b feature/nueva-funcion`)
3. Haz commit de tus cambios (`git commit -m 'Añade X función'`)
4. Haz push a la rama (`git push origin feature/nueva-funcion`)
5. Abre un Pull Request

📌 **Guía completa**: [CONTRIBUTING.md](https://github.com/jesusquijada34/packagemaker/blob/main/CONTRIBUTING.md)

---

📜 **Licencia**: GPL-3.0  
💻 **Repositorio**: [github.com/jesusquijada34/packagemaker](https://github.com/jesusquijada34/packagemaker)  
🌐 **Sitio Web**: [jesusquijada34.github.io](https://jesusquijada34.github.io/)  

*"Organiza, construye y distribuye con estilo"* - Jesús Quijada
