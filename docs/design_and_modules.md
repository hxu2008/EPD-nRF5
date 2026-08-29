# EPD-nRF5 Architecture, GUI Design & Code Module Documentation

## 1. System Overview

The **EPD-nRF5** repository provides a low-power e-Paper calendar and clock firmware for Nordic nRF52/nRF51 SoCs, along with a Windows MSYS2-compatible desktop emulator (`emulator.exe`).

### Core Architecture Diagram
```
+-------------------------------------------------------------------+
|                        System Core (main.c)                       |
|  - System Initialization & BLE Advertising                        |
|  - 1-Second Repeated Hardware App Timer (app_timer)               |
+---------------------------------+---------------------------------+
                                  |
                                  v
+---------------------------------+---------------------------------+
|                    EPD BLE Service (EPD_service.c)                |
|  - Timestamp & Timezone Handling                                  |
|  - Refresh Scheduling (ble_epd_on_timer)                          |
+---------------------------------+---------------------------------+
                                  |
                                  v
+---------------------------------+---------------------------------+
|                    GUI Display Module (GUI/GUI.c)                 |
|  - Calendar Header & Week Layout                                  |
|  - Multi-Year Holiday Engine (Hong Kong & Mainland China)         |
|  - Solar to Lunar Conversion & 24 Solar Terms (GUI/Lunar.c)       |
|  - Traditional Chinese RLE Bitmap Fonts (GUI/fonts.c)             |
+---------------------------------+---------------------------------+
                                  |
        +-------------------------+-------------------------+
        |                                                   |
        v                                                   v
+-------+-----------------------+           +---------------+---------------+
| e-Paper Driver (EPD/epd_*.c)  |           | Win32 Simulator (emulator.c)  |
| Hardware SPI & Panel Control  |           | MSYS2 MinGW-w64 GDI Window    |
+-------------------------------+           +-------------------------------+
```

---

## 2. Module Details & Design Specifications

### 2.1 GUI Calendar & Font Engine

#### Files:
- [`GUI/GUI.c`](file:///D:/workspace/opensource/EPD-nRF5/GUI/GUI.c): Core UI layout, date header, week header, day box rendering, and holiday engine.
- [`GUI/Lunar.c`](file:///D:/workspace/opensource/EPD-nRF5/GUI/Lunar.c): Solar-to-Lunar date algorithm, Stem-Branch (天幹地支), Zodiacs (生肖), and 24 Solar Terms (節氣).
- [`GUI/fonts.c`](file:///D:/workspace/opensource/EPD-nRF5/GUI/fonts.c): u8g2 RLE-compressed 9pt and 12pt font arrays (`u8g2_font_wqy9_t_lunar`, `u8g2_font_wqy12_t_lunar`).

#### Traditional Chinese & Character Encoding:
All calendar text elements are localized in **Traditional Chinese (繁體中文)**:
- **Lunar Months**: 正月, 二月 ... 臘月.
- **Zodiacs**: 鼠, 牛, 虎, 兔, 龍, 蛇, 馬, 羊, 猴, 雞, 狗, 豬.
- **Solar Terms**: 驚蟄, 穀雨, 小滿, 芒種, 處暑, etc.
- **Festivals**: 農曆新年, 元宵節, 復活節, 佛誕, 勞動節, 特區成立紀念日, 國慶日, 重陽節, 萬聖節, 聖誕節, 拆禮物日.
- **Font Character Subset**: The u8g2 fonts contain 276 unique ASCII, Traditional Chinese, and Simplified Chinese characters compiled from WenQuanYi BDF bitmap fonts using `bdfconv`. Zero missing glyphs.

#### Multi-Year Dual-Region Holiday Engine:
The holiday engine uses a dynamic `YearHolidays` structure supporting multiple years without hardcoded year constants:

```c
typedef struct {
    uint16_t year;
    const uint16_t* holidays;
    uint8_t count;
} YearHolidays;
```

1. **Hong Kong General Holidays (Top-Right / 右上角)**:
   - Configured in `year_holidays_hk[]` for 2026 and 2027.
   - Rendered at top-right of the day box (`rx = bx + (large ? 36 : 27)`).
   - Displayed in **Red** for rest days (`休`) and Black for work days (`班`).
2. **Mainland China State Council Holidays (Top-Left Symmetrical / 左上角對稱位置)**:
   - Configured in `year_holidays_cn[]` for 2026 and 2027.
   - Rendered symmetrically at top-left of the day box (`rx_left = bx - (large ? 6 : 5)`).
   - Displayed in **Black** (`GFX_BLACK`) for both rest (`休`) and make-up work days (`班`).

---

### 2.2 Screen Refresh & Power Schedule

#### Files:
- [`main.c`](file:///D:/workspace/opensource/EPD-nRF5/main.c): Initializes Nordic `app_timer` (RTC1-backed, 1000ms tick) and manages power states.
- [`EPD/EPD_service.c`](file:///D:/workspace/opensource/EPD-nRF5/EPD/EPD_service.c): Handles BLE GATT time synchronization and determines screen refresh triggers.

#### Refresh Timing Logic (`ble_epd_on_timer`):
```c
void ble_epd_on_timer(ble_epd_t* p_epd, uint32_t timestamp, bool force_update) {
    // Update calendar on 00:00:00, clock on every minute
    if (force_update || (p_epd->config.display_mode == MODE_CALENDAR && timestamp % 86400 == 0) ||
        (p_epd->config.display_mode == MODE_CLOCK && timestamp % 60 == 0)) {
        epd_gui_update_event_t event = {p_epd, timestamp};
        app_sched_event_put(&event, sizeof(epd_gui_update_event_t), epd_gui_update);
    }
}
```

- **Calendar Mode (`MODE_CALENDAR`)**: Refreshes **once per day at 00:00:00 (Midnight / 午夜零點整)** when `timestamp % 86400 == 0`.
- **Clock Mode (`MODE_CLOCK`)**: Refreshes **every 60 seconds** when `timestamp % 60 == 0`.
- **Forced Update (`force_update`)**: Immediately triggered upon BLE time sync (`EPD_CMD_SET_TIME`) or display configuration updates.

---

### 2.3 Desktop Simulator & Build System

#### Files:
- [`emulator.c`](file:///D:/workspace/opensource/EPD-nRF5/emulator.c): Windows GDI application that emulates the e-Paper display buffer (400x300, 3-color BWR mode).
- [`Makefile`](file:///D:/workspace/opensource/EPD-nRF5/Makefile): Build configuration for MSYS2 MinGW-w64 GCC.

#### Compiling the Simulator:
Using MSYS2 MinGW 64-bit environment:
```bash
make clean && make
```
Produces `emulator.exe`, allowing full visual verification of calendar rendering and layout adjustments on Windows desktop.
