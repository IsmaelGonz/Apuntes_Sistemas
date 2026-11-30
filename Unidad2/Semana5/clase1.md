# SISTEMAS DIGITALES
## Apuntes de clase – Unidad 2

**Asignatura:** Sistemas Digitales

---

# Semana 5 – Unidad 2 – Clase 1: Procesamiento digital de señales

**Fecha:** 24/11/2026

## 1.1. ¿Qué es el procesamiento digital de señales?

El procesamiento digital de señales (PDS) transforma variables físicas continuas en secuencias de números que un microcontrolador puede manipular.

### Ventajas del PDS

| Ventaja | Descripción |
|---|---|
| Inmunidad al ruido | Los datos binarios toleran mejor las interferencias electromagnéticas. |
| Reprogramabilidad | Los filtros se actualizan por código, sin cambiar el hardware. |
| Precisión estable | Presenta menos deriva térmica y por envejecimiento que un circuito analógico. |

Un osciloscopio digital es un ejemplo de PDS: muestrea, digitaliza y dibuja la señal.

## 1.2. Cadena de digitalización (ADC)

La conversión de una señal analógica a digital se realiza mediante las siguientes etapas:

| Etapa | Descripción | Ejemplo en ESP32 |
|---|---|---|
| Sensor | Captura una magnitud física y la convierte en un voltaje continuo. | Potenciómetro o LM35: 0 a 3.3 V. |
| Muestreo | Discretiza el tiempo tomando muestras cada cierto intervalo. | `analogRead()` cada 1 ms → frecuencia de muestreo de 1 kHz. |
| Cuantificación | Discretiza la amplitud y redondea el voltaje al nivel más cercano. | 12 bits → 4096 niveles. |
| Codificación | Representa cada nivel mediante una palabra binaria. | 1.65 V → 2048 → `100000000000`. |

### Muestreo y cuantificación

- **Muestreo:** discretiza el tiempo; guarda un valor cada \(T_s\) segundos.
- **Cuantificación:** discretiza la amplitud; redondea la señal a un nivel fijo.

La frecuencia de muestreo se calcula como:

\[
f_s = \frac{1}{T_s}
\]

Donde:
- \(f_s\): frecuencia de muestreo.
- \(T_s\): periodo de muestreo.

## 1.3. Resolución del ADC

La resolución indica la cantidad de niveles de amplitud que puede representar el convertidor.

Para un ADC de 12 bits:

\[
2^{12} = 4096 \text{ niveles}
\]

Considerando un rango de 0 a 3.3 V, el tamaño aproximado de cada escalón es:

\[
\frac{3.3\ V}{4095} \approx 0.8\ mV
\]

| Lectura ADC | Voltaje aproximado |
|---|---|
| 0 | 0 V |
| 4095 | 3.3 V |

## 1.4. Teorema de muestreo de Nyquist

La frecuencia de muestreo debe superar el doble de la frecuencia máxima de la señal:

\[
f_s > 2 \cdot f_{max}
\]

### Aliasing

El aliasing ocurre cuando la frecuencia de muestreo es insuficiente. Una frecuencia alta puede aparentar ser una frecuencia baja falsa y esa información no se puede recuperar.

**Solución indicada en clase:** utilizar un filtro anti-aliasing (RC) antes del ADC.

## 1.5. Filtrado digital

El filtrado digital permite reducir el ruido de una señal mediante operaciones realizadas por el programa.

### Tipos de filtros mencionados

| Tipo | Descripción |
|---|---|
| FIR | Puede promediar las últimas N muestras. |
| IIR | Reutiliza también salidas anteriores. |

### Filtro de promedio móvil

El promedio móvil calcula la media de las últimas \(N\) muestras:

\[
y[n] = \frac{1}{N}\sum_{k=0}^{N-1}x[n-k]
\]

**Ventajas:**
- Es fácil de programar.
- Reduce el ruido de alta frecuencia.

**Desventaja:**
- Introduce retardo. Mientras mayor sea \(N\), más lenta será la respuesta.

### Convolución discreta

Cada salida se obtiene sumando las muestras multiplicadas por los coeficientes del filtro.

## 1.6. ADC del ESP32

En la presentación se indican las siguientes características:

| Característica | Descripción |
|---|---|
| Convertidores ADC | 2 |
| Canales | 18 |
| Resolución | 12 bits |
| Rango nominal | 0 a 3.3 V |

### ADC1 y ADC2

| Convertidor | Canales / pines indicados | Característica |
|---|---|---|
| ADC1 | 8 canales, GPIO 32 a 39 | Funciona incluso cuando el Wi-Fi está activo. |
| ADC2 | 10 canales | Se bloquea cuando el Wi-Fi está encendido; se recomienda usarlo sin Wi-Fi. |

**Precaución:** nunca se debe aplicar más de 3.3 V a un pin del ESP32.

---

# Declaración de uso de inteligencia artificial

Se utilizó inteligencia artificial como herramienta de apoyo para organizar, estructurar y dar formato a los apuntes recopilados durante las clases de la asignatura de Sistemas Digitales. Su utilización se limitó a mejorar la presentación de la información mediante encabezados, tablas y organización del contenido, conservando la información original registrada en clase.