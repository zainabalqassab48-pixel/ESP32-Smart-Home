# ESP32 Smart Home Controller 🏠💡

![ESP32 Smart Home wiring diagram](esp32_wiring_matched_to_code.png)

Control 4 LEDs (standing in for home appliances) from a **web page** on any phone or laptop, or from **physical push buttons** on the board. Every change is pushed to all open browsers instantly using **Server-Sent Events**, so the page always shows the real state without refreshing.

Built by following the "ESP32-based Home Automation: A Beginner's Guide" tutorial by [DIY TechRush](https://www.youtube.com/@DIYTechRush) ([watch on YouTube](https://www.youtube.com/watch?v=4bpU2V0kms8)), then adapted to my own circuit.

## Features

- 🌐 The ESP32 joins Wi-Fi and hosts its own web page
- 📱 Turn each LED ON/OFF from any device on the same network
- 🔘 Physical push buttons control the same LEDs
- ⚡ Live sync: pressing a button on the board updates every open browser instantly
- 🔄 **Reset ALL** button turns everything off at once
- 📍 Reachable at `http://esp32.local` (mDNS) as well as by IP address

## Components

| Qty | Part |
|---|---|
| 1 | ESP32 Dev Module |
| 4 | LEDs (yellow, green, blue, red) |
| 4 | 220 Ω resistors |
| 4 | Push buttons |
| 1 | Breadboard |
| – | Jumper wires |

## Wiring

| Device | LED color | LED pin | Button pin |
|---|---|---|---|
| d1 | Yellow | GPIO 19 | GPIO 27 |
| d2 | Green  | GPIO 18 | GPIO 26 |
| d3 | Blue   | GPIO 17 | GPIO 14 |
| d4 | Red    | GPIO 16 | GPIO 12 |

- **LED:** GPIO pin → LED long leg (+) → LED short leg (–) → 220 Ω resistor → GND
- **Button:** one leg to its GPIO pin, the other leg to GND (the code uses the ESP32's internal pull-up resistors, so no extra resistor is needed)

## Software

- Arduino IDE with the **ESP32 board package**
- Libraries:
  - [ESPAsyncWebServer](https://github.com/me-no-dev/ESPAsyncWebServer)
  - [AsyncTCP](https://github.com/me-no-dev/AsyncTCP)

## How to run

1. Download `ESP32-Smart-Home.ino` and open it in the Arduino IDE (if it asks to create a folder for the sketch, click OK).
2. Put your Wi-Fi name and password in these lines:
   ```cpp
   const char *ssid     = "YOUR_WIFI_NAME";
   const char *password = "YOUR_WIFI_PASSWORD";
   ```
   ⚠️ The ESP32 only supports **2.4 GHz** Wi-Fi.
3. Select **ESP32 Dev Module** and your COM port, then upload.
4. Open the **Serial Monitor** at **115200 baud** and press **EN** on the board to see the IP address.
5. Open `http://<that IP>` or `http://esp32.local` in a browser on the same network.

## How it works

- **Web server:** `ESPAsyncWebServer` serves the page. Placeholders like `%btn1txt%` are filled in with the current LED state when the page loads.
- **Routes:** `/set?button_id=N` toggles LED N, `/reset` turns all LEDs off, and both redirect back to `/`.
- **Buttons:** read with `INPUT_PULLUP` (1 = released, 0 = pressed). The LED toggles on the moment the button changes from released to pressed.
- **Live updates:** every toggle sends a `toggleState` event like `{"id":"btn2","status":1}` on `/events`. JavaScript in the page listens for it and updates the matching button.

## What I learned

- Using the Serial Monitor to tell a code bug from a wiring bug
- Remapping GPIO pins so the hardware, code and web labels all match
- Reading buttons with internal pull-ups and edge detection
- Pushing real-time updates from a microcontroller to a browser with SSE

## Future improvements

- Save LED states so they survive a power cut
- Replace LEDs with relays to control real appliances
- Add proper button debouncing

## Credits

Based on the tutorial by [DIY TechRush](https://www.youtube.com/@DIYTechRush) – [YouTube video](https://www.youtube.com/watch?v=4bpU2V0kms8).
