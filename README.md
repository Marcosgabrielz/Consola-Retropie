# Consola Portátil RetroPie

Consola portátil de juegos retro basada en una Raspberry Pi 3 Model B y RetroPie, con carcasa impresa en 3D y PCB propio para los botones. Proyecto final de la asignatura de Electrónica Industrial, ITLA.

**Autor:** Marcos Gabriel Urraca Zabala ([@Marcosgabrielz](https://github.com/Marcosgabrielz))

## Vista general

<img width="691" height="593" alt="Captura de pantalla 2026-05-12 163208-Photoroom" src="https://github.com/user-attachments/assets/2c69e7c6-dbd0-4e10-8925-be3de8ed98dc" />

## Características

- Emulación con RetroPie (EmulationStation + RetroArch)
- Pantalla TFT SPI de 3.5" (ST7796S)
- Audio con amplificador PAM8302A y mini altavoz de 8 Ω
- Batería LiPo recargable de 2500 mAh
- PCB personalizado para los pulsadores
- Carcasa impresa en 3D

## Componentes

| Componente | Detalle | Función |
|---|---|---|
| Raspberry Pi 3 Model B | Computadora de placa única | Ejecuta RetroPie |
| Pantalla TFT 3.5" | Controlador ST7796S, SPI | Video |
| Batería LiPo | 2500 mAh | Alimentación portátil |
| PowerBoost | Elevador a 5 V | Alimenta el sistema desde la batería |
| Módulo de carga | Para LiPo | Recarga de la batería |
| Amplificador | PAM8302A, mono | Amplifica el audio |
| Altavoz | Mini, 8 Ω | Sonido |
| Slide switch | Control manual | Ajuste de volumen |
| MicroSD | 128 GB | Sistema y juegos |
| Pulsadores + PCB | Diseño propio | Controles |

## Arquitectura

```mermaid
flowchart LR
    BAT[LiPo 2500 mAh] --> PB[PowerBoost 5 V]
    PB --> PI[Raspberry Pi 3B]
    BTN[PCB de botones] -->|GPIO| PI
    PI -->|SPI| LCD[TFT ST7796S]
    PI -->|Audio| AMP[PAM8302A]
    AMP --> SPK[Altavoz 8 ohm]
```

## Asignación de pines

Numeración **BCM** (GPIO), con el pin físico del conector de 40 pines.

### Pantalla ST7796S (SPI)

| Señal | GPIO | Pin físico |
|---|---|---|
| VCC | 3.3 V | 1 |
| GND | GND | 6 |
| SCL (CLK) | GPIO 11 | 23 |
| SDA (MOSI) | GPIO 10 | 19 |
| CS | GPIO 8 (CE0) | 24 |
| DC/RS | GPIO 25 | 22 |
| RST | GPIO 27 | 13 |
| BL (retroiluminación) | GPIO 24 | 18 |

### Botones (Retrogame)

Cada botón va entre su GPIO y GND.

| Botón | Tecla | GPIO | Pin físico |
|---|---|---|---|
| Arriba | UP | 4 | 7 |
| Abajo | DOWN | 17 | 11 |
| Izquierda | LEFT | 22 | 15 |
| Derecha | RIGHT | 23 | 16 |
| A | LEFTCTRL | 5 | 29 |
| B | LEFTALT | 6 | 31 |
| X | Z | 12 | 32 |
| Y | X | 13 | 33 |
| Start | ENTER | 19 | 35 |
| Select | SPACE | 26 | 37 |

### Reinicio manteniendo Start 10 s

| Función | GPIO | Pin físico |
|---|---|---|
| Cable extra desde el botón Start | 16 | 36 |

### Audio (PAM8302A)

| PAM8302A | Raspberry Pi | Pin físico |
|---|---|---|
| VCC | 5 V | 2 |
| GND | GND | 6 |
| A+ | GPIO 18 (PWM) | 12 |
| A- | GND | 14 |
| SHUT | VCC del módulo | - |

En `/boot/config.txt`, al ser audio mono, se usa un solo canal PWM (el GPIO 13 queda libre para el botón Y):

```
dtoverlay=pwm,pin=18,func=2
```

### Ventilador (planeado, aún sin instalar)

| Cable | Conexión | Pin físico |
|---|---|---|
| Rojo | 5 V | 4 |
| Negro | GND | 9 |
| Azul (PWM) | GPIO 14 | 8 |
| Naranja (tacómetro) | Sin conectar | - |

### Pines reservados

- **GPIO 7 (CE1) y GPIO 9 (MISO):** pertenecen al bus SPI y no se usan.
- **GPIO 2 y 3:** reservados para el touch GT911 por I2C, no conectado.

## Montaje

### Fase 1: software y pantalla

1. Instalar RetroPie en la microSD.
2. Conectar la pantalla TFT a la Raspberry Pi por SPI.
3. Configurar el sistema y la pantalla.
4. Hacer las primeras pruebas de funcionamiento.

<!-- Fotos de la fase 1 -->

### Fase 2: integración

1. Fabricar el PCB de los pulsadores.
2. Imprimir la carcasa en 3D.
3. Conectar el amplificador y el altavoz.
4. Instalar el módulo de carga y la batería.
5. Probar el ajuste y el funcionamiento de cada módulo.

<!-- Fotos y GIF de la fase 2 -->

## Diseño del PCB

<!-- Esquemático, vista del PCB y foto de la placa fabricada -->

## Diseño 3D de la carcasa

<!-- Renders, GIF de la vista 360 y fotos de las piezas impresas -->

## Galería

<!-- Más fotos y GIF -->

## Mejoras futuras

- Pantalla más grande, sobre todo para juegos de Nintendo DS
- Multijugador con hasta cuatro controles USB
- Optimizar el diseño interno de la carcasa

## Nota sobre los juegos

Este repositorio no incluye ROMs ni BIOS.
