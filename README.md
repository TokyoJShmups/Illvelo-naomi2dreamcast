# Illvelo – Naomi to Dreamcast Port

Unofficial fan port of **Illvelo** (Milestone, Sega Naomi) to the Sega Dreamcast.

This kit lets you build a Dreamcast disc image using your own game data.  
**No ROMs or game assets are included.**

---

## Requirements

| File            | Description                                              |
|-----------------|----------------------------------------------------------|
| `illvelo.zip`   | MAME set for Illvelo (Naomi)                             |
| `naomi.zip`     | MAME Naomi BIOS set (any set containing `epr-21576*.ic27`) |
| Python 3.8+     | Required to run the build script                         |

---

## How to Build

1. Place `illvelo.zip` and `naomi.zip` in the same folder as the build script.
2. Run one of the following:

```bash
python3 build_illvelo.py

python3 build_illvelo.py --rom illvelo.zip --bios naomi.zip --out "Illvelo DC"

The finished disc will appear in the output folder as a .gdi (and related tracks).

You can run it in Flycast or copy the files to a GDEMU / MODE.Status (Real Hardware)

ModeStatusNative VerticalFull speed (60 fps)HorizontalWorks, but has significant slowdownTexture StreamingUsed to manage memoryControls

ActionDreamcast ButtonMoveD-Pad / AnalogShotABomb / SpecialBStartStartExact button mapping may vary slightly depending on the final loader.Notes
This is an unofficial fan project and is not affiliated with Milestone or Sega.
You must legally own / dump the original game yourself.
Built using research and techniques from the Naomi → Dreamcast community (including CaptainKoffski’s work).
LicenseThe loader, tools, and scripts in this repository are released under the MIT License.

The game itself remains the property of its original rights holders.
