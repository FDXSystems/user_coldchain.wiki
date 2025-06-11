# 🧊 CRUD - Gateway RFID (Cold Chain Platform)

This section describes how to manage RFID gateways in the **Cold Chain Platform** through basic **CRUD** (Create, Read, Update, Delete) operations.

<img src="https://github.com/FDXSystems/user_coldchain/blob/main/img/3.gateway_config.png" width="600" alt="Dashboard Overview">


---

## ✅ Create (Add a New Gateway / Topic)

To add a new gateway:

1. Use the **left panel** labeled.
2. Fill in the following fields:
   - **Topic** (required)
   - **Device** (optional)
   - **Model** (optional)
3. Click the **ADD** button to save the new gateway.

---

## 🔍 Read (View Existing Gateways)

- Registered gateways appear on the **right side** of the screen.
- Each gateway card displays:
  - **Device ID** (e.g., `12345678`)
  - **Device Name** (e.g., `zebra`)
  - **Model** (e.g., `9600`)
  - **Green number**: the number of valid MQTT messages received (e.g., `1268`)
  - **Last Update**: timestamp of the last valid message received (e.g., `28/04/2025 14:23:09`)

> You can use the **search bar** and **pagination controls** at the top to navigate the list of topics.

---

## ✏️ Update (Edit Existing Gateway)

- There is no visible **Edit** button on this screen.
- To update gateway information, you may need to:
  - Access a different section of the platform.
  - Or **delete** the entry and **re-add** it with the correct details.

---

## 🗑️ Delete (Remove Gateway)

- No direct **Delete** option is shown in this view.
- Deletion may be:
  - Available only to **admin users**
  - Or handled via a separate interface

---

## Notes

- This interface is specific to **RFID gateways**.
- The number shown in **green** indicates how many valid **MQTT messages** have been received for that topic.

