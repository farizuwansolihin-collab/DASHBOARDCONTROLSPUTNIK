# 🚀 GARUDA CLOUD ROBOT HUD — TEAM 23

Antarmuka kendali jarak jauh berbasis web (*Head-Up Display* / HUD) untuk mengoperasikan robot IoT ESP32 dan memantau data telemetri sensor secara *real-time* melalui **Firebase Realtime Database**.

Antarmuka ini dirancang dengan arsitektur *single-file* (HTML, CSS, dan JavaScript murni tanpa *dependency* eksternal) serta mendukung mode layar penuh (*fullscreen*) responsif untuk pengoperasian melalui laptop maupun *smartphone* (mode *landscape*).

---

## ✨ Fitur Utama

* **Kendali Navigasi & Kecepatan (PWM):**
  * Kontrol pergerakan arah (**Maju, Mundur, Belok Kiri, Belok Kanan**) melalui tombol sentuh di layar maupun *shortcut* keyboard (`W/A/S/D` atau tombol panah).
  * Pengaturan kecepatan motor (**PWM 0–255**) dilengkapi tombol *preset* cepat (`100`, `180`, `255`).
  * Tombol **Emergency Stop** instan (`Spasi` atau tombol merah di layar) untuk menghentikan pergerakan motor seketika.
* **Kontrol Lengan & Capit Servo + Visualisasi SVG:**
  * Kendali sudut **Bracket / Lengan** (`0°–180°`, terhubung ke `GPIO 16`) dengan preset posisi (`30° Turun`, `90°`, `140° Siaga`).
  * Kendali bukaan **Capit / Gripper** (`20°–90°`, terhubung ke `GPIO 17`) dengan preset (`20° Buka`, `55° Sedang`, `90° Capit`).
  * Ilustrasi vektor (SVG) interaktif yang bergerak dinamis mengikuti perubahan sudut servo secara langsung.
* **Panel Telemetri Real-Time (Polling 800ms):**
  * **Waktu & Tanggal RTC:** Sinkronisasi waktu aktual dari modul RTC robot.
  * **Suhu Lingkungan & Objek (MLX90614):** Pemantauan suhu *ambient* dan suhu permukaan objek inframerah dengan peringatan visual otomatis saat suhu objek mencapai **$\ge 45^\circ\text{C}$** (*Hotspot Alert*).
  * **Status MicroSD:** Indikator kesiapan kartu memori, nama file log (`/data_robot.csv`), serta jumlah baris data yang tersimpan.
* **Pelaporan Hotspot Ganda & Manajemen WiFi Jarak Jauh:**
  * Pengiriman status deteksi `hotspot` (`true`/`false`) secara bersamaan ke **Database Pribadi Tim** dan **Database Pusat Evaluasi**.
  * Fitur **Ganti Hotspot ESP32** untuk mengirim sinyal *reset* WiFiManager jarak jauh sehingga ESP32 kembali membuka *Access Point* konfigurasi (`ROBOT-GARUDA-WIFI`).

---

## 🛠️ Arsitektur & Struktur Data Firebase

Aplikasi berkomunikasi menggunakan **Firebase REST API (`PATCH` & `GET`)** pada node `missions/<nama_tim>`:

```json
{
  "missions": {
    "team23": {
      "hotspot": false,
      "control": {
        "dir": "S",
        "pwm": 180,
        "arm": 90,
        "grip": 20,
        "seq": 1,
        "wifi_reset": false
      },
      "telemetry": {
        "date": "2026/12/08",
        "time": "21:50:00",
        "amb": 29.45,
        "obj": 32.10,
        "sd": true,
        "file": "/data_robot.csv",
        "rows": 124
      }
    }
  }
}
```

### Pemetaan Pin Perangkat Keras (ESP32)

| Komponen | Pin ESP32 | Rentang Nilai | Keterangan |
| :--- | :--- | :--- | :--- |
| **Servo Bracket (Lengan)** | `GPIO 16` | `0° – 180°` | Posisi default: `90°` |
| **Servo Capit (Gripper)** | `GPIO 17` | `20° – 90°` | Posisi default: `20°` (Terbuka) |
| **Sensor Suhu IR** | I2C (`SDA`/`SCL`) | `°C` | Sensor MLX90614 (Ambang hotspot $\ge 45^\circ\text{C}$) |

---

## 🚀 Cara Penggunaan

1. **Jalankan Antarmuka Web:**
   * Buka file `index.html` langsung di peramban (*browser*) modern (Chrome, Edge, Safari, atau Firefox), atau *deploy* menggunakan **GitHub Pages** / **Vercel**.
2. **Hubungkan ke Server:**
   * Masukkan nama node tim pada kolom `missions/` di pojok kiri atas (default: `team23`).
   * Klik tombol **Connect Server** hingga indikator status berubah menjadi hijau (**FIREBASE ONLINE**).
3. **Gunakan Mode Layar Penuh (Opsional):**
   * Klik tombol **⛶ Full** di pojok kanan atas untuk tampilan *cockpit* penuh tanpa gangguan bilah navigasi browser (sangat disarankan saat menggunakan ponsel dalam posisi *landscape*).

---

## ⌨️ Pintasan Keyboard (Laptop / PC)

| Tombol Keyboard | Fungsi |
| :--- | :--- |
| `W` atau `Panah Atas (↑)` | Bergerak **Maju** (`F`) |
| `S` atau `Panah Bawah (↓)` | Bergerak **Mundur** (`B`) |
| `A` atau `Panah Kiri (←)` | Belok **Kiri** (`L`) |
| `D` atau `Panah Kanan (→)` | Belok **Kanan** (`R`) |
| `Spasi (Spacebar)` | **Emergency Stop** — Menghentikan semua motor (`S`) |

---

## ⚙️ Konfigurasi Endpoint Firebase

Jika ingin mengganti alamat server Firebase, sesuaikan konstanta berikut di dalam tag `<script>` pada file `index.html`:

```javascript
// Firebase Pribadi (Kontrol & Telemetri)
const FB_ROOT = "https://garuda-hud-team23-default-rtdb.asia-southeast1.firebasedatabase.app/missions/";

// Firebase Pusat / Dosen (Laporan Hotspot >= 45C)
const FB_DOSEN_ROOT = "https://garudaoperationiot-default-rtdb.asia-southeast1.firebasedatabase.app/missions/";
```

> **Catatan:** Pastikan *Security Rules* pada Firebase Realtime Database mengizinkan akses baca/tulis (`read` & `write`) untuk jalur `missions/<team>` agar perintah kontrol dan telemetri dapat tersinkronisasi tanpa hambatan.
