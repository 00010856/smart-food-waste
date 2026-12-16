# Smart Food Waste Management System (IoT)

An IoT smart bin and web dashboard for supermarket back stores. Staff log in with an RFID badge and scan a product's barcode. The bin looks up the product's waste category and opens the right compartment. Every disposal is recorded, and the dashboard warns about products that are close to expiry so they can be marked down or donated.

**Source code:** [gitlab.com/iot-project4021646/smart-waste-management](https://gitlab.com/iot-project4021646/smart-waste-management)
M2 MIAGE 2IS, Internet of Things module, Université Toulouse Capitole, November 2026. Team of 4.

## Screenshots

| Home | Dashboard |
|---|---|
| ![Home](docs/screenshots/home.png) | ![Dashboard](docs/screenshots/dashboard.png) |
| **Products & inventory** | **Waste tracking** |
| ![Products and inventory](docs/screenshots/products-inventory.png) | ![Waste tracking](docs/screenshots/waste-tracking.png) |
| **Bin control** | **Circuit (Raspberry Pi 1)** |
| ![Bin control](docs/screenshots/bin-control.png) | ![Circuit](docs/screenshots/circuit.png) |

![System architecture](docs/screenshots/architecture.png)

## How it works

```
Raspberry Pi 1 (bin)            Raspberry Pi 2                University server
RFID reader, USB barcode  ──►   Mosquitto MQTT broker   ──►   Node.js / Express API
camera, servo lid, button,      + gateway                     MongoDB
LEDs, speaker                                                 AngularJS dashboard
```

- **Sensing and actuation (Pi 1):** `smart_bin.py` (Python, about 800 lines) reads RFID badges over UART and decodes barcodes from a USB camera with OpenCV and pyzbar. It drives a servo lid whose angles stand for four bins (packaging, glass, food waste, residual), and it gives feedback with LEDs and a speaker. The Pi talks only to the MQTT broker.
- **Messaging:** 8 MQTT topics, QoS 1, JSON payloads, a last-will status message, and reconnection every 5 s.
- **Back end:** Node.js 22 and Express 4 provide a REST API for status, catalog, inventory, camera scans and bin control. Sessions use RFID-based login, every write is validated, and the API sends bin commands over MQTT.
- **Data:** MongoDB 4.0 with a documented schema. Unknown products are looked up in Open Food Facts.
- **Front end:** an AngularJS dashboard with inventory, expiry alerts, disposal history, Chart.js charts and bin control. Charts carry ARIA labels.
- **Disposal confirmation:** a disposal only counts once someone presses the physical button. The server's event ID travels with the command and comes back with the button press, so duplicate messages are ignored.
- **Sustainability:** assessed with an RGESN 2024 eco-design declaration. The service targets SDG 12.3 (halving food waste) and 12.5 (reducing waste).

## My role

I wrote most of the code: the Raspberry Pi program (RFID, barcode camera, servo, button, LEDs), the Express API with the MQTT command and confirmation logic, and the AngularJS dashboard. I presented the MQTT topics, physical confirmation and RFID login at the oral defence.

## Stack

Raspberry Pi · Python (paho-mqtt, OpenCV, pyzbar) · MQTT / Mosquitto · Node.js · Express · MongoDB · AngularJS · Chart.js
