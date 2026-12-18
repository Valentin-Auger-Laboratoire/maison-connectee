# Connected house: room temperature control

**Try the demo:** https://valentin-auger-laboratoire.github.io/portfolio/demos/maison-connectee/

## The project
Final-year high-school project in **STI2D, digital systems option** (French technology track, November 2022). In the "connected house" project, my part was task 1: *how to anticipate when the heater or the fan should run, depending on the temperature?*

The temperature of a room is regulated with:
- a Grove sensor (thermistor) on A0;
- a heating resistor switched by a relay;
- a fan;
- an LCD screen that shows the temperature.

I did my part of the project on my own:
- the needs analysis and the SysML diagrams (in draw.io);
- the information and power chains;
- the flowcharts;
- the commented Arduino program;
- the setup and the tests.

| My setup at 23.83 °C: the heater relay is on | At 30.11 °C: the relay is off |
|---|---|
| ![Setup, relay on](images/montage-1.jpg) | ![Setup, relay off](images/montage-2.jpg) |

## Analysis and design
| Stakes | Use cases | Requirements |
|---|---|---|
| ![Stakes](images/enjeux.png) | ![Use cases](images/cas-utilisation.png) | ![Requirements](images/exigences.png) |

| Information and power chains | Functional flowchart | Technical flowchart |
|---|---|---|
| ![Chains](images/chaines.png) | ![Functional flowchart](images/algorigramme-fonctionnel.png) | ![Technical flowchart](images/algorigramme-technique-1.png) |

The diagrams are in French, as in the original project.

## The program (`code/`)
The programs are **transcribed** from the screenshots of my presentation (`images/code-*.png`).
- `maison_2022_televersee.ino`: the uploaded version, with its thresholds:
  - heater on if T ≤ 26 °C;
  - everything off between 26.1 and 29.9 °C;
  - fan on if T > 30 °C.
- `maison_2022_premiere_version_extrait.ino`: the beginning of the first version, with thresholds at 27 and 30 °C.
- `maison_2026.ino`: the version corrected in 2026, **not tested on the setup**, which no longer exists.

Pins: the heater relay is on D2 (`digPin`), the fan on D4 (`relayPin`). My two photos confirm it: the relay LED is on at 23.83 °C and off at 30.11 °C.

## 2026 review
1. **The relay chatters.** The thresholds are right next to each other: from 26 to 26.1 °C, then from 29.9 to 30 °C. The measurement changes by about 0.08 °C per converter step. With a little noise, the heater switches on and off every few seconds. Over a simulated winter day, there are about 3,000 switchings. With a 1 °C hysteresis, fewer than 100 remain.
2. **Unplugged sensor = heater on.** If the sensor is unplugged (0) or short-circuited (1023), the formula gives −273.15 °C. That is lower than 26, so the heater stays on. Fix: detect the fault and switch everything off.
3. **Misleading names.** `relayPin` (D4) drives the fan, whereas the relay is on `digPin` (D2), with the heater. A comment says "the fan switches on" where it is the heater. The declaration of `digPin` carries the comment of the B constant. The wiring was right; only the names and comments are misleading.
4. **The comments no longer match the thresholds.** They say "T greater than 25, T less than or equal to 27" for a test between 26.1 and 29.9 °C.
5. **A slow, blocking loop.** delay(100) + delay(1000) + delay(1000), i.e. 2.1 s per iteration. `analogRead(A0)` is read twice and `Serial.begin` is called twice.
6. **The screen keeps leftovers.** Line 2 is never cleared: after "-273.15", displaying "26.43" leaves "26.4315".
7. **An overflow that happens to work.** On an Arduino Uno, an `int` is 16 bits, at most 32,767. `const int R0 = 100000` therefore becomes −31,072. The temperature is still right, because R0 cancels out in R/R0.

## The demo (`demo/`)
- Both programs run side by side over the same simulated day: winter, mid-season, summer, unplugged sensor, no noise.
- It shows the LCD screen, the serial monitors and the timing diagram of the outputs.
- **The room is an assumed thermal model,** used only to compare the two programs: capacity 4,000 J/K, losses 1 W/K, heater 20 W, fan +3 W/K, noise of ±1 step.

```bash
node demo/tests/test.js   # 62 tests
```

---

← [Portfolio](https://valentin-auger-laboratoire.github.io/portfolio/#projets)
