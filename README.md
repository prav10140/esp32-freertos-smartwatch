# ESP32 FreeRTOS Smartwatch

A DIY smartwatch built with an ESP32, an OLED display, an ADXL345 accelerometer and a 4x4 keypad. It connects to an Android phone over Bluetooth Low Energy using the Chronos app.

## Features

- Phone notifications, incoming call alerts, time sync and weather
- Music control, camera shutter and find phone
- Step counter with daily goal, distance and calorie estimates
- 6 watch faces, including a custom bitmap wallpaper
- Alarm, timer, stopwatch, calculator and torch
- Raise to wake and double wrist flick gesture
- Fall detection with a countdown that rings the phone
- Sit reminder, PIN-locked messages, virtual pet and tilt game

## Hardware

- ESP32 development board (classic ESP32)
- SSD1306 128x64 I2C OLED
- ADXL345 accelerometer
- 4x4 matrix keypad
- Push button
- Buzzer (optional)

## Wiring

| Part | ESP32 |
|---|---|
| OLED and ADXL345 SDA | GPIO 21 |
| OLED and ADXL345 SCL | GPIO 22 |
| OLED and ADXL345 VCC / GND | 3V3 / GND |
| ADXL345 CS / SDO | 3V3 / GND |
| Keypad pins 1 to 8 | GPIO 13, 14, 27, 26, 25, 33, 32, 23 |
| Push button | GPIO 4 and GND |
| Buzzer | GPIO 18 and GND |

The pin order in the code matches this keypad. If your keys give wrong characters, change `rowPins` and `colPins`.

## Software design

| Task | Priority | Period | Job |
|---|---|---|---|
| motion | 3 | 20 ms | Steps, falls, gestures |
| input | 3 | 10 ms | Keypad and button |
| app | 2 | Event or 50 ms | Application logic and Bluetooth |
| display | 1 | 100 ms | OLED drawing |

It uses a queue for events, mutexes for the I2C bus and shared state, a critical section for the step count and a software timer for saving.

## Setup

1. Install the Arduino IDE and ESP32 board support.
2. Install these libraries: ChronosESP32, Adafruit SSD1306, Adafruit GFX and Keypad.
3. Open `esp32_smartwatch_rtos.ino`, select your board and upload.
4. Install the Chronos app, then go to Watches > Pair New Devices > **ESP32 Watch**.

## Controls

| Key | Action |
|---|---|
| A | Menu |
| B | Messages (default PIN 1234) |
| C | Change watch face |
| D | Torch |
| 2 / 8 | Up / down |
| # | Select |
| * | Back (clears or resets in some apps) |
| Button | Short press: home. Long press: menu |

## Limitations

- Calls must be answered on the phone.
- Only English characters are displayed.
- Step counting and fall detection are approximate. This is a hobby project, **not a safety or medical device**.
