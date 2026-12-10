# Guía de instalación — Programas que usamos en URBots

Todos los instaladores son para **Windows x64**. Instálalos en este orden.

| Programa | Para qué lo usamos | Carpeta |
|---|---|---|
| Arduino IDE | Programar placas Arduino/ESP32 de los robots | `01_Arduino_IDE` |
| Visual Studio Code | Editor de código con Git integrado | `02_Visual_Studio_Code` |
| Git | Control de versiones (terminal / Git Bash) | `03_Git` |
| GitHub Desktop + cuenta de GitHub | Interfaz visual de Git y repos de URBots | `04_GitHub_Desktop` |
| Bambu Studio | Laminar piezas para la impresora 3D Bambu Lab | `05_Bambu_Studio` |

---

## 01 · Arduino IDE
- Archivo: `arduino-ide_2.3.6_Windows_64bit.exe`
1. Ejecuta el instalador → *Para todos los usuarios* → ruta por defecto → *Instalar*.
2. Acepta instalar los **drivers USB** (Arduino / Adafruit / Espressif) cuando los pida.
3. Para placas ESP32: *Archivo → Preferencias → URLs adicionales de gestor de placas* →
   `https://espressif.github.io/arduino-esp32/package_esp32_index.json` y luego instala *esp32* en el Gestor de placas.
- Web oficial: https://www.arduino.cc/en/software

## 02 · Visual Studio Code
- Archivo: `VSCodeUserSetup-x64-latest.exe`
1. Ejecuta el instalador y acepta la licencia.
2. Marca **"Agregar a PATH"** y **"Agregar la acción 'Abrir con Code'"** al menú contextual.
3. Extensiones recomendadas: *C/C++*, *Python*, *PlatformIO IDE*, *GitLens*.
- Web oficial: https://code.visualstudio.com

## 03 · Git
- Archivo: `Git_2.56.1_User_X64_inno_en-US.exe`
1. Ejecuta el instalador. Deja todas las opciones por defecto salvo:
   - *Default editor*: elige **Visual Studio Code**.
   - *Initial branch name*: **Override → `main`**.
2. Abre **Git Bash** y configura tu identidad:
   ```bash
   git config --global user.name "Tu Nombre"
   git config --global user.email "tu-correo@ejemplo.com"
   git --version
   ```
- Web oficial: https://git-scm.com/downloads

## 04 · GitHub (cuenta) y GitHub Desktop
- Archivos: `GitHub Desktop_3.7.1_User_X64_exe_en-US.exe` y la presentación del taller
  **`Taller_Git_GitHub_URBOTS.pptx`** (explica paso a paso Git, GitHub, GitHub Desktop y VS Code).
1. Crea tu cuenta gratuita en https://github.com/signup (usa un correo al que tengas acceso: te llegará un código).
   Con el correo de la URV puedes pedir **GitHub Education** (Copilot y extras gratis): https://education.github.com
2. Ejecuta el instalador de GitHub Desktop (se instala solo) → *Sign in to GitHub.com* → autoriza en el navegador.
3. *File → Clone repository* para descargar los repos de la organización: https://github.com/URBotsURV
- Web oficial: https://desktop.github.com

## 05 · Bambu Studio
- Archivo: `Bambu_Studio_win-v02.09.02.65.exe`
1. Ejecuta el instalador con las opciones por defecto.
2. En el primer arranque elige región **Europa**, inicia sesión con la cuenta de Bambu Lab
   (si la impresora está vinculada) y selecciona el modelo de impresora y boquilla.
3. Importa el `.stl` / `.3mf`, *Laminar placa* → *Imprimir*.
- Web oficial: https://bambulab.com/es/download/studio
