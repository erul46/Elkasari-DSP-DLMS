
# ⚡ ELKASARI DSP S3 — Firmware ESP32-S3 (2-In / 4-Out DLMS)

<p align="center">
  <b>Firmware Digital Loudspeaker Management System (DLMS) Real-Time 48 kHz / 24-Bit berbasis ESP32-S3 dengan OLED 32-Band RTA &amp; Kontrol Web Bluetooth (BLE).</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Board-ESP32--S3%20(PSRAM)-00e5ff?style=for-the-badge&logo=espressif" alt="ESP32-S3">
  <img src="https://img.shields.io/badge/Sample%20Rate-48kHz%20%2F%2024--Bit%20I2S-3ee89a?style=for-the-badge" alt="48kHz 24-Bit">
  <img src="https://img.shields.io/badge/BLE-EDSP%20AXXX%202.4-blue?style=for-the-badge&logo=bluetooth" alt="BLE">
  <img src="https://img.shields.io/badge/Trial-48%20Jam%20Gratis%20Selamanya-ffc94a?style=for-the-badge" alt="Trial 48 Jam">
</p>

---

## 🎯 Tentang Firmware Ini

Firmware **ELKASARI DSP S3** mengubah modul **ESP32-S3 + 1× ADC PCM1808 + 2× DAC PCM5102A** menjadi prosesor audio **DLMS 2-Input 4-Output** berkinerja tinggi. Seluruh pemrosesan audio real-time dijalankan terpisah di inti DSP (`Core 0`) sehingga suara tetap jernih, stabil, dan bebas putus-putus saat Anda melakukan *tuning* lewat tombol/rotary di box maupun lewat HP melalui Bluetooth.

* 🌐 **Dashboard Kontrol (Tanpa Install APK):** 👉 **[Buka Web Dashboard ](https://erul46.github.io/EDSP32S3/)**
* 📱 **Aplikasi Dashboard Kontrol (Install APK):** 👉 
 **[Download aplikasi ](https://github.com/erul46/elkasari)**
* 📖 **Skema & Panduan Perakitan Hardware:** 👉 **[Dokumentasi](https://erul46.github.io/EDSP32S3/readme_elkasari_dsp.html)**
* **flash firmware tanpa aplikasi tambahan** ⚡ **[Web Flasher](https://erul46.github.io/EDSP32S3/flasher.html)**

---

## ⚙️ Kemampuan Mesin DSP & Fitur Hardware

* **Audio Engine 48.000 Hz / 24-Bit (Slot I2S 32-Bit):** Latensi rendah dan presisi tinggi untuk kebutuhan *live sound system*, miniatur, masjid, hingga audio rumahan.
* **Matrix Routing & Fasa 2×4:** Pilih sumber **IN A**, **IN B**, atau **MIX (L+R)** serta balik fasa (**0° / 180°**) di masing-masing dari 4 output.
* **Crossover Presisi (OUT 1&2 Main + OUT 3&4 Sub):** Filter *Linkwitz-Riley, Butterworth, Bessel, & Bypass* hingga kemiringan **48 dB/oct**.
* **9-Band Parametric EQ per Channel:** Dapat diatur langsung via dashboard grafik interaktif maupun menu lokal.
* **Time Alignment Delay Independen (4 Channel):** Hingga **100.0 ms** pada ESP32-S3 dengan PSRAM (atau maks. **50.0 ms** pada varian tanpa PSRAM).
* **Dynamic Limiter + Live GR Meter:** Perlindungan *clip* untuk tweeter dan speaker disertai pemantauan *Gain Reduction* real-time.
* **Subharmonic Synthesizer (*Glerr*):** Penguat nada sub-bass rendah khusus jalur Subwoofer (**OUT 3&4**).
* **Internal Signal Generator:** *Pink Noise, Sine Wave, Log Sweep,* dan *Warble Tone* langsung dari DSP untuk kalibrasi sistem.
* **Layar OLED SSD1306 Lokal + 32-Band RTA:** Menampilkan status Volume/Mute, Preset aktif (`P:1`–`P:8`), serta spektrum analyzer **32-Band FFT RTA** langsung di perangkat keras.
* **Kontrol Fisik Lengkap:** Rotary encoder + tombol **Back** dan **Mute** untuk pengoperasian penuh meski tanpa HP.
* **8 Bank Preset Memory & PIN Keamanan:** Tersimpan permanen di memori internal chip (NVS) lengkap dengan pengaman PIN Bluetooth 6 angka.

---

## 🔌 Daftar Pinout Hardware (GPIO ESP32-S3)

> ⚠️ **Penting:** Pastikan modul yang digunakan adalah **ESP32-S3** (disarankan varian dengan **PSRAM**, misalnya **N16R8**, agar fitur Delay 100 ms & buffer berjalan maksimal).

| Blok | Fungsi Sinyal | Keterangan Komponen | Pin GPIO ESP32-S3 |
| :--- | :--- | :--- | :---: |
| **I2S Clock** | `BCK` | Bit Clock (Shared ADC & DAC) | **`GPIO 46`** |
| **I2S Clock** | `WS` / `LRCK` | Word Select / Left-Right Clock | **`GPIO 9`** |
| **I2S Clock** | `MCLK` | Master Clock (untuk ADC PCM1808) | **`GPIO 18`** |
| **Audio In** | `DIN` | Data Input dari **ADC PCM1808** | **`GPIO 14`** |
| **Audio Out 1&2** | `DOUT` | Data Output ke **DAC 1 PCM5102A** (Main/High) | **`GPIO 17`** |
| **Audio Out 3&4** | `LOW_DOUT` | Data Output ke **DAC 2 PCM5102A** (Sub) | **`GPIO 15`** |
| **OLED Display** | `SDA` / `SCL` | **OLED SSD1306** I2C (`0x3C`, 400 kHz) | **`GPIO 8`** / **`GPIO 4`** |
| **Rotary Encoder** | `CLK` / `DT` / `SW` | Navigasi Menu & Volume Lokal | **`GPIO 5`** / **`GPIO 6`** / **`GPIO 7`** |
| **Tombol Fisik** | `BACK` / `MUTE` | Tombol Kembali & Panic Mute | **`GPIO 1`** / **`GPIO 2`** |

---

## 🔥 Cara Flashing Firmware (`.bin`) ke ESP32-S3

File rilis yang tersedia merupakan **Merged Binary (`.bin`)**, sehingga **tidak perlu repot membagi alamat partisi satu per satu**—cukup flash di alamat awal **`0x0`**.

### Opsi A — Menggunakan Flash Download Tool / `esptool` (PC)
1. Unduh file firmware `eDSP v5.6.zip / .bin` dari halaman **[Releases](../../releases)** repositori ini.
2. Sambungkan **ESP32-S3** ke komputer melalui port **USB-C (UART / OTG)** dalam mode download (jika tidak otomatis masuk mode boot, tahan tombol **BOOT**, tekan **RST**, lalu lepas **BOOT**).
3. Flash file firmware (Alamat flash non merged)
 elkasari_dsp_v5.6.cpp.bootloader.bin `0x0`
 elkasari_dsp_v5.6.cpp.partitions.bin `0x8000`
 elkasari_dsp_v5.6.cpp.bin            `0x10000`
4. atau Flash file firmware merged jika tersedia `singgle_frimware_merged.bin` ke alamat **`0x0`** (baudrate `460800` atau `921600`):
   ```bash
   esptool.py --chip esp32s3 --baud 460800 write_flash -z 0x0 elkasari_dsp_s3_merged.bin

* **flash firmware tanpa aplikasi tambahan** ⚡ **[Web Flasher](https://erul46.github.io/EDSP32S3/flasher.html)**
  
🔑 Mode Trial 48 Jam & Aktivasi Full

Firmware ini bisa langsung dicoba Gratis selama 48 Jam pemakaian aktif setelah
di-flash agar Anda dapat menguji wiring dan kualitas suaranya terlebih dahulu:

  - Mode Trial (48 Jam): Aktif Routing, Fase, Mixer, Crossover hingga 24 dB/oct,
    PEQ 5-Band, Delay maks. 5.0 ms, serta Load Preset Bank 1–2.
  - Mode Full (Permanen Offline): Membuka seluruh fitur penuh (9-Band PEQ,
    Slope 48 dB/oct, Delay 100 ms, Dynamic Limiter + GR Meter, Subharmonic
    Glerr, dan Save 8 Bank Preset) selamanya tanpa koneksi internet.
    - Jika masa trial habis perangkat tetap bisa di gunakan dengan batas volume -12db

Cara Aktivasi ke Mode Full:

1.  Cek Device ID unik board Anda melalui:
      - Layar OLED: masuk menu 6. SYSTEM → Info Lisensi, atau
      - Web Dashboard: hubungkan Bluetooth EDSP AXXXX 2.4, lalu buka TOOLS →
        SETUP & LISENSI.
2.  Kirimkan Device ID tersebut ke kontak resmi di bawah untuk mendapatkan kode
    aktivasi.
3.  Tempel kode aktivasi di menu TOOLS → SETUP & LISENSI, lalu tekan AKTIVASI
    KODE.

📞 Pemesanan Lisensi, Reseller & Dukungan Teknis

  - 💬 WhatsApp (ELKASARI AUDIO): `0813-1857-4216`

___
