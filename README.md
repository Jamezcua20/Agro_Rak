# AgroRak — Nodo Agrícola LoRaWAN de Ultra Bajo Consumo

**AgroRak** es un dispositivo IoT de grado industrial diseñado para la agricultura de precisión. El sistema adquiere telemetría en campo mediante sensores con lazo de corriente de 4–20 mA e interfaces RS-485 (Modbus RTU), transmitiendo los datos a largas distancias a través de redes LoRaWAN bajo un esquema de ultra bajo consumo de energía.

> **Nota sobre propiedad y derechos:** Este proyecto fue desarrollado por José de Jesús Amezcua López durante sus prácticas profesionales en **Galio Electronics**. El diseño de hardware y esquemáticos se incluyen en este repositorio como parte de su portafolio profesional con la debida autorización de la empresa.

---

## Características Principales

- **Procesamiento y Radio RF:** Módulo **RAK3172** (basado en el SoC STM32WLE5CC con núcleo ARM Cortex-M4).
- **Conectividad:** Protocolo **LoRaWAN** en la banda US915 (Clase A), optimizado para ciclos prolongados de *Deep Sleep*.
- **Lazo de Corriente 4–20 mA:** Front-end analógico con resistencia de precisión (1%) y filtrado pasabajo RC para transmisores de presión/nivel.
- **Interfaz RS-485 / Modbus RTU:** Transceptor dedicado para la integración de sondas agrícolas multivariable (NPK, pH, conductividad eléctrica, humedad de suelo).
- **Gestión Inteligente de Energía (Sensor Power Control):** Control de energización de la etapa analógica y bus RS-485 mediante un pin de habilitación (`EN`) desde el RAK3172. La alimentación a los sensores externos solo se activa durante la ventana de muestreo para maximizar la autonomía de la batería.
- **Power Management:** Sistema de carga de batería Li-Ion / LiFePO4 mediante panel solar y regulación LDO con ultra baja corriente de reposo ($I_q$).

---

## Arquitectura de Hardware

El diseño de la PCB fue realizado en **Altium Designer**, priorizando la integridad de señal y la eficiencia energética.
```text
                     +-------------------+
                     |    PANEL SOLAR    |
                     +---------+---------+
                               |
                               v
                     +-------------------+
                     | POWER MANAGEMENT  |
                     |   Charger & LDO   |
                     +---------+---------+
                               |
                               v
                     +-------------------+
                     |      RAK3172      |
                     |  (LoRaWAN + MCU)  |
                     +---+-----------+---+
                         |           |
            +------------+           +------------+
            |                        | (Datos/UART)
            v                        v
  +------------------+      +------------------+
  | Sensores 4-20 mA |      |    Bus RS-485    |
  | (Presión/Nivel)  |      |   (Modbus RTU)   |
  +--------+---------+      +--------+---------+
           ^                         ^
           |    [Pin ENABLE GPIO]    |
           +-------------------------+

```


## Especificaciones Técnicas

| Parámetro | Descripción |
| --- | --- |
| **Microcontrolador / RF** | RAK3172 (STM32WLE5CC) |
| **Frecuencia RF** | 915 MHz (US915) |
| **Entradas Analógicas** | Lazo de corriente 4–20 mA |
| **Entradas Digitales / Bus** | RS-485 (Half-Duplex) con protección TVS |
| **Estrategia de Energía** | Desconexión de sensores en *Sleep* vía GPIO `EN` |
| **Alimentación** | Batería recargable + Recarga Solar |
| **Herramienta de Diseño PCB** | Altium Designer |

---

## Estructura del Repositorio

- `hardware/`: Esquemáticos de diseño de la PCB creados en Altium Designer.
