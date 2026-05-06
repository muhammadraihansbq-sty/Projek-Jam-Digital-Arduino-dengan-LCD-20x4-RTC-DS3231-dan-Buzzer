# Jam Digital Arduino dengan LCD 20x4

Proyek ini adalah implementasi jam digital menggunakan Arduino Uno dengan tampilan LCD 20x4 dan modul RTC DS3231 untuk pemeliharaan waktu yang akurat.

## 📋 Daftar Isi

- [Fitur](#fitur)
- [Komponen Hardware](#komponen-hardware)
- [Diagram Koneksi](#diagram-koneksi)
- [Instalasi dan Setup](#instalasi-dan-setup)
- [Cara Penggunaan](#cara-penggunaan)
- [Struktur Kode](#struktur-kode)
- [Dokumentasi API](#dokumentasi-api)
- [Troubleshooting](#troubleshooting)

## ✨ Fitur

- ⏰ Menampilkan waktu real-time (jam, menit, detik) dengan akurasi tinggi
- 📅 Menampilkan tanggal lengkap (hari, tanggal, bulan, tahun) dalam bahasa Indonesia
- 🔊 Efek suara (tone) sebagai indikator setiap detik
- 📺 LCD 20x4 untuk tampilan yang jelas dan mudah dibaca
- 🔋 Baterai backup pada modul RTC untuk mempertahankan waktu saat power mati
- 🎓 Dirancang untuk proyek pembelajaran di lab robotika

## 🔧 Komponen Hardware

| Komponen | Jumlah | Spesifikasi |
|----------|--------|-------------|
| Arduino Uno | 1 | Microcontroller utama |
| LCD 20x4 | 1 | Display karakter 20 kolom × 4 baris |
| RTC DS3231 | 1 | Module Real Time Clock dengan akurasi tinggi |
| Buzzer/Speaker | 1 | Untuk output audio (pin 8) |
| Kabel Jumper | Sesuai | Untuk menghubungkan komponen |
| Power Supply | 1 | 5V untuk Arduino |
| Breadboard | 1 | Untuk koneksi (opsional) |

## 📐 Diagram Koneksi

### Pin Koneksi LCD ke Arduino:

```
LCD Pin  →  Arduino Pin
RS       →  7
EN       →  6
D4       →  5
D5       →  4
D6       →  3
D7       →  2
VSS      →  GND
VDD      →  5V
```

### Pin Koneksi RTC DS3231 ke Arduino:

```
RTC Pin  →  Arduino Pin
GND      →  GND
VCC      →  5V
SDA      →  A4 (I2C)
SCL      →  A5 (I2C)
```

### Pin Koneksi Buzzer/Speaker:

```
Buzzer(+) → Pin 8
Buzzer(-) → GND
```

## 🚀 Instalasi dan Setup

### Prasyarat

- Arduino IDE atau VS Code dengan PlatformIO
- Driver USB untuk Arduino Uno
- Library yang diperlukan (akan diinstall otomatis via PlatformIO)

### Langkah-langkah Instalasi

1. **Clone atau download proyek ini**
   ```bash
   git clone <repository-url>
   cd "Latihan Projek Jam Digital Arduino dengan LCD 20x4"
   ```

2. **Buka proyek di VS Code**
   ```bash
   code .
   ```

3. **PlatformIO akan otomatis menginstall dependencies:**
   - `LiquidCrystal` oleh FM. Delgado (v1.5.0+)
   - `RTClib` oleh Adafruit (v2.1.4+)

4. **Hubungkan Arduino Uno ke komputer via kabel USB**

5. **Upload sketch ke Arduino:**
   - Klik tombol **Upload** di toolbar PlatformIO
   - Atau gunakan shortcut: `Ctrl+Alt+U`

6. **Verifikasi koneksi komponen**
   - LCD harus menyala dan menampilkan "JAM DIGITAL"
   - Buzzer akan berbunyi saat menyala

## 💡 Cara Penggunaan

1. **Power on Arduino** melalui USB atau power supply eksternal
2. **Splash screen** akan ditampilkan selama 1 detik:
   ```
   JAM DIGITAL
   LAB ROBOTIK
   ```
3. **Display akan menampilkan informasi berikut:**
   - **Baris 1**: Hari, Tanggal/Bulan/Tahun
   - **Baris 2**: Waktu (Jam,Menit,Detik)
   - **Baris 4**: Nama institusi (SMP BQ Islamic BS Bogor)

4. **Update waktu:**
   - RTC akan secara otomatis mempertahankan waktu
   - Jika RTC kehilangan power, waktu akan di-reset sesuai waktu kompilasi program

## 📝 Struktur Kode

### Fungsi Utama

#### `setup()`
- Inisialisasi LCD (20 kolom × 4 baris)
- Inisialisasi modul RTC DS3231
- Cek apakah RTC kehilangan power
- Tampilkan splash screen
- Bersihkan LCD

#### `loop()`
- Baca waktu dan tanggal dari RTC
- Tampilkan hari dan tanggal di baris 1
- Tampilkan waktu di baris 2
- Tampilkan nama institusi di baris 4
- Bunyikan tone sebagai indikator
- Delay 250ms sebelum update berikutnya

#### `printAngka(int digits)`
**Fungsi helper** untuk menampilkan angka dengan format dua digit.
- Input: nilai angka (0-59 atau 0-99)
- Output: angka dengan leading zero jika < 10
- Contoh: 5 → "05", 15 → "15"

### Variabel Global

```cpp
LiquidCrystal lcd(7, 6, 5, 4, 3, 2)  // Inisialisasi LCD
RTC_DS3231 rtc                        // Inisialisasi RTC
char nameDay[7][12]                   // Array nama hari (Ahad-Sabtu)
```

## 📚 Dokumentasi API

### Library LiquidCrystal

**Inisialisasi:**
```cpp
LiquidCrystal(rs, en, d4, d5, d6, d7)
```

**Fungsi Umum:**
- `lcd.begin(cols, rows)` - Inisialisasi display
- `lcd.print(text)` - Cetak teks
- `lcd.setCursor(col, row)` - Atur posisi kursor
- `lcd.clear()` - Bersihkan layar

### Library RTClib (Adafruit)

**Inisialisasi:**
```cpp
RTC_DS3231 rtc
```

**Fungsi Umum:**
- `rtc.begin()` - Inisialisasi RTC
- `rtc.now()` - Dapatkan waktu saat ini
- `rtc.adjust(DateTime)` - Atur waktu RTC
- `rtc.lostPower()` - Cek jika RTC kehilangan power

**Metode DateTime:**
- `now.year()` - Tahun
- `now.month()` - Bulan (1-12)
- `now.day()` - Tanggal (1-31)
- `now.hour()` - Jam (0-23)
- `now.minute()` - Menit (0-59)
- `now.second()` - Detik (0-59)
- `now.dayOfTheWeek()` - Hari (0=Ahad, 6=Sabtu)

## 🐛 Troubleshooting

### LCD Tidak Menyala
- **Solusi:**
  1. Periksa koneksi pin LCD ke Arduino
  2. Verifikasi bahwa koneksi VCC dan GND benar
  3. Sesuaikan kontras dengan potensiometer di modul LCD

### Waktu Tidak Akurat / RTC Error
- **Solusi:**
  1. Pastikan koneksi SDA (A4) dan SCL (A5) benar
  2. Verifikasi library RTClib sudah terinstall
  3. Upload ulang sketch
  4. Periksa baterai RTC (jika sudah tua, ganti dengan CR2032 baru)

### Buzzer Tidak Berbunyi
- **Solusi:**
  1. Periksa koneksi pin 8
  2. Verifikasi buzzer/speaker berfungsi dengan baik
  3. Cek polaritas buzzer (+ ke pin 8, - ke GND)

### Program Tidak Upload
- **Solusi:**
  1. Periksa koneksi USB
  2. Pastikan driver Arduino Uno terinstall
  3. Pilih board dan port yang benar di PlatformIO
  4. Restart VS Code jika perlu

### LCD Menampilkan Karakter Aneh
- **Solusi:**
  1. Sesuaikan kontras LCD menggunakan potensiometer
  2. Verifikasi koneksi pin D4-D7
  3. Upload ulang sketch

## 📖 Referensi Tambahan

- [Arduino Official Documentation](https://www.arduino.cc/reference/)
- [LiquidCrystal Library](https://docs.arduino.cc/tutorials/communication/lcd-display)
- [Adafruit RTClib](https://github.com/adafruit/RTClib)
- [PlatformIO Documentation](https://docs.platformio.org/)

## 📄 Lisensi

Proyek ini adalah proyek pembelajaran untuk keperluan pendidikan.

## ✏️ Author

Dikembangkan sebagai bagian dari kegiatan lab robotika.

---

**Catatan:** Proyek ini menggunakan baterai backup pada modul RTC DS3231. Pastikan baterai dalam kondisi baik untuk mempertahankan jam saat power mati.