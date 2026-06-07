# Mapa de Pines — AGV Firmware

## 1. Análisis de Conflictos (STM32F446RE)

Se identificaron y corrigieron los siguientes conflictos en el mapa propuesto:

### Conflicto 1: Pines de dirección de motor vs canales ADC
- **Propuesto**: PC0–PC3 para dirección de motor (GPIO out)
- **Problema**: PC0–PC3 son ADC1_IN10–IN13, los únicos canales ADC disponibles
  para completar los 8 canales del QTR-8 (los otros canales ADC en PA/PB están
  ocupados por encoders y USART2).
- **Solución**: Mover los 4 pines de dirección de motor a **PB10, PB12, PB13, PB14**
  (GPIO libres, sin función alternativa en conflicto con lo que usamos).

### Conflicto 2: PC4/PC5 como ADC para QTR-8
- **Propuesto original**: PC4, PC5 para XSHUT; PA4, PA5, PB0, PC1 para QTR-8
- **Nota**: Con la corrección anterior, el QTR-8 usa PA4, PA5, PB0, PB1, PC0–PC3
  (8 canales exactos). PC4/PC5 quedan libres para XSHUT. ✓

### Conflicto 3: Servo pins (TIM1 PA8/PA9)
- Eliminados del diseño (no se usan servos en esta versión).

---

## 2. STM32F446RE — Pinout Validado

### Encoders en Cuadratura

| Función | Pin | AF | Timer | Notas |
|---------|-----|----|-------|-------|
| Encoder Izq CH1 | PA0 | AF1 | TIM2_CH1 | Encoder mode |
| Encoder Izq CH2 | PA1 | AF1 | TIM2_CH2 | Encoder mode |
| Encoder Der CH1 | PA6 | AF2 | TIM3_CH1 | Encoder mode |
| Encoder Der CH2 | PA7 | AF2 | TIM3_CH2 | Encoder mode |

### PWM Motores

| Función | Pin | AF | Timer | Frecuencia |
|---------|-----|----|-------|-----------|
| PWM Motor Izq | PB6 | AF2 | TIM4_CH1 | 20 kHz |
| PWM Motor Der | PB7 | AF2 | TIM4_CH2 | 20 kHz |

### Pines de Dirección Motor (GPIO Output, sin pull)

| Función | Pin | Nivel lógico |
|---------|-----|-------------|
| Motor Izq — IN1 | PB10 | 0/1 |
| Motor Izq — IN2 | PB12 | 0/1 |
| Motor Der — IN1 | PB13 | 0/1 |
| Motor Der — IN2 | PB14 | 0/1 |

**Lógica de dirección (tipo L298N / TB6612):**

| IN1 | IN2 | Comportamiento |
|-----|-----|----------------|
| 1 | 0 | Avanzar |
| 0 | 1 | Reversa |
| 0 | 0 | Corte libre (stop) |
| 1 | 1 | Freno activo (brake) |

### I²C — IMU + Láseres

| Función | Pin | AF | Periférico |
|---------|-----|----|-----------|
| SCL | PB8 | AF4 | I2C1_SCL |
| SDA | PB9 | AF4 | I2C1_SDA |

Dispositivos en el bus I²C1:
- MPU-6050 → dirección 0x68 (AD0=GND) o 0x69 (AD0=VCC)
- VL53L0X × 4 → dirección de fábrica 0x29, se reasignan a 0x30–0x33 por XSHUT al boot

### XSHUT Láseres VL53L0X (GPIO Output, iniciar en LOW para desactivar)

| Función | Pin | Dirección asignada tras boot |
|---------|-----|------------------------------|
| XSHUT Láser Frontal Izq | PC4 | 0x30 |
| XSHUT Láser Frontal Der | PC5 | 0x31 |
| XSHUT Láser Lateral Izq | PC10 | 0x32 |
| XSHUT Láser Lateral Der | PC11 | 0x33 |

### QTR-8 — ADC1 DMA (8 canales, modo scan)

| Sensor | Pin | Canal ADC1 | Orden conversión |
|--------|-----|-----------|-----------------|
| QTR S0 | PA4 | IN4 | 1° |
| QTR S1 | PA5 | IN5 | 2° |
| QTR S2 | PB0 | IN8 | 3° |
| QTR S3 | PB1 | IN9 | 4° |
| QTR S4 | PC0 | IN10 | 5° |
| QTR S5 | PC1 | IN11 | 6° |
| QTR S6 | PC2 | IN12 | 7° |
| QTR S7 | PC3 | IN13 | 8° |

DMA: ADC1 → DMA2 Stream 0 Channel 0, modo circular, buffer[8] de uint16_t.

### UART

| Función | Pin | AF | Periférico | Baudrate |
|---------|-----|----|-----------|---------|
| TX a ESP32 | PC6 | AF8 | USART6_TX | 115200 |
| RX desde ESP32 | PC7 | AF8 | USART6_RX | 115200 |
| TX debug (ST-Link) | PA2 | AF7 | USART2_TX | 115200 |
| RX debug (ST-Link) | PA3 | AF7 | USART2_RX | 115200 |

USART6 RX usa DMA2 Stream 1 Channel 5, modo circular, para recepción no bloqueante.

### Reservado para expansión futura

| Función | Pin | Nota |
|---------|-----|------|
| TIM1_CH1 | PA8 | Libre (servo / encoder futuro) |
| TIM1_CH2 | PA9 | Libre |

---

## 3. ESP32-S3 — Pinout Validado

| Función | GPIO | Notas |
|---------|------|-------|
| UART TX → STM32 PC7 | GPIO17 | UART2 en ESP-IDF |
| UART RX ← STM32 PC6 | GPIO18 | UART2 en ESP-IDF |
| OLED SDA | GPIO8 | I2C Wire (no es strapping pin) |
| OLED SCL | GPIO9 | I2C Wire (no es strapping pin) |
| GPIO4 (libre) | GPIO4 | Libre — futuro: divisor para batería de motores |

**Pines de strapping evitados para funciones críticas:**
GPIO0, GPIO3, GPIO45, GPIO46 → no usados para UART/I2C/ADC.

---

## 4. Configuración CubeMX — Paso a Paso

### 4.1 Crear proyecto nuevo

1. Abrir STM32CubeMX → **New Project**
2. Buscar `STM32F446RETx` → seleccionar **Nucleo-F446RE**
3. En **Project Manager** → **Project**:
   - Project Name: `firmware_stm32`
   - Project Location: `<ruta>/firmware_stm32`
   - Toolchain/IDE: **CMake** ← importante para VSCode

### 4.2 RCC (Reloj)

- **RCC** → High Speed Clock (HSE): **Crystal/Ceramic Resonator**
- **Clock Configuration** → configurar PLL:
  - Input frequency: 8 MHz (oscilador Nucleo)
  - HCLK = 180 MHz
  - PLL Source: HSE
  - /M = 4, ×N = 180, /P = 2
  - APB1 Prescaler = /4 → PCLK1 = 45 MHz → TIM clock APB1 = 90 MHz
  - APB2 Prescaler = /2 → PCLK2 = 90 MHz → TIM clock APB2 = 180 MHz

### 4.3 TIM2 — Encoder Izquierdo

- **Timers → TIM2**
  - Combined Channels: **Encoder Mode**
  - Counter Period (ARR): `65535`
  - Prescaler: `0`
- **TIM2** → **GPIO Settings**: PA0 → TIM2_CH1, PA1 → TIM2_CH2
- **TIM2** → **NVIC Settings**: habilitar `TIM2 global interrupt` si se necesita

### 4.4 TIM3 — Encoder Derecho

- **Timers → TIM3**: igual que TIM2
- GPIO: PA6 → TIM3_CH1, PA7 → TIM3_CH2

### 4.5 TIM4 — PWM Motores (20 kHz)

- **Timers → TIM4**
  - Clock source: **Internal Clock**
  - Channel 1: **PWM Generation CH1**
  - Channel 2: **PWM Generation CH2**
  - Prescaler: `0`
  - Counter Period (ARR): `4499`
    *(90 MHz / 1 / 4500 = 20 kHz)*
  - Pulse CH1 y CH2: `0` (duty inicial 0%)
  - PWM Mode: **PWM Mode 1**
- GPIO: PB6 → TIM4_CH1, PB7 → TIM4_CH2

### 4.6 TIM6 — Loop de Control (1 kHz)

- **Timers → TIM6**
  - Activated: ✓
  - Prescaler: `89`  *(90 MHz / 90 = 1 MHz)*
  - Counter Period (ARR): `999` *(1 MHz / 1000 = 1 kHz)*
  - auto-reload preload: **Enable**
- **TIM6 → NVIC**: habilitar `TIM6 global interrupt`

### 4.7 I2C1 — IMU + Láseres

- **Connectivity → I2C1**
  - Mode: **I2C**
  - Speed Mode: **Fast Mode** (400 kHz)
  - Rise Time: `100` ns, Fall Time: `10` ns
- GPIO: PB8 → I2C1_SCL, PB9 → I2C1_SDA

### 4.8 USART6 — Comunicación con ESP32

- **Connectivity → USART6**
  - Mode: **Asynchronous**
  - Baud Rate: `115200`
  - Word Length: **8 bits**, Parity: **None**, Stop Bits: **1**
- **DMA Settings** → Add → USART6_RX:
  - DMA Request: USART6_RX
  - Stream: DMA2 Stream 1
  - Direction: Peripheral to Memory
  - Mode: **Circular**
- GPIO: PC6 → USART6_TX, PC7 → USART6_RX

### 4.9 USART2 — Debug (ST-Link VCP)

- **Connectivity → USART2**
  - Mode: **Asynchronous**
  - Baud Rate: `115200`
- GPIO: PA2 → USART2_TX, PA3 → USART2_RX (configurados automáticamente en Nucleo)

### 4.10 ADC1 — QTR-8 con DMA

- **Analog → ADC1**
  - IN4, IN5, IN8, IN9, IN10, IN11, IN12, IN13: todos **IN - Single ended**
  - ADC Settings:
    - Scan Conversion Mode: **Enabled**
    - Continuous Conversion Mode: **Enabled**
    - DMA Continuous Requests: **Enabled**
    - End of Conversion Selection: **End of Sequence**
  - Rank order: IN4→IN5→IN8→IN9→IN10→IN11→IN12→IN13 (1° a 8°)
  - Sampling Time para todos: **480 Cycles**
- **DMA Settings** → Add → ADC1:
  - DMA Request: ADC1
  - Stream: DMA2 Stream 0
  - Direction: Peripheral to Memory
  - Mode: **Circular**
  - Data Width: Half Word (16 bits)

### 4.11 GPIO — Pines de Dirección de Motor

En la vista de pines del chip, hacer clic en cada pin y configurar:

| Pin | Modo | Label sugerida |
|-----|------|----------------|
| PB10 | GPIO_Output | MOT_IZQ_IN1 |
| PB12 | GPIO_Output | MOT_IZQ_IN2 |
| PB13 | GPIO_Output | MOT_DER_IN1 |
| PB14 | GPIO_Output | MOT_DER_IN2 |
| PC4 | GPIO_Output | XSHUT_0 |
| PC5 | GPIO_Output | XSHUT_1 |
| PC10 | GPIO_Output | XSHUT_2 |
| PC11 | GPIO_Output | XSHUT_3 |

Todos: Output level = **Low**, Output type = **Push-Pull**, Pull = **No pull-up/pull-down**,
Speed = **Low**.

### 4.12 Generar código

- **Project Manager → Code Generator**:
  - [x] Generate peripheral initialization as a pair of .c/.h files per peripheral
  - [x] Keep user code when re-generating
- Click **GENERATE CODE**
- Abrir `CMakeLists.txt` generado en VSCode con la extensión **STM32 VS Code Extension**
  (o abrirlo manualmente y compilar con `cmake -B build && cmake --build build`)

### 4.13 Integrar con PlatformIO (alternativa)

Después de generar con CubeMX, copiar las carpetas `Core/` y `Drivers/` al directorio
`firmware_stm32/` y ajustar el `platformio.ini` para que las incluya (ver README.md
del proyecto STM32).
