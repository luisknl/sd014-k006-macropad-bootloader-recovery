# SD014_K006_10Key_RGB_V1.0 Macropad — Bootloader Recovery Guide (`VID_5566&PID_0009` → `VID_0816&PID_2472`)

> **Idioma / Language:** [Español](#español) · [English](#english)

---

## Español

### Resumen del problema
Este documento detalla cómo recuperar un macropad USB de **10 teclas + 2 perillas rotatorias con pulsador + RGB** (PCB marcada como **`SD014_K006_10Key_RGB_V1.0`**, fecha `2023-10-16`, configurable por WebHID en [`sdcx-tech.com`](https://www.sdcx-tech.com/)) cuando queda bloqueado permanentemente en modo **`Bootloader`**.

#### Síntoma observado en Windows
- Windows detectaba el dispositivo sin errores de controlador (`HidUsb`, `ProblemCode: 0`), pero únicamente en modo `Bootloader`:
  - **Instance ID:** `USB\VID_5566&PID_0009\2021-01-15`
  - **Descripción reportada por el bus (`DEVPKEY_Device_BusReportedDeviceDesc`):** `Bootloader`
  - **Interfaz HID:** solo un dispositivo HID genérico (`HID\VID_5566&UP:0001_U:0000`)
- No aparecían interfaces de teclado HID ni controles multimedia; ninguna tecla ni perilla respondía.

#### Causa
El firmware principal del microcontrolador se corrompió o quedó incompleto (un fallo común cuando se interrumpe una actualización de firmware desde `sdcx-tech.com`), haciendo que el dispositivo arranque directamente en su bootloader HID propietario (`5566:0009`).

> **Comprobación física previa:** Antes de flashear, revisa que no haya residuos de flux/corrosión ni teclas en corto en la PCB. En esta familia de macropads, mantener presionadas **la 1ª y la 3ª tecla de la fila superior** al conectar el USB fuerza manualmente el modo `Bootloader`.

---

### ⚠️ Advertencia crítica de seguridad sobre `k10_n2_v106.rar`
El paquete de firmware correspondiente a esta placa (10 teclas + 2 perillas, sin hub USB) proviene del repositorio [`Dongqian1618/Customized-keyboard-firmware`](https://github.com/Dongqian1618/Customized-keyboard-firmware) bajo el archivo **`k10_n2_v106.rar`**.

Al analizar el contenido del archivo `.rar` antes de ejecutarlo se comprobó que **la alerta de antivirus NO es un falso positivo**:

- `k10n2_v106.exe` (**4,591,104 bytes**) está infectado por un virus infector de ejecutables (`Worm:Win32/AutoRun`), bloqueado por Windows Defender.
- Sin embargo, ese mismo infector dejó guardado dentro del `.rar` el **ejecutable original limpio** (`USBEndUser.exe`, **3,814,912 bytes**) bajo el nombre `._cache_k10n2_v106.exe`:
  - **SHA-256 del ejecutable limpio:** `A5EBED1B773C5A9446161F9A5B779DAEF4D59C88DE8BD7290EDF9DFA9C2ED5D7`

**Nunca desactives tu antivirus para ejecutar el `k10n2_v106.exe` de 4.59 MB.** Usa únicamente el binario limpio recuperado con los pasos de abajo.

---

### Solución paso a paso

1. **Descargar y descomprimir `k10_n2_v106.rar`** en una carpeta temporal (sin ejecutar ningún `.exe`).
2. **Eliminar los archivos infectados y duplicados:**
   - Borra `k10n2_v106.exe` (4,591,104 bytes, infectado), `._cache_k10_n2.exe`, `._cache_k10_n2_v104.exe` y el archivo `.rar`.
   - Conserva únicamente estos 3 archivos:
     - `._cache_k10n2_v106.exe` (`3,814,912` bytes)
     - `k10n2_v106.gini` (`28,896` bytes — payload del firmware)
     - `settings.ini` (`22` bytes)
3. **Restaurar el nombre del actualizador limpio y verificarlo:**
   - Renombra `._cache_k10n2_v106.exe` → **`k10n2_v106.exe`** (el actualizador `USBEndUser.exe` busca un archivo `.gini` con el mismo nombre base).
   - Verifica el hash SHA-256 (`A5EBED1B773C5A9446161F9A5B779DAEF4D59C88DE8BD7290EDF9DFA9C2ED5D7`) y escanea toda la carpeta con Windows Defender (`MpCmdRun.exe -Scan -ScanType 3`) confirmando **0 amenazas**.
4. **Flashear el firmware de recuperación:**
   - Cierra cualquier pestaña abierta de `sdcx-tech.com` para liberar el dispositivo HID.
   - Conecta el macropad directo a un puerto USB de la PC (en modo `Bootloader`, `VID_5566&PID_0009`).
   - Ejecuta el `k10n2_v106.exe` limpio como **Administrador**.
   - Inicia la actualización y **no desconectes el cable** hasta que aparezca **`Upgrade successful`**.
   - Desconecta y vuelve a conectar el cable USB.

---

### Resultado verificado
El dispositivo salió del modo `Bootloader` (`5566:0009`) y volvió a enumerar en Windows como **`USB\VID_0816&PID_2472`** (`SIDE-KEYBOARD`) con todas sus interfaces HID funcionales:

- **Teclado HID** (`MI_00&Col01`, `MI_01`)
- **Mouse HID** (`MI_00&Col02`)
- **Control del consumidor / Multimedia HID** (`MI_00&Col03`)
- **Controlador del sistema HID** (`MI_00&Col04`)
- **Interfaz de proveedor WebHID** (`MI_02`, `Usage Page 0xFF00 / Usage 0x02`)

Luego se conectó en [`https://www.sdcx-tech.com/`](https://www.sdcx-tech.com/) con Chrome/Edge y se configuraron correctamente las 10 teclas y las 2 perillas.

> **Recomendación:** Si el macropad ya funciona correctamente, **omite futuras actualizaciones de firmware en línea** desde `sdcx-tech.com` para evitar que vuelva a quedar en modo `Bootloader`.

---

## English

### Problem Summary
This guide documents how to recover a **10-key + 2 clickable rotary knobs + RGB** USB macropad (PCB silkscreen: **`SD014_K006_10Key_RGB_V1.0`**, date `2023-10-16`, configured via WebHID at [`sdcx-tech.com`](https://www.sdcx-tech.com/)) stuck permanently in **`Bootloader`** mode.

#### Observed Symptoms on Windows
- Windows detected the device with no driver errors (`HidUsb`, `ProblemCode: 0`), but strictly as a bootloader:
  - **Instance ID:** `USB\VID_5566&PID_0009\2021-01-15`
  - **Bus-reported description (`DEVPKEY_Device_BusReportedDeviceDesc`):** `Bootloader`
  - **HID interface:** single generic HID device (`HID\VID_5566&UP:0001_U:0000`)
- No HID keyboard or consumer/media control interfaces appeared, and neither keys nor knobs sent any input.

#### Root Cause
The main application firmware was corrupted or left incomplete (a common issue after an interrupted online firmware update on `sdcx-tech.com`), causing the MCU to stay in its proprietary HID bootloader (`5566:0009`).

> **Hardware check first:** Before flashing, inspect the PCB for flux residue/corrosion or stuck switches. On this macropad family, holding down the **1st and 3rd keys on the top row** while plugging in USB forces `Bootloader` mode.

---

### ⚠️ Critical Security Warning About `k10_n2_v106.rar`
The matching recovery package for this board (10 keys + 2 knobs, no USB hub) is hosted in [`Dongqian1618/Customized-keyboard-firmware`](https://github.com/Dongqian1618/Customized-keyboard-firmware) as **`k10_n2_v106.rar`**.

Inspecting the archive prior to execution revealed that **antivirus alerts are NOT a false positive**:

- `k10n2_v106.exe` (**4,591,104 bytes**) is infected by a real file-infector worm (`Worm:Win32/AutoRun`), blocked by Windows Defender.
- However, the infector left the **clean original updater executable** (`USBEndUser.exe`, **3,814,912 bytes**) inside the same `.rar` under the name `._cache_k10n2_v106.exe`:
  - **Clean binary SHA-256:** `A5EBED1B773C5A9446161F9A5B779DAEF4D59C88DE8BD7290EDF9DFA9C2ED5D7`

**Do NOT disable your antivirus to run the 4.59 MB `k10n2_v106.exe`.** Use only the clean original binary following the steps below.

---

### Step-by-Step Recovery

1. **Download and extract `k10_n2_v106.rar`** into a clean folder (do not run any executable yet).
2. **Delete the infected and redundant files:**
   - Delete the infected `k10n2_v106.exe` (4,591,104 bytes), `._cache_k10_n2.exe`, `._cache_k10_n2_v104.exe`, and the `.rar` archive.
   - Keep only these 3 files:
     - `._cache_k10n2_v106.exe` (`3,814,912` bytes)
     - `k10n2_v106.gini` (`28,896` bytes — firmware payload)
     - `settings.ini` (`22` bytes)
3. **Restore the clean updater filename and verify:**
   - Rename `._cache_k10n2_v106.exe` → **`k10n2_v106.exe`** (`USBEndUser.exe` looks for a `.gini` file sharing its base filename).
   - Verify SHA-256 (`A5EBED1B773C5A9446161F9A5B779DAEF4D59C88DE8BD7290EDF9DFA9C2ED5D7`) and scan the folder with Windows Defender (`MpCmdRun.exe -Scan -ScanType 3`) to confirm **0 threats**.
4. **Flash the recovery firmware:**
   - Close any open `sdcx-tech.com` tabs so the HID interface is free.
   - Plug the macropad directly into a PC USB port (in `Bootloader` state, `VID_5566&PID_0009`).
   - Run the clean `k10n2_v106.exe` as **Administrator**.
   - Start the upgrade and **do not unplug** until it displays **`Upgrade successful`**.
   - Unplug and reconnect the USB cable.

---

### Verified Result
The macropad exited `Bootloader` mode (`5566:0009`) and re-enumerated on Windows as **`USB\VID_0816&PID_2472`** (`SIDE-KEYBOARD`) with all standard HID interfaces restored:

- **HID Keyboard** (`MI_00&Col01`, `MI_01`)
- **HID Mouse** (`MI_00&Col02`)
- **HID Consumer / Media Control** (`MI_00&Col03`)
- **HID System Control** (`MI_00&Col04`)
- **WebHID Vendor Interface** (`MI_02`, `Usage Page 0xFF00 / Usage 0x02`)

It then connected normally on [`https://www.sdcx-tech.com/`](https://www.sdcx-tech.com/) via WebHID (Chrome/Edge) and all 10 keys and 2 rotary knobs were configured without issues.

> **Tip:** Once working properly, **skip future online firmware updates** on `sdcx-tech.com` to avoid getting stuck in `Bootloader` mode again.
