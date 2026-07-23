# 📊 Matriz de Librerías Externas - Vista Detallada

## Tabla de Proyectos vs Librerías

| **CATEGORÍA** | **LIBRERÍA** | **T-WATCH V2** | **ESP32_OTA** | **ESP-NOW** | **D1-mini** | **M5StickC** | **Tkinter** | **Python-S** | **T-WATCH C** |
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **Hardware/MCU** | LilyGoWatch | ✅ | - | - | - | - | - | - | ✅ |
| **Hardware/MCU** | M5StickCPlus | - | - | - | - | ✅ | - | - | - |
| **Pantallas** | Adafruit_SSD1306 | - | - | ✅ | ✅ | - | - | - | - |
| **Pantallas** | Adafruit_GFX | - | - | ✅ | - | - | - | - | - |
| **LEDs/RGB** | Adafruit_NeoPixel | - | - | ✅ | - | - | - | - | - |
| **Comunicación** | ESP8266WiFi | - | - | ✅ | - | - | - | - | - |
| **Comunicación** | WiFi (ESP32) | - | - | ✅ | - | - | - | - | - |
| **Comunicación** | espnow (ESP8266) | - | - | ✅ | - | - | - | - | - |
| **Comunicación** | esp_now (ESP32) | - | - | ✅ | - | - | - | - | - |
| **Infrarrojo** | IRremote | - | - | - | - | ✅ | - | - | - |
| **Power Management** | AXP20X | ✅ | - | - | - | - | - | - | ✅ |
| **Python - UI** | tkinter | - | - | - | - | - | ✅ | - | - |
| **Python - Serial** | serial | - | - | - | - | - | ✅ | ✅ | - |
| **Python - Serial** | serial.tools | - | - | - | - | - | - | ✅ | - |
| **Python - Timing** | time | - | - | - | - | - | ✅ | ✅ | - |
| **Arduino I2C** | Wire | - | - | ✅ | ✅ | - | - | - | - |

---

## Leyenda

- ✅ = Librería utilizada en el proyecto
- \- = No utilizado

## Estadísticas de la Matriz

### Total de Librerías por Proyecto

```
T-WATCH V2 Set-Time     : 2 librerías
ESP32_OTA              : 0 librerías (firmware binary)
ESP-NOW                : 7 librerías
D1-mini                : 2 librerías
M5StickC Plus IR       : 2 librerías
Tkinter-Serial         : 3 librerías
Python-Serial          : 3 librerías
T-WATCH Calculadora    : 2 librerías

TOTAL ÚNICO            : 16 librerías externas
```

### Frecuencia de Uso

```
AXP20X                 : 2 proyectos
Adafruit_SSD1306       : 2 proyectos
serial                 : 2 proyectos
time                   : 2 proyectos
Wire                   : 2 proyectos
LilyGoWatch            : 2 proyectos

Resto                  : 1 proyecto cada una
```

---

## Tabla por Categoría Detallada

### 1. Hardware/MCU (2 librerías)

| Librería | Versión | Propósito | Proyectos | Tipo |
|---|---|---|---|---|
| LilyGoWatch | - | Framework oficial LILYGO T-WATCH 2020 | 2 | Arduino |
| M5StickCPlus | - | Framework oficial M5 Stack | 1 | Arduino |

### 2. Pantallas/Display (2 librerías)

| Librería | Versión | Propósito | Proyectos | Tipo |
|---|---|---|---|---|
| Adafruit_SSD1306 | - | Driver OLED 128x64 | 2 | Arduino |
| Adafruit_GFX | - | Gráficos y primitivas | 1 | Arduino |

### 3. LEDs/RGB (1 librería)

| Librería | Versión | Propósito | Proyectos | Tipo |
|---|---|---|---|---|
| Adafruit_NeoPixel | - | Control LEDs WS2812B | 1 | Arduino |

### 4. Comunicación Inalámbrica (4 librerías)

| Librería | Versión | Propósito | Proyectos | Tipo |
|---|---|---|---|---|
| ESP8266WiFi | - | WiFi ESP8266 nativo | 1 | Arduino |
| WiFi | - | WiFi ESP32 nativo | 1 | Arduino |
| espnow | - | ESP-NOW ESP8266 | 1 | Arduino |
| esp_now | - | ESP-NOW ESP32 | 1 | Arduino |

### 5. Infrarrojo (1 librería)

| Librería | Versión | Propósito | Proyectos | Tipo |
|---|---|---|---|---|
| IRremote | - | Control remoto IR | 1 | Arduino |

### 6. Power Management (1 librería)

| Librería | Versión | Propósito | Proyectos | Tipo |
|---|---|---|---|---|
| AXP20X | - | Gestión de batería/potencia | 2 | Arduino |

### 7. I2C (1 librería)

| Librería | Versión | Propósito | Proyectos | Tipo |
|---|---|---|---|---|
| Wire | - | Comunicación I2C | 2 | Arduino |

### 8. Python - UI (1 librería)

| Librería | Versión | Propósito | Proyectos | Tipo |
|---|---|---|---|---|
| tkinter | 3.x | Interfaz gráfica | 1 | Built-in |

### 9. Python - Serial (2 librerías)

| Librería | Versión | Propósito | Proyectos | Tipo |
|---|---|---|---|---|
| serial (pySerial) | 3.x | Puerto serial | 2 | PyPI |
| serial.tools | 3.x | Herramientas puerto | 1 | PyPI |

### 10. Python - Timing (1 librería)

| Librería | Versión | Propósito | Proyectos | Tipo |
|---|---|---|---|---|
| time | 3.x | Funciones temporales | 2 | Built-in |

---

## Resumen Final

- **Total de librerías únicas**: 16
- **Proyectos analizados**: 8
- **Lenguajes utilizados**: 2 (C++/C, Python)
- **Categorías**: 10
- **Librerías más reutilizadas**: AXP20X, Adafruit_SSD1306, serial, time, Wire, LilyGoWatch (2 proyectos cada una)
