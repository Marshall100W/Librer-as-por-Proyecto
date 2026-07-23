# 📚 Matriz de Librerías por Proyecto

Documentación completa de todas las librerías externas utilizadas en mis proyectos de IoT y Python, organizadas por categoría.

---

## 📊 Tabla Resumen Rápido

| Proyecto | Librerías | Lenguaje | Categoría |
|---|---|---|---|
| **T-WATCH V2 Set-Time** | 2 | C++ | Hardware IoT |
| **ESP32_OTA** | 0 | Binary | Firmware |
| **ESP-NOW** | 7 | C++ | Comunicación IoT |
| **D1-mini** | 2+ | C++ | Hardware IoT |
| **M5StickC Plus IR** | 3 | C/C++ | Hardware IoT |
| **Tkinter-Serial** | 2 | Python | UI/Desktop |
| **Python-Serial** | 2 | Python | CLI/Serial |
| **T-WATCH Calculadora** | 2 | C++ | Hardware IoT |

---

## 🔍 Matriz Completa de Librerías

### Hardware/MCU

| Librería | Descripción | Proyectos |
|---|---|---|
| **LilyGoWatch** | Framework para LILYGO T-WATCH 2020 V2 | T-WATCH V2 Set-Time, T-WATCH Calculadora |
| **M5StickCPlus** | Framework para M5StickC Plus | M5StickC Plus IR |

### Pantallas OLED

| Librería | Descripción | Proyectos |
|---|---|---|
| **Adafruit_SSD1306** | Control de pantallas OLED SSD1306 | ESP-NOW, D1-mini |
| **Adafruit_GFX** | Librería gráfica Adafruit base | ESP-NOW |

### LEDs RGB/NeoPixel

| Librería | Descripción | Proyectos |
|---|---|---|
| **Adafruit_NeoPixel** | Control de LEDs RGB direccionables | ESP-NOW |

### Comunicación Inalámbrica

| Librería | Descripción | Proyectos |
|---|---|---|
| **ESP8266WiFi** | WiFi para ESP8266 | ESP-NOW |
| **WiFi (ESP32)** | WiFi para ESP32 | ESP-NOW |
| **espnow (ESP8266)** | ESP-NOW para ESP8266 | ESP-NOW |
| **esp_now (ESP32)** | ESP-NOW para ESP32 | ESP-NOW |

### Infrarrojo

| Librería | Descripción | Proyectos |
|---|---|---|
| **IRremote** | Control remoto IR | M5StickC Plus IR |

### Power Management

| Librería | Descripción | Proyectos |
|---|---|---|
| **AXP20X** | Gestión de batería y potencia | T-WATCH V2 Set-Time, T-WATCH Calculadora |

### I2C (Arduino)

| Librería | Descripción | Proyectos |
|---|---|---|
| **Wire** | Comunicación I2C | ESP-NOW, D1-mini |

### Python - UI

| Librería | Descripción | Proyectos |
|---|---|---|
| **tkinter** | GUI de escritorio Python | Tkinter-Serial |

### Python - Comunicación Serial

| Librería | Descripción | Proyectos |
|---|---|---|
| **serial** | Comunicación puerto serial | Tkinter-Serial, Python-Serial |
| **serial.tools** | Herramientas para puertos seriales | Python-Serial |

### Python - Timing

| Librería | Descripción | Proyectos |
|---|---|---|
| **time** | Funciones de tiempo | Tkinter-Serial, Python-Serial |

---

## 📈 Análisis por Tipo

### Por Lenguaje
- **C++ / C**: 6 proyectos (IoT/Hardware)
- **Python**: 2 proyectos (Desktop/Serial)
- **Binary**: 1 proyecto (Firmware OTA)

### Por Categoría
- **Hardware IoT**: 6 proyectos
- **Comunicación**: 1 proyecto (ESP-NOW con 7 librerías)
- **UI/Desktop**: 1 proyecto
- **Serial Communication**: 1 proyecto

### Librerías Más Utilizadas
1. **LilyGoWatch** (2 proyectos) - T-WATCH
2. **Adafruit_SSD1306** (2 proyectos) - Pantallas OLED
3. **serial** (2 proyectos) - Python Serial

---

## 🏢 Detalles por Proyecto

Para información detallada de cada proyecto, consulta:
- **PROYECTOS_DETALLADOS.md** - Descripción completa de cada proyecto
- **MATRIZ_COMPLETA.md** - Tabla detallada de librerías
- **ESTADISTICAS.md** - Análisis y estadísticas
- **libraries-data.json** - Datos estructurados en JSON

---

## 📋 Archivos en este Repositorio

| Archivo | Descripción |
|---|---|
| **README.md** | Este archivo - Introducción y resumen |
| **MATRIZ_COMPLETA.md** | Tabla completa de proyectos vs librerías |
| **PROYECTOS_DETALLADOS.md** | Descripción detallada de cada proyecto |
| **ESTADISTICAS.md** | Análisis estadístico y visualizaciones |
| **libraries-data.json** | Datos estructurados en formato JSON |
| **.gitignore** | Configuración de Git |

---

## 🔗 Enlaces a Repositorios

1. [T-WATCH V2 Set-Time](https://github.com/Marshall100W/T-WATCH-V2-Set-Time)
2. [ESP32_OTA](https://github.com/Marshall100W/ESP32_OTA)
3. [ESP-NOW](https://github.com/Marshall100W/ESP-NOW)
4. [D1-mini](https://github.com/Marshall100W/D1-mini)
5. [M5StickC Plus IR](https://github.com/Marshall100W/M5StickC-Plus-IR)
6. [Tkinter-Serial](https://github.com/Marshall100W/Tkinter-Serial)
7. [Python-Serial](https://github.com/Marshall100W/Python-Serial)
8. [T-WATCH Calculadora](https://github.com/Marshall100W/T-WATCH-Calculadora)

---

## 📊 Estadísticas Rápidas

```
Total de Proyectos:        8
Total de Librerías:        16
Total de Categorías:       10
Librerías Reutilizadas:    6 (37.5%)
Librerías Únicas:          10 (62.5%)
Promedio por Proyecto:     2.1
```

---

**Última actualización**: 23 de Julio de 2026

**Autor**: Marshall100W

**Descripción**: Documentación completa de dependencias externas organizadas por categoría y proyecto para referencia rápida.
