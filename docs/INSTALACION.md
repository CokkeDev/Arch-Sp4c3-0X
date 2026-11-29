# Guía de instalación paso a paso

Esta guía es para quien **nunca ha instalado una máquina virtual de Linux**. Explica cada clic y cada comando, en orden. Si sigues los pasos tal cual, al final tendrás la misma máquina que se ve en las capturas.

> ⚠️ **Solo para uso autorizado.** Usa estas herramientas solo en sistemas propios, laboratorios (HackTheBox, TryHackMe) o pruebas con autorización por escrito.

**Tiempo aproximado:** 1,5 a 3 horas. La mayor parte es esperar descargas.

---

## Índice

0. [Conceptos básicos](#0-conceptos-básicos)
1. [Lo que necesitas](#1-lo-que-necesitas)
2. [Instalar VMware Workstation](#2-instalar-vmware-workstation)
3. [Descargar y verificar la ISO de Arch Linux](#3-descargar-y-verificar-la-iso-de-arch-linux)
4. [Crear la máquina virtual](#4-crear-la-máquina-virtual)
5. [Arrancar la ISO y preparar la instalación](#5-arrancar-la-iso-y-preparar-la-instalación)
6. [Instalar el sistema base](#6-instalar-el-sistema-base)
7. [Primer arranque](#7-primer-arranque)
8. [Herramientas de pentesting](#8-herramientas-de-pentesting)
9. [Tema Orbiter y widgets](#9-tema-orbiter-y-widgets)
10. [Escritorio bspwm y pantalla de login](#10-escritorio-bspwm-y-pantalla-de-login)
11. [Estilo Orbital para Plasma](#11-estilo-orbital-para-plasma)
12. [Privacidad (opcional)](#12-privacidad-opcional)
13. [Seguridad y snapshot final](#13-seguridad-y-snapshot-final)
14. [Problemas frecuentes](#14-problemas-frecuentes)

---

## 0. Conceptos básicos

| Palabra | Qué significa |
|---|---|
| **Máquina virtual (VM)** | Un computador "simulado" que funciona dentro de una ventana de tu PC. Lo que pase dentro no afecta a tu Windows. |
| **Host** | Tu PC real (Windows). |
| **Invitado** | El sistema que corre dentro de la VM (aquí, Arch Linux). |
| **ISO** | Un archivo que hace de "DVD de instalación". |
| **Terminal** | Ventana donde se escriben comandos. Cada comando de esta guía se escribe y se ejecuta con **Enter**. |
| **root** | El administrador de Linux. `sudo` delante de un comando lo ejecuta como administrador y te pide tu contraseña. |
| **Snapshot** | Una "foto" de la VM. Si algo sale mal, vuelves a ese punto en segundos. |

**Cómo leer los comandos de esta guía:** copia el texto de los recuadros grises exactamente como está. En la **pantalla negra del instalador (pasos 5 y 6) no funciona copiar y pegar**, así que esos comandos hay que escribirlos a mano. Desde el paso 7 sí puedes copiar y pegar.

---

## 1. Lo que necesitas

| Requisito | Mínimo | Recomendado |
|---|---|---|
| Procesador | 4 hilos, con virtualización (Intel VT-x o AMD-V) | 8 hilos |
| Memoria RAM del PC | 8 GB | 16 GB |
| Espacio libre en disco | 100 GB | 150 GB en SSD |
| Sistema | Windows 10 u 11 de 64 bits | — |
| Internet | Sí, durante toda la instalación (se descargan unos 15 GB) | — |

**Comprueba que la virtualización está activada:**
1. Abre el **Administrador de tareas** (Ctrl + Shift + Esc).
2. Ve a la pestaña **Rendimiento** > **CPU**.
3. Abajo a la derecha debe decir **Virtualización: Habilitado**.
4. Si dice "Deshabilitado", hay que activarla en la BIOS o UEFI de tu PC. Reinicia, entra a la BIOS (normalmente con F2, F10, Supr o Esc al encender) y busca *Intel Virtualization Technology*, *VT-x* o *SVM Mode*. Actívala y guarda.

---

## 2. Instalar VMware Workstation

VMware Workstation Pro es **gratuito para uso personal**.

1. Entra a https://support.broadcom.com y crea una cuenta gratuita (pide correo y datos básicos).
2. Busca **VMware Workstation Pro** en la sección de descargas, elige la versión más reciente para **Windows** y descárgala.
3. Ejecuta el instalador y acepta las opciones por defecto. Si pregunta por "Enhanced Keyboard Driver", puedes marcarlo.
4. Reinicia el PC si lo pide.
5. Abre VMware y elige **Use VMware Workstation for Personal Use** cuando lo pregunte.
6. Ve a **Help > Software Updates** y comprueba que tienes la última versión. Es importante: las versiones antiguas tienen fallos de seguridad graves.

---

## 3. Descargar y verificar la ISO de Arch Linux

1. Entra a https://archlinux.org/download/.
2. Baja hasta **HTTP Direct Downloads**, elige un servidor (mirror) de tu país o uno cercano y descarga el archivo `archlinux-x86_64.iso` (unos 1,2 GB).
3. En la misma carpeta del servidor descarga también **`sha256sums.txt`**.
4. **Verifica que la ISO no está dañada ni alterada.** Abre **PowerShell** (tecla Windows, escribe `PowerShell`, Enter) y ejecuta, cambiando la ruta si la guardaste en otro lugar:
   ```powershell
   Get-FileHash $HOME\Downloads\archlinux-x86_64.iso -Algorithm SHA256
   ```
5. Abre `sha256sums.txt` con el Bloc de notas. El código de la línea `archlinux-x86_64.iso` debe ser **idéntico** al que mostró PowerShell (mayúsculas y minúsculas no importan). Si no coincide, vuelve a descargar la ISO.

---

## 4. Crear la máquina virtual

En VMware: **File > New Virtual Machine…**

| Pantalla del asistente | Qué elegir |
|---|---|
| Tipo de configuración | **Custom (advanced)** > Next |
| Hardware compatibility | Deja la que viene > Next |
| Guest Operating System Installation | **I will install the operating system later** > Next |
| Guest operating system | **Linux** · Versión: **Other Linux 6.x kernel 64-bit** > Next |
| Name the Virtual Machine | Nombre: `ArchHacker`. Ubicación: una carpeta con 100 GB libres, por ejemplo `D:\VMs\ArchHacker` > Next |
| Firmware Type | **UEFI**. **No** marques Secure Boot > Next |
| Processor Configuration | 1 procesador, **4 núcleos** (2 si tu PC tiene 4 hilos) > Next |
| Memory | **6144 MB** (mínimo 3072 MB) > Next |
| Network Type | **Use network address translation (NAT)** > Next |
| I/O Controller | Deja la recomendada > Next |
| Virtual Disk Type | **SATA**. **No elijas NVMe** (ver nota abajo) > Next |
| Disk | **Create a new virtual disk** > Next |
| Disk Capacity | **80 GB**, **Store virtual disk as a single file** > Next |
| Disk File | Deja el nombre > Next > **Finish** |

> **Por qué SATA y no NVMe:** el script de instalación espera que el disco se llame `/dev/sda`. Con NVMe se llamaría `/dev/nvme0n1` y el script fallaría.

**Conectar la ISO:**
1. Selecciona la VM y abre **VM > Settings…**
2. Haz clic en **CD/DVD (SATA)**.
3. Marca **Connected** y **Connect at power on**.
4. Elige **Use ISO image file** > **Browse…** y selecciona `archlinux-x86_64.iso`.

**Opcional:** si tu PC tiene una tarjeta gráfica dedicada, en **Display** marca **Accelerate 3D graphics**. Si no, déjalo desmarcado: el escritorio funcionará algo más lento, pero estable.

Pulsa **OK**.

> 💡 **Haz un snapshot ahora:** **VM > Snapshot > Take Snapshot…**, con el nombre `vm-vacia`. Si la instalación falla, vuelves aquí sin rehacer el asistente.

---

## 5. Arrancar la ISO y preparar la instalación

1. Pulsa **Power on this virtual machine** (el botón verde ▶).
2. Aparece un menú. Deja la primera opción, **Arch Linux install medium (x86_64, UEFI)**, y pulsa **Enter**.
3. Espera a que termine de cargar. Verás algo como:
   ```
   root@archiso ~ #
   ```
   Eso es la terminal del instalador. Ya estás como administrador.

> Para escribir dentro de la VM haz clic en su ventana. Para devolver el ratón a Windows, pulsa **Ctrl + Alt**.

**5.1 Teclado en español.** Por defecto el teclado está en inglés, y símbolos como `/`, `-`, `=` o `|` salen en otras teclas.
- Teclado **latinoamericano**:
  ```bash
  loadkeys la-latin1
  ```
- Teclado de **España**:
  ```bash
  loadkeys es
  ```
Si al escribir `loadkeys la-latin1` el guion sale como otro símbolo, en un teclado latinoamericano sin configurar el `-` suele estar en la tecla `?` (a la derecha del 0).

**5.2 Comprueba que hay internet:**
```bash
ping -c 3 archlinux.org
```
Deben aparecer tres líneas `64 bytes from …`. Si dice "Temporary failure", revisa que la red de la VM esté en **NAT** (VM > Settings > Network Adapter).

**5.3 Comprueba el disco:**
```bash
lsblk
```
Debe aparecer **`sda`** con unos **80G**. Si aparece `nvme0n1`, la VM se creó con disco NVMe: apágala y vuelve al paso 4.

**5.4 Descarga el script de instalación.** Escríbelo con cuidado, todo en una línea:
```bash
curl -LO https://raw.githubusercontent.com/CokkeDev/Arch-Sp4c3-0X/main/scripts/arch_base_install.sh
```
Comprueba que se descargó (debe mostrar el nombre del archivo):
```bash
ls -l arch_base_install.sh
```

---

## 6. Instalar el sistema base

> ⚠️ **Este paso borra por completo el disco `/dev/sda` de la VM.** Es el disco virtual de 80 GB que acabas de crear: **no toca tu Windows**.

Ejecuta, cambiando la zona horaria por la tuya (por ejemplo `America/Santiago`, `America/Mexico_City`, `America/Bogota`, `America/Argentina/Buenos_Aires` o `Europe/Madrid`):

```bash
DISK=/dev/sda AH_USER=hacker AH_HOSTNAME=archhacker AH_TZ=America/Santiago bash arch_base_install.sh
```

> **Mantén el usuario `hacker`.** Algunos scripts de herramientas lo usan por defecto.

El script te pide tres cosas:
1. **Confirmar el disco:** escribe `/dev/sda` y pulsa Enter.
2. **Contraseña para root:** escríbela y pulsa Enter. **No se ve nada mientras escribes**; es normal.
3. **Contraseña para hacker:** igual.

Usa contraseñas largas, de 12 caracteres o más, y **guárdalas en un gestor de contraseñas**. Sin ellas no podrás entrar.

La instalación tarda entre 10 y 40 minutos, según tu internet. Termina cuando aparece:
```
### INSTALL_BASE_DONE
```

**Antes de reiniciar, quita la ISO:**
1. En VMware abre **VM > Settings > CD/DVD (SATA)**.
2. Desmarca **Connected** y **Connect at power on**. Pulsa **OK**.

Luego reinicia:
```bash
reboot
```

---

## 7. Primer arranque

1. Aparece la pantalla de inicio de sesión (SDDM).
2. Usuario: `hacker`, con la contraseña que elegiste. Sesión: **Plasma (Wayland)**.
3. Ya estás en el escritorio KDE Plasma.

**Abre una terminal:** menú de aplicaciones (abajo a la izquierda) > **Konsole**. Desde aquí **sí funciona copiar y pegar**: Ctrl + Shift + V para pegar en Konsole.

**Descarga el repositorio completo:**
```bash
git clone https://github.com/CokkeDev/Arch-Sp4c3-0X.git ~/Arch-Sp4c3-0X
cd ~/Arch-Sp4c3-0X
```

**Algunos scripts los ejecuta root desde su carpeta.** Cópialos:
```bash
sudo cp scripts/asuser.sh scripts/kscript.sh /root/
```

> 💡 **Snapshot recomendado:** apaga la VM (menú > Apagar), haz **VM > Snapshot > Take Snapshot** con el nombre `base-instalada` y vuelve a encenderla.

---

## 8. Herramientas de pentesting

En Konsole, dentro de `~/Arch-Sp4c3-0X`:

**8.1 Repositorio BlackArch y herramientas** (tarda de 30 a 90 minutos y descarga unos 10 GB):
```bash
sudo bash scripts/pentest_tools.sh
```
No muestra nada mientras trabaja. Para ver el progreso, abre **otra pestaña** de Konsole (Ctrl + Shift + T) y ejecuta:
```bash
sudo tail -f /root/tools.log
```
Termina cuando aparece `### TOOLS_DONE`. Cierra el seguimiento con **Ctrl + C**.

> Si ves `ERROR: strap.sh no coincide con el SHA1 publicado`, BlackArch actualizó su instalador. El script se detiene a propósito para no ejecutar algo no verificado. Ver [problemas frecuentes](#14-problemas-frecuentes).

**8.2 Reintentar las que fallaron:**
```bash
sudo bash scripts/fix_tools.sh
sudo cat /root/fix_result.txt
```
Cada línea debe decir `OK`. Si alguna dice `FAIL`, vuelve a ejecutar el comando anterior.

**8.3 Menú de herramientas por categorías:**
```bash
sudo bash scripts/menu_setup.sh
```
En el menú de aplicaciones aparece una carpeta **ArchHacker** con las herramientas ordenadas.

**8.4** Cierra sesión y vuelve a entrar, para que se aplique el grupo `wireshark`.

---

## 9. Tema Orbiter y widgets

Orbiter es un tema de otro autor (licencia MIT), y el estilo de este proyecto se construye sobre él. Hazlo **dentro de la sesión Plasma**.

**9.1 Descarga Orbiter en una versión revisada:**
```bash
git clone https://github.com/omnicons/orbital-kde-shell.git ~/orbital
git -C ~/orbital checkout 51fd6d213d20
```

**9.2 Instálalo:**
```bash
sudo bash ~/Arch-Sp4c3-0X/scripts/orbiter_apply.sh
```
Termina con `### ORBITER_INSTALL_FIN rc=0`. El fondo cambia a la Tierra ASCII animada.

**9.3 Widgets** ("IP víctima" y "calaveras" de tareas):
```bash
cd ~/Arch-Sp4c3-0X
kpackagetool6 --type Plasma/Applet --install widgets/org.archhacker.iptarget
kpackagetool6 --type Plasma/Applet --install widgets/org.archhacker.skulltasks
```
Para añadirlos: clic derecho en el panel > **Añadir o gestionar widgets** > busca "IP" o "skull" y arrástralos al panel.

---

## 10. Escritorio bspwm y pantalla de login

**10.1 Instala la sesión bspwm**, como tu usuario y **sin sudo**:
```bash
cd ~/Arch-Sp4c3-0X/bspwm-orbital
bash install.sh
```

**10.2 Pantalla de login Orbital** (requiere el paso 9):
```bash
sudo bash sddm/install-sddm-theme.sh hacker
```

**10.3 Pruébalo:**
1. Cierra sesión (menú > Cerrar sesión).
2. En la pantalla de login usa las flechas ↑/↓ para elegir **bspwm** y pulsa Enter.
3. Al entrar se abre una terminal con la lista de atajos. Los más útiles:

| Tecla | Acción |
|---|---|
| Super (tecla Windows) + Enter | Abrir terminal |
| Super + D | Menú de aplicaciones |
| Super + W | Cerrar ventana |
| Super + Shift + Q | Salir al login |
| Botón rojo arriba a la derecha | Bloquear, cerrar sesión, reiniciar o apagar |

En la terminal, `settarget 10.10.11.42` muestra la IP objetivo en la barra y `cleartarget` la borra.

> Si la pantalla parpadea en bspwm, edita `~/.config/picom/picom.conf`, cambia `backend = "glx"` por `backend = "xrender"` y cierra y abre sesión.

---

## 11. Estilo Orbital para Plasma

Entra con la sesión **Plasma (Wayland)**, abre Konsole y ejecuta:
```bash
cd ~/Arch-Sp4c3-0X/plasma-orbital
bash apply.sh
```
Cambia colores, paneles, fuentes y Konsole. Antes guarda un respaldo en `~/.config/orbital-plasma-backup-<fecha>/`. Para deshacerlo:
```bash
bash restore.sh ~/.config/orbital-plasma-backup-<fecha>
```

---

## 12. Privacidad (opcional)

Instala Tor, Tor Browser y uBlock Origin, y evita que la VM anuncie su nombre en la red:
```bash
sudo bash ~/Arch-Sp4c3-0X/scripts/privacy_setup.sh localhost
```
Al final debe decir `"IsTor":true`. Para usar Tor con una herramienta, antepón `torsocks`, por ejemplo `torsocks curl https://check.torproject.org`.

---

## 13. Seguridad y snapshot final

La instalación ya deja:
- **Firewall activado:** bloquea todas las conexiones entrantes.
- **SSH apagado**, salvo que hayas puesto una clave pública. Nunca acepta contraseñas.
- **Bloqueo de pantalla** en bspwm: botón rojo > Bloquear pantalla, y automático tras 5 minutos.

**Para recibir conexiones durante una práctica** (reverse shell, Responder, servidor HTTP), el firewall debe dejarlas pasar. Abre el puerto solo mientras dure la prueba:
```bash
sudo nft add rule inet filter input tcp dport 4444 accept    # cambia 4444 por tu puerto
```
Al reiniciar, la regla desaparece y el firewall vuelve a cerrarse solo.

**Recomendaciones en VMware:**
- No actives **VNC** (VM > Settings > Options > VNC Connections) salvo que lo necesites.
- Si en tu PC hay datos importantes, cifra la VM: **VM > Settings > Options > Access Control > Encrypt**. **Si olvidas esa contraseña, la VM no se puede recuperar.**
- Mantén VMware actualizado (Help > Software Updates).

**Actualiza Arch una vez por semana.** Haz un snapshot antes:
```bash
sudo pacman -Syu
```

**Snapshot final:** apaga la VM y haz **VM > Snapshot > Take Snapshot** con el nombre `archhacker-lista`.

---

## 14. Problemas frecuentes

| Problema | Solución |
|---|---|
| Al encender la VM dice "Virtualization disabled" o "VT-x not available" | Activa la virtualización en la BIOS (paso 1). En Windows, si usas Hyper-V o WSL2, VMware funciona igualmente, pero más lento. |
| El menú de arranque de la ISO no aparece o dice "No bootable device" | Revisa que la ISO esté conectada (paso 4) y que el firmware sea **UEFI** (VM > Settings > Options > Advanced > Firmware type). |
| Los símbolos salen en otras teclas | Ejecuta `loadkeys la-latin1` (o `loadkeys es`) en el paso 5.1. |
| `No existe el disco /dev/sda` | La VM tiene disco NVMe. Créala de nuevo con disco **SATA** (paso 4). |
| Tras reiniciar vuelve a aparecer el instalador | La ISO sigue conectada. Desconéctala (final del paso 6) y reinicia. |
| `ERROR: strap.sh no coincide con el SHA1 publicado` | Entra a https://blackarch.org/downloads.html#install-repo, copia el nuevo SHA1 de `strap.sh`, ponlo en `STRAP_SHA1=` dentro de `scripts/pentest_tools.sh` y vuelve a ejecutar el script. **No** quites la comprobación. |
| `ERROR: pacman -Syu falló` | Normalmente es un problema temporal del servidor. Espera unos minutos y repite. Si dice "invalid or corrupted package (PGP signature)", ejecuta `sudo pacman -Sy archlinux-keyring` y repite. |
| `plasmashell no esta corriendo` en el paso 9 | Ese paso debe ejecutarse **dentro de la sesión Plasma**, no en bspwm ni por SSH. |
| La resolución no se ajusta a la ventana | Comprueba que esté activo `vmtoolsd` con `systemctl status vmtoolsd`. En bspwm, cierra y abre sesión. |
| Olvidé la contraseña de `hacker` | Entra como root en una consola de texto (Ctrl + Alt + F3, usuario `root`) y ejecuta `passwd hacker`. |
