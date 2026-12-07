<h1 align="center">ESP32 2-Channel Relay Board</h1>

<p align="center">
  <b>Tiếng Việt</b> · <a href="README.en.md">English</a>
</p>

<p align="center">
  <b>Mạch relay 2 kênh dùng ESP32</b><br>
  Wi-Fi + Bluetooth · cổng USB-C nạp code tự động · relay cách ly quang · terminal NO/COM/NC
</p>

<p align="center">
  <img src="https://img.shields.io/badge/MCU-ESP32--WROOM--32-E7352C?logo=espressif&logoColor=white" alt="ESP32-WROOM-32">
  <img src="https://img.shields.io/badge/Ngu%E1%BB%93n-5%20V%20USB--C-F9A825" alt="5 V USB-C">
  <img src="https://img.shields.io/badge/Relay-2%20k%C3%AAnh-2E7D32" alt="2 relays">
  <img src="https://img.shields.io/badge/Thi%E1%BA%BFt%20k%E1%BA%BF-KiCad%2010-314CB0?logo=kicad&logoColor=white" alt="KiCad 10">
  <img src="https://img.shields.io/badge/License-CERN--OHL--P--2.0-green" alt="CERN-OHL-P-2.0">
</p>

<p align="center">
  <img src="docs/pcb-3d-front.png" width="85%" alt="ESP32 2-Channel Relay Board">
</p>

---

## Giới thiệu

Bo mạch điều khiển **2 relay** bằng **ESP32-WROOM-32**, dùng cho các dự án nhà thông minh, bật/tắt thiết bị điện qua Wi-Fi hoặc Bluetooth. Bo có sẵn mạch nạp USB-C nên chỉ cần một sợi cáp để cấp nguồn, nạp code và xem log — không cần mạch nạp rời hay bấm nút BOOT.

## Tính năng

- 📶 **ESP32-WROOM-32** — Wi-Fi 2.4 GHz + Bluetooth, lập trình bằng Arduino IDE, PlatformIO hoặc ESP-IDF.
- 🔌 **USB-C tích hợp CP2102N** — tự động reset/boot khi nạp code, có chống tĩnh điện cho cổng USB.
- 🔀 **2 relay SPDT** — mỗi kênh có đủ 3 cực **NO / COM / NC** trên terminal bắt vít.
- 🛡️ **Cách ly quang PC817** — tách phần điều khiển của ESP32 khỏi cuộn relay.
- 💡 **Đèn báo** — LED nguồn và LED trạng thái riêng cho từng relay.
- 🔘 **Nút BOOT / RESET** trên bo.

## Thông số kỹ thuật

| Thông số | Giá trị |
|---|---|
| Vi điều khiển | ESP32-WROOM-32 (Wi-Fi + Bluetooth) |
| Nguồn vào | 5 V qua USB-C, hoặc header XH 2 chân |
| Ổn áp | AMS1117-3.3 |
| Cổng USB | USB-C, chip CP2102N, chống ESD USBLC6-2SC6 |
| Relay | 2 × SRD-05VDC-SL-C (SPDT, cuộn 5 V) |
| Tiếp điểm relay | 10 A 250 VAC / 10 A 30 VDC (theo datasheet relay) |
| Ngõ ra | 2 × terminal 3 chân 5.08 mm: NO – COM – NC |
| Chân điều khiển | IO32 (relay 1), IO33 (relay 2), kích mức thấp |
| Kích thước PCB | 52.5 × 88.5 mm, 2 lớp |

## Nguyên lý hoạt động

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

Mỗi kênh relay hoạt động như sau:

1. ESP32 kéo chân điều khiển (IO32 / IO33) xuống **LOW**.
2. Dòng chạy qua LED trong opto **PC817** và LED đỏ báo trạng thái.
3. Opto dẫn, mở transistor **BC847**, transistor đóng cuộn relay xuống GND → **relay hút**, COM nối sang NO.
4. Diode **1N4007** dập xung ngược của cuộn relay khi nhả.

## Đấu nối

### Cấp nguồn

Cắm cáp **USB-C** từ máy tính hoặc cục sạc 5 V (≥ 1 A). Có thể cấp 5 V qua header **J4** (XH 2.54 mm) khi lắp cố định. LED vàng sáng báo có nguồn.

### Đấu tải vào relay

Mỗi relay có terminal 3 chân **NO – COM – NC**:

| Cực | Ý nghĩa | Dùng khi |
|---|---|---|
| **COM** | Chân chung | Luôn đấu một dây của tải / nguồn vào đây |
| **NO** | Thường hở | Tải **bật** khi relay hút (thường dùng) |
| **NC** | Thường đóng | Tải **tắt** khi relay hút |

Ví dụ bật/tắt bóng đèn 220 V: dây **L** từ ổ điện → **COM**, **NO** → đèn, dây **N** nối thẳng vào đèn.

> [!WARNING]
> Ngõ ra relay có thể đóng cắt điện lưới 220 VAC. Ngắt điện trước khi đấu dây, không chạm vào mạch khi đang có điện lưới, và đặt bo trong hộp cách điện khi sử dụng.

## Lập trình

| Chức năng | Chân ESP32 | Ghi chú |
|---|---|---|
| Relay 1 (J1) | **IO32** | LOW = relay hút |
| Relay 2 (J2) | **IO33** | LOW = relay hút |
| BOOT | IO0 | Nút BOOT, tự động khi nạp code |
| RESET | EN | Nút RESET, tự động khi nạp code |
| UART | TX0 / RX0 | Serial qua cổng USB-C |

Ví dụ Arduino — bật/tắt relay 1 mỗi giây:

```cpp
#define RELAY1 32
#define RELAY2 33

void setup() {
  pinMode(RELAY1, OUTPUT); digitalWrite(RELAY1, HIGH);  // HIGH = tắt
  pinMode(RELAY2, OUTPUT); digitalWrite(RELAY2, HIGH);
}

void loop() {
  digitalWrite(RELAY1, LOW);  delay(1000);  // bật relay 1
  digitalWrite(RELAY1, HIGH); delay(1000);  // tắt relay 1
}
```

Trong Arduino IDE chọn board **ESP32 Dev Module**, cắm USB-C và bấm Upload.

## Hình ảnh

| Mặt trên | Mặt dưới |
|:---:|:---:|
| <img src="docs/pcb-top.png" width="380" alt="Mặt trên"> | <img src="docs/pcb-bottom.png" width="380" alt="Mặt dưới"> |

## Danh sách linh kiện (BOM)

| Ký hiệu | Linh kiện | Kiểu chân |
|---|---|---|
| U4 | ESP32-WROOM-32 | Module |
| U8 | CP2102N | QFN-28 |
| U1 | AMS1117-3.3 | SOT-223 |
| U7 | USBLC6-2SC6 | SOT-23-6 |
| U5, U6 | PC817 | SMD DIP-4 |
| K1, K2 | Relay SRD-05VDC-SL-C | THT |
| Q1, Q2 | BC847 (NPN) | SOT-23 |
| Q3, Q4 | BC847W (NPN) | SOT-323 |
| D3, D5 | 1N4007 | SMA |
| D8 | 1N4148 | SOD-123 |
| D1 | LED vàng (nguồn) | 0603 |
| D2, D4 | LED đỏ (trạng thái relay) | 0603 |
| J3 | Cổng USB-C 16 chân | SMD |
| J1, J2 | Terminal 3 chân 5.08 mm | THT |
| J4 | Header XH 2.54 mm 2 chân | THT |
| SW3, SW4 | Nút nhấn SMD | — |
| C1, C2 | 22 µF | 0603 |
| C3, C14 | 10 µF | 0603 |
| C4, C10, C13 | 100 nF | 0603 |
| R2–R5, R13, R20, R21 | 10 kΩ | 0603 |
| R6, R7 | 5.6 kΩ | 0805 |
| R8, R10 | 2.2 kΩ | 0805 |
| R9, R11 | 1 kΩ | 0603 |
| R1 | 2 kΩ | 0603 |

## Mở dự án

Cần **KiCad 10** trở lên.

```bash
git clone https://github.com/Shuzukochan/ESP32-2-Relay.git
```

Mở `ESP32-2-Relay.kicad_pro`. Thư viện symbol, footprint và model 3D nằm sẵn trong thư mục `Shuzuko_lib/`, không cần cài thêm.

```text
ESP32-2-Relay/
├── ESP32-2-Relay.kicad_pro / _sch / _pcb   # Dự án KiCad
├── Shuzuko_lib/                            # Thư viện symbol, footprint, model 3D
├── docs/                                   # Ảnh render
└── ESP32-2-Relay.rar                       # Bản lưu trữ dự án
```

## Giấy phép

Phát hành theo [CERN Open Hardware Licence v2 – Permissive](LICENSE) · © 2024 Shuzukochan
