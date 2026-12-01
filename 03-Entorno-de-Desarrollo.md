# 3. Entorno de desarrollo

## Secuencia

```mermaid
flowchart TD
    W[Windows: venv Python 3.10 + xArm SDK<br/>MATLAB pyenv OutOfProcess] --> U[Ubuntu en la laptop]
    U --> M[MATLAB R2026a: raspi falla<br/>libcamera 0.8 vs 0.7]
    M --> M2[MATLAB R2026b + parche g++ / lc_compat.h]
    M2 --> N[Red laptop-robot<br/>driver r8125]
    N --> P[Pi: eth0 al robot + Python 3.10 con uv]
```

## 1. Primer arranque (Windows)

- Entorno virtual de **Python 3.10** con `xarm-python-sdk`. La creación del venv fallaba por el antivirus.
- MATLAB llama al SDK con `pyenv`. MATLAB se cerraba solo: los hilos del SDK chocaban con la redirección de salida de Python dentro del proceso de MATLAB. **Solución:** `pyenv('ExecutionMode','OutOfProcess')`.
- Primeros scripts: mover el brazo por varias posiciones cartesianas y regresar a HOME.

## 2. MATLAB R2026a → R2026b

- `raspi()` compila en la Pi un servidor de E/S en C/C++. El de **R2026a** espera **libcamera 0.7**; Raspberry Pi OS Trixie trae **0.8**. Síntoma: *"Transport layer object is corrupted"*.
- Copiar libcamera 0.7 no sirve (ABI incompatible).
- **Solución:** R2026b en `/usr/local/MATLAB/R2026b` (R2026a desinstalado) + un envoltorio de `g++` y un encabezado `lc_compat.h` en la Pi + `apt-mark hold` para que libcamera no se actualice.
- Toolboxes: Raspberry Pi Blockset, visión, MATLAB Coder, procesamiento de señales.
- Reflashear la Pi con Bookworm quedó como plan B; ya no hizo falta.

> Pendiente para el repo: copiar el texto real de `/usr/local/bin/g++` y `/usr/local/include/lc_compat.h` de la Pi.

## 3. Red laptop ↔ robot (etapa 1)

- La NIC Killer E3000 (Realtek `10ec:3000`) no levantaba enlace (*carrier 0*) con el driver `r8169`.
- **Solución:** regla udev, driver `r8125-dkms` y bloquear `r8169` (blacklist).
- Laptop con IP fija `192.168.1.100/24`; robot en `192.168.1.171`.

## 4. Cámara desde MATLAB

- `raspi()` sin argumentos usa la configuración guardada (IP, usuario, contraseña).
- MATLAB usa el formato **YUYV**, no MJPG. Por eso 1024×768 fallaba aunque la cámara lo anuncia. Verificar con:
  ```bash
  v4l2-ctl -d /dev/video0 --list-formats-ext
  ```
- Resoluciones YUYV que sí funcionan: 640×480 a 30 fps, 800×600, 1280×960 y **1600×1200 a 5 fps** (la final).
- Si `/dev/video0` sale ocupado: el proceso `mwUnifiedSrvr` de una sesión anterior retiene la cámara. Usar `clear cam r` y reintentar.

## 5. La Pi como controlador (etapa 2)

```bash
# Robot por cable en eth0; Wi-Fi queda para SSH e internet
sudo nmcli con add type ethernet ifname eth0 con-name robot \
  ipv4.method manual ipv4.addresses 192.168.1.50/24 \
  ipv4.never-default yes ipv6.method disabled connection.autoconnect-priority 10
sudo nmcli con up robot

# Python 3.10 en paralelo al 3.13 del sistema
curl -LsSf https://astral.sh/uv/install.sh | sh
uv python install 3.10
mkdir -p ~/pickplace && cd ~/pickplace
uv venv --python 3.10 .venv && source .venv/bin/activate
uv pip install xarm-python-sdk
```

- La IP de Wi‑Fi de la Pi cambia por DHCP (pasó de `.246` a `.210`). Revisar con `hostname -I`.
- Correr los `.elf` **sin `sudo`** (usuario en el grupo `video`), para que los `.txt` no queden con dueño `root`.
- **No subir contraseñas al repo:** usar `setenv('PI_PASS', '...')` o `TU_PASSWORD` como marcador.
