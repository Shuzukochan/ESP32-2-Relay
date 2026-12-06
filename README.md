# ESP32 2-Channel Relay Board

Mạch relay 2 kênh dùng **ESP32-WROOM-32**, có sẵn mạch nạp USB-C (CP2102N) tự reset/boot, cách ly quang (PC817) cho từng kênh relay. Thiết kế bằng **KiCad**.

![KiCad](https://img.shields.io/badge/KiCad-10-314CB0?logo=kicad&logoColor=white)
![MCU](https://img.shields.io/badge/MCU-ESP32--WROOM--32-E7352C?logo=espressif&logoColor=white)
![License](https://img.shields.io/badge/License-CERN--OHL--P--2.0-green)

<p align="center">
  <img src="docs/pcb-3d.png" width="80%" alt="ESP32 2-Channel Relay – 3D render">
</p>

| Mặt trên | Mặt dưới |
|:---:|:---:|
| <img src="docs/pcb-top.png" width="380"> | <img src="docs/pcb-bottom.png" width="380"> |

## Thông số

| Mục | Giá trị |
|---|---|
| Vi điều khiển | ESP32-WROOM-32 (Wi-Fi + Bluetooth) |
| Số kênh relay | 2 × SRD-05VDC-SL-C (SPDT, cuộn hút 5 V) |
| Ngõ ra relay | Terminal block 3 chân 5.08 mm: **NO – COM – NC** |
| Nguồn vào | 5 V qua USB-C hoặc header XH 2.54 mm 2 chân (J4) |
| Ổn áp | AMS1117-3.3 (5 V → 3.3 V) |
| USB-UART | CP2102N (QFN-28), chống ESD USBLC6-2SC6 |
| Kích thước PCB | ~52.5 × 88.5 mm, 2 lớp |

## Sơ đồ khối

```
USB-C ──┬── USBLC6 (ESD) ── CP2102N ── TX/RX ──────────────┐
        │                     │ DTR/RTS                    │
        │                     └─ 2×BC847W (auto reset/boot)─┤
        │                                                   ▼
        ├── 5V ── AMS1117-3.3 ── 3V3 ───────────────► ESP32-WROOM-32
        │                                              IO32 │ IO33
        │                                                   ▼
        └── 5V ── PC817 (opto) ── BC847 ── Relay K1 / K2 ── J1 / J2
```

## Các khối chính

- **Nguồn:** 5 V từ USB-C (CC1/CC2 kéo xuống 5.6 kΩ) hoặc J4. AMS1117-3.3 cấp 3.3 V cho ESP32. LED vàng (D1) báo nguồn.
- **Nạp code:** CP2102N chuyển USB ↔ UART. Hai transistor BC847W dùng DTR/RTS để tự kéo `EN` và `IO0` — nạp từ Arduino IDE / PlatformIO / ESP-IDF không cần bấm nút.
- **Nút bấm:** SW3 = **BOOT** (IO0), SW4 = **RESET** (EN).
- **Relay (mỗi kênh):** GPIO kéo xuống mức thấp → dòng chạy từ 5 V qua 1 kΩ, LED opto PC817 và LED đỏ báo trạng thái → opto dẫn, cấp dòng vào base transistor NPN BC847 qua 2.2 kΩ (10 kΩ kéo xuống) → transistor đóng cuộn relay xuống GND. Diode 1N4007 xả ngược cho cuộn relay.

## Gán chân

| Chức năng | Chân ESP32 | Mức kích |
|---|---|---|
| Relay 1 (K1 → J1) | **IO32** | LOW = đóng |
| Relay 2 (K2 → J2) | **IO33** | LOW = đóng |
| BOOT | IO0 | Nút SW3 + auto-boot |
| RESET | EN | Nút SW4 + auto-reset |
| UART | TX0 / RX0 | Nối CP2102N |

### Code mẫu (Arduino)

```cpp
#define RELAY1 32
#define RELAY2 33

void setup() {
  pinMode(RELAY1, OUTPUT); digitalWrite(RELAY1, HIGH); // HIGH = tắt
  pinMode(RELAY2, OUTPUT); digitalWrite(RELAY2, HIGH);
}

void loop() {
  digitalWrite(RELAY1, LOW);  delay(1000);  // bật relay 1
  digitalWrite(RELAY1, HIGH); delay(1000);  // tắt relay 1
}
```

## Danh sách linh kiện (BOM)

| Ký hiệu | Giá trị | Footprint |
|---|---|---|
| U4 | ESP32-WROOM-32 | Module |
| U8 | CP2102N-Axx-xQFN28 | QFN-28 5×5 mm |
| U1 | AMS1117-3.3 | SOT-223 |
| U7 | USBLC6-2SC6 | SOT-23-6 |
| U5, U6 | PC817 | SMDIP-4 |
| K1, K2 | SRD-05VDC-SL-C | Relay THT |
| Q1, Q2 | BC847 (NPN) | SOT-23 |
| Q3, Q4 | BC847W | SOT-323 |
| D3, D5 | 1N4007 | SMA |
| D8 | 1N4148 | SOD-123 |
| D1 | LED vàng | 0603 |
| D2, D4 | LED đỏ | 0603 |
| J3 | USB-C 2.0 (GCT USB4105) | SMD |
| J1, J2 | Terminal block 3P 5.08 mm | THT |
| J4 | XH 2.54 mm 2P | THT |
| SW3, SW4 | Nút nhấn SMD | CK PTS636 |
| C1, C2 | 22 µF | 0603 |
| C3, C14 | 10 µF | 0603 |
| C4, C10, C13 | 100 nF | 0603 |
| R2–R5, R13, R20, R21 | 10 kΩ | 0603 |
| R6, R7 | 5.6 kΩ | 0805 |
| R8, R10 | 2.2 kΩ | 0805 |
| R9, R11 | 1 kΩ | 0603 |
| R1 | 2 kΩ | 0603 |

## Lịch sử sửa đổi

### Rev 1.1
- **Chuyển chân điều khiển relay từ IO34/IO35 sang IO32/IO33.** IO34–IO39 của ESP32 là chân *chỉ input*, không xuất/kéo dòng được nên không điều khiển được opto. Đã đi lại dây ngắn trên PCB tại chân module.
- **Q1, Q2 đổi từ BC857 (PNP) sang BC847 (NPN).** Transistor nằm phía thấp (emitter nối GND) nên phải là NPN. Pinout SOT-23 giống nhau (1 = B, 2 = E, 3 = C), không đổi footprint.
- File PCB đã lưu bằng KiCad 10.

### Rev 1.0
- Bản thiết kế đầu tiên (11/2024).

## Cấu trúc thư mục

```
ESP32-2-Relay.kicad_pro   # Project KiCad
ESP32-2-Relay.kicad_sch   # Schematic
ESP32-2-Relay.kicad_pcb   # PCB layout
ESP32-2-Relay.rar         # Bản nén project (Rev 1.0)
docs/                     # Ảnh render 3D
Shuzuko_lib/              # Thư viện symbol, footprint, model 3D tự làm
fp-lib-table, sym-lib-table
```

## Mở project

1. Cài **KiCad 10** trở lên.
2. Clone repo:
   ```bash
   git clone https://github.com/Shuzukochan/ESP32-2-Relay.git
   ```
3. Mở `ESP32-2-Relay.kicad_pro`. Thư viện `Shuzuko_lib` được tham chiếu tương đối qua `fp-lib-table` / `sym-lib-table`, không cần cấu hình thêm.

## ⚠️ An toàn

Ngõ ra relay có thể đóng cắt điện lưới 220 VAC. Kiểm tra kỹ khoảng cách cách điện, không chạm vào mạch khi đang cắm điện lưới, và dùng hộp bảo vệ khi lắp đặt.

## Giấy phép

Phát hành theo [CERN Open Hardware Licence v2 – Permissive](LICENSE).
