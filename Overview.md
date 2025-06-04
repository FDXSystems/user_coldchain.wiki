# ❄️ Cold Chain Platform – Introduction

Welcome to the **Cold Chain Platform**, a web-based system designed to monitor, manage, and analyze temperature-sensitive assets in real time base on TAG RFID from AZXON company.

This platform is built for companies that depend on cold chain logistics, such as food, pharmaceuticals, biotech, and industrial supply chains — where temperature control is critical.

---

## 🚀 What You Can Do with the Platform.

the platform is capable to receibe heigh volume of data caming of the TAG via MQTT protocol and quickly this data is avilable for that the user analysis online or downloable from UI.
If the TAG is read for more one GATEWAY RFID in the TAG travel, the platform store the new data, showing to user only unique data in all travel of the tags.


### ✅ Key Capabilities

- **Real-Time Monitoring**  
  Track temperature data from IoT sensors (TAGs) deployed in your supply chain.

- **Alerts & Status Insights**  
  Get instant visibility on high temperature events, low battery alerts, tampering, and device status.

- **Historical Charts**  
  Visualize temperature trends over time with detailed graphs and threshold indicators.

- **Sensor Management**  
  Add new sensors, update tracking IDs, and manage device metadata.

- **MQTT Topic Integration**  
  Easily configure and monitor MQTT topics for device data ingestion.

- **Role-Based Access Control**  
  Fine-grained permissions ensure the right users access the right features.

- **Downloadable Reports**  
  Generate and export temperature reports for audits, quality control, and regulatory compliance.

---

## 👤 Who Should Use This Platform?

| User Role       | Typical Use Case                                      |
|------------------|--------------------------------------------------------|
| **Company Admin**  | Manage company-specific devices, topics, users        |
| **Company User**   | Monitor sensor data, download reports, stay compliant |

---

## 🧭 First-Time User Tips

1. **Check the Dashboard**  
   After login, the dashboard gives you an overview of all your sensors and their current status.

2. **Explore Your TAGs**  
   Click on a TAG card to view its temperature history, threshold breaches, and real-time data.

3. **Use Filters & Search**  
   Quickly find TAGs, sensors, or MQTT topics using the search bar and filters.

4. **Configure Devices**  
   As an admin, go to the Sensor or Topic management views to add or update devices.

5. **Download Reports**  
   Use the report buttons to export temperature data as needed.

---

## 🧩 How It Works – Behind the Scenes

- **Devices (TAGs)** send temperature data via **MQTT**
- The platform listens on **configured topics**
- Data is stored, visualized, and analyzed in real time
- Users access filtered data based on their role and permissions

---

Need more help? Visit the full documentation or contact your administrator to get started.
