# SISTEMAS DIGITALES
## Apuntes de clase – Unidad 2

**Asignatura:** Sistemas Digitales

---

# Semana 5 – Unidad 2 – Clase 2: Manejo de pantallas LCD en ESP32

**Fecha:** 25/11/2026

## 2.1. ¿Qué es una pantalla LCD?

LCD significa *Liquid Crystal Display* (pantalla de cristal líquido).

El cristal líquido no emite luz por sí mismo: bloquea o deja pasar la luz de una retroiluminación.

### Características

- Es una pantalla alfanumérica: muestra texto y números, no gráficos.
- Tiene bajo consumo y es económica.
- Se utiliza en termostatos, balanzas, multímetros y paneles de control.
- Con el ESP32 permite mostrar valores medidos sin necesitar una computadora.

### Formatos comunes

| Formato | Capacidad |
|---|---|
| LCD 16×2 | 16 columnas × 2 filas = 32 caracteres. |
| LCD 20×4 | 20 columnas × 4 filas = 80 caracteres. |

## 2.2. Controlador HD44780

El HD44780 es un controlador utilizado en pantallas LCD alfanuméricas. Los caracteres se representan mediante una matriz de 5×8 píxeles.

### Memorias del HD44780

| Memoria | Función |
|---|---|
| DDRAM | Guarda el texto que se muestra en la pantalla (80 bytes). |
| CGROM | Contiene los caracteres de fábrica (ASCII y otros). |
| CGRAM | Permite crear hasta 8 caracteres personalizados. |

**Alimentación y contraste:** la lógica se alimenta a 5 V y el contraste es ajustable mediante un potenciómetro.

## 2.3. Pines de la pantalla LCD

La pantalla LCD dispone de 16 pines.

En el modo paralelo de 4 bits se utilizan las señales RS, E y D4–D7, por lo que se necesitan 6 GPIO del ESP32.

## 2.4. Conexión paralela frente a conexión I2C

| Característica | Modo paralelo (4 / 8 bits) | Adaptador I2C (PCF8574) |
|---|---|---|
| Pines del ESP32 | Utiliza entre 6 y 10 GPIO. | Utiliza dos pines de datos. |
| Cableado | Más complejo; requiere potenciómetro externo. | Más sencillo; incluye trimmer de contraste y jumper de luz. |
| Comunicación | Escritura directa, sin conversor. | Utiliza el bus I2C. |
| Otros dispositivos | No se indica bus compartido. | Puede compartir el bus con otros sensores I2C. |

## 2.5. Módulo adaptador I2C (PCF8574)

El PCF8574 convierte los dos hilos del bus I2C en ocho salidas paralelas hacia la pantalla LCD.

### Elementos del módulo

- **Chip PCF8574:** realiza la conversión de I2C a salidas paralelas.
- **Dirección I2C:** puede ser `0x27` (PCF8574) o `0x3F` (PCF8574A). La dirección se verifica mediante un escáner I2C.
- **Trimmer de contraste:** se gira con un destornillador pequeño hasta visualizar los caracteres.
- **Jumper de luz:** cuando está conectado, la retroiluminación permanece activa.

## 2.6. Conexión I2C entre ESP32 y LCD

La conexión indicada en clase es la siguiente:

| ESP32 | Módulo I2C / LCD | Función |
|---|---|---|
| GND | GND | Tierra común. |
| VIN (5 V) | VCC | Alimentación de 5 V. |
| GPIO 21 | SDA | Datos. |
| GPIO 22 | SCL | Reloj. |

**Consideraciones:**
- Conectar VCC al pin VIN/5V, no al pin 3V3.
- El ESP32 trabaja con nivel lógico de 3.3 V y el módulo se alimenta a 5 V.

## 2.7. Puesta en marcha de la pantalla

1. **Instalar la librería:** en Arduino IDE, abrir el Gestor de bibliotecas y buscar `LiquidCrystal I2C` (Frank de Brabander).
2. **Conectar los cuatro cables:** GND, VIN/5V, GPIO 21 (SDA) y GPIO 22 (SCL).
3. **Escanear la dirección:** cargar un escáner I2C y comprobar si la dirección es `0x27` o `0x3F`.
4. **Cargar el código:** subir el programa y ajustar el trimmer de contraste si no se visualiza el texto.

## 2.8. Programación con LiquidCrystal_I2C

La librería `LiquidCrystal_I2C` permite controlar la pantalla mediante comunicación I2C.

### Código: configuración

```cpp
#include <Wire.h>
#include <LiquidCrystal_I2C.h>

LiquidCrystal_I2C lcd(0x27, 16, 2);

const int PIN_ADC = 34;   // ADC1, solo entrada
const int N = 10;         // tamaño del promedio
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

### ¿Qué realiza la configuración?

- Incluye `Wire` para la comunicación I2C y la librería de la pantalla.
- Crea el objeto LCD con dirección `0x27`, 16 columnas y 2 filas.
- Define el pin ADC 34.
- Crea un arreglo `buf` para guardar las últimas N lecturas.
- Inicializa la comunicación I2C y la pantalla.
- Enciende la retroiluminación y escribe el título en la primera fila.

### Código: lectura y promedio móvil

```cpp
void loop() {
  suma -= buf[idx];
  buf[idx] = analogRead(PIN_ADC);
  suma += buf[idx];
  idx = (idx + 1) % N;
  int prom = suma / N;
  float volt = prom * 3.3 / 4095.0;

  lcd.setCursor(11, 0);
  lcd.print("     ");   // borra restos
  lcd.setCursor(11, 0);
  lcd.print(prom);
  lcd.setCursor(0, 1);
  lcd.print("V: ");
  lcd.print(volt, 2);
  lcd.print(" V   ");
  delay(100);
}
```

### ¿Qué realiza el programa?

1. Lee el valor del ADC conectado al GPIO 34.
2. Actualiza el arreglo de muestras y calcula el promedio móvil de N lecturas.
3. Convierte el valor promedio a voltios mediante la expresión:

\[
V = \frac{\text{promedio} \times 3.3}{4095}
\]

4. Muestra el valor ADC y el voltaje en la pantalla.
5. Actualiza la pantalla cada 100 ms.

## 2.9. Proyecto integrador: monitor de señal

El proyecto integra un sensor o una entrada de 0 a 3.3 V, el ADC del ESP32, un filtro de promedio móvil y una pantalla LCD con adaptador I2C.

### Secuencia de funcionamiento

```text
Sensor (0–3.3 V)
       |
       v
   ADC (GPIO 34)
       |
       v
 Promedio móvil
       |
       v
    LCD I2C
     (0x27)
```

Con el potenciómetro aproximadamente a la mitad, la presentación muestra como salida esperada:

```text
Senal ADC: 2048
V: 1.65 V
```

## 2.10. Problemas comunes y soluciones

| Problema | Solución indicada |
|---|---|
| Se ven cuadros negros. | Ajustar el trimmer de contraste. |
| La pantalla está en blanco. | Probar la dirección `0x3F` o utilizar el escáner I2C. |
| Aparecen caracteres raros o no aparece nada. | Revisar SDA/SCL, GND común y alimentación de 5 V. |
| Las lecturas cambian demasiado. | Utilizar promedio móvil, un capacitor de 100 nF y ADC1 si se utiliza Wi-Fi. |

## 2.11. Conclusiones de la clase

- El PDS convierte señales reales en números que se pueden filtrar y analizar.
- El ADC de 12 bits y una frecuencia de muestreo superior al doble de la frecuencia máxima permiten digitalizar señales sin perder información por un muestreo insuficiente.
- La conexión LCD mediante I2C permite que el ESP32 muestre datos utilizando solamente dos líneas de comunicación.

La combinación de procesamiento digital de señales y visualización I2C en el ESP32 permite construir sistemas de instrumentación compactos y fáciles de depurar.

---

# Declaración de uso de inteligencia artificial

Se utilizó inteligencia artificial como herramienta de apoyo para organizar, estructurar y dar formato a los apuntes recopilados durante las clases de la asignatura de Sistemas Digitales. Su utilización se limitó a mejorar la presentación de la información mediante encabezados, tablas y organización del contenido, conservando la información original registrada en clase.