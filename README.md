# Fingerprint Gate Lock with Mobile Alerts

ESP32-based smart door lock with fingerprint authentication and real-time mobile notifications.

## Features
- Fingerprint authentication using R307 sensor
- Real-time push notifications on mobile via ntfy.sh
- Dual-core FreeRTOS task architecture
- WiFi connected over HTTP

## Components Used
- ESP32
- R307 Fingerprint Sensor
- Relay Module
- Power Supply (5V)

## How It Works
FreeRTOS dual-core setup separates WiFi and fingerprint tasks to prevent blocking conflict.
On successful fingerprint match — door unlocks and mobile alert is sent instantly.

## Skills Demonstrated
Embedded C · FreeRTOS · ESP32 · Sensor Interfacing · IoT · HTTP
