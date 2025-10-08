# quietspace-smart-desk-assistant

This project uses an **Arduino Mega 2560** to visualize ambient noise so I can stay focused in dorms and shared spaces. A small mic measures sound levels; an addressable LED strip shows status (calm → borderline → too loud). It’s meant to be low-cost, beginner-friendly, and resume-ready.

## Why I built this
I get distracted by sudden chatter and music spikes. QuietSpace gives gentle, glanceable feedback so I don’t constantly police my environment. It also helps guests see when they’re pushing the noise floor.

## Hardware (required)
- **Arduino Mega 2560** + USB A-B cable  
- **Analog microphone module** (MAX4466 w/ gain pot, or similar electret mic breakout)  
- **5V addressable RGB LED strip** (WS2812B / “NeoPixel”)  
- **330 Ω resistor** on LED data line, **1000 µF capacitor** across 5V & GND (first LED safety)  
- **Breadboard + jumper wires**, optional external **5V power supply** (≥2 A if many LEDs)

## Software/accounts
- **Arduino IDE** (latest)  
- **Adafruit NeoPixel** library (Library Manager)  
- **GitHub account** (this repo)  
- Optional: **Google Teachable Machine** or **Hugging Face** (if I try tiny audio models)  
- Optional: **Python 3.x** for quick data logging or calibration

## Pinout (Mega 2560)
- Mic **AO → A0**, **VCC → 5V**, **GND → GND**  
- LED strip **DIN → D6** (through 330 Ω), **5V → 5V**, **GND → GND**  
> If powering long LED strips from an external 5V supply, **tie grounds together**.

## How it works (high level)
1. Read analog audio envelope on **A0**.  
2. Smooth it (moving average).  
3. Compare to thresholds:
   - **Green** = ok  
   - **Yellow** = borderline  
   - **Red** = too loud  
4. (Planned) Log spikes and add a “quiet hours” mode.

## Getting started
1. Install Arduino IDE → Tools → Board: **Arduino Mega or Mega 2560**; select the right port.  
2. Install **Adafruit NeoPixel** via Library Manager.  
3. Open `firmware/quietspace_mega/quietspace_mega.ino`, set `LED_COUNT`, upload.  
4. Open **Serial Monitor** (115200) and clap/talk to tune `THRESH_*` values.

## Roadmap
- [ ] Calibrate thresholds for different rooms  
- [ ] Optional: buzzer cue for “break time”  
- [ ] Optional: simple keyword (“focus”) via Teachable Machine  
- [ ] Log to CSV over serial for later analysis

## License
MIT — see `LICENSE`.
