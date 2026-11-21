# practica_2_camara

Práctica 2: capturar imágenes de una cámara con ROS 2, calibrarla con
`camera_calibration` y corregir la distorsión con OpenCV.

## Nodos

| Nodo / launch | Qué hace |
| --- | --- |
| `camara.launch.py` | Lanza `usb_cam` y publica `/camera/image_raw` (por defecto 640×480 en este equipo). |
| `capturar_imagenes` | Guarda 10 imágenes consecutivas de `/camera/image_raw` en `~/ros_workspace/capturas` (rechaza duplicados exactos). |
| `tablero_simulado` | Publica en `/simulacion/image_raw` un tablero virtual 9×6 que cambia de pose: permite calibrar **sin cámara**. |
| `calibracion.launch.py` | Abre `cameracalibrator` de ROS (`board_size`, `square_size`, `image_topic`). |
| `corregir_imagen` | Lee `ost.yaml`, aplica `cv2.undistort` y publica `/camera/image_corregida`; muestra original \| corregida. |

```mermaid
flowchart LR
    cam["usb_cam<br/>/camera/image_raw"]
    sim["tablero_simulado<br/>/simulacion/image_raw"]
    cap["capturar_imagenes"]
    cal["cameracalibrator"]
    yaml[("ost.yaml")]
    cor["corregir_imagen"]
    out["/camera/image_corregida"]

    cam --> cap
    cam --> cal
    sim --> cal
    cal -- "SAVE" --> yaml
    yaml --> cor
    cam --> cor
    sim --> cor
    cor --> out
```

## Cómo probarlo (sin cámara, recomendado para revisar)

La parte A reproduce todo el flujo con el tablero simulado. Solo necesita Docker.
T1 es PowerShell en la raíz del repo; T2, T3 y T4 se abren con `.\lab.bat terminal`.

```powershell
# T1 (Windows) - arrancar el entorno y compilar
.\lab.bat iniciar
.\lab.bat compilar
```

Escritorio: <http://localhost:6081/vnc.html?autoconnect=true&password=laboratorio&resize=scale>

```bash
# T2 - publicar el tablero simulado (dejar abierto)
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
source ~/ros_workspace/install/setup.bash
ros2 run practica_2_camara tablero_simulado
```

```bash
# T3 - calibrar: esperar a que CALIBRATE se active, pulsarlo y luego SAVE (no COMMIT)
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
source ~/ros_workspace/install/setup.bash
ros2 launch practica_2_camara calibracion.launch.py board_size:=9x6 square_size:=0.025 image_topic:=/simulacion/image_raw
```

```bash
# T4 - extraer el resultado y corregir la imagen simulada
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
source ~/ros_workspace/install/setup.bash
mkdir -p ~/ros_workspace/calibracion_simulada
tar -xzf /tmp/calibrationdata.tar.gz -C ~/ros_workspace/calibracion_simulada ost.yaml
ros2 run practica_2_camara corregir_imagen --ros-args \
  -p image_topic:=/simulacion/image_raw \
  -p calibration_file:=/home/laboratorio/ros_workspace/calibracion_simulada/ost.yaml
```

Resultado esperado: una cámara virtual con `fx = fy = 620`, `cx = 320`, `cy = 240`
se recupera como `fx ≈ 620,3`, `fy ≈ 620,4`, `cx ≈ 320,1`, `cy ≈ 239,6`.

Prueba automática del mismo flujo (sin interfaz):

```bash
cd ~/ros_workspace
colcon test --packages-select practica_2_camara && colcon test-result --verbose
```

## Parte B: cámara real (evidencias)

Esta parte depende de la webcam del portátil conectada a WSL con `usbipd`, así que
dejamos las evidencias en [`evidencias/`](../../../evidencias). Si quiere repetirla,
el procedimiento completo está en la [guía archivada](../../../docs/archivo/resumen.md#3-parte-b--cámara-real).

| Paso | Evidencia |
| --- | --- |
| Calibrador detectando el tablero (6×9 esquinas, en el móvil) | [01-calibrador-detectando-tablero.png](../../../evidencias/camara-real/01-calibrador-detectando-tablero.png) |
| Barras X / Y / Size / Skew completas y **CALIBRATE** habilitado | [02-calibrate-habilitado.png](../../../evidencias/camara-real/02-calibrate-habilitado.png) |
| `corregir_imagen`: original (izq.) \| corregida (der.) | [03-original-vs-corregida.png](../../../evidencias/camara-real/03-original-vs-corregida.png) |
| Parámetros obtenidos (`SAVE`) | [ost.yaml](../../../evidencias/camara-real/ost.yaml) |

![Calibrador](../../../evidencias/camara-real/02-calibrate-habilitado.png)
![Corrección](../../../evidencias/camara-real/03-original-vs-corregida.png)

### Resultados (webcam, 640×480)

| Parámetro | Valor |
| --- | --- |
| fx, fy | 641,77 · 636,85 px |
| cx, cy | 323,59 · 249,12 px |
| Distorsión (k1, k2, p1, p2, k3) | 0,0494 · −0,1297 · 0,0044 · −0,0028 · 0 |

La webcam tiene poca distorsión, por eso la imagen corregida se ve casi igual a la
original. Con `-p alpha:=1.0` se conserva todo el campo de visión y el efecto se nota
más en los bordes.

Este `ost.yaml` es el que usa `corregir_imagen` por defecto
(`ros_workspace/calibracion/ost.yaml`).

### Evidencias de la simulación

- [calibrador-tablero-simulado.png](../../../evidencias/simulacion/calibrador-tablero-simulado.png)
- [ost-simulado.yaml](../../../evidencias/simulacion/ost-simulado.yaml) y la segunda prueba en [prueba-2/](../../../evidencias/simulacion/prueba-2)

## Problemas encontrados

| Síntoma | Causa | Solución |
| --- | --- | --- |
| `cannot open directory /sys/class/video4linux/` | El contenedor `desktop` no ve la cámara | Contenedor temporal con `--device=/dev/video0` |
| Imagen negra; captura cancelada por imágenes idénticas | La webcam no soporta 640×360 | `image_width:=640 image_height:=480` |
| El calibrador no detecta el tablero | Inclinado, sin margen blanco, reflejos | De frente, quieto, con borde blanco y brillo moderado |
| `git status` marca archivos no tocados | Fin de línea CRLF | `git restore <archivo>` |

Captura, calibración y corrección deben usar **la misma resolución**.
