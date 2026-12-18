# HydroSense

Sistem monitoring dan kontrol hidroponik berbasis IoT. Data sensor dibaca oleh mikrokontroler, dikirim lewat ESP32 ke backend, disimpan di database, lalu ditampilkan di aplikasi mobile.

## Arsitektur

## Struktur Repositori

| Folder | Fungsi | Teknologi |
|---|---|---|
| `ATMEGA2560_PA_2_12/` | Membaca sensor dan mengontrol aktuator | Arduino C++ |
| `ESP32_PA_2_12/` | Penghubung WiFi, mengirim data ke backend | Arduino C++ (ESP32) |
| `BACKEND_PA_2_12/` | REST API, autentikasi, penyimpanan data | Python, Flask, PostgreSQL |
| `FRONTEND_PA_2_12/` | Aplikasi monitoring dan kontrol | Flutter / Dart |

## Fitur

- Monitoring data sensor secara real-time (TODO: sebutkan sensor, misalnya pH, TDS, suhu)
- Kontrol aktuator (TODO: misalnya pompa nutrisi, pompa air)
- Login pengguna dengan peran (role)
- Penyimpanan riwayat data di PostgreSQL

## Komponen Hardware

- ATmega2560
- ESP32
- TODO: daftar sensor, relay, pompa, catu daya

## Cara Menjalankan

### 1. Backend

```bash
cd BACKEND_PA_2_12
python -m venv venv
venv\Scripts\activate        # Linux: source venv/bin/activate
pip install flask psycopg2-binary flask-cors
python app_PA_2_12.py
```

Siapkan database PostgreSQL (port 5432) dan sesuaikan pengaturan koneksi di `app_PA_2_12.py`.

### 2. Firmware

1. Buka `ATMEGA2560_PA_2_12/mega1.ino` di Arduino IDE, pilih board Arduino Mega 2560, lalu upload.
2. Buka `ESP32_PA_2_12/espterbaru.ino`, ubah SSID, password WiFi, dan alamat server backend, lalu upload ke ESP32.

### 3. Aplikasi

```bash
cd FRONTEND_PA_2_12
flutter pub get
flutter run
```

## Dokumentasi

TODO: tambahkan tangkapan layar aplikasi dan foto rangkaian di folder `docs/`.

## Catatan Keamanan

Kredensial pada kode ini hanya untuk keperluan pengembangan. Untuk penggunaan sebenarnya, simpan password di variabel environment atau file yang tidak ikut ke repositori.

## Penulis

Markos Panjaitan
