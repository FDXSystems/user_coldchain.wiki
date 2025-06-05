---

## 🏠 Dashboard Overview

After login, users land on the **dashboard**, which shows all TAG avilable and status.

<img src="https://github.com/FDXSystems/user_coldchain/blob/main/img/1.overview.png?raw=true" width="600" alt="Dashboard Overview">


### 🔷 Status Summary Cards
- **High Temp**: TAGs with temperature above threshold
- **Battery Low**: Critically low battery TAGs
- **Tamper**: Devices physically tampered
- **Online**: TAGs currently reporting
- **Inactive**: TAGs not reporting

Each card is clickable and filters the list below.

### 🌡 TAG Cards
- Current temperature
- Last update timestamp
- TAG ID (e.g., `AXZ_0`)
- Company name (e.g., `Axzon`)
- Tracking number association
- **Color Indicators**:
  - 🔵 Below 0°C
  - 🔴 Above 0°C

---

## 📊 Temperature Monitoring View


Clicking on a TAG opens the detailed monitoring view.

<img src="https://github.com/FDXSystems/user_coldchain/blob/main/img/1.1.chart_tag.png" width="600" alt="Dashboard Overview">

### 📈 Temperature Chart
- **Black Line**: historic readings
- **Green Dashed Lines**: Threshold limits (e.g., -10°C, +10°C)
- **Red Markers**: Out-of-range readings
- **Blue Zoom Selector**: Time range control

### 🔲 Readings Panel
- Most recent critical values
- Temperature + timestamp
- Pagination for older data
- Threshold limits configured in each tag.
-Download CSV temperature.


### 🧊 TAG List
- Repeated at the bottom
- Same format as dashboard
- Shows TID, status, and optional tracking number

---

## 🛠 Sensor Management View

### 🔍 Search & Filter
- **TID**: Sensor identifier
- **Tracking Number**: Logistics reference (optional)
- **Company**: Auto-filled
- Pagination for navigation

### 🧾 Sensor Cards
- **TID** (e.g., `AAA_49`)
- **Tracking Number** (editable)
- **Manufacturer**: Always `Axzon`
- Action icons:
  - ⚙️ Settings
  - ✏️ Edit
  - 🗑️ Delete
- ✅ Checkbox: for batch actions


---