# Guía de instalación — Programas del Grado en Ingeniería Electrónica Industrial y Automática (URV)

Recopilación de **URBots** con todos los programas que se usan durante la carrera.
Todos los instaladores son para **Windows x64**. Cada programa está en su propia carpeta numerada;
si en una carpeta solo hay un archivo `DESCARGA.md`, el instalador no se puede redistribuir o necesita
cuenta, y ese archivo explica de dónde y cómo descargarlo.

> Consejo: instala solo lo que necesites para las asignaturas del cuatrimestre. Varios programas
> (MATLAB, Xilinx, TIA Portal, KUKA.Sim, Visual Studio 2008) ocupan muchos GB.

---

## Qué programa se usa en cada asignatura

| Curso | Asignatura | Programa | Carpeta |
|---|---|---|---|
| 1º | Fonaments de Programació | Code::Blocks, Docker Desktop | `01_CodeBlocks`, `02_Docker_Desktop` |
| 2º | Dibuix Tècnic | AutoCAD e Inventor | `03_Autodesk_AutoCAD_Inventor` |
| 2º | Teoria de Circuits 1 y 2 | PSIM | `04_PSIM` |
| 2º | Fonaments d'Electrònica | PSIM | `04_PSIM` |
| 2º | Fonaments de Màquines Elèctriques | Anki (mazo de estudio) | `05_Anki_Maquinas_Electricas` |
| 2º | Màquines i Mecanismes | Archivo .Mec (laboratorio) | `06_Maquinas_Mecanicas` |
| 2º | Materials | MDSolids 4.0 | `07_MDSolids` |
| 3º | Electrònica Digital | Xilinx ISE + VirtualBox / VMware | `08_Xilinx_ISE`, `09_VirtualBox` |
| 3º | Informàtica Industrial | Atmel Studio 7, Tera Term | `10_Atmel_Studio_7`, `11_Tera_Term` |
| 3º | Electrònica Analògica | PSIM | `04_PSIM` |
| 3º | Electrònica de Potència | PSIM | `04_PSIM` |
| 3º | Control Automàtic | MATLAB | `12_MATLAB` |
| 3º | Equips Electrònics | KiCad | `13_KiCad` |
| 3º | Instrumentació | PSIM | `04_PSIM` |
| 3º | Microprocessadors | Atmel Studio 7, Tera Term | `10_Atmel_Studio_7`, `11_Tera_Term` |
| 4º | Automatització | TIA Portal V13 SP1 (en máquina virtual Windows 7) | `14_TIA_Portal_V13SP1_Windows7`, `09_VirtualBox` |
| 4º | Modelització | MATLAB | `12_MATLAB` |
| 4º | Sistemes Elèctrics de Potència (SEP) | PSIM | `04_PSIM` |
| 4º | Informàtica 2 | Visual Studio 2008 | `15_Visual_Studio_2008` |
| 4º | Sistemes Robotitzats | KUKA.Sim | `16_KUKA_Sim` |
| 4º | Projecte Integrador | Arduino IDE, Raspberry Pi Imager | `17_Arduino_IDE`, `18_Raspberry_Pi_Imager` |

Asignaturas sin programa: Àlgebra Lineal, Física 1 y 2, OPA, Anàlisi 1 y 2, Anglès Tècnic,
Compus, Economia, Estadística, Química, Termodinàmica, Instal·lacions Elèctriques,
Oficina Tècnica y Organització.

---

## Instrucciones por programa

### 01 · Code::Blocks (Fonaments de Programació)
- Archivo: `codeblocks-20.03-setup.exe`
- Doble clic → *Next* → acepta la licencia → instalación *Full* → *Install*.
- **Importante:** este instalador **no trae compilador**. Si al compilar sale *"can't find compiler"*,
  descarga la versión con MinGW: `codeblocks-20.03mingw-setup.exe` desde
  https://www.codeblocks.org/downloads/binaries/ y usa esa en su lugar.

### 02 · Docker Desktop (Fonaments de Programació)
- Archivo: `Docker Desktop Installer.exe`
- Ejecútalo y deja marcada la opción **Use WSL 2 instead of Hyper-V**.
- Al terminar pide reiniciar. Si Windows pide instalar/actualizar WSL, acepta (`wsl --update`).
- Requiere tener la virtualización activada en la BIOS.
- Web oficial: https://www.docker.com/products/docker-desktop/

### 03 · AutoCAD e Inventor (Dibuix Tècnic)
- Archivos: `AutoCAD_2026_..._webinstall.exe`, `Autodesk_Inventor_Professional_2026_..._webinstall.exe`
- Son **instaladores web**: necesitan internet y una **cuenta educativa de Autodesk** (gratuita
  con el correo de la URV): https://www.autodesk.com/education/edu-software/overview
- Inicia sesión en la web, verifica que eres estudiante y después ejecuta el instalador.
- Inventor ocupa ~40 GB: asegúrate de tener espacio.

### 04 · PSIM (Teoria de Circuits, Electrònica, Potència, Instrumentació, SEP)
- Archivos: `AltairPSIM2026_win64.exe` (versión completa), `Psim9.3_Demo.exe` (versión demo),
  `p2_4_PID_circuito.psimsch` (circuito de ejemplo para comprobar que funciona).
1. Doble clic en `AltairPSIM2026_win64.exe`.
2. Marca *"I accept the terms of the License Agreement"*.
3. Deja seleccionada la opción *Altair License* y la ruta por defecto (`C:\Altair\Altair_PSIM_2026`).
4. *Install* → *Done*.
5. Licencia: PSIM necesita una licencia válida. Pide la licencia de estudiante
   (Altair Student Edition / licencia de la universidad) en
   https://altair.com/student-editions o pregunta al profesor de la asignatura.
   Si no tienes licencia, usa `Psim9.3_Demo.exe` (versión demo gratuita, limitada en tamaño de circuito).
6. Comprobación: abre `p2_4_PID_circuito.psimsch` y pulsa *Run Simulation*; si sale la gráfica, todo OK.

### 05 · Anki (Fonaments de Màquines Elèctriques)
- Archivos: `anki-26.11-win-x64.msi` (programa), `Màquines Elèctriques__T1.apkg`, `Màquines Elèctriques__T2.apkg` (mazos) y un PDF con configuraciones útiles.
1. Instala Anki con el `.msi` (siguiente, siguiente…).
2. Abre Anki → *Archivo → Importar* → selecciona los `.apkg` (o doble clic sobre ellos).
3. Lee el PDF *Configuracions útils ANKI* para ajustar el mazo.
- Web oficial: https://apps.ankiweb.net

### 06 · Màquines i Mecanismes
- Archivo `Prac_def_.Mec`: archivo de la práctica de laboratorio.
- Carpeta `MecMovies BO`: MecMovies (animaciones de Mecánica de Materiales). No se instala:
  ejecuta directamente `MecMovies.exe`.

### 07 · MDSolids 4.0 (Materials)
- Ver `07_MDSolids/DESCARGA.md`.

### 08 · Xilinx ISE (Electrònica Digital)
- Ver `08_Xilinx_ISE/DESCARGA.md`. Se ejecuta dentro de una máquina virtual (necesitas VirtualBox, carpeta 09).

### 09 · VirtualBox
- Archivos: `VirtualBox-7.2.2-170484-Win.exe` y `Oracle_VirtualBox_Extension_Pack-7.2.2.vbox-extpack`.
1. Instala VirtualBox (acepta instalar los drivers de red/USB cuando lo pida).
2. Doble clic en el `.vbox-extpack` (o en VirtualBox: *Archivo → Herramientas → Extension Pack Manager → Instalar*). Necesario para el USB de las placas FPGA.
- Alternativa: VMware Workstation Pro (gratuito para uso personal) https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion
- Se usa para Xilinx ISE (08) y para la máquina virtual de Windows 7 con TIA Portal (14).

### 10 · Atmel Studio 7 / Microchip Studio (Informàtica Industrial, Micros)
- Archivo: `as-installer-7.0.2594-web.exe` (instalador web, necesita internet).
- En la selección de arquitecturas marca al menos **AVR**. Acepta instalar los drivers (Atmel/Microchip).
- Web oficial: https://www.microchip.com/en-us/tools-resources/develop/microchip-studio

### 11 · Tera Term (Informàtica Industrial, Micros)
- Archivo: `teraterm-5.3.exe`. Instalación por defecto.
- Para comunicarte con el micro: *Setup → Serial port* → elige el puerto COM y los baudios de la práctica.

### 12 · MATLAB (Control Automàtic, Modelització)
- Archivo: `matlab_R2025b_Windows.exe` (instalador de MathWorks).
1. Crea una cuenta en https://www.mathworks.com con el **correo de la URV** (la universidad tiene licencia Campus).
2. Ejecuta el instalador, inicia sesión y elige la licencia de la URV.
3. Productos recomendados: MATLAB, Simulink, Control System Toolbox (añade los que pida el profesor).

### 13 · KiCad (Equips Electrònics)
- Archivo: `kicad-9.0.7-x86_64.exe`. Instalación por defecto (incluye librerías de símbolos y huellas).
- Web oficial: https://www.kicad.org/download/windows/

### 14 · TIA Portal V13 SP1 en Windows 7 (Automatització)
- Ver `14_TIA_Portal_V13SP1_Windows7/DESCARGA.md`.

### 15 · Visual Studio 2008 (Informàtica 2)
- Archivo: `en_visual_studio_2008_professional_x86_dvd_x14-26326.iso`.
1. Clic derecho sobre el `.iso` → *Montar* (se abre como una unidad de DVD).
2. Ejecuta `setup.exe` → *Install Visual Studio 2008* → instalación por defecto (o personalizada con solo Visual C++).
3. Al terminar, expulsa la unidad virtual.
- Origen: https://archive.org/download/VisualStudio2008_Collection
- El ISO es de 32 bits (x86) pero funciona en Windows de 64 bits.

### 16 · KUKA.Sim 4.3 (Sistemes Robotitzats)
- Archivo: `KUKA.Sim 4.3.1.433.zip`.
1. Descomprime el `.zip` (clic derecho → *Extraer todo*).
2. Instala primero las dependencias de `Dependencies` (.NET Framework 4.8 y Visual C++ 2019 x64/x86) si no las tienes.
3. Ejecuta `KUKA.Sim 4.3.1.433 Setup.exe`.
4. La licencia la proporciona la asignatura (servidor de licencias de la universidad / licencia de estudiante de KUKA). Consulta `KUKA_Sim_43_Installation_en.pdf`.

### 17 · Arduino IDE (Projecte Integrador)
- Archivo: `arduino-ide_2.3.6_Windows_64bit.exe`. Instalación por defecto; acepta los drivers USB.

### 18 · Raspberry Pi Imager (Projecte Integrador)
- Archivo: `imager_2.0.6.exe`. Instálalo, elige modelo de Raspberry, sistema operativo y la tarjeta SD → *Escribir*.
- Web oficial: https://www.raspberrypi.com/software/
