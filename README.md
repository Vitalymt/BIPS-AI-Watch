# BIPS AI-Watch

**An AI voice assistant on your wrist.**

A little robot from the future that lives on your wrist. You speak — it answers
with a voice. It thinks with free AI models, remembers facts, and shows its mood
right on the screen. And when you stop talking, it quietly turns into a big
glowing clock.

No subscriptions. No token limits. No "upgrade to premium" popups. Connects to
Wi-Fi once and works on its own — or on a mobile hotspot when you leave the
house. Choose a voice, set a personality, make it yours.

The transparent case is not a compromise — it is the point. The board, the
wires, the whole thing working inside, all visible. People take it in their
hands, turn it around, and can't put it down.

![BIPS AI-Watch](photos/ai-watch.jpg)

---

## The clock

The idle screen is not a black rectangle. The watch dims first, then turns into
a full-screen clock at minimum brightness — redrawn once a minute, with the
display and CPU asleep between redraws. When the power-off timer runs out it
goes dark, and one button press brings it back.

Everything is configured in the web interface: the clock itself, the dim and
power-off timers, 12/24 format. Notifications and device status appear over the
clock face and hide on their own timer.

This clock stage is being upstreamed to the Xiaozhi ESP32 firmware, so any
device with a display can opt in.

## Specs

- **Brain:** ESP32-S3
- **Board:** LC-S3 WiFi 1.54 TFT
- **Display:** 1.54" LCD, 240x240, SPI
- **Audio:** I2S, 1W speaker + microphone
- **Battery:** LiPo 600 mAh
- **Charging:** USB-C
- **Buttons:** 3 — wake/power, volume up/down
- **Body:** transparent, 3D printed, silicone strap
- **Wi-Fi:** 802.11 b/g/n
- **Language:** Russian

## How it works

1. **Wake** — say the wake phrase or press the button
2. **Speak** — the screen shows it is listening
3. **Think** — speech goes to the cloud, AI processes it
4. **Respond** — voice comes out of the 1W speaker
5. **Idle** — the screen dims, then the big clock takes over
6. **Sleep** — deep sleep, wakes on the button

## Pinout

```
Display 1.54" LCD (SPI):
DC   → GPIO10
CS   → GPIO13
CLK  → GPIO14
MOSI → GPIO15
RST  → GPIO16
Backlight → GPIO21

Audio (I2S + codec over I2C):
MCLK → GPIO5
WS   → GPIO2
BCLK → GPIO4
DIN  → GPIO3
DOUT → GPIO1
PA enable → GPIO8
Codec SDA → GPIO7
Codec SCL → GPIO6

Buttons:
BOOT (wake) → GPIO0
VOL+ → GPIO40
VOL- → GPIO39

LED: GPIO46
```

## Firmware

The firmware is based on [Xiaozhi ESP32](https://github.com/78/xiaozhi-esp32) —
an open-source platform for building AI voice assistants on ESP32 hardware.
Without Xiaozhi, the device would not function. The clock stage, sleep timers
and 12/24 setting live in our product build and are contributed back upstream
so any Xiaozhi device can use them.

### OTA updates

The device checks for updates on every boot:

```
Boot → downloads ota.json → compares version → if newer → updates
```

## Gallery

![On the wrist](photos/ai-watch-wrist-face.jpg)
*On the wrist — the face shows mood, while time, Wi-Fi and battery sit in the corners*
![Transparent case](photos/ai-watch-wrist-side.jpg)
*The transparent case is the point — every wire inside is visible*
![Buttons and LED](photos/ai-watch-wrist-closeup.jpg)
*Three buttons on the side, status LED glowing inside*

## Links

- [Xiaozhi ESP32](https://github.com/78/xiaozhi-esp32) — base firmware (open-source)
- [ESP-IDF](https://github.com/espressif/esp-idf) — build framework

## Contact

- Telegram: [@hitdata](https://t.me/hitdata)

## License

Docs, photos, branding: © Vitaly Mitrofanov. All rights reserved.

The firmware runs on Xiaozhi ESP32 (MIT) and stays open — anyone can
rebuild this device from off-the-shelf parts.
