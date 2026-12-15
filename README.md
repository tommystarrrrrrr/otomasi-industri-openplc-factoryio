# Otomasi Industri — OpenPLC & Factory I/O

Repository proyek dan praktikum mata kuliah **Otomasi Industri** menggunakan **OpenPLC (Ladder Diagram)** yang terintegrasi dengan **Factory I/O** melalui protokol **Modbus TCP/IP**.

## Proyek Utama: Sistem Sortir Barang 3 Warna

Simulasi stasiun sortir otomatis untuk memisahkan 3 jenis barang (**Green Product Base**, **Blue Product Base**, dan **Metal Product Base**) menggunakan 3 *Vision Sensor*, 3 *Diffuse Sensor*, dan 3 *Pusher* monostabil, lengkap dengan panel kontrol industri dan *Digital Display* counter.

### Software & Protokol
- **OpenPLC Editor**: v4.2.11 (bahasa *Ladder Diagram* — 66 rung pada `main.ld`)
- **OpenPLC Runtime**: v4.2.4
- **Factory I/O**: v2.5.10
- **Komunikasi**: Modbus TCP/IP (`127.0.0.1:5030`, Slave ID `1`, polling `20 ms`)
  - **Factory I/O** berperan sebagai **Modbus TCP/IP Server**
  - **OpenPLC Runtime** berperan sebagai **Remote Device (Modbus TCP Client / Master)**

---

### Komponen pada Scene Factory I/O
- **Belt Conveyor (6m)** × 1
- **Emitter** × 1 (`Green Product Base`, `Blue Product Base`, `Metal Product Base`)
- **Vision Sensor** × 3 (`Hijau`, `Biru`, `Metal`)
- **Diffuse Photoelectric Sensor** × 3 (`Diffuse 1`, `Diffuse 2`, `Diffuse 3`)
- **Monostable Pusher** × 3 (dilengkapi *Front Limit* & *Back Limit*)
- **Remover** × 3 (aktif otomatis pada akhir tiap jalur *chute*)
- **Panel Kontrol**: Tombol `Start` (NO), `Stop` (NC), `Reset` (NO), `Emergency Stop` (NC *latching*)
- **Digital Display** × 4 (`Counter Hijau`, `Counter Biru`, `Counter Metal`, `Counter Total`)

---

### Alur Kerja Sistem
1. **Start**: Menekan tombol `Start` menyalakan konveyor dan membangkitkan pulsa `Emitter` teratur (jeda `2.5 s` saat konveyor berjalan, pulsa `250 ms`) agar jarak antar barang aman dan tidak bertumpuk.
2. **Deteksi & Sortir**: `Vision Sensor` mendeteksi warna barang dan menyimpannya ke *latch* menuju `Diffuse Sensor` terkait (`TON` timeout `1.8 s` membersihkan *latch* usang). Saat barang tiba di `Diffuse Sensor`, konveyor berhenti sejenak, `Pusher` mendorong barang ke *chute* dan menaikkan counter warna serta total, lalu konveyor berjalan kembali setelah `Pusher` kembali ke *Back Limit*.
3. **Stop**: Menekan tombol `Stop` menghentikan konveyor dan siklus sistem. Jika ada `Pusher` yang sedang di tengah langkah, `Pusher` tetap mundur kembali ke *Back Limit* demi keamanan. Menekan `Start` kembali akan melanjutkan siklus.
4. **Reset**: Menekan tombol `Reset` (saat `Emergency Stop` tidak aktif) menghentikan sistem, membersihkan seluruh *latch* dan status `Pusher`, serta mereset seluruh counter (`Digital Display`) ke `0`.
5. **Emergency Stop**: Menekan `Emergency Stop` langsung mematikan seluruh output fisik dan mengabaikan tombol `Start`, `Stop`, maupun `Reset`. Melepas/menekan kembali `Emergency Stop` akan mengizinkan sistem kembali beroperasi.

---

### Struktur Folder
```text
.
├── README.md
├── .gitignore
├── docs/
│   └── wiring-io-mapping.md        # Tabel alamat Modbus & I/O PLC
├── ujian_sortir_barang.factoryio   # File scene Factory I/O v2.5.10
└── ujian_sortir_plc/               # Proyek OpenPLC Editor v4
    ├── project.json
    ├── devices/
    │   ├── configuration.json
    │   └── remote/factoryio.json   # Konfigurasi Modbus TCP Client (127.0.0.1:5030)
    └── pous/programs/main.ld       # Program Ladder Diagram
```

---

### Cara Menjalankan Simulasi
1. Jalankan **OpenPLC Runtime v4** (`StartOpenPLC.bat`).
2. Buka `ujian_sortir_barang.factoryio` di **Factory I/O**, lalu pastikan di **File → Drivers** driver **`Modbus TCP/IP Server`** aktif pada `127.0.0.1:5030` (Slave ID `1`).
3. Buka folder `ujian_sortir_plc` di **OpenPLC Editor**, klik **Upload** ke `127.0.0.1`, lalu klik **Start PLC** hingga status menjadi **`PLC: RUNNING`**.
4. Kembali ke **Factory I/O**, tekan **Play**, lalu tekan tombol **Start** hijau pada panel kontrol.

Detail pemetaan pin lengkap tersedia di [docs/wiring-io-mapping.md](docs/wiring-io-mapping.md).
