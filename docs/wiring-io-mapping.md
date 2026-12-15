# Pemetaan I/O & Alamat Modbus TCP/IP

Konfigurasi komunikasi antara **Factory I/O (Modbus TCP/IP Server)** dan **OpenPLC Runtime v4 (`factoryio.json`)**:
- **Host**: `127.0.0.1`
- **Port**: `5030`
- **Slave ID**: `1`
- **Cycle Time**: `20 ms`

---

## 1. Discrete Inputs (`FC 2` — Read Discrete Inputs)

| Alamat Modbus | Alamat IEC | Variabel OpenPLC | Komponen Factory I/O | Keterangan |
|---|---|---|---|---|
| 0 | `%IX0.0` | `Start_Btn` | `PB ON` | Tombol Start (NO) |
| 1 | `%IX0.1` | `Stop_Btn_NC` | `Push Button (NC) 0` | Tombol Stop (NC: `TRUE` normal) |
| 2 | `%IX0.2` | `Reset_Btn` | `Reset Button 0` | Tombol Reset (NO) |
| 3 | `%IX0.3` | `EStop_NC` | `Emergency Stop 0` | Tombol E-Stop (NC latching: `TRUE` normal) |
| 4 | `%IX0.4` | `Vision_Hijau` | `Vision Sensor 1 (Hijau)` | Mode: `Green Bases` |
| 5 | `%IX0.5` | `Diffuse_1` | `Diffuse Sensor 1 (Hijau)` | Deteksi posisi Pusher 1 |
| 6 | `%IX0.6` | `Pusher1_Front` | `Pusher 1 (Front Limit)` | Limit depan Pusher 1 |
| 7 | `%IX0.7` | `Pusher1_Back` | `Pusher 1 (Back Limit)` | Limit belakang Pusher 1 |
| 8 | `%IX1.0` | `Vision_Biru` | `Vision Sensor 2 (Biru)` | Mode: `Blue Bases` |
| 9 | `%IX1.1` | `Diffuse_2` | `Diffuse Sensor 2 (Biru)` | Deteksi posisi Pusher 2 |
| 10 | `%IX1.2` | `Pusher2_Front` | `Pusher 2 (Front Limit)` | Limit depan Pusher 2 |
| 11 | `%IX1.3` | `Pusher2_Back` | `Pusher 2 (Back Limit)` | Limit belakang Pusher 2 |
| 12 | `%IX1.4` | `Vision_Kuning` | `Vision Sensor 3 (Metal)` | Mode: `Metal Bases` |
| 13 | `%IX1.5` | `Diffuse_3` | `Diffuse Sensor 3 (Metal)` | Deteksi posisi Pusher 3 |
| 14 | `%IX1.6` | `Pusher3_Front` | `Pusher 3 (Front Limit)` | Limit depan Pusher 3 |
| 15 | `%IX1.7` | `Pusher3_Back` | `Pusher 3 (Back Limit)` | Limit belakang Pusher 3 |

---

## 2. Coils (`FC 15` — Write Multiple Coils)

| Alamat Modbus | Alamat IEC | Variabel OpenPLC | Komponen Factory I/O |
|---|---|---|---|
| 0 | `%QX0.0` | `Conveyor_Run` | `Belt Conveyor (6m) 0` |
| 1 | `%QX0.1` | `Emitter_Emit` | `Emitter 0 (Emit)` |
| 2 | `%QX0.2` | `Pusher1_Out` | `Pusher 1 (Hijau)` |
| 3 | `%QX0.3` | `Pusher2_Out` | `Pusher 2 (Biru)` |
| 4 | `%QX0.4` | `Pusher3_Out` | `Pusher 3 (Metal)` |
| 5 | `%QX0.5` | `Start_Light` | `L ON` |
| 6 | `%QX0.6` | `Stop_Light` | `Push Button (NC) 0 (Light)` |
| 7 | `%QX0.7` | `Reset_Light` | `Reset Button 0 (Light)` |

---

## 3. Holding Registers (`FC 16` — Write Multiple Registers)

| Alamat Modbus | Alamat IEC | Variabel OpenPLC | Komponen Factory I/O |
|---|---|---|---|
| 0 | `%QW0` | `Counter_Hijau` | `Counter Hijau` |
| 1 | `%QW1` | `Counter_Biru` | `Counter Biru` |
| 2 | `%QW2` | `Counter_Kuning` | `Counter Metal` |
| 3 | `%QW3` | `Counter_Total` | `Counter Total` |
| — | `%QW4` | `Tmp_Sum` | *(Internal penjumlahan STruC++)* |
