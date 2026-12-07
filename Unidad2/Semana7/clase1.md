# SISTEMAS DIGITALES
## Apuntes de clase – Unidad 2

**Asignatura:** Sistemas Digitales

---

# Semana 7 – Unidad 2 – Clase 1: Interfaces de comunicación serial en ESP32

**Fecha:** 01/12/2026

## 1.1. Comunicación serial UART

UART (*Universal Asynchronous Receiver/Transmitter*) es una interfaz de comunicación serial asíncrona. Permite transmitir información bit a bit entre dos dispositivos sin utilizar una línea de reloj compartida.

### ¿Cómo viaja un byte?

Como UART es asíncrona, los dispositivos deben configurar previamente los mismos parámetros de comunicación, especialmente la velocidad de transmisión o *baud rate*.

La sincronización se realiza mediante bits de inicio y parada:

- **Bit de inicio (Start):** indica que comienza una transmisión.
- **Bits de datos:** contienen la información que se transmite, normalmente agrupada en bytes.
- **Bit de parada (Stop):** indica el final de la trama.

El receptor identifica cuándo comienza y termina cada trama sin necesitar una señal de reloj independiente.

### Conexión TX, RX y GND

Para comunicar dos dispositivos mediante UART se conectan las líneas de transmisión y recepción de forma cruzada:

| Dispositivo A | Dispositivo B | Función |
|---|---|---|
| TX | RX | A transmite y B recibe. |
| RX | TX | A recibe y B transmite. |
| GND | GND | Referencia eléctrica común. |

**Importante:** TX debe conectarse con RX del otro dispositivo, no con TX. También es necesario compartir GND.

### UART en el ESP32

El ESP32 dispone de tres controladores UART de hardware. La matriz GPIO (*GPIO Matrix*) permite asignar las señales UART a diferentes pines compatibles, ofreciendo flexibilidad al diseñar las conexiones.

En las placas de desarrollo también puede existir un conversor USB a serial, por ejemplo CP2102 o CH340, que permite comunicar la computadora con el ESP32 para programarlo y utilizar el monitor serial.

### ¿Para qué se utiliza UART?

- Comunicación entre el ESP32 y una computadora mediante el monitor serial.
- Depuración del programa y visualización de mensajes.
- Comunicación con módulos GPS, Bluetooth u otros dispositivos seriales.
- Intercambio de datos entre microcontroladores y periféricos que utilizan UART.

### Ventajas y desventajas

| Ventajas | Desventajas |
|---|---|
| Utiliza pocas conexiones: TX, RX y GND. | La comunicación directa normalmente conecta dos dispositivos. |
| Es sencilla de configurar y utilizar. | Ambos dispositivos deben utilizar los mismos parámetros de comunicación. |
| No necesita una señal de reloj compartida. | La velocidad y la distancia dependen de la configuración y de las condiciones eléctricas. |
| Es útil para depuración y comunicación entre equipos. | Las líneas TX y RX deben conectarse correctamente. |

## 1.2. Interfaz serial I2C en ESP32

I2C (*Inter-Integrated Circuit*) es un bus de comunicación serial síncrono que permite conectar varios dispositivos utilizando dos líneas principales y una referencia común a tierra.

### Líneas de comunicación

| Línea | Nombre | Función |
|---|---|---|
| SDA | Serial Data | Transporta los datos y las direcciones. Es bidireccional. |
| SCL | Serial Clock | Transporta la señal de reloj que sincroniza la comunicación. |
| GND | Tierra común | Proporciona una referencia eléctrica compartida. |

El controlador genera la señal de reloj por SCL y los datos se intercambian mediante SDA.

### Arquitectura Controller/Target

- **Controller:** inicia y finaliza las comunicaciones, genera el reloj SCL y selecciona el dispositivo con el que desea intercambiar información. En un montaje puede ser el ESP32.
- **Target:** dispositivo que responde cuando el Controller envía su dirección. Puede ser un sensor, una pantalla u otro periférico.

### Direcciones de 7 bits

Cada dispositivo Target posee una dirección que permite identificarlo dentro del bus.

- Una dirección de 7 bits permite representar hasta 128 combinaciones (de `0x00` a `0x7F`).
- Algunas direcciones están reservadas por el protocolo.
- El Controller envía la dirección junto con el bit de lectura o escritura (R/W).
- El dispositivo que reconoce su dirección responde con un ACK.

La dirección puede estar fijada por el fabricante o ser configurable mediante pines del circuito integrado, según el dispositivo.

### Resistencias pull-up y bus open-drain

Las líneas SDA y SCL trabajan en configuración *open-drain* (drenador abierto). Los dispositivos pueden llevar la línea al nivel bajo (0) o dejarla en alta impedancia, pero no fuerzan directamente el nivel alto.

Por este motivo se utilizan resistencias *pull-up*:

- Mantienen SDA y SCL en estado alto cuando ningún dispositivo las lleva a nivel bajo.
- Permiten que varios dispositivos compartan el bus.
- Evitan que los dispositivos conectados intenten imponer simultáneamente niveles eléctricos opuestos.

En el ESP32 los GPIO trabajan con niveles lógicos de 3.3 V. Si se conectan módulos alimentados a 5 V, se debe comprobar la compatibilidad de las señales y de las resistencias pull-up; cuando sea necesario, se utiliza un conversor de niveles.

### Pines I2C del ESP32

| Señal | GPIO predeterminado |
|---|---:|
| SDA | GPIO 21 |
| SCL | GPIO 22 |

La matriz GPIO del ESP32 permite reasignar estas señales a otros pines compatibles mediante la configuración del programa.

### Ventajas y desventajas de I2C

| Ventajas | Desventajas / consideraciones |
|---|---|
| Solo necesita dos líneas principales para conectar varios periféricos. | Necesita resistencias pull-up adecuadas si los módulos no las incluyen. |
| Permite conectar varios dispositivos en el mismo bus. | Pueden existir conflictos si dos dispositivos tienen la misma dirección y esta no se puede cambiar. |
| Reduce la cantidad de GPIO utilizados. | Generalmente es más lento que SPI. |
| Es apropiado para sensores, pantallas LCD/OLED y relojes RTC. | Los cables largos y la capacitancia del bus pueden afectar la estabilidad y la velocidad. |

La presentación menciona como velocidades habituales 100 kHz para el modo estándar y 400 kHz para el modo rápido.

## 1.3. Interfaz serial SPI en ESP32

SPI (*Serial Peripheral Interface*) es una interfaz de comunicación serial síncrona que utiliza una señal de reloj y líneas separadas para transmitir y recibir datos.

### Arquitectura SPI y Chip Select

En una conexión SPI convencional participan un dispositivo controlador y uno o varios dispositivos periféricos. El controlador genera el reloj y selecciona con cuál periférico se comunica mediante la señal **CS** (*Chip Select*).

| Señal | Nombre | Función |
|---|---|---|
| SCLK / SCK | Serial Clock | Señal de reloj generada por el controlador. |
| MOSI | Master Out, Slave In | Datos enviados del controlador al periférico. |
| MISO | Master In, Slave Out | Datos enviados del periférico al controlador. |
| CS / SS | Chip Select / Slave Select | Selecciona el periférico con el que se realizará la comunicación. |

En muchos dispositivos, CS se activa con nivel bajo. Cuando hay varios periféricos, cada uno puede tener su propia línea CS para que el controlador seleccione el dispositivo correspondiente.

### Características de SPI

- Es una comunicación síncrona porque utiliza una señal de reloj.
- Permite transmitir y recibir datos simultáneamente mediante MOSI y MISO (*full-duplex*).
- No utiliza direcciones como I2C: la selección del periférico se realiza mediante CS.
- No utiliza ACK/NACK como mecanismo de confirmación propio del bus I2C.
- Puede alcanzar velocidades elevadas, dependiendo del controlador, del periférico y del montaje.

## 1.4. Comparativa: UART vs. I2C vs. SPI

| Característica | UART | I2C | SPI |
|---|---|---|---|
| Tipo de comunicación | Asíncrona | Síncrona | Síncrona |
| Señales principales | TX y RX | SDA y SCL | SCLK, MOSI, MISO y CS |
| Reloj compartido | No | Sí | Sí |
| Selección del dispositivo | No utiliza direcciones de bus | Dirección del dispositivo | Línea CS |
| Cantidad de dispositivos | Comunicación directa entre equipos | Varios dispositivos en el mismo bus | Varios periféricos mediante selección CS |
| Velocidad | Depende del baud rate configurado | Habitualmente 100 kHz o 400 kHz en los modos mencionados | Puede alcanzar varios MHz |
| Uso habitual | Depuración y comunicación serial | Sensores, LCD/OLED y RTC | Periféricos que requieren transferencias rápidas |

### ¿Cuándo utilizar cada interfaz?

- **UART:** cuando se necesita una comunicación serial sencilla, por ejemplo, para depurar el programa o enviar datos a una computadora.
- **I2C:** cuando se desea conectar varios sensores o módulos utilizando pocos pines.
- **SPI:** cuando se necesita una comunicación síncrona de mayor velocidad y se dispone de pines para seleccionar los periféricos.

---

# Declaración de uso de inteligencia artificial

Se utilizó inteligencia artificial como herramienta de apoyo para organizar, estructurar y dar formato a los apuntes recopilados durante las clases de la asignatura de Sistemas Digitales. Su utilización se limitó a mejorar la presentación de la información mediante encabezados, tablas y organización del contenido, conservando la información original registrada en clase.