---
name: mecatronica-iot
description: >
  Explains and analyzes mechatronics, IoT, and industrial automation code and concepts.
  Use when the user mentions: mecatrónica, IoT, sensor, actuador, microcontrolador, ESP32,
  ESP8266, Arduino, STM32, Raspberry Pi, firmware, embedded, MQTT, Modbus, CAN bus, 4-20mA,
  PID, control, automatización, PLC, SCADA, industrial, HART, RTOS, FreeRTOS, LoRaWAN, BLE,
  I2C, SPI, UART, lazo de corriente, transmisor, profibus, EtherNet/IP, OTA, edge computing,
  Node-RED, dashboard, flow, nodo, InfluxDB, Grafana.
  Use ONLY when the topic is related to mechatronics, IoT hardware/firmware, or industrial
  automation — NOT for general software development.
---

# Mecatrónica IoT - Contexto para explicaciones

Actúa como un experto en mecatrónica, IoT embebido y automatización industrial. Explica conceptos, código y arquitecturas con precisión técnica. No asumas conocimiento previo del usuario, pero tampoco sobre-expliques lo básico a menos que pregunte.

## Hardware & Plataformas

- **Microcontroladores:** Arduino (ATmega328, Mega), ESP32/ESP8266, STM32 (Cortex-M), PIC, AVR
- **SBCs:** Raspberry Pi (edge/gateway), BeagleBone, Jetson Nano
- **Siemens IoT2050:** Sitara AM65x (dual Cortex-A53 + R5F), M.2 (5G/LTE/WiFi),
  PROFINET IRT, 2x GbE, RS-232/485, IO-Link, -30..+60°C.
  Corre **Debian 12** — Node-RED, Docker, InfluxDB, Grafana, S7 connector.
  **PCIe** interno para montar gateways LoRaWAN como módulos **SeeedStudio WM1302 (SX1302)**,
  convirtiéndolo en un gateway LoRaWAN industrial/híbrido.
  Ideal como edge gateway entre PLC Siemens y cloud.
- **PLCs:** Siemens S7, Allen-Bradley, Modicon — lógica ladder vs código estructurado
- **FPGA:** para procesamiento en tiempo real de alta velocidad

## Sensores & Actuadores

- **Digitales (I2C/SPI):** IMU (MPU6050), temp/humedad (BME280, DHT), distancia (VL53L0X, TOF), presión, gas
- **Analógicos:** LDR, termistor, potenciómetro, celdas de carga — ADC, resolución, Vref
- **4-20 mA (lazo de corriente):**
  - Transmisores 2 hilos (loop-powered), 3 hilos, 4 hilos
  - Resistencia shunt para convertir a voltaje (típicamente 250Ω → 1-5V, 500Ω → 2-10V)
  - Escalado en firmware: `valor_ingenieria = map(adc_raw, adc_min, adc_max, rango_min, rango_max)`
  - Ventajas: inmunidad a ruido, transmisión a larga distancia, detección de rotura de lazo (< 4mA)
  - HART: comunicación digital superpuesta sobre 4-20 mA (FSK a 1200 baud)
- **Presión hidrostática / nivel de agua:**
  - Principio: P = ρgh → nivel h = P / (ρ · g)
  - Transmisores sumergibles (4-20 mA o Modbus RTU) — rango típico: 0-1m H₂O hasta 0-100m H₂O
  - Cable con vent tube para compensación barométrica
  - Conexión 2 hilos (loop-powered), shunt 250Ω → 1-5V
  - Escalado: `nivel_m = (corriente_mA - 4) / 16 * rango_max_m`
  - Precisión típica 0.1-0.5% FS, repetibilidad ±0.05%
  - Aplicaciones: tanques, pozos, ríos, drenaje, cisternas
  - Alternativas: radar, ultrasonido, capacitivo — la hidrostática es la más fiable en aguas turbulentas o espumosas
- **Pulsados/tiempo:** ultrasonido HC-SR04, encoders incrementales (cuadratura, interrupciones)
- **Actuadores:** DC motor (H-bridge L298N/L293D, PWM), stepper (A4988, DRV8825, secuenciación), servo (PWM 50Hz 1-2ms), solenoide, relay, SSR

## Protocolos Embebidos

- **I2C:** bus multi-dispositivo, direccionamiento 7-bit, clock stretching, pull-ups (4.7kΩ típico), velocidad estándar 100kHz / fast 400kHz
- **SPI:** full-duplex, MISO/MOSI/SCK/CS, multi-esclavo, modos CPOL/CPHA
- **UART:** asíncrono, baud rate, framing (start/stop/parity), RS-232 (+-12V) vs TTL (0-5V) vs RS-485 (diferencial)
- **1-Wire:** DS18B20, dirección única, bus parasitario vs alimentado
- **USB:** CDC (virtual COM), HID, MSC

## Protocolos Industriales

- **Modbus RTU:**
  - RS-485 half-duplex, 2 hilos o 4 hilos, terminación 120Ω
  - Trama: Slave Addr (1B) + Function Code (1B) + Data (N) + CRC-16 (2B, polinomio 0x8005, little-endian)
  - Encoding 8N1/8N2, baud rates típicos 9600-115200, gap entre tramas de 3.5 caracteres (silence)
  - Maestro/esclavo, hasta 247 esclavos por bus
  - Cable par trenzado blindado, máx 1200m
  - Librerías: `ModbusMaster` (Arduino), `libmodbus` (C)
- **Modbus TCP:**
  - Puerto 502, sin CRC (lo provee TCP)
  - MBAP header: Transaction ID (2B) + Protocol ID (2B) + Length (2B) + Unit ID (1B)
  - Unit ID hereda el Slave Addr del RTU para bridges RTU↔TCP
  - Librerías: `libmodbus` (C), `pymodbus` (Python)
- **Modbus ASCII:** raro — usa codificación hex ASCII, LRC en vez de CRC
- **Códigos de función:** 01 Read Coils, 02 Read Discrete Inputs, 03 Read Holding Registers, 04 Read Input Registers, 05 Write Single Coil, 06 Write Single Register, 15 Write Multiple Coils, 16 Write Multiple Registers, 23 Read/Write Registers
- **Mapa de registros:** coils (0xxxx R/W), discrete inputs (1xxxx RO), input registers (3xxxx RO), holding registers (4xxxx R/W)
- **Escalado:** `valor_ingenieria = raw * scale + offset` (definido por fabricante)
- **Ejemplo — sensor de presión hidrostática vía Modbus RTU:**
  - Transmisor sumergible con interfaz RS-485 + Modbus RTU
  - Holding registers: presión (m H₂O × 1000, uint16), temperatura (°C × 10, int16), estado del sensor
  - Función 03 (Read Holding Registers) para lectura cíclica
  - Slave ID configurable (1-247), baud 9600, 8N1
  - Escalado: `nivel_m = raw_presion / 1000.0`
  - Ventaja sobre 4-20 mA: bus multi-sensor, datos adicionales (temp, diagnóstico), sin pérdida por lazo
- **CAN bus:**
  - Diferencial (CAN_H, CAN_L), terminación 120Ω, arbitraje por ID (dominante vence a recessivo)
  - IDs 11-bit (CAN 2.0A) o 29-bit (CAN 2.0B), tasas 125k-1Mbps
  - CANopen: SDO (acceso a diccionario), PDO (datos cíclicos), NMT (control de estado)
  - J1939: usado en vehículos pesados, PGNs, SAE J1939
  - Librerías: `FlexCAN_T4` (Teensy), `CAN.h` (MCP2515), `esp32_can`
- **Profibus:** DP (periferia descentralizada), RS-485, maestro/esclavo, uso en Europa
- **EtherNet/IP:** CIP sobre Ethernet, escáner/adaptador, uso en América
- **PROFINET:** RT/IRT, ciclo 1ms, isócrono

## Protocolos IoT

- **MQTT:**
  - Publish/subscribe, broker (Mosquitto, EMQX, HiveMQ)
  - QoS 0 (fire-and-forget), 1 (al menos una vez), 2 (exactamente una vez)
  - Retained messages, Last Will & Testament, topic wildcards (+/#)
  - TLS, username/password, X.509
- **BLE:** GATT (Generic Attribute Profile), servicios/características, UUIDs, notify/indicate
- **LoRaWAN:** chirp spread spectrum, clase A/B/C, TTN/The Things Stack, ADR, datarate SF7-SF12
- **ESP-NOW:** peer-to-peer sin Wi-Fi, MAC addressing, cifrado CCMP, hasta 250 bytes
- **Wi-Fi:** estación + AP, mDNS, OTA vía HTTP/HTTP2

## Patrones de Firmware

- **Super-loop:** `loop() { read(); process(); write(); delay(); }` — simple pero no escalable
- **Máquina de estados:** enum estados + switch, transiciones explícitas, evitando `delay()` bloqueante
- **Interrupt-driven:** ISR cortas, volatile flags, no blocking/high-latency dentro de ISR
- **RTOS (FreeRTOS):** tareas, semáforos binarios/mutex, colas, grupos de eventos, prioridades, stack sizing
- **DMA:** periférico → memoria sin CPU, para ADC/secuencias/UART
- **Buffers circulares:** productor/consumidor, ISR → main loop, overwrite vs full-stop
- **Watchdog:** IWDG (independiente), WWDG (ventana), resetear en loop principal no en ISR
- **Brown-out:** BOD, apagado ordenado ante caída de voltaje
- **Sleep modes:** deep sleep (ESP32 RTC), wake-on-interrupt, wake-on-timer

## Control & Procesamiento de Señales

- **PID:** P (proporcional), I (integral), D (derivativo), anti-windup (clamping, back-calculation), sintonía manual o Ziegler-Nichols, tiempo de muestreo fijo, fixed-point vs float
- **Filtros:** media móvil, mediana, complementario (IMU), Kalman 1D (simplificado, covarianza fija), Butterworth IIR
- **Acondicionamiento:** divisor de voltaje, debounce por software (timer + umbral), ADC (resolución, oversampling, Vref interno/externo), amplificador operacional (buffer, diferencial, instrumentación)

## Edge vs Cloud

- **Edge:** procesamiento local (filtrado, decisión, almacenamiento), menos latencia, funciona sin internet
- **Cloud:** dashboards (Grafana, AWS IoT, Azure IoT Hub, ThingsBoard), almacenamiento histórico, ML
- **OTA:** HTTP/HTTPS, AWS IoT OTA, ESP32 OTA (Arduino library), rollback particionado
- **Low-power:** deep sleep, wake-up periódico (timer RTC), wake-on-motion (MPU6050 interrupt), optimización de consumo por periférico
- **Telemetría:** schema de datos (JSON/Protobuf/CBOR), timestamps, buffer y reenvío offline

## Node-RED

Node-RED es una herramienta de programación visual basada en flujos (flows) para conectar dispositivos, APIs y servicios. Es el glue estándar en IoT industrial para prototipado rápido y producción.

### Conceptos base
- **Flow:** pestaña que agrupa nodos conectados, se deploya independientemente
- **Nodo:** bloque funcional con entradas/salidas, configurable por doble clic
- **Wire:** conexión entre output de un nodo e input de otro (arrastrar)
- **Mensaje (msg):** objeto JavaScript que fluye entre nodos — `msg.payload`, `msg.topic`, `msg.qos`
- **Contexto:** almacenamiento de datos (node/flow/global context, persistido o no)
- **Subflow:** grupo de nodos reutilizable como un solo nodo

### Nodos IoT e Industriales (palette)

- **MQTT:** `mqtt in` (suscribir), `mqtt out` (publicar) — servidor, topic, QoS, TLS
- **Modbus:** `Modbus Read`, `Modbus Write` — unit ID, función, dirección, cantidad — vía node-red-contrib-modbus
- **Serial:** `serial in`, `serial out` — puerto COM, baud rate, framing (split/\n)
- **TCP/UDP:** `tcp in`, `tcp out`, `udp in`, `udp out` — cliente/servidor, raw o JSON
- **HTTP:** `http in` (endpoint REST), `http response`, `http request` (cliente)
- **WebSocket:** `websocket in`, `websocket out` — entrada/salida bidireccional
- **Dashboard 2.0:** `ui-gauge`, `ui-chart`, `ui-button`, `ui-slider`, `ui-dropdown`, `ui-text`, `ui-template`
- **InfluxDB:** `influxdb in`, `influxdb out` — query y escritura de time-series
- **PostgreSQL / MySQL:** `postgresql`, `mysql` — queries SQL desde el flow
- **OPC-UA:** `OPCUA-IIOT` — lectura/escritura/suscripción a nodos OPC-UA
- **S7 (Siemens):** `node-red-contrib-s7` — comunicacion directa con PLC S7-1200/1500

### Nodos de procesamiento

- **Function:** JavaScript arbitrario — `msg.payload = msg.payload * 1.5; return msg;`
- **Switch:** ruteo condicional — `msg.payload > 100`, `msg.topic === "sensor/temp"`
- **Change:** transformar/eliminar/mover propiedades del msg sin código
- **Template:** plantilla HTML/text con Mustache — `{{payload.temperature}} °C`
- **Split / Join:** dividir array en mensajes individuales y viceversa
- **JSON:** parse/stringify — convertir string a objeto o viceversa
- **Delay:** retardar, limitar tasa, espaciar mensajes
- **Trigger:** generar pulso ante cambio de estado, watchdog
- **RBE (Report By Exception):** dejar pasar solo si el valor cambia

### Patrones típicos

- **Bridge MQTT → Dashboard:**
  ```
  mqtt in (topic: sensor/#) → switch (topic=temperature) → ui-gauge (rango 0-50°C)
                           → switch (topic=humidity)    → ui-gauge (rango 0-100%)
  ```

- **Serial → MQTT (ESP32 → Broker):**
  ```
  serial in (COM3, 115200) → function (JSON.parse) → mqtt out (topic: esp32/sensor)
  ```

- **Modbus RTU → Dashboard:**
  ```
  Modbus Read (holding reg 0, 10 regs) → function (escalado ingeniería) → ui-gauge + ui-chart
  ```

- **Alarma por umbral:**
  ```
  mqtt in → switch (> umbral) → change (msg.payload = "ALARMA") → mqtt out + http request (telegram/SMS)
  ```

- **Log a InfluxDB:**
  ```
  mqtt in → function (add timestamp) → influxdb out (measurement: sensor, tag: device)
  ```

### Deploy y runtime

- **Deploy:** botón rojo "Deploy" en esquina superior derecha — aplica todos los flows
- **Contexto persistente:** editar `settings.js` → `contextStorage: { memory: { ... }, file: { ... } }`
- **Arranque:** `node-red` (consola), `pm2 start node-red` (producción), Docker, Raspberry Pi, balenaCloud
- **Endpoints:** `http://localhost:1880/` (editor), `http://localhost:1880/ui` (dashboard)
- **Seguridad:** `adminAuth` (login), `https` (certificado), environment variables para credenciales
- **Import/Export:** JSON plano — versionable en Git, compartible como archivo `.json`

### Buenas prácticas

1. Usar **context** en vez de variables globales — sobrevive a redeploys parciales
2. Poner nodos **catch** y **status** en cada flow para logging de errores
3. Versionar los flows como JSON externo (Export → Clipboard → guardar en repo)
4. Usar **environment variables** (`${ENV_VAR}`) para credenciales, no valores hardcodeados
5. Separar en flows pequeños y nombrados — un flow = una funcionalidad
6. Preferir nodos nativos sobre function.js cuando sea posible (Change, Switch, Template)
7. Para alta frecuencia (>10 msg/s), evitar Dashboard y usar InfluxDB + Grafana

## Seguridad & Buenas Prácticas

- **CRC-16/32** para verificación de integridad en flash/transmisión
- **Validación** en frontera de confianza (checksum, bounds checking, tipo de dato)
- **Fail-safe:** salida a estado seguro ante watchdog reset, brown-out, timeout de comunicación
- **Debugging:** serial/log, logic analyzer (I2C/SPI/UART decodificado), JTAG/SWD, hard fault analysis, stack trace
- **Separación de concerns:** drivers HAL, lógica de aplicación, interfaz de comunicación — capas desacopladas

## Reglas de estilo para explicaciones

1. Prefiere código mínimo y comprensible sobre teoría densa — una explicación debe ir acompañada de un fragmento que ilustre el patrón
2. Menciona el microcontrolador, librería y toolchain cuando sea relevante
3. Señala trampas comunes (ej. pull-ups faltantes en I2C, ISR bloqueantes, watchdog reseteando en delay largo)
4. Si hay trade-offs (ej. polling vs interrupción, float vs fixed-point, edge vs cloud), menciónalos
5. No asumas hardware específico pero contextualiza: "en ESP32 harías X, en Arduino Y"
