# EKOLIN - Asistente de Voz IoT 🎙️🤖

**EKOLIN** es un proyecto integrador de Internet de las Cosas (IoT) desarrollado bajo la metodología de Aprendizaje Basado en Problemas (ABP). El sistema consiste en un asistente de voz perimetral que permite auditar variables físicas ambientales críticas (temperatura y niveles de ruido acústico) en tiempo real mediante comandos de voz estructurados desde una interfaz web local.

Este proyecto fue desarrollado para la tecnología en Gestión de Redes de Telecomunicaciones del **Instituto Tecnológico Metropolitano (ITM)**.

## 👥 Integrantes
* **Manuel Mendoza** (Responsable de Software, Nube e Integración)
* **Samuel Ramos** (Responsable de Hardware, Pruebas y Análisis)

---

## 🚀 Arquitectura del Sistema

El flujo de datos del ecosistema funciona de la siguiente manera:
1. **Frontend (Dashboard Web):** Captura el audio del usuario y procesa la señal mediante un modelo de redes neuronales convolucionales en el navegador utilizando **TensorFlow.js** y **Teachable Machine**.
2. **Backend API (Flask):** Al reconocer un comando con una confianza $\ge 75\%$, el navegador envía una petición HTTP POST al servidor local en Python.
3. **Hardware (Periferia):** El servidor Flask se comunica vía serial síncrona (**UART @ 115200 bps**) a través de USB con la tarjeta **BBC micro:bit V2**.
4. **Adquisición y Alerta:** La micro:bit toma las lecturas físicas de sus sensores integrados (micrófono MEMS y sensor térmico), las muestra en su matriz de $5\times5$ LEDs y devuelve los datos estructurados al servidor para ser guardados de forma persistente en un archivo `registros.csv`.

---

## 🛠️ Tecnologías y Herramientas Utilizadas

### Hardware
* **BBC micro:bit V2** (Procesador ARM Cortex-M4 nRF52833)
* Micrófono MEMS y Sensor de temperatura internos en placa
* Cable de datos Micro-USB

### Software y Librerías
* **MicroPython:** Firmware del nodo perimetral.
* **Python 3.10+ & Flask:** Servidor backend y API REST.
* **PySerial:** Comunicación serial local.
* **TensorFlow.js & Speech Commands:** Clasificación de audio en el cliente.
* **Teachable Machine:** Modelo entrenado con firmas espectrales de voz.

---

## 🗣️ Comandos de Voz Soportados

* `"temperatura"`: Solicita la lectura actual del transductor térmico (°C).
* `"ruido"`: Solicita el nivel de presión sonora relativo (escala 0-255).
* `"estado"`: Realiza un diagnóstico compuesto ambiental (Normal / Medio / Alerta).
* `"hola"`: Verifica el enlace de comunicación con el hardware (Muestra carita feliz).
* `"alerta"`: Dispara de forma manual una rutina visual de emergencia (Icono de calavera).

---
## Enlace drive para visualizar el proyecto realizado
https://drive.google.com/drive/folders/1srF9bnS_LGKf166WPK28gpNTxfwf2KYa?usp=sharing
