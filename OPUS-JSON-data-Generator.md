the following link :
> URL: [https://coldchain.fdx.systems:5555](https://coldchain.fdx.systems:5555)

This tool allows users to generate a JSON data file for OPUS tag simulations with the main parameters to integrate to coldChain platform, used primarily for MQTT-based temperature data logging and testing.



---

## ✅ Overview

This generator creates configuration files (`OpusStatus.json`) to simulate temperature logging via MQTT using specific intervals, ranges, and sine-based formulas.

---

## 🔧 Configuration Fields

### 🔌 MQTT Connection

- **Broker**: MQTT broker hostname (e.g., `coldchain_01.fdx.systems`)
- **Port**: MQTT port (default: `1883`)

### 📡 Topic Configuration

- **Topic**: MQTT topic to which data is published (e.g., `fx9600_123/data`) 

### 🏷 Tag Identification

- **EPC**: Electronic Product Code (e.g., `AF1234`)
- **TID**: Tag Identifier (e.g., `AF1234`)
- **Number of Tags**: Number of tags to simulate

### ⏲ Logging Parameters

- **Interval**: Time between log entries (e.g., `1 second`)
- **Number of Logged Data Points**: Total entries to generate
- **Start Datetime for Logged Data**: Logging start timestamp (e.g., `14/06/2025 19:09`)

### 🌡 Temperature Parameters

- **Temperature Lower Limit**: Minimum value (e.g., `-10`)
- **Temperature Upper Limit**: Maximum value (e.g., `10`)

#### 📐 Formula for Simulated Temperature

```text
temperature = A * sin(time) + B + C

Where:
- A: Sine wave amplitude

- B: Offset/base temperature

- C: Random noise (between 0 and C)
