# Xilinx ISE 14.7 — Electrònica Digital

ISE 14.7 es la última versión de ISE (ya no se actualiza). En Windows 10/11 AMD lo distribuye como
**máquina virtual** lista para usar, por eso necesitas VirtualBox (carpeta `09_VirtualBox`).

**Dónde descargarlo (necesita cuenta gratuita de AMD):**
https://www.xilinx.com/support/download/index.html/content/xilinx/en/downloadNav/vivado-design-tools/archive-ise.html

Pasos:
1. Instala VirtualBox y su Extension Pack (carpeta `09_VirtualBox`).
2. En la página de AMD, en *ISE Design Suite → 14.7 Windows 10*, descarga
   **"ISE 14.7 Windows 10 and Windows 11"** (archivo `.zip`, unos 16 GB).
   Te pedirá iniciar sesión / crear cuenta de AMD y rellenar un formulario de exportación.
3. Descomprime el `.zip` y ejecuta `xsetup.exe`. Elige **Oracle VirtualBox** como hipervisor.
4. Al terminar tendrás un acceso directo *ISE Design Suite 14.7* que arranca la VM con ISE dentro.
5. Licencia: en ISE abre *Help → Manage License → Get Free Vivado/ISE WebPack License*
   (la versión WebPACK es gratuita y vale para las prácticas).
6. Para programar la placa por USB, conecta el dispositivo a la VM en
   *Dispositivos → USB* de VirtualBox.

Alternativa: VMware Workstation Pro también sirve como hipervisor.
