# PLC Training

A browser-based trainer for PLC programming, with a 2D and 3D simulator of a Mitsubishi FX3U training kit. Nothing to install.

Open `plc-training-kit-sim.html` in a browser, or use GitHub Pages (`index.html` redirects to the main page).

## Languages (IEC 61131-3)

| Tab | Language | Notes |
|---|---|---|
| LD | Ladder Diagram | GX Works2-style editing: F5 contact, Shift+F5 parallel, F7 coil, F8 instruction (SET RST PLS PLF ALT MOV INC DEC ADD SUB MUL DIV ZRST, compares); live monitor while running |
| IL | Instruction List | MELSEC IL, Siemens STL and Allen-Bradley rung text; open as Ladder or export to CSV |
| ST | Structured Text | CODESYS style; I/O as `X0` or `%IX0.0` |
| SFC | Sequential Function Chart | Steps and transitions, N/S/R actions, step time in conditions such as `Check.T >= T#2S` |
| FBD | Function Block Diagram | Drag AND, OR, NOT, SR, RS, TON, TOF, TP, CTU and comparators, then wire them |

## Training tools

- **16 graded challenges**, from a single contact to finding a fault: contacts, self-holding, SET/RST, edges, on- and off-delay timers, blinking, running lights, counters, data registers, an alarm, two machine sequences and a troubleshooting task. Write the answer in any of the five languages; the checker drives the inputs on a fixed time line, grades each expected output and draws the test as a timing chart. Progress is kept in the browser.
- **Pause and Step**: freeze the scan and the machine, then run one 10 ms scan at a time.
- **Trace**: a timing chart of X0–X7 and Y0–Y7 over the last 10 s, beside the machine.
- **Faults**: stuck or dead sensors, a broken STOP wire, a cylinder without air, a slow cylinder, a gripper that drops parts, a tripped conveyor. *Mystery fault* hides which one is active for troubleshooting practice.
- **Reference** of every instruction, device and special relay, and a 14-question **quiz** with explanations.
- **Save project / Open project** keeps all five programs in one JSON file.

## Training kit I/O

| Input | Function | Output | Function |
|---|---|---|---|
| X0 | START button, green | Y0 | Green lamp |
| X1 | STOP button, red | Y1 | Yellow lamp |
| X2 | Part sensor at the pick point (left) | Y2 | Red lamp |
| X3 | Metal sensor, green head | Y3 | Kicker cylinder (right) |
| X4 to X7 | Spare | Y4 | Gripper cylinder |
| | | Y5 | Left-right cylinder |
| | | Y6 | Up-down cylinder |
| | | Y7 | Conveyor motor (runs to the right) |

### Hardware in the real kit

| Use | Part |
|---|---|
| PLC | Mitsubishi FX3U-16MT/ES |
| HMI | Mitsubishi GOT2000 GT2103-PMBD (3.8 in, monochrome), cable GT21-C10R4-8P5 |
| X0, X1 | Push buttons ABW110-G (green), ABW110-R (red) |
| X2 | Keyence fibre head FU-35FZ with amplifier FS-N41N (NPN) |
| X3 | Autonics inductive proximity sensor PRT30-15DO (M30) |
| Y0 to Y2 | SUNMOON 24 V DC LED pilot lamps (green, yellow, red) |
| Y3 | Koganei cylinder SUPS16x50 (kicker) |
| Y4 | SMC parallel gripper MHZ2-16D |
| Y5 | SMC cylinder CDJ2KB10-60 (left-right) |
| Y6 | Koganei twin rod cylinder TBDA10x50 (up-down) |
| Y7 | MISUMI stepping motor C-57STM01 with driver DR57A, 50 x 10 cm belt |
| Valves | Koganei 030-4E1 (24 V DC) on manifold YM4F01, SMC SY7120 |
| Air | Koganei regulator RZ30, MISUMI speed controllers and fittings |
| Power | MEAN WELL LRS-75-24, Mitsubishi breaker NF30-CS (2P 20 A) |
| Programming | FX-USB-AW (PLC), GT09-C30USB-5P (HMI) |

A part waits at the pick point (X2). The gripper moves it to the conveyor, which carries it past the metal sensor (X3). Metal parts are kicked into the bin by Y3; plastic parts run to the end of the conveyor.

The real kit has no cylinder position sensors, so the example programs use timers. The times are estimates and may need tuning on the real machine.

## GX Works2

- **CSV exchange:** in GX Works2, right-click the Ladder window and choose Read from CSV File or Write to CSV File.
- **Real time with GX Simulator2:** run `gx_bridge.py` (needs MX Component).

```
pip install pywin32 websockets
python gx_bridge.py --station 1
```

Then open `plc-training-kit-sim.html` from your computer (not the online page) and press Connect.

## Notes

- The 3D view downloads Three.js from a CDN the first time, so it needs an internet connection.
- Programs are saved in the browser's localStorage on the device you use.
