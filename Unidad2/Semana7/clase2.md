# SISTEMAS DIGITALES
## Apuntes de clase – Unidad 2

**Asignatura:** Sistemas Digitales

---

# Semana 7 – Unidad 2 – Clase 2: Funcionamiento y señales de los protocolos I2C y SPI

**Fecha:** 02/12/2026

## 2.1. Repaso de las interfaces seriales

En la clase se revisaron las interfaces de comunicación serial utilizadas con el ESP32:

- **UART:** comunicación asíncrona mediante TX y RX.
- **I2C:** comunicación síncrona mediante SDA y SCL.
- **SPI:** comunicación síncrona mediante SCLK, MOSI, MISO y CS.

## 2.2. Comunicación I2C

I2C permite que un dispositivo controlador se comunique con uno o varios dispositivos periféricos mediante dos líneas: SDA y SCL.

### Roles de comunicación

En los apuntes se identifican los roles tradicionales:

- **Maestro:** inicia la comunicación, genera el reloj y dirige el intercambio de información.
- **Esclavo:** espera una solicitud del maestro y responde cuando reconoce su dirección.

En la terminología actual también se utilizan los nombres Controller y Target, respectivamente.

### Líneas SDA y SCL

| Línea | Función |
|---|---|
| SDA | Transporta los datos. |
| SCL | Transporta la señal de reloj. |

Ambas líneas se comparten entre los dispositivos conectados al bus.

### Condiciones de inicio y parada

La comunicación I2C utiliza condiciones especiales para indicar el comienzo y el final de una transmisión:

- **START (inicio):** se produce cuando SDA cambia de nivel alto a bajo mientras SCL permanece en nivel alto. Indica que comienza una comunicación.
- **STOP (parada):** se produce cuando SDA cambia de nivel bajo a alto mientras SCL permanece en nivel alto. Indica que termina la comunicación.

Estas condiciones permiten que los dispositivos reconozcan los límites de una transacción.

### Transmisión de datos y ACK/NACK

Los datos se transmiten en grupos de 8 bits (un byte). Después de cada byte se utiliza un bit de respuesta:

- **ACK (Acknowledge):** indica que el receptor recibió el byte y confirma que puede continuar el intercambio.
- **NACK (Not Acknowledge):** indica que no se envía la confirmación. Puede utilizarse para señalar que no se desea continuar recibiendo más datos.

En el bus I2C, el dispositivo que recibe los datos participa en la respuesta mediante SDA.

### Secuencia general de una comunicación I2C

1. El Controller genera la condición START.
2. Envía la dirección del dispositivo Target y el bit de lectura o escritura.
3. El dispositivo que reconoce la dirección responde con ACK.
4. Se transmiten los bytes de datos y se reciben las respuestas ACK o NACK correspondientes.
5. El Controller finaliza la comunicación mediante la condición STOP.

### Estado de las líneas SDA y SCL

De acuerdo con los apuntes:

- SDA puede cambiar mientras SCL está en nivel bajo para transmitir los bits.
- SDA debe mantenerse estable mientras SCL está en nivel alto, excepto cuando se generan las condiciones START y STOP.

Esto permite que los dispositivos identifiquen correctamente los datos durante cada pulso de reloj.

## 2.3. Comunicación SPI

SPI es un protocolo serial síncrono en el que el dispositivo controlador genera el reloj y selecciona el periférico con el que desea comunicarse.

### Roles y señales

- **Maestro:** controla la comunicación, genera SCLK y selecciona el periférico.
- **Esclavo:** recibe las señales del maestro y responde cuando su línea CS está seleccionada.

| Señal | Función |
|---|---|
| SCLK / SCK | Reloj de sincronización. |
| MOSI | Datos del maestro hacia el esclavo. |
| MISO | Datos del esclavo hacia el maestro. |
| CS / SS | Selecciona el esclavo con el que se comunica el maestro. |

### Comunicación full-duplex

SPI permite transmitir y recibir información al mismo tiempo:

- El maestro envía datos por MOSI.
- El esclavo envía datos por MISO.
- Ambos intercambios se sincronizan con los pulsos de SCLK.

Por esta razón se considera una comunicación *full-duplex*.

### Chip Select (CS)

La señal CS permite elegir el periférico que participará en la comunicación.

- El maestro activa la línea CS del dispositivo que desea utilizar.
- Los demás periféricos permanecen sin participar en esa transferencia.
- En muchos módulos, CS es activo en nivel bajo.

A diferencia de I2C, SPI no selecciona los dispositivos mediante direcciones transmitidas por el bus: utiliza líneas de selección.

## 2.4. Modos de funcionamiento SPI: CPOL y CPHA

SPI cuenta con cuatro modos de funcionamiento, determinados por dos parámetros:

- **CPOL (Clock Polarity):** define el nivel que mantiene el reloj cuando está inactivo.
- **CPHA (Clock Phase):** define en qué flanco del reloj se capturan o muestrean los datos.

Los valores de CPOL y CPHA pueden ser 0 o 1.

### Modos SPI

| Modo | CPOL | CPHA |
|---|---:|---:|
| Modo 0 | 0 | 0 |
| Modo 1 | 0 | 1 |
| Modo 2 | 1 | 0 |
| Modo 3 | 1 | 1 |

### Interpretación de CPOL

- **CPOL = 0:** el reloj permanece en nivel bajo cuando está inactivo.
- **CPOL = 1:** el reloj permanece en nivel alto cuando está inactivo.

### Interpretación de CPHA

- **CPHA = 0:** los datos se muestrean en el primer flanco del reloj.
- **CPHA = 1:** los datos se muestrean en el segundo flanco del reloj.

El modo configurado en el ESP32 debe coincidir con el modo requerido por el periférico. Si no coinciden, el dispositivo puede interpretar incorrectamente los datos.

## 2.5. SPI en ESP32

Los apuntes de clase identifican los siguientes pines para una conexión SPI del ESP32:

| Señal | GPIO |
|---|---:|
| SCLK / SCK | GPIO 18 |
| MISO | GPIO 19 |
| MOSI | GPIO 23 |
| CS | GPIO 5 |

Estos pines corresponden a una asignación habitual de SPI en placas ESP32. La asignación puede variar según la placa y la configuración utilizada.

## 2.6. Diferencias entre I2C y SPI

| Característica | I2C | SPI |
|---|---|---|
| Tipo de comunicación | Síncrona | Síncrona |
| Señales principales | SDA y SCL | SCLK, MOSI, MISO y CS |
| Selección de periféricos | Direcciones | Chip Select |
| Confirmación | ACK y NACK | No utiliza ACK/NACK propio del protocolo |
| Transmisión y recepción | Se realizan mediante la línea SDA compartida | Puede transmitir y recibir simultáneamente |
| Velocidad | Generalmente menor que SPI | Puede alcanzar velocidades mayores |
| Cableado | Menos líneas | Más líneas, especialmente cuando hay varios periféricos |

---

# Declaración de uso de inteligencia artificial

Se utilizó inteligencia artificial como herramienta de apoyo para organizar, estructurar y dar formato a los apuntes recopilados durante las clases de la asignatura de Sistemas Digitales. Su utilización se limitó a mejorar la presentación de la información mediante encabezados, tablas y organización del contenido, conservando la información original registrada en clase.