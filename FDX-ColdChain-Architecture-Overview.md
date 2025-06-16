# 🌐 FDX ColdChain Architecture Overview

This diagram illustrates the end-to-end architecture of the **FDX ColdChain Platform**, which enables real-time temperature monitoring of critical commodities across global supply chains.

![](https://github.com/FDXSystems/user_coldchain/blob/main/img/architecture.png)
---

## 🔧 Core Components

### ☁️ FDX COLDCHAIN Cloud
The central platform that **collects**, **stores**, and **visualizes** temperature and logistics data.

### 🖧 MQTT SERVER
Acts as the **broker** for all data communication from gateways (RFID readers) deployed globally.

### 📡 GATEWAY RFID 
These gateways collect data from **RFID tags** (attached to packages or pallets) and publish it to the **MQTT server**.

### 🖧 OPUS: TAG RFID DATALOGGER
This is the **key component** of the system. It must be **installed on the package** and properly **configured** to collect temperature data throughout the entire journey of the goods.


---

## 🚚 Logistic Chain Integration

### 📦 RFID TAG on Packages
Each shipment is tagged with an **RFID sensor** (e.g., *OPUS tag from AXZON*) that continuously monitors and logs temperature.

### 🚛 Transport Methods
- **Truck**
- **Cargo Ship**
- **Airplane**

### 🏢 Storage Facilities
Cold rooms, warehouses, and logistics hubs are integrated for comprehensive tracking.

---

## 🔗 Data Flow

1. **RFID tags** capture temperature data.
2. **Gateways** read the RFID data and send it via **MQTT** to the server.
3. The **MQTT Server** forwards the data to the **FDX ColdChain** platform.
4. The **User Interface (UI)** displays real-time dashboards (example shown in top-right corner).
5. **External APIs** (FedEx, DHL, etc.) can be integrated for tracking, documentation, and automation.

---

## 🧠 Benefits

- ✅ Full traceability of temperature history for sensitive goods.
- 🔔 Real-time alerts and actionable insights.
- 🔗 Integration with shipment tracking numbers and invoices.
- 💊 Suitable for **pharmaceuticals**, **food**, and other **temperature-sensitive** commodities.

---

> _This system ensures compliance and reliability throughout the global cold chain ecosystem._
