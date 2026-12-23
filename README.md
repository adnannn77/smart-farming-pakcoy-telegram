## English

# Smart Farming Pakcoy

An automated pakcoy watering and water tank monitoring system built with ESP32 and Telegram Bot.

## Features

- Automatic watering when soil moisture drops below 50% (3s watering, 5s pause, repeated until moisture reaches 70%)
- Low water tank protection (stops the pump when water level is at or below 10% and sends a Telegram alert)
- Safety limit that stops watering after 10 cycles if soil moisture still has not reached 70%
- Works offline for automatic watering even when WiFi is disconnected
- Remote monitoring and notifications via Telegram Bot

## Hardware & Pinout

| Component | Component Pin | ESP32 / Connection |
| :--- | :--- | :--- |
| Soil Moisture Sensor | VCC / GND / AO | `3V3` / `GND` / `D34` |
| Water Level Sensor | `+` / `-` / `S` | `3V3` / `GND` / `D35` |
| Relay Module | VCC / GND / IN | `3V3` (not VIN) / `GND` / `D26` |
| Water Pump (Relay) | COM / NO | `Battery(+)` / `Pump(+)` (leave NC empty) |
| Water Pump (Negative) | `Pump(-)` | `Battery(-)` |
| ESP32 Power | MicroUSB | Laptop or 2A charger (separate from pump battery) |

## Libraries

Install these libraries via **Tools > Manage Libraries** in Arduino IDE:

- `UniversalTelegramBot` (by Brian Lough)
- `ArduinoJson` (by Benoit Blanchon)

## Getting Started

1. Clone this repository:
   ```bash
   git clone https://github.com/adnannn77/smart-farming-pakcoy-telegram.git
   ```
2. Open `pakcoy_telegram.ino` in Arduino IDE.
3. Install the required libraries listed above.
4. Fill in `WIFI_SSID`, `WIFI_PASS`, `BOT_TOKEN`, and `CHAT_ID` with your own credentials.
5. Select your ESP32 board and port, then upload the sketch.

---

## Bahasa Indonesia

# Smart Farming Pakcoy

Sistem penyiraman otomatis tanaman pakcoy dan monitoring ketinggian air tandon berbasis ESP32 yang terintegrasi dengan Telegram Bot.

## Fitur

- Penyiraman otomatis saat kelembapan tanah di bawah 50% (menyiram 3 detik, jeda 5 detik, diulang sampai tanah mencapai 70%)
- Proteksi tandon kosong (pompa otomatis mati saat air tandon <= 10% dan mengirim notifikasi ke Telegram)
- Batas keamanan yang menghentikan penyiraman setelah 10 putaran jika kelembapan tanah belum mencapai 70%
- Penyiraman otomatis tetap berjalan meskipun koneksi WiFi terputus
- Monitoring dan notifikasi jarak jauh melalui Telegram Bot

## Rangkaian Pin

| Komponen | Pin Komponen | Pin ESP32 / Koneksi |
| :--- | :--- | :--- |
| Sensor Kelembapan Tanah | VCC / GND / AO | `3V3` / `GND` / `D34` |
| Sensor Ketinggian Air | `+` / `-` / `S` | `3V3` / `GND` / `D35` |
| Modul Relay | VCC / GND / IN | `3V3` (bukan VIN) / `GND` / `D26` |
| Pompa (Terminal Relay) | COM / NO | `Baterai(+)` / `Pompa(+)` (NC dibiarkan kosong) |
| Pompa (Negatif) | `Pompa(-)` | `Baterai(-)` |
| Daya ESP32 | MicroUSB | Laptop atau charger HP 2A (terpisah dari baterai pompa) |

## Library

Instal library berikut melalui **Tools > Manage Libraries** di Arduino IDE:

- `UniversalTelegramBot` (oleh Brian Lough)
- `ArduinoJson` (oleh Benoit Blanchon)

## Cara Penggunaan

1. Clone repositori ini:
   ```bash
   git clone https://github.com/adnannn77/smart-farming-pakcoy-telegram.git
   ```
2. Buka file `pakcoy_telegram.ino` di Arduino IDE.
3. Instal library yang dibutuhkan sesuai daftar di atas.
4. Isi `WIFI_SSID`, `WIFI_PASS`, `BOT_TOKEN`, dan `CHAT_ID` sesuai konfigurasi kamu.
5. Pilih board dan port ESP32, lalu upload program.
