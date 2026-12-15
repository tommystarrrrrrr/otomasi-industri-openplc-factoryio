# Otomasi Industri — Sortir Barang 3 Warna (OpenPLC & Factory I/O)

Proyek mata kuliah **Otomasi Industri** yang mengintegrasikan **OpenPLC (Ladder Diagram)** dengan simulasi 3D **Factory I/O** melalui protokol **Modbus TCP/IP**.

## Arsitektur & Software
- **PLC / Controller**: OpenPLC Editor v4.2.11 + OpenPLC Runtime v4.2.4 (`Remote Device` / Modbus TCP Client, polling `20 ms`)
- **Plant Simulation**: Factory I/O v2.5.10 (`Modbus TCP/IP Server` pada `127.0.0.1:5030`, Slave ID `1`)
- **Bahasa Pemrograman**: Ladder Diagram (LD) — [main.ld](ujian_sortir_plc/pous/programs/main.ld)

## Fitur & Alur Kerja Sistem
Sistem menyortir 3 jenis barang dari Emitter (**Green Product Base**, **Blue Product Base**, dan **Metal Product Base**):
1. **Start**: Menjalankan Belt Conveyor dan Emitter (dengan kontrol pulsa `250 ms` setiap `2.5 s` agar jarak antar barang aman). *Vision Sensor* membaca jenis barang lalu mengunci (*latch*) ke *Diffuse Sensor* masing-masing stasiun. Saat *Diffuse Sensor* aktif, konveyor berhenti sementara, *Pusher* mendorong barang ke jalur buang, counter bertambah, lalu konveyor berjalan kembali setelah *Pusher* kembali ke *Back Limit*.
2. **Stop (NC)**: Menghentikan sistem secara aman. Jika *Pusher* sedang berada di tengah langkah dorong saat tombol Stop ditekan, *Pusher* tetap mundur ke posisi *Back Limit* sebelum berhenti penuh. Menekan **Start** melanjutkan siklus.
3. **Reset (NO)**: Menghentikan sistem, membersihkan seluruh *latch* dan status internal *Pusher*, serta mereset seluruh **Digital Display** (`Counter Hijau`, `Counter Biru`, `Counter Metal`, `Counter Total`) menjadi `0`.
4. **Emergency Stop (NC Latching)**: Menghentikan seluruh output seketika dan mengabaikan tombol **Start**, **Stop**, maupun **Reset** selama Emergency Stop aktif. Melepas Emergency Stop mengizinkan sistem kembali berjalan.

## Mapping I/O (Modbus TCP/IP)

### Discrete Inputs (Factory I/O → OpenPLC, FC2)
| Alamat PLC | Variabel | Komponen Factory I/O |
| :--- | :--- | :--- |
| `%IX0.0` | `Start_Btn` | PB ON (NO) |
| `%IX0.1` | `Stop_Btn_NC` | Push Button (NC) 0 |
| `%IX0.2` | `Reset_Btn` | Reset Button 0 (NO) |
| `%IX0.3` | `EStop_NC` | Emergency Stop 0 (NC) |
| `%IX0.4` | `Vision_Hijau` | Vision Sensor 1 (Hijau) |
| `%IX0.5` | `Diffuse_1` | Diffuse Sensor 1 (Hijau) |
| `%IX0.6` | `Pusher1_Front` | Pusher 1 (Front Limit) |
| `%IX0.7` | `Pusher1_Back` | Pusher 1 (Back Limit) |
| `%IX1.0` | `Vision_Biru` | Vision Sensor 2 (Biru) |
| `%IX1.1` | `Diffuse_2` | Diffuse Sensor 2 (Biru) |
| `%IX1.2` | `Pusher2_Front` | Pusher 2 (Front Limit) |
| `%IX1.3` | `Pusher2_Back` | Pusher 2 (Back Limit) |
| `%IX1.4` | `Vision_Kuning` | Vision Sensor 3 (Metal) |
| `%IX1.5` | `Diffuse_3` | Diffuse Sensor 3 (Metal) |
| `%IX1.6` | `Pusher3_Front` | Pusher 3 (Front Limit) |
| `%IX1.7` | `Pusher3_Back` | Pusher 3 (Back Limit) |

### Coils (OpenPLC → Factory I/O, FC15)
| Alamat PLC | Variabel | Komponen Factory I/O |
| :--- | :--- | :--- |
| `%QX0.0` | `Conveyor_Run` | Belt Conveyor (6m) 0 |
| `%QX0.1` | `Emitter_Emit` | Emitter 0 (Emit) |
| `%QX0.2` | `Pusher1_Out` | Pusher 1 (Hijau) |
| `%QX0.3` | `Pusher2_Out` | Pusher 2 (Biru) |
| `%QX0.4` | `Pusher3_Out` | Pusher 3 (Metal) |
| `%QX0.5` | `Start_Light` | L ON |
| `%QX0.6` | `Stop_Light` | Push Button (NC) 0 (Light) |
| `%QX0.7` | `Reset_Light` | Reset Button 0 (Light) |

### Holding Registers (OpenPLC → Factory I/O, FC16)
| Alamat PLC | Variabel | Komponen Factory I/O |
| :--- | :--- | :--- |
| `%QW0` | `Counter_Hijau` | Digital Display — Counter Hijau |
| `%QW1` | `Counter_Biru` | Digital Display — Counter Biru |
| `%QW2` | `Counter_Kuning` | Digital Display — Counter Metal |
| `%QW3` | `Counter_Total` | Digital Display — Counter Total |

## Struktur Folder
- `ujian_sortir_barang.factoryio` — File scene simulasi Factory I/O
- `ujian_sortir_plc/` — Proyek OpenPLC Editor v4 (`project.json`, `main.ld`, dan konfigurasi `devices/remote/factoryio.json`)

## Cara Menjalankan
1. Jalankan **OpenPLC Runtime v4** (`StartOpenPLC.bat`).
2. Buka `ujian_sortir_barang.factoryio` di **Factory I/O**, lalu pastikan di **File → Drivers** driver aktif adalah **Modbus TCP/IP Server** (`127.0.0.1:5030`, Slave ID `1`).
3. Buka folder `ujian_sortir_plc/` di **OpenPLC Editor**, klik **Upload** ke `127.0.0.1`, lalu **Start PLC** hingga status menjadi `PLC: RUNNING`.
4. Tekan **Play** di Factory I/O dan operasikan panel kontrol (**Start**, **Stop**, **Reset**, **Emergency Stop**).
