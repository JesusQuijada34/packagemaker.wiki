# Uso de la Línea de Comandos (CLI) de Influent Package Maker

Influent Package Maker ofrece una robusta interfaz de línea de comandos (CLI) que permite automatizar y gestionar proyectos sin necesidad de la interfaz gráfica. Esto es especialmente útil para scripts, integración continua (CI) o entornos headless. A continuación, se detallan los comandos y argumentos disponibles.

## Comandos Principales

### `create` - Crear un Nuevo Proyecto

Este comando permite inicializar un nuevo proyecto de Packagemaker con una estructura predefinida. Es ideal para la automatización de la creación de proyectos.

**Uso:**

```bash
python packagemaker.py create --name "Mi App" --shortname "mi-app" --author "GitHub" --publisher "Tesla-Inc" --version "1.0" --platform win
```

**Argumentos:**

| Argumento      | Descripción                                                                 | Requerido | Valor por Defecto | Ejemplos                                |
|----------------|-----------------------------------------------------------------------------|-----------|-------------------|-----------------------------------------|
| `--name`       | Nombre completo del proyecto (ej: "Mi App").                                | Sí        | N/A               | `"Mi App"`                              |
| `--shortname`  | Nombre corto del proyecto (ej: "mi-app"). Se usa para directorios y archivos. | Sí        | N/A               | `"mi-app"`                              |
| `--author`     | Autor del proyecto.                                                         | No        | `Unknown`         | `"GitHub"`, `"JesusQuijada34"`          |
| `--publisher`  | Editor o empresa del proyecto.                                              | No        | N/A               | `"Tesla-Inc"`                           |
| `--version`    | Versión inicial del proyecto.                                               | No        | `1.0.0`           | `"1.0"`, `"2.0.1-beta"`                 |
| `--platform`   | Plataforma objetivo.                                                        | No        | `win`             | `win`, `linux`, `all`                   |
| `--description`| Descripción para el archivo `details.xml`.                                  | No        | `Proyecto creado con Influent Package Maker` | `"Mi primera app"`                      |
| `--headless`   | Crear el proyecto sin abrir la interfaz de usuario (GUI).                   | No        | `False`           |                                         |

### `compile` - Compilar un Proyecto Existente

Utilice este comando para compilar un proyecto de Packagemaker previamente creado. Permite especificar opciones de optimización y scripts a compilar.

**Uso:**

```bash
python packagemaker.py compile --name "Mi App" --shortname "mi-app" --author "GitHub" --publisher "Tesla-Inc" --version "1.0" --optimize
```

**Argumentos:**

| Argumento      | Descripción                                                                 | Requerido | Valor por Defecto | Ejemplos                                |
|----------------|-----------------------------------------------------------------------------|-----------|-------------------|-----------------------------------------|
| `--name`       | Nombre completo del proyecto.                                               | Sí        | N/A               | `"Mi App"`                              |
| `--shortname`  | Nombre corto del proyecto.                                                  | Sí        | N/A               | `"mi-app"`                              |
| `--author`     | Autor del proyecto.                                                         | No        | `Unknown`         | `"GitHub"`                              |
| `--publisher`  | Editor o empresa del proyecto.                                              | No        | N/A               | `"Tesla-Inc"`                           |
| `--version`    | Versión del proyecto a compilar.                                            | No        | `1.0.0`           | `"1.0"`                                 |
| `--optimize`   | Optimizar los binarios después de la compilación.                           | No        | `False`           |                                         |
| `--scripts`    | Lista de scripts a compilar manualmente, separados por comas.               | No        | N/A               | `"main.py,utils.py"`                    |

### `moonfix` / `repair` - Reparar un Proyecto con MoonFix

Este comando se utiliza para reparar proyectos, aplicando la lógica de MoonFix. Es útil para corregir posibles inconsistencias o errores en la estructura del proyecto.

**Uso:**

```bash
python packagemaker.py moonfix --name "Mi App" --shortname "mi-app" --author "GitHub" --publisher "Tesla-Inc" --version "1.0"
```

**Argumentos:**

| Argumento      | Descripción                                                                 | Requerido | Valor por Defecto | Ejemplos                                |
|----------------|-----------------------------------------------------------------------------|-----------|-------------------|-----------------------------------------|
| `--name`       | Nombre completo del proyecto.                                               | Sí        | N/A               | `"Mi App"`                              |
| `--shortname`  | Nombre corto del proyecto.                                                  | Sí        | N/A               | `"mi-app"`                              |
| `--author`     | Autor del proyecto.                                                         | No        | `Unknown`         | `"GitHub"`                              |
| `--publisher`  | Editor o empresa del proyecto.                                              | No        | N/A               | `"Tesla-Inc"`                           |
| `--version`    | Versión del proyecto.                                                       | No        | `1.0.0`           | `"1.0"`                                 |

## Opciones de Modo Globales

Estas opciones pueden ser utilizadas con cualquier comando principal o de forma independiente.

### `--compact`

Ejecuta Packagemaker en un modo compacto, optimizado para invocaciones desde scripts de shell o entornos con recursos limitados.

**Uso:**

```bash
python packagemaker.py --compact compile --name "Mi App" --shortname "mi-app"
```

### `--shell-mode`

Ejecuta Packagemaker en un modo de shell integrado, lo que puede ofrecer una experiencia de línea de comandos más interactiva o específica para ciertas operaciones.

**Uso:**

```bash
python packagemaker.py --shell-mode
```

### `--headless`

Fuerza la ejecución de Packagemaker en modo headless (sin GUI). Esto es útil para servidores, CI/CD o cuando la interfaz gráfica no es necesaria o no está disponible.

**Uso:**

```bash
python packagemaker.py --headless create --name "Mi App" --shortname "mi-app"
```

### `--tui`

Inicia la interfaz de texto (TUI) en la terminal. Proporciona una interfaz interactiva basada en texto para entornos donde la GUI no es viable.

**Uso:**

```bash
python packagemaker.py --tui
```

## Opciones de Información

### `--app-version`

Muestra la versión actual de la aplicación Influent Package Maker.

**Uso:**

```bash
python packagemaker.py --app-version
```

### `--version-update`

Actualiza la versión de la aplicación utilizando la lógica interna del actualizador.

**Uso:**

```bash
python packagemaker.py --version-update
```

## Integración con Shell

### `--shellpatch`

Gestiona la integración de Packagemaker con el shell del sistema, permitiendo instalar, desinstalar o crear accesos directos.

**Acciones:**

*   `install`: Instala la integración de Packagemaker con el shell.
*   `remove`: Desinstala la integración del shell.
*   `shortcuts`: Crea accesos directos específicos para Packagemaker.

**Uso:**

```bash
python packagemaker.py --shellpatch install
python packagemaker.py --shellpatch remove
python packagemaker.py --shellpatch shortcuts
```

## Compilación Directa

### `--buildthis`

Compila el proyecto ubicado en la carpeta actual o en la ruta especificada. Este comando es una forma rápida de iniciar una compilación sin configurar un proyecto explícitamente a través de los comandos `create` o `compile`.

**Uso:**

```bash
# Compilar el proyecto en el directorio actual
python packagemaker.py --buildthis

# Compilar el proyecto en una ruta específica
python packagemaker.py --buildthis /ruta/a/mi/proyecto
```

**Argumentos:**

| Argumento      | Descripción                                                                 | Requerido | Valor por Defecto | Ejemplos                                |
|----------------|-----------------------------------------------------------------------------|-----------|-------------------|-----------------------------------------|
| `PATH`         | Ruta al directorio del proyecto a compilar. Si se omite, usa el directorio actual. | No        | `.` (directorio actual) | `/ruta/a/mi/proyecto`                   |

---

### Referencias

[1] [cliHandler.py del repositorio Packagemaker](https://github.com/JesusQuijada34/packagemaker/blob/main/lib/cliHandler.py)
