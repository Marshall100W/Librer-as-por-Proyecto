# 📈 Estadísticas y Análisis

## 📊 Resumen General

```
┌──────────────────────────────────────┐
│  MATRIZ DE LIBRERÍAS - RESUMEN      │
├──────────────────────────────────────┤
│ Total de Proyectos:        8        │
│ Total de Librerías:        16       │
│ Total de Categorías:       10       │
│ Librerías Reutilizadas:    6        │
│ Librería Promedio/Proyecto: 2.1    │
└──────────────────────────────────────┘
```

---

## 📝 Por Lenguaje de Programación

### Distribución
```
C++/Arduino       ████████░░ 50% (4 proyectos)
Python            ████░░░░░░ 25% (2 proyectos)
C                 ██░░░░░░░░ 12.5% (1 proyecto)
Binary/Firmware   ██░░░░░░░░ 12.5% (1 proyecto)
```

### Detalles
| Lenguaje | Proyectos | % | Librerías Total |
|---|---|---|---|
| C++ | 4 | 50% | 12 |
| Python | 2 | 25% | 5 |
| C | 1 | 12.5% | 3 |
| Binary | 1 | 12.5% | 0 |
| **TOTAL** | **8** | **100%** | **20** |

---

## 🏷️ Por Categoría de Proyecto

```
Hardware IoT      ██████████ 50% (4 proyectos)
UI/Desktop        ██░░░░░░░░ 12.5% (1 proyecto)
Comunicación IoT  ██░░░░░░░░ 12.5% (1 proyecto)
CLI/Serial        ██░░░░░░░░ 12.5% (1 proyecto)
Firmware          ██░░░░░░░░ 12.5% (1 proyecto)
```

### Detalles
| Categoría | Cantidad | % | Descripción |
|---|---|---|---|
| Hardware IoT | 4 | 50% | Dispositivos con sensores/control |
| UI/Desktop | 1 | 12.5% | Aplicaciones de escritorio |
| Comunicación IoT | 1 | 12.5% | Sistemas de comunicación |
| CLI/Serial | 1 | 12.5% | Herramientas de línea de comandos |
| Firmware | 1 | 12.5% | Binarios de firmware |

---

## 📚 Por Categoría de Librería

```
Comunicación       ████░░░░░░ 25% (4 librerías)
Hardware/MCU       ██░░░░░░░░ 12.5% (2 librerías)
Pantallas          ██░░░░░░░░ 12.5% (2 librerías)
Python - Serial    ██░░░░░░░░ 12.5% (2 librerías)
Resto              ██████░░░░ 37.5% (6 librerías)
```

### Detalles Completos
| Categoría | Librerías | % | Ejemplos |
|---|---|---|---|
| Comunicación | 4 | 25% | ESP8266WiFi, WiFi, espnow, esp_now |
| Hardware/MCU | 2 | 12.5% | LilyGoWatch, M5StickCPlus |
| Pantallas | 2 | 12.5% | Adafruit_SSD1306, Adafruit_GFX |
| Python - Serial | 2 | 12.5% | serial, serial.tools |
| LEDs/RGB | 1 | 6.25% | Adafruit_NeoPixel |
| Infrarrojo | 1 | 6.25% | IRremote |
| Power Management | 1 | 6.25% | AXP20X |
| Arduino I2C | 1 | 6.25% | Wire |
| Python - UI | 1 | 6.25% | tkinter |
| Python - Timing | 1 | 6.25% | time |

---

## 🔄 Librerías Reutilizadas (Usado en múltiples proyectos)

### Top 6 Librerías Más Utilizadas

```
1. LilyGoWatch        ██ 2 proyectos (25% del uso)
2. AXP20X             ██ 2 proyectos (25% del uso)
3. Adafruit_SSD1306   ██ 2 proyectos (25% del uso)
4. serial             ██ 2 proyectos (25% del uso)
5. time               ██ 2 proyectos (25% del uso)
6. Wire               ██ 2 proyectos (25% del uso)
```

### Detalles de Reutilización

| Librería | Proyectos | Uso | Tipo |
|---|---|---|---|
| **LilyGoWatch** | 2 | T-WATCH V2 Set-Time, T-WATCH Calculadora | Hardware |
| **AXP20X** | 2 | T-WATCH V2 Set-Time, T-WATCH Calculadora | Power |
| **Adafruit_SSD1306** | 2 | ESP-NOW, D1-mini | Display |
| **serial** | 2 | Tkinter-Serial, Python-Serial | Serial |
| **time** | 2 | Tkinter-Serial, Python-Serial | Timing |
| **Wire** | 2 | ESP-NOW, D1-mini | I2C |

---

## 🎯 Librerías Únicas (Usadas en 1 proyecto)

```
Total: 10 librerías (62.5%)
```

| Librería | Proyecto | Tipo |
|---|---|---|
| M5StickCPlus | M5StickC Plus IR | Hardware |
| Adafruit_GFX | ESP-NOW | Display |
| Adafruit_NeoPixel | ESP-NOW | LEDs |
| ESP8266WiFi | ESP-NOW | Comunicación |
| WiFi (ESP32) | ESP-NOW | Comunicación |
| espnow | ESP-NOW | Comunicación |
| esp_now | ESP-NOW | Comunicación |
| IRremote | M5StickC Plus IR | IR |
| tkinter | Tkinter-Serial | UI |
| serial.tools | Python-Serial | Serial |

---

## 🏅 Librerías por Proyecto (Ranking)

### Mayor Complejidad (Más Librerías)
```
1. ESP-NOW                 ███████ 7 librerías
2. Tkinter-Serial          █████ 3 librerías
2. Python-Serial           █████ 3 librerías
4. T-WATCH V2 Set-Time     ███ 2 librerías
4. D1-mini                 ███ 2 librerías
4. M5StickC Plus IR        ███ 2 librerías
4. T-WATCH Calculadora     ███ 2 librerías
8. ESP32_OTA               █ 0 librerías
```

---

## 🏢 Fabricantes/Proveedores de Librerías

### Arduino Ecosystem
- **LILYGO**: LilyGoWatch
- **M5Stack**: M5StickCPlus
- **Adafruit**: Adafruit_SSD1306, Adafruit_GFX, Adafruit_NeoPixel
- **Espressif**: ESP8266WiFi, WiFi, espnow, esp_now, IRremote
- **Arduino Core**: Wire, time (portado)

### Python Ecosystem
- **PySerial**: serial, serial.tools
- **Python Built-in**: tkinter, time

---

## 💡 Insights Clave

### 1. Dominio de IoT/Hardware
- **50% de los proyectos** son hardware IoT
- **75% de las librerías** están enfocadas en hardware/control
- Predominio de **Arduino IDE y PlatformIO**

### 2. Especialización en T-WATCH
- **2 proyectos dedicados** al LILYGO T-WATCH
- **100% reutilización** de LilyGoWatch y AXP20X
- Indica **profunda especialización** en esta plataforma

### 3. Comunicación Inalámbrica
- **ESP-NOW es el proyecto más completo** (7 librerías)
- Única implementación de **múltiples protocolos WiFi**
- Centro de **experimentación con IoT avanzado**

### 4. Python para Herramientas
- **Ambos proyectos Python** relacionados con **serial/comunicación**
- Patrón: **Escritorio ↔ Microcontrolador**
- Herramientas de **desarrollo y depuración**

### 5. Reutilización Moderada
- **37.5% de reutilización** (6 librerías en 2+ proyectos)
- **62.5% son específicas** de cada proyecto
- Indica **diversidad tecnológica** en el portfolio
