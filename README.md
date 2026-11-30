# SISTEMAS DIGITALES
## Apuntes de clase

**Asignatura:** Sistemas Digitales

---

# Índice

1. [Primera clase: Introducción a los sistemas digitales](#1-primera-clase-introducción-a-los-sistemas-digitales)
2. [Segunda clase: Buses, arquitecturas, memorias y periféricos](#2-segunda-clase-buses-arquitecturas-memorias-y-periféricos)
3. [Tercera clase: Registros y operaciones con pines](#3-tercera-clase-registros-y-operaciones-con-pines)
4. [Cuarta clase: Del AVR al ESP32](#4-cuarta-clase-del-avr-al-esp32)
5. [Quinta clase: Comunicación UART, SPI y características del ESP32](#5-quinta-clase-comunicación-uart-spi-y-características-del-esp32)
6. [Sexta clase: Temporizadores de hardware en el ESP32](#6-sexta-clase-temporizadores-de-hardware-en-el-esp32)
7. [Séptima clase: Sondeo e interrupciones](#7-séptima-clase-sondeo-e-interrupciones)
8. [Octava clase: Procesamiento digital de señales](#8-octava-clase-procesamiento-digital-de-señales)
9. [Novena clase: Manejo de pantallas LCD en ESP32](#9-novena-clase-manejo-de-pantallas-lcd-en-esp32)
10. [Historial de versiones](#historial-de-versiones)
11. [Declaración de uso de inteligencia artificial](#declaración-de-uso-de-inteligencia-artificial)

---

# 1. Primera clase: Introducción a los sistemas digitales

## 1.1. Conceptos fundamentales

| Concepto | Descripción |
|---|---|
| Sistema embebido | Sistema que puede ejecutar una tarea en tiempo real. |
| Microcontrolador | Computadora que cumple con una función. Ejemplos: memoria SRAM y periféricos de entrada/salida (E/S). |
| Microprocesador | Solo es el CPU; los componentes externos se conectan a él. Ejemplo: memoria RAM. |

## 1.2. Fundamentos de los sistemas digitales

- Todo nace de un transistor.
- Depende de la información de la *datasheet* para saber si nos devuelve un 0 lógico o un 1 lógico.

## 1.3. Microprocesadores y microcontroladores

| Característica | Microprocesadores | Microcontroladores |
|---|---|---|
| Bits de trabajo | 64 bits | 8, 16 y 32 bits |
| Referencia | CPU | Registros de memoria |

---

# 2. Segunda clase: Buses, arquitecturas, memorias y periféricos

## 2.1. Tipos de buses

| Bus | Función | Dirección |
|---|---|---|
| Bus de direcciones | Indica qué casillero se va a utilizar. | Hacia afuera. |
| Bus de datos | Transporta el contenido que se va a llevar. | Ambos sentidos. |
| Bus de control | Utiliza 1 o 2 cables que permiten leer o escribir. | Señales sueltas. |

## 2.2. Arquitecturas de Von Neumann y Harvard

| Característica | Von Neumann | Harvard |
|---|---|---|
| Buses | Tiene un bus de datos que se utiliza una sola vez. | Tiene varios buses. |
| Instrucciones y datos | Las instrucciones y los datos se traen por turnos mediante el mismo bus. | Tiene un bus para ingresar a la memoria de programa y otro para ingresar a la memoria de datos. |

## 2.3. Tipos de memoria

| Memoria | Características | Uso |
|---|---|---|
| Flash | No se borra. Se reescribe al subir un programa. | Almacena el programa que ejecutamos. |
| SRAM | Se borra, es rápida y pequeña. | Guarda las variables mientras el programa corre. |
| EEPROM | No se borra. | Guarda pocos datos que el programa cambia y que deben sobrevivir al apagado. |

### Datos importantes

| Elemento | Valor o característica |
|---|---|
| Tamaño de un `int` | 2 bytes. |
| Ciclos de escritura de Flash | 10 000 ciclos. |
| Ciclos de escritura de EEPROM | 100 000 ciclos. |

## 2.4. Periféricos

| Periférico | Función |
|---|---|
| GPIO | Poner un pin en 0 o 1, o leerlo. |
| Timer | Contar pulsos para medir tiempo. |
| Interrupción | Avisar a la CPU que algo pasó. |
| ADC | Convierte voltaje en número. Ejemplo: sensor LM35. |
| DAC | Convierte número en voltaje. |
| PWM | Encender y apagar rápidamente. Ejemplo: servo. |
| UART | Comunicación serial por 2 cables (TX, RX). |
| I2C | Bus de 2 cables con direcciones. |
| SPI | Bus rápido de 4 cables. |

## 2.5. Comparación entre ATmega328P y ESP32

### ATmega328P

| Característica | Descripción |
|---|---|
| Fabricante | Microchip. |
| Placa típica | Arduino Uno. |
| Bits y núcleos | 8 bits y 1 núcleo. |
| Reloj | 16 MHz en el Uno. |
| Voltaje | 5 V. |
| Wi-Fi y Bluetooth | No. |
| Uso en el curso | Semana 1, en simulación. |

### ESP32

| Característica | Descripción |
|---|---|
| Fabricante | Espressif. |
| Placa | ESP32 DevKit V1. |
| Bits y núcleos | 32 bits y 2 núcleos. |
| Reloj | 240 MHz. |
| Voltaje | 3.3 V. |
| Wi-Fi y Bluetooth | Sí. |
| Uso en el curso | Semana 2 a 16. |

## 2.6. Criterios para seleccionar un microcontrolador

- ¿Necesitamos Wi-Fi?
- ¿Cuántos pines y cuánta memoria?
- ¿De dónde sale la energía?

## 2.7. Bits, operaciones bit a bit y E/S mapeada en memoria

### Valores registrados en clase

```text
5, 32, 0x81, 255
```

### Niveles lógicos del ESP32

| Nivel | Rango de voltaje |
|---|---|
| Bajo | 0 - 0.8 V |
| Alto | 2.5 - 3.3 V |

### Representación binaria

```text
1000 0001
```

### Operaciones bit a bit

| Operación | Funcionamiento |
|---|---|
| AND | 1 si ambos son 1. |
| OR | 1 si alguno es 1. |
| XOR | 1 si son distintos. |
| NOT | Invierte. |

---

# 3. Tercera clase: Registros y operaciones con pines

## 3.1. Registros del puerto B

| Registro | Función |
|---|---|
| DDRB | Configura los pines: 0 = entrada, 1 = salida. |
| PORTB | En salida: establece el valor que sale. En entrada: activa la resistencia pull-up. |
| PINB | Permite leer el voltaje real del pin: 1 significa que está alto y 0 significa que está bajo. |

### Funcionamiento de PORTB

| Configuración | Comportamiento |
|---|---|
| 0 | 0 V. |
| 1 | 5 V. |

## 3.2. Alta impedancia

La alta impedancia significa que el pin está flotando (aislar).

- Sirve para conectar sensores principalmente.
- Se utiliza para sensores frágiles (analógicos), en los cuales cualquier ruido puede cambiar el voltaje.

## 3.3. Bits, bytes y dígitos hexadecimales

| Concepto | Descripción |
|---|---|
| Bit | Es un nivel de voltaje. |
| Byte | Son 8 bits. |
| Dígito hexadecimal | Son 4 bits. |

## 3.4. Operaciones bit a bit

Las operaciones bit a bit aplican AND, OR, XOR y NOT columna por columna.

### Máscaras de bits

Con una máscara:

```c
1 << n
```

Se puede tocar un solo bit sin cambiar los demás.

## 3.5. Control de periféricos mediante registros

- Los periféricos se controlan con registros que tienen dirección, como la memoria.
- DDR elige entrada o salida.
- PORT pone el valor.
- PIN lee el pin.

### Resumen de los registros

| Registro | Acción principal |
|---|---|
| DDR | Elegir entrada o salida. |
| PORT | Poner el valor. |
| PIN | Leer el pin. |

---

# 4. Cuarta clase: Del AVR al ESP32

## 4.1. Registros y periféricos

- Existen 2 tipos de registros: memoria y periféricos.
- Un periférico es un circuito interno que cumple una función específica.
- Un pin es una conexión física entre el mundo exterior y el circuito interior del microcontrolador.

## 4.2. Multiplexor

Circuito combinacional que recibe múltiples señales de entrada y permite transmitir una sola de ellas hacia una única salida.

## 4.3. GPIO

GPIO significa entrada y salidas de propósito general.

## 4.4. Registros W1TS y W1TC

| Registro | Función |
|---|---|
| W1TS | Setear los 1. |
| W1TC | Clear, limpia ese 1, apagar. |

## 4.5. Temas abordados en clase

- Cómo funcionan los pines y periféricos.
- Cómo se relacionan W1TS y W1TC con el problema.

---

# 5. Quinta clase: Comunicación UART, SPI y características del ESP32

## 5.1. Comunicación UART

UART es un protocolo que permite al microcontrolador enviar y recibir datos con otros dispositivos.

## 5.2. Alimentación del ESP32

| Pin | Característica |
|---|---|
| VIN | Sin regular. |
| 3V3 | Regulada. |

## 5.3. Pines Strapping

Strapping: lee los pines que se deben encender cuando se enciende el ESP32.

| GPIO | Condición o característica |
|---|---|
| GPIO0 | En bajo al arrancar: modo de carga. Es el botón BOOT. |
| GPIO2 | Debe estar en bajo o al aire para cargar. Suele tener el LED azul de la placa. |
| GPIO12 | En alto al arrancar: Flash a 3.3 V. La placa no arranca. |

## 5.4. Cálculo de corriente del LED

Datos registrados:

- LED rojo.
- Resistencia de 330 ohmios.
- Voltaje de alimentación: 3.3 V.
- Voltaje del LED (Vf): 2.0 V.

Cálculo:

```text
(3.3 - 2.0) / 330 = 4 mA
```

Fórmula:

```text
R = (3.3 V - Vf) / I
```

**Observación:** La carga determina la corriente.

## 5.5. Comunicación SPI

SPI es un protocolo de comunicación que permite al microcontrolador conectarse con dispositivos externos.

### Pines relacionados con la memoria Flash

- GPIO6 al GPIO11 sirven para conectar de forma interna el microcontrolador a la memoria Flash SPI que almacena el programa.

## 5.6. Bootloader ROM

El Bootloader ROM arranca el sistema.

## 5.7. Deep Sleep

Si no tiene tareas, da vueltas en modo ahorro de energía para no gastar.

---

# 6. Sexta clase: Temporizadores de hardware en el ESP32

## 6.1. Características generales

- Temporizadores de hardware en el ESP32.
- Del GPIO34 al GPIO39 solo nos sirven como entrada.

## 6.2. Conceptos fundamentales de temporizadores

| Concepto | Descripción |
|---|---|
| Temporizador | Circuito dentro del microcontrolador que cuenta pulsos de reloj. |
| Periférico | Circuito dentro del microcontrolador. |
| Contador | Es un registro del temporizador. |
| Registro | Espacio pequeño de almacenamiento de bits. |
| Reloj | Señal que sube y baja a ritmo fijo. Cada subida es un pulso. |

### Representación de una señal de reloj

```text
_|-|_|-
```

## 6.3. Bus APB

APB significa Advanced Peripheral Bus.

- Es el bus de periféricos del ESP32.
- Frecuencia: 80 MHz.
- No todos los ESP32 trabajan a esos MHz.

### Características de 80 MHz

| Característica | Valor |
|---|---|
| Frecuencia | 80 MHz. |
| Pulsos por segundo | 80 millones. |
| Duración de cada pulso | 12.5 ns. |

## 6.4. Prescaler, resolución y ticks

| Concepto | Descripción |
|---|---|
| Prescaler | Divide la velocidad del contador. |
| Resolución | Lo que dura un tick. Es el tiempo más pequeño que el temporizador puede distinguir. |
| Ticks | Cantidad de pulsos. |

### Fórmula de resolución

```text
r = 1 / f
```

Donde:

- `r`: resolución.
- `f`: frecuencia.

## 6.5. Alarma del temporizador

La alarma es un número que se guarda en un registro. Cuando el contador lo alcanza, el temporizador genera un aviso.

### Fórmulas

```text
tiempo = alarma * resolución
```

Despejando:

```text
alarma = tiempo * f
```

Otra expresión registrada para el prescaler:

```text
prescaler: 8000 / f
```

## 6.6. Ejercicio de cálculo de ticks

Datos:

- 10 000 ticks por segundo.
- Alarma que suene en 2500 ticks.
- Calcular la resolución.

Cálculo registrado:

```text
r = 1 / 10000
r = 0.0001
r = 1 ms = 100 micro s
```

## 6.7. Autorecarga y desbordamiento

| Concepto | Descripción |
|---|---|
| Autorecarga | El aviso se repite solo. El contador se compara con la alarma y vuelve a 0. |
| Desbordamiento | Es la capacidad que tiene de almacenar esa información. Nosotros lo elegimos. Vuelve a 0 sin llegar a la alarma. |

## 6.8. Características de los temporizadores del ESP32

| Característica | Descripción |
|---|---|
| Cantidad de timers | 4. |
| Capacidad | Todos de 64 bits. |
| Prescaler | De 16 bits. |
| Grupos | TIMG0, TIMG0. |
| Rango del prescaler | De 2 a 65 535 en ESP32. |

### Pregunta registrada en clase

¿Cuál es el límite del controlador?

## 6.9. API y Core

### API

Conjunto de funciones que alguien ya programó para que uno las use sin saber cómo están hechas por dentro.

- Llama a una función.
- El API calcula el prescaler y la alarma.
- Registros del temporizador: guarda los valores y habilita el contador.

### Core

Paquete de software que se instala en el Arduino IDE para programar una placa concreta.

- Trae compilador.
- Trae la API para esa placa.

## 6.10. Interrupciones y funciones relacionadas

| Concepto | Descripción |
|---|---|
| Interrupción | Señal que manda un periférico a la CPU para decirle que se detenga porque algo pasó. |
| ISR | Rutina de servicio de interrupción. |
| Callback | Función que tú escribes, pero no llamas tú. |
| IRAM_ATTR | Guardar la ISR donde siempre esté a la mano. |
| IRAM | Memoria interna rápida para instrucciones, dentro del ESP32 siempre disponible. |

### Volátil

Volátil: traduce el código a instrucciones del chip y toma atajos para que el programa sea más rápido.

### Patrón bandera

```text
Patrón bandera
```

---

# 7. Séptima clase: Sondeo e interrupciones

## 7.1. Sondeo e interrupciones

| Concepto | Descripción |
|---|---|
| Sondeo (Polling) | Preguntar una y otra vez, voy a ver si llegó. |
| Interrupción | Es cuando te avisan. Está definido: suena el timbre, vas a abrir y vuelves a lo tuyo. Se atiende y se siguen las instrucciones. |
| Interrupción externa | El circuito está trabajando, alguien aplasta el botón y se interrumpe el programa. No está definido. |

## 7.2. ISR

ISR es la función que se ejecuta al llegar el aviso; la llama el hardware.

## 7.3. Flancos y niveles

- Flanco: constante de una señal que cambia de 1 a 0 o de 0 a 1.
- Nivel: es el tiempo que tarda en cambiar de estado.
- Flanco es la respuesta que se da en ese momento.

### Tipos de flancos

| Modo | Funcionamiento |
|---|---|
| Rising | Cambio de 0 a 1. |
| Falling | Cambio de 1 a 0. |
| Change | Detecta los 2 estados. |

## 7.4. Watchdog

Watchdog (perro guardián): reinicia el chip si algo se queda trabado mucho tiempo.

## 7.5. Periférico encargado de vigilar el pin

El periférico GPIO es el encargado de vigilar el pin.

## 7.6. Pines del ESP32

| Pines GPIO | Características |
|---|---|
| GPIO16 al GPIO33 | Sirven para interrupciones. |
| GPIO34 al GPIO39 | Solo entrada, con cuidado; no tienen pull-up interna. |
| GPIO0, GPIO2, GPIO5, GPIO12 y GPIO15 | Pines Strapping. Evitar si están presionados al encender, porque el chip arranca mal. |
| GPIO6 al GPIO11 | Son de la Flash. No utilizarlos; los usa la memoria del programa. Son los canales de comunicación con la CPU. |

### Consideraciones para utilizar interrupciones

- Primero activo el `INPUT_PULLUP` y luego la interrupción.
- Guardar datos en la memoria Flash es igual a que se apague el caché.
- La información debe quedar en la memoria SRAM.

## 7.7. Memoria e interrupciones

Cuando hay una interrupción:

- La CPU se va a la SRAM y lee la IRAM, que contiene las instrucciones.


---

# 8. Octava clase: Procesamiento digital de señales

**Fecha:** 24/11/2026

## 8.1. ¿Qué es el procesamiento digital de señales?

El procesamiento digital de señales (PDS) transforma variables físicas continuas en secuencias de números que un microcontrolador puede manipular.

### Ventajas del procesamiento digital de señales

| Ventaja | Descripción |
|---|---|
| Inmunidad al ruido | Los datos binarios toleran mejor las interferencias electromagnéticas. |
| Reprogramabilidad | Los filtros se pueden actualizar mediante código, sin cambiar el hardware. |
| Precisión estable | Presenta menos deriva térmica y por envejecimiento que un circuito analógico. |

**Ejemplo:** Un osciloscopio digital muestrea, digitaliza y representa una señal.

## 8.2. Cadena de digitalización (ADC)

La conversión de una señal analógica a digital comprende cuatro etapas:

| Etapa | Funcionamiento | Ejemplo en el ESP32 |
|---|---|---|
| Sensor | Captura una magnitud física y la convierte en un voltaje continuo. | Potenciómetro o LM35. |
| Muestreo | Toma valores de la señal cada cierto intervalo de tiempo. | `analogRead()` cada 1 ms equivale a una frecuencia de muestreo de 1 kHz. |
| Cuantificación | Redondea el voltaje al nivel de amplitud más cercano. | ADC de 12 bits: 4096 niveles. |
| Codificación | Representa cada nivel mediante un número binario. | 1.65 V → 2048 → `100000000000`. |

## 8.3. Muestreo y cuantificación

| Proceso | ¿Qué discretiza? | Descripción |
|---|---|---|
| Muestreo | El tiempo | Guarda un valor de la señal cada intervalo `Ts`. |
| Cuantificación | La amplitud | Redondea cada muestra a uno de los niveles disponibles. |

- La señal analógica es continua.
- La señal muestreada contiene valores tomados en instantes determinados.
- La señal cuantificada utiliza niveles de amplitud definidos.
- Al aumentar la cantidad de muestras y los bits de resolución, la representación digital puede aproximarse mejor a la señal original.

### Frecuencia de muestreo

La frecuencia de muestreo indica cuántas muestras se toman por segundo.

```text
fs = 1 / Ts
```

Donde:

- `fs`: frecuencia de muestreo, en muestras por segundo o Hz.
- `Ts`: período de muestreo, en segundos.

**Ejemplo registrado:** Si se ejecuta `analogRead()` cada 1 ms, entonces `fs = 1 kHz`.

## 8.4. Resolución del ADC

La resolución indica la cantidad de niveles que puede representar el convertidor analógico-digital.

Para un ADC de `n` bits:

```text
Niveles = 2^n
```

En el ESP32, con 12 bits:

```text
2^12 = 4096 niveles
```

La presentación utiliza como referencia un rango nominal de 0 a 3.3 V:

| Lectura ADC | Voltaje aproximado |
|---|---|
| 0 | 0 V |
| 4095 | 3.3 V |

### Tamaño del escalón

La fórmula indicada para calcular el tamaño de cada escalón es:

```text
LSB = Vref / (2^n - 1)
```

Donde:

- `LSB`: tamaño del escalón o resolución en voltios.
- `Vref`: voltaje de referencia.
- `n`: cantidad de bits del ADC.

Para 12 bits y `Vref = 3.3 V`:

```text
LSB = 3.3 / 4095 ≈ 0.000806 V
LSB ≈ 0.8 mV
```

### Comparación del tamaño del escalón

| Resolución | Tamaño aproximado del escalón con Vref = 3.3 V |
|---|---:|
| 8 bits | 12.9 mV |
| 10 bits | 3.2 mV |
| 12 bits (ESP32) | 0.8 mV |
| 16 bits | 0.05 mV |

**Observación:** Más bits representan más niveles y permiten una resolución teórica mayor. Sin embargo, el ruido y la no linealidad del ADC limitan la precisión efectiva.

## 8.5. Teorema de muestreo de Nyquist

La frecuencia de muestreo debe ser superior al doble de la frecuencia máxima presente en la señal:

```text
fs > 2 * fmax
```

Donde:

- `fs`: frecuencia de muestreo.
- `fmax`: frecuencia máxima de la señal.

### Aliasing

El aliasing ocurre cuando la frecuencia de muestreo es insuficiente. Una señal de frecuencia alta puede representarse como si tuviera una frecuencia más baja, generando una lectura falsa que no se puede corregir después de realizar el muestreo.

**Ejemplo de la presentación:**

- Frecuencia de la señal real: 9 Hz.
- Frecuencia de muestreo: 10 Hz.
- Frecuencia mínima requerida según Nyquist: superior a 18 Hz.
- Resultado: se produce aliasing y puede observarse una falsa señal de 1 Hz.

### Solución

Utilizar un filtro anti-aliasing, como un filtro RC pasa-bajos, antes de ingresar la señal al ADC.

## 8.6. Filtrado digital

El filtrado digital permite reducir el ruido presente en las muestras de una señal.

| Tipo de filtro | Característica |
|---|---|
| FIR | La salida se calcula a partir de las muestras actuales y anteriores de la entrada. |
| IIR | La salida también utiliza salidas anteriores del propio filtro. |

### Filtro de promedio móvil

Es un filtro FIR sencillo que calcula el promedio de las últimas `N` muestras.

```text
y[n] = (1/N) * Σ x[n-k]
       k = 0 ... N-1
```

Donde:

- `y[n]`: salida filtrada.
- `x[n-k]`: muestras de entrada.
- `N`: cantidad de muestras utilizadas para calcular el promedio.

**Ventajas:**

- Es fácil de programar.
- Reduce el ruido de alta frecuencia.

**Desventaja:**

- Introduce un retardo. Cuanto mayor sea `N`, más lento será el seguimiento de los cambios de la señal.

## 8.7. Convolución discreta

La convolución discreta es una operación matemática utilizada en el filtrado digital. Cada valor de salida se obtiene sumando las muestras de entrada multiplicadas por los coeficientes del filtro.

## 8.8. ADC del ESP32

La presentación resume las características generales del ADC del ESP32 de la siguiente manera:

| Característica | Descripción |
|---|---|
| Convertidores | 2 ADC. |
| Canales | 18 canales en total, según la presentación. |
| Resolución | 12 bits. |
| Rango nominal indicado | De 0 a 3.3 V. |

### Atenuación y rango nominal de entrada

| Atenuación | Rango nominal de entrada |
|---|---|
| 0 dB | Aproximadamente 0 – 1.1 V |
| 2.5 dB | Aproximadamente 0 – 1.5 V |
| 6 dB | Aproximadamente 0 – 2.2 V |
| 11 dB (por defecto) | Aproximadamente 0 – 3.3 V |

**Importante:** Nunca se debe aplicar más de 3.3 V a un pin del ESP32.

### ADC1 y ADC2

| Convertidor | Canales y pines indicados | Consideración |
|---|---|---|
| ADC1 | 8 canales, GPIO 32 al GPIO 39. | Funciona incluso cuando el Wi-Fi está activo. |
| ADC2 | 10 canales. | Se bloquea cuando el Wi-Fi está encendido; utilizarlo sin Wi-Fi. |

**Observación:** La presentación recomienda ADC1 cuando el proyecto utiliza Wi-Fi. También señala que los rangos son nominales y que la respuesta del ADC no es perfectamente lineal en los extremos.

---

# 9. Novena clase: Manejo de pantallas LCD en ESP32

**Fecha:** 25/11/2026

## 9.1. ¿Qué es una pantalla LCD?

LCD significa *Liquid Crystal Display* o pantalla de cristal líquido.

- El cristal líquido no emite luz por sí mismo; permite bloquear o dejar pasar la luz de una retroiluminación LED.
- Las pantallas LCD alfanuméricas muestran texto y números, no gráficos.
- Tienen bajo consumo y son económicas.
- Se utilizan en termostatos, balanzas, multímetros y paneles de control.
- Con el ESP32 permiten visualizar valores medidos sin necesitar una computadora.

### Formatos comunes

| Formato | Capacidad |
|---|---|
| 16 × 2 | 16 columnas y 2 filas: 32 caracteres. |
| 20 × 4 | 20 columnas y 4 filas: 80 caracteres. |

## 9.2. Controlador HD44780 y memorias

Muchas pantallas LCD alfanuméricas utilizan el controlador HD44780. Cada carácter se representa mediante una matriz de 5 columnas por 8 filas de píxeles.

### Memorias del controlador

| Memoria | Función |
|---|---|
| DDRAM | Guarda el texto que se muestra en la pantalla. La presentación indica una capacidad de 80 bytes. |
| CGROM | Contiene los caracteres de fábrica, como los caracteres ASCII y otros símbolos. |
| CGRAM | Permite crear y almacenar hasta 8 caracteres personalizados. |

**Dato de clase:** La CGROM contiene las formas de las letras grabadas de fábrica, mientras que la DDRAM guarda el contenido que se presenta en la pantalla.

### Características adicionales

- La lógica de la pantalla trabaja a 5 V.
- El contraste se ajusta mediante un potenciómetro.
- La función `createChar()` permite definir caracteres personalizados en la CGRAM.

## 9.3. Pines de una pantalla LCD

Una pantalla LCD 16 × 2 convencional tiene 16 pines:

| Pin | Nombre | Conexión o función |
|---|---|---|
| 1 | VSS | GND o tierra. |
| 2 | VDD | +5 V, alimentación de la lógica. |
| 3 | V0 | Potenciómetro para ajustar el contraste. |
| 4 | RS | GPIO; selecciona comando o dato. |
| 5 | RW | GND para trabajar normalmente en modo escritura. |
| 6 | E | GPIO; habilita la escritura (Enable). |
| 7–14 | D0–D7 | Bus de datos de 4 u 8 bits. |
| 15 | A | Ánodo de la retroiluminación LED; +5 V. |
| 16 | K | Cátodo de la retroiluminación LED; GND. |

### Modo paralelo de 4 bits

En el modo paralelo de 4 bits se utilizan las señales RS, E y D4–D7. En total se requieren 6 GPIO del ESP32.

## 9.4. Conexión paralela frente a módulo I2C

| Característica | Modo paralelo | Adaptador I2C (PCF8574) |
|---|---|---|
| Pines de datos del ESP32 | De 6 a 10 GPIO, según el modo. | 2 GPIO. |
| Conexión | Más compleja. | Más sencilla. |
| Contraste | Requiere potenciómetro externo. | Incluye trimmer de contraste. |
| Retroiluminación | Depende del montaje. | Incluye jumper para la luz. |
| Bus compartido | No corresponde al bus I2C. | Puede compartir el bus I2C con otros sensores. |

El adaptador I2C permite controlar la pantalla utilizando dos líneas de comunicación: SDA y SCL.

## 9.5. Módulo I2C (PCF8574)

El PCF8574 convierte la comunicación de dos hilos I2C en ocho salidas paralelas que controlan la pantalla LCD.

### Elementos del módulo

| Elemento | Función |
|---|---|
| Chip PCF8574 | Convierte las señales I2C en salidas paralelas para el LCD. |
| Dirección I2C | Generalmente `0x27` o `0x3F`, según el módulo. |
| Trimmer | Permite ajustar el contraste de la pantalla. |
| Jumper de luz | Al estar conectado, activa la retroiluminación. |

**Importante:** Si la pantalla no responde, se debe comprobar su dirección con un escáner I2C.

## 9.6. Conexión I2C entre ESP32 y LCD

La conexión de ejemplo utiliza cuatro cables:

| ESP32 DevKit | Módulo I2C LCD | Función |
|---|---|---|
| GND | GND | Tierra común. |
| VIN (5 V) | VCC | Alimentación de 5 V. |
| GPIO 21 | SDA | Línea de datos. |
| GPIO 22 | SCL | Línea de reloj. |

**Consideraciones:**

- Conectar VCC al pin VIN/5V, no al pin 3V3, según el esquema de la presentación.
- El ESP32 trabaja con niveles lógicos de 3.3 V y el módulo se alimenta a 5 V.
- Si existen problemas de compatibilidad de niveles, puede utilizarse un convertidor de nivel lógico.

## 9.7. Pasos para poner en funcionamiento la pantalla

1. **Instalar la librería:** En Arduino IDE, abrir el Gestor de bibliotecas y buscar `LiquidCrystal I2C` (Frank de Brabander).
2. **Conectar los cuatro cables:** GND, VIN/5V, GPIO 21 (SDA) y GPIO 22 (SCL).
3. **Escanear la dirección:** Cargar un escáner I2C y comprobar si el módulo responde en `0x27` o `0x3F`.
4. **Cargar el código:** Subir el programa y ajustar el trimmer si no se visualizan los caracteres.

El escáner I2C recorre las direcciones disponibles y permite identificar cuáles dispositivos responden en el bus.

## 9.8. Funciones principales de LiquidCrystal_I2C

| Función | ¿Qué hace? |
|---|---|
| `LiquidCrystal_I2C lcd(0x27, 16, 2);` | Crea el objeto indicando dirección I2C, columnas y filas. |
| `lcd.init();` | Inicializa la pantalla. |
| `lcd.backlight();` | Enciende la retroiluminación. |
| `lcd.setCursor(col, fila);` | Ubica el cursor. Los índices empiezan en 0. |
| `lcd.print(valor);` | Escribe texto o números. |
| `lcd.clear();` | Borra todo el contenido de la pantalla. |

**Ejemplo:** `lcd.setCursor(11, 0)` ubica el cursor en la columna 12 de la primera fila.

**Observación:** Cuando se actualiza un número y el nuevo valor tiene menos dígitos, pueden quedar caracteres anteriores. Para evitarlo, se escriben espacios antes de imprimir el nuevo valor.

## 9.9. Código de ejemplo: configuración de la pantalla

```cpp
#include <Wire.h>
#include <LiquidCrystal_I2C.h>

LiquidCrystal_I2C lcd(0x27, 16, 2);

const int PIN_ADC = 34;   // ADC1, solo entrada
const int N = 10;         // Tamaño del promedio
int buf[N] = {0};
int idx = 0;
long suma = 0;

void setup() {
  Wire.begin(21, 22);     // SDA, SCL
  lcd.init();
  lcd.backlight();

  lcd.setCursor(0, 0);
  lcd.print("Senal ADC:");
}
```

### Explicación

- `Wire.h` permite utilizar la comunicación I2C.
- `LiquidCrystal_I2C.h` proporciona las funciones para controlar la pantalla.
- El objeto `lcd` se configura con la dirección `0x27`, 16 columnas y 2 filas.
- El arreglo `buf` almacena las últimas `N` lecturas.
- En la primera fila se muestra el título `Senal ADC:`.

## 9.10. Código de ejemplo: lectura, promedio móvil y visualización

```cpp
void loop() {
  suma -= buf[idx];
  buf[idx] = analogRead(PIN_ADC);
  suma += buf[idx];
  idx = (idx + 1) % N;

  int prom = suma / N;
  float volt = prom * 3.3 / 4095.0;

  lcd.setCursor(11, 0);
  lcd.print("     ");   // Borra restos del valor anterior
  lcd.setCursor(11, 0);
  lcd.print(prom);

  lcd.setCursor(0, 1);
  lcd.print("V: ");
  lcd.print(volt, 2);
  lcd.print(" V   ");

  delay(100);
}
```

### Explicación del funcionamiento

1. Se resta de la suma la lectura más antigua del arreglo.
2. Se toma una nueva lectura del ADC mediante `analogRead(PIN_ADC)`.
3. Se suma la nueva lectura y se actualiza la posición del arreglo.
4. Se calcula el promedio de las últimas `N` muestras.
5. Se convierte el valor promedio a voltios mediante la fórmula:

```text
Voltaje = valor ADC * 3.3 / 4095
```

6. Se muestra el promedio en la primera fila y el voltaje en la segunda.
7. La pantalla se actualiza cada 100 ms.

## 9.11. Proyecto integrador: monitor de señal

El proyecto integra la lectura de una señal analógica y su visualización en una pantalla LCD.

### Secuencia de funcionamiento

```text
Sensor (0 a 3.3 V)
        |
        v
ADC del ESP32 (GPIO 34)
        |
        v
Promedio móvil
        |
        v
Pantalla LCD I2C (0x27)
```

### Salida esperada

Cuando el potenciómetro se encuentra aproximadamente a la mitad, la presentación muestra como ejemplo:

```text
Senal ADC: 2048
V: 1.65 V
```

## 9.12. Problemas comunes y soluciones

| Problema | Posible solución |
|---|---|
| Se ven cuadros negros. | Ajustar el trimmer de contraste. |
| La pantalla está en blanco. | Probar la dirección `0x3F` o utilizar un escáner I2C. |
| Aparecen caracteres raros o no se muestra nada. | Revisar SDA, SCL, GND común y alimentación de 5 V. |
| Las lecturas cambian demasiado. | Utilizar promedio móvil, un capacitor de 100 nF y ADC1 si se utiliza Wi-Fi. |

---

# Historial de versiones

Este historial permite identificar los cambios realizados en los apuntes. Las versiones se registran de forma incremental y cada modificación importante debe quedar acompañada de su fecha.

| Versión | Fecha | Cambios |
|---|---|---|
| `v1.0.0` | Versión inicial | Apuntes de las primeras siete clases de la Unidad 1. |
| `v1.1.0` | 24/11/2026 | Se incorporó la clase de procesamiento digital de señales: digitalización, ADC, muestreo, cuantificación, Nyquist y filtrado digital. |
| `v1.2.0` | 25/11/2026 | Se incorporó la clase de manejo de pantallas LCD en ESP32: HD44780, memorias, conexión I2C, librería y proyecto monitor de señal. |

---

# Declaración de uso de inteligencia artificial

Se utilizó inteligencia artificial como herramienta de apoyo para organizar, estructurar y dar formato a los apuntes recopilados durante las clases de la asignatura de Sistemas Digitales. Su utilización se limitó a mejorar la presentación de la información mediante encabezados, tablas y organización del contenido, conservando la información original registrada en clase.


---

