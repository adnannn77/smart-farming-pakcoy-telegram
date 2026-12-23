# Smart Farming Pakcoy: Penyiraman Otomatis & Monitoring via Telegram

Sistem penyiraman otomatis tanaman pakcoy dan monitoring ketinggian air tandon berbasis **ESP32** yang terintegrasi dengan **Telegram Bot**.

## Rangkaian Pin

| Komponen | Pin Komponen | Pin ESP32 / Koneksi |
| :--- | :--- | :--- |
| **Sensor Kelembapan Tanah** | VCC / GND / AO | `3V3` / `GND` / `D34` |
| **Sensor Ketinggian Air** | `+` / `-` / `S` | `3V3` / `GND` / `D35` |
| **Modul Relay** | VCC / GND / IN | `3V3` *(bukan VIN)* / `GND` / `D26` |
| **Pompa (Terminal Relay)** | COM / NO | `Baterai(+)` / `Pompa(+)` *(NC dibiarkan kosong)* |
| **Pompa (Negatif)** | `Pompa(-)` | `Baterai(-)` |
| **Daya ESP32** | MicroUSB | Laptop / Charger HP 2A *(terpisah dari baterai pompa)* |

## Library yang Dibutuhkan

Instal melalui **Tools > Manage Libraries** di Arduino IDE:
- `UniversalTelegramBot` (oleh Brian Lough)
- `ArduinoJson` (oleh Benoit Blanchon)

## Cara Kerja

- **Penyiraman Otomatis**: Jika kelembapan tanah `< 50%`, pompa menyiram selama `3 detik`, lalu jeda `5 detik` agar air meresap, kemudian dicek ulang. Siklus ini diulang sampai kelembapan tanah `>= 70%`.
- **Proteksi Tandon Kosong**: Jika air tandon `<= 10%`, pompa tidak akan menyala dan sistem mengirim notifikasi `"Air Akan Habis"` ke Telegram.
- **Batas Keamanan**: Jika sudah `10 putaran` penyiraman namun tanah belum mencapai `70%`, penyiraman dihentikan otomatis untuk keamanan (mengantisipasi sensor lepas atau selang bocor).
- **Mode Offline**: Penyiraman otomatis tetap berjalan meskipun koneksi WiFi terputus.
