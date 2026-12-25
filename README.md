<h1 align="center">ExplorerPatcher · CroketWorld</h1>

<p align="center"><b><a href="#es">Español</a> · <a href="#en">English</a></b></p>

---

<a id="es"></a>

## Español

Esta es una versión modificada de [ExplorerPatcher](https://github.com/valinet/ExplorerPatcher), el programa de Valentin Radu (valinet) y sus colaboradores para personalizar la barra de tareas, el menú Inicio y el Explorador de Windows.

CroketWorld añade un botón configurable al Explorador de archivos.

> **Experimental.** No hay instalador de esta versión. Si solo quieres usar ExplorerPatcher, descarga el [original](https://github.com/valinet/ExplorerPatcher/releases/latest), que no incluye este botón.

[Qué añade](#es-boton) · [Compilar](#es-compilar) · [Estado y límites](#es-estado) · [Créditos y licencia](#es-licencia)

<a id="es-boton"></a>

### Qué añade

El botón, llamado Magic Explorer Button, abre el programa que elijas y puede pasarle la carpeta que estás viendo.

- **Clic:** abre el programa.
- **Clic derecho o Mayús + clic:** vuelve a leer la configuración.
- **Ctrl + clic:** abre las instrucciones.

Se configura en el registro de Windows, en `HKCU\Software\ExplorerPatcher\MagicExplorerButton`:

| Valor | Contenido |
| --- | --- |
| `Label` | Texto del botón |
| `Command` | Programa que se abre |
| `Args` | Opciones del programa; `%PATH%` se cambia por la carpeta abierta |
| `Icon` y `HotIcon` | Iconos del botón |

Tienes más detalles en las [instrucciones del botón](ExplorerPatcher/MagicExplorerButton/Readme.es.md).

<a id="es-compilar"></a>

### Compilar

Necesitas Windows y Visual Studio con las herramientas de C++. El proyecto principal es `ExplorerPatcher.sln`. Descarga también los submódulos:

```bash
git clone --recursive https://github.com/croketworld/ExplorerPatcher.git
```

ExplorerPatcher cambia el funcionamiento del escritorio de Windows. Prueba esta versión en una máquina virtual, no en tu equipo de trabajo.

<a id="es-estado"></a>

### Estado y límites

- Parte del ExplorerPatcher original de julio de 2025 y no incluye sus cambios posteriores.
- El botón está pendiente de probar en un Windows aislado. Por eso todavía no hay capturas.
- No hay una ventana para configurarlo.

Para lo demás, consulta la [documentación original](https://github.com/valinet/ExplorerPatcher/wiki).

<a id="es-licencia"></a>

### Créditos y licencia

ExplorerPatcher es obra de [valinet](https://github.com/valinet) y sus [colaboradores](https://github.com/valinet/ExplorerPatcher/graphs/contributors). El botón es de [CroketWorld](https://croket.tech). Si te gusta el programa, puedes [apoyar a sus autores](https://github.com/valinet/ExplorerPatcher?sponsor).

Licencia GPL-2.0: consulta [LICENSE](LICENSE).

---

<a id="en"></a>

## English

This is a modified version of [ExplorerPatcher](https://github.com/valinet/ExplorerPatcher), the program by Valentin Radu (valinet) and its contributors for customising the Windows taskbar, Start menu and File Explorer.

CroketWorld adds a configurable button to File Explorer.

> **Experimental.** There is no installer for this version. If you only want to use ExplorerPatcher, download the [original](https://github.com/valinet/ExplorerPatcher/releases/latest), which does not include this button.

[What it adds](#en-button) · [Building](#en-building) · [Status and limitations](#en-status) · [Credits and licence](#en-licence)

<a id="en-button"></a>

### What it adds

The button, called Magic Explorer Button, opens the program you choose and can pass it the folder you are viewing.

- **Click:** opens the program.
- **Right-click or Shift + click:** reads the settings again.
- **Ctrl + click:** opens the instructions.

You configure it in the Windows registry, under `HKCU\Software\ExplorerPatcher\MagicExplorerButton`:

| Value | Contents |
| --- | --- |
| `Label` | Button text |
| `Command` | Program to open |
| `Args` | Program options; `%PATH%` is replaced with the open folder |
| `Icon` and `HotIcon` | Button icons |

There are more details in the [button's instructions](ExplorerPatcher/MagicExplorerButton/Readme.en.md).

<a id="en-building"></a>

### Building

You need Windows and Visual Studio with the C++ tools. The main project is `ExplorerPatcher.sln`. Download the submodules too:

```bash
git clone --recursive https://github.com/croketworld/ExplorerPatcher.git
```

ExplorerPatcher changes how the Windows desktop works. Try this version in a virtual machine, not on your everyday computer.

<a id="en-status"></a>

### Status and limitations

- It is based on the original ExplorerPatcher from July 2025 and does not include later changes.
- The button still has to be tested on an isolated Windows system. That is why there are no screenshots yet.
- There is no window for configuring it.

For everything else, see the [original documentation](https://github.com/valinet/ExplorerPatcher/wiki).

<a id="en-licence"></a>

### Credits and licence

ExplorerPatcher is the work of [valinet](https://github.com/valinet) and its [contributors](https://github.com/valinet/ExplorerPatcher/graphs/contributors). The button is by [CroketWorld](https://croket.tech). If you like the program, you can [support its authors](https://github.com/valinet/ExplorerPatcher?sponsor).

GPL-2.0 licence: see [LICENSE](LICENSE).
