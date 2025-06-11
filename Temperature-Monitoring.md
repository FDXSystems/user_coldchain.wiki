# 📈 Sensor Data Monitoring View - Cold Chain Platform

This view allows real-time monitoring and visualization of temperature data from sensors connected to the Cold Chain Platform.

![](https://github.com/FDXSystems/user_coldchain/blob/main/img/1.1.chart_tag.png)
---

## 🔺 Temperatures Over Time (Graph)

- Displays a **time-series chart** of temperature data.
- Y-axis shows **temperature in °C**, with customizable min/max thresholds (e.g., `-10°C` to `+10°C`).
- X-axis shows the **timestamp** of the readings.
- Red points highlight **temperature threshold violations** (e.g., above `10°C`).
- Includes zoom and scroll features to explore specific time intervals.
- A download button allows exporting data.

---

## 🔍 Critical Sensor Temperatures

- Located to the right of the graph.
- Displays **real-time or recent critical temperature values**.
- Each box shows:
  - Temperature value (e.g., `10.79`)
  - Timestamp of reading (e.g., `28/04/2025, 12:18:19`)
- Helps identify hotspots or excursions quickly.

---

## 🌡️ Package Temperature Cards

- Below the graph, a dashboard displays multiple **sensor readings** in a card layout.
- Each card includes:
  - **Package Temperature** value in °C
  - **Timestamp** of last update
  - **Sensor Source** (e.g., Axzon)
  - **Sensor ID** (e.g., `AAA_14`)
  - Optional **tracking number field**
- The circular gauge visual highlights temperature levels at a glance.

---

## 🔁 Navigation & Search

- Use **pagination controls** to navigate between pages of sensors.
- A **search bar** is available to filter sensors by name, ID, or other metadata.


# 📥 Export Sensor Data (CSV Format)

The Cold Chain Platform allows exporting sensor temperature data in CSV format for external analysis, auditing, or compliance reporting.
![](https://github.com/FDXSystems/user_coldchain/blob/main/img/4.data_download.png)
---

## 📄 Example CSV Structure


```csv
Alarm Name,Comp Name,Status,Temp Sens,Temp Low,Temp Up,Temp At,TID,Tracking
HIGH_TEMPERATURE,FDX,1,0.02,-10,10,28-04-25 15:26,AXZ_4,

Tamper,Temperatura,Fecha,Hora
FALSE,3.1,28-04-25,12:18:00
FALSE,2.5,28-04-25,12:18:01
FALSE,0.48,28-04-25,12:18:02
...


---

## 📝 Notes

- This interface is especially useful for:
  - Cold chain compliance monitoring
  - Real-time alerts for temperature deviations
  - Visual inspection of package-level conditions
- Sensor data is likely sourced via **MQTT**, processed and visualized on this dashboard.




