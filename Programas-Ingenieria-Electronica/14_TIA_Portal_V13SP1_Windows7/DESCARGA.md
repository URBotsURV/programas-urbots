# TIA Portal V13 SP1 (en máquina virtual Windows 7) — Automatització

En la asignatura se usa **TIA Portal V13 SP1** (STEP 7 + WinCC). Esta versión solo funciona bien en
**Windows 7 SP1 x64**, así que se instala dentro de una máquina virtual con VirtualBox
(carpeta `09_VirtualBox`).

## 1. Conseguir Windows 7 SP1 x64 (ISO)
Microsoft ya no ofrece descargas públicas de Windows 7. Opciones legales:
- **Azure Dev Tools for Teaching** con la cuenta de la URV (si la universidad lo tiene activado):
  https://azureforeducation.microsoft.com/devtools
- Pedir la máquina virtual / ISO preparada al profesor o al laboratorio de la asignatura.

## 2. Crear la máquina virtual
1. VirtualBox → *Nueva* → tipo *Windows 7 (64-bit)*, mínimo **4 GB de RAM** y **60 GB** de disco.
2. Monta el ISO de Windows 7 y haz la instalación normal.
3. Instala las *Guest Additions* (*Dispositivos → Insertar imagen de CD de las Guest Additions*).

## 3. Descargar e instalar TIA Portal V13 SP1
**Dónde descargarlo (necesita cuenta gratuita de Siemens / SiePortal):**
https://support.industry.siemens.com → busca *"STEP 7 Professional V13 SP1 Trial Download"*
y *"WinCC V13 SP1 Trial"*.

1. Inicia sesión con tu cuenta de Siemens y descarga los archivos de STEP 7 Professional V13 SP1
   (y WinCC si lo pide la asignatura) **dentro de la máquina virtual**.
2. Ejecuta el primer archivo `.exe` de la descarga (se autoextrae) y luego `Start.exe`.
3. Instalación *Typical*, acepta las licencias y reinicia cuando lo pida.
4. Instala también **PLCSIM V13 SP1** si en las prácticas se simula el autómata.
5. Licencia: la descarga *Trial* incluye 21 días; la licencia de estudiante la proporciona la asignatura.
