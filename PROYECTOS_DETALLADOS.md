# 📋 Descripción Detallada de Proyectos

## 1️⃣ T-WATCH V2 Set-Time

**URL**: https://github.com/Marshall100W/T-WATCH-V2-Set-Time

### Información
- **Lenguaje**: C++
- **Plataforma**: Arduino IDE
- **Hardware**: LILYGO T-WATCH 2020 V2
- **Creación**: 18 de Septiembre de 2022
- **Estado**: Activo

### Descripción
Aplicación de reloj con pantalla táctil que permite configurar la hora, ajustar brillo y monitorear información de batería.

### Librerías (2)
- **LilyGoWatch** - Framework completo del T-WATCH
- **AXP20X** - Gestión de energía y batería

### Características
- Pantalla táctil IPS 240x240
- Ajuste de hora mediante interfaz táctil
- Información en tiempo real de batería
- Control de brillo de pantalla
- RTC integrado

---

## 2️⃣ ESP32_OTA

**URL**: https://github.com/Marshall100W/ESP32_OTA

### Información
- **Lenguaje**: Binary
- **Plataforma**: ESP32
- **Creación**: 10 de Mayo de 2026
- **Estado**: Almacenamiento de firmware

### Descripción
Repositorio para almacenar y distribuir binarios de firmware con soporte para actualización OTA (Over-The-Air).

### Contenido
- `firmware.bin` - Binario compilado del firmware
- `version.txt` - Control de versión
- `README.md` - Documentación

### Sin librerías externas
Este repositorio contiene solo archivos compilados.

---

## 3️⃣ ESP-NOW

**URL**: https://github.com/Marshall100W/ESP-NOW

### Información
- **Lenguaje**: C++
- **Plataforma**: Arduino IDE
- **Descripción Oficial**: WEMOS D1 mini y micro:STEAMaker
- **Creación**: 19 de Julio de 2026
- **Estado**: Reciente

### Descripción
Implementación de comunicación inalámbrica ESP-NOW entre dispositivos D1 mini (ESP8266) y microSTEAMaker (ESP32). Incluye transmisión y recepción con interfaz OLED y retroalimentación LED.

### Librerías (7)

#### Comunicación
- **ESP8266WiFi** - WiFi para ESP8266
- **WiFi** - WiFi para ESP32
- **espnow** - ESP-NOW en ESP8266
- **esp_now** - ESP-NOW en ESP32

#### Display
- **Adafruit_SSD1306** - Pantalla OLED 128x64
- **Adafruit_GFX** - Gráficos base

#### Periféricos
- **Adafruit_NeoPixel** - LEDs RGB direccionables (25 píxeles)

#### Comunicación
- **Wire** - I2C para pantalla OLED

### Características
- Comunicación peer-to-peer entre ESP8266 y ESP32
- Pantalla OLED para estado y mensajes
- LEDs RGB con patrones de color
- Buzzer para retroalimentación sonora
- Botones de control para envío de datos

---

## 4️⃣ D1-mini

**URL**: https://github.com/Marshall100W/D1-mini

### Información
- **Lenguaje**: C++
- **Plataforma**: Arduino IDE
- **Hardware**: WEMOS D1 mini ESP8266
- **Creación**: 24 de Enero de 2025
- **Estado**: Ejemplos/Tutoriales

### Descripción
Colección de ejemplos básicos y fundamentales para trabajar con el WEMOS D1 mini.

### Estructura
```
D1-mini/
├── Internet_Display/      (Conectividad WiFi)
├── OLED SSD1306/         (Control de pantalla OLED)
├── Pir/                  (Sensor movimiento PIR)
└── Pir_SSD1306/          (PIR + pantalla OLED)
```

### Librerías (2+)
- **Adafruit_SSD1306** - Control OLED
- **Wire** - I2C
- Posiblemente más en subcarpetas

### Características
- Ejemplos de conectividad WiFi
- Control de pantallas OLED
- Lectura de sensores PIR
- Combinaciones de componentes

---

## 5️⃣ M5StickC Plus IR

**URL**: https://github.com/Marshall100W/M5StickC-Plus-IR

### Información
- **Lenguaje**: C
- **Plataforma**: Arduino IDE
- **Hardware**: M5StickC Plus
- **Creación**: 27 de Abril de 2024
- **Estado**: Activo

### Descripción
Aplicación que permite enviar señales de control remoto IR con los botones del M5StickC Plus.

### Descripción Oficial
"M5StickC Plus que envía un IR con el botón superior y otro IR con el botón lateral"

### Librerías (3)
- **M5StickCPlus** - Framework M5 Stack
- **IRremote** - Control remoto infrarrojo
- Hardware definitions personalizadas

### Características
- 2 botones de control IR
- Pantalla LCD para feedback visual
- Envío de comandos NEC
- Control de volumen por IR
- LED indicador de estado

---

## 6️⃣ Tkinter-Serial

**URL**: https://github.com/Marshall100W/Tkinter-Serial

### Información
- **Lenguaje**: Python 3
- **Plataforma**: Desktop (Windows/Linux/macOS)
- **Creación**: 2 de Abril de 2024
- **Estado**: Aplicación + Ejecutable

### Descripción
Interfaz gráfica Tkinter para lectura y monitoreo de datos desde puerto serial.

### Descripción Oficial
"Pruebas Tkinter con Serial"

### Librerías (3)
- **tkinter** - GUI
- **serial** - Comunicación puerto serial
- **time** - Timing y delays

### Contenido
- `Serial.pyw` - Script Python
- `Serial_(GUI).exe` - Ejecutable Windows compilado

### Características
- Interfaz gráfica intuitiva
- Conexión automática a puerto COM
- Visualización de datos en tiempo real
- Leyenda de colores
- Distribución como ejecutable standalone

---

## 7️⃣ Python-Serial

**URL**: https://github.com/Marshall100W/Python-Serial

### Información
- **Lenguaje**: Python 3
- **Plataforma**: CLI (Command Line Interface)
- **Creación**: 2 de Abril de 2024
- **Estado**: Herramienta + Ejecutable

### Descripción
Herramienta CLI para lectura de datos desde puerto serial con listado automático de puertos disponibles.

### Descripción Oficial
"Serial en Python"

### Librerías (3)
- **serial** - Comunicación puerto serial
- **serial.tools** - Detección de puertos
- **time** - Delays

### Contenido
- `Serial.py` - Script Python
- `Serial.exe` - Ejecutable Windows compilado
- `README.md` - Documentación

### Características
- Listado automático de puertos seriales disponibles
- Selección de puerto por usuario
- Lectura de datos en tiempo real
- Manejo de errores y reconexión
- CLI simple e intuitiva

---

## 8️⃣ T-WATCH Calculadora

**URL**: https://github.com/Marshall100W/T-WATCH-Calculadora

### Información
- **Lenguaje**: C++
- **Plataforma**: Arduino IDE
- **Hardware**: LILYGO T-WATCH 2020 V2
- **Creación**: 1 de Octubre de 2022
- **Estado**: Activo
- **Autor**: Alberto Mouriño Pardo

### Descripción
Calculadora interactiva con interfaz táctil para el LILYGO T-WATCH 2020.

### Descripción Oficial
"Calculadora para el LILYGO T-WATCH 2020"

### Librerías (2)
- **LilyGoWatch** - Framework T-WATCH
- **AXP20X** - Gestión de potencia

### Características
- Interfaz de calculadora clásica 4x4
- Operaciones matemáticas básicas: +, -, *, /
- Botón de borrado (C)
- Soporte para decimales
- Pantalla táctil responsiva
- Arquitectura modular con funciones separadas
- Debug por Serial

---

## 🔍 Análisis Comparativo

### Por Complejidad de Librerías
```
ESP-NOW              (7)  ████████░
Tkinter-Serial       (3)  ███░░░░░░
Python-Serial        (3)  ███░░░░░░
Resto                (2)  ██░░░░░░░
ESP32_OTA            (0)  ░░░░░░░░░
```

### Por Tipo de Aplicación
```
Hardware IoT:         4 proyectos (50%)
Comunicación:         1 proyecto  (12.5%)
Herramientas Python:  2 proyectos (25%)
Firmware:             1 proyecto  (12.5%)
```

### Por Madurez
```
2022-2024: Establecimiento de base (3 proyectos)
2024-2025: Expansión de herramientas Python (2 proyectos)
2025-2026: Innovación en comunicación (2 proyectos)
```
