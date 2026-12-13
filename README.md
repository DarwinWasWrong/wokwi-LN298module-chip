## L298N dual H-bridge module for Wokwi

A custom chip that behaves like the common red L298N motor-driver board:
two channels (A and B), PWM speed control on ENA / ENB, direction on IN1-IN4,
brake, the removable enable jumpers, and analog motor outputs M1-M4 that you
can wire to a motor chip such as
[wokwi-motor-chip](https://github.com/DarwinWasWrong/wokwi-motor-chip).

**The diagram.json must include the chip as a part and the GitHub dependency:**

> { "type": "chip-moduleLN298", "id": "chip1", "top": XX, "left": YY, "attrs": {} }

> "dependencies": { "chip-moduleLN298": "github:DarwinWasWrong/wokwi-LN298module-chip@X.X.X" }

where X.X.X is the release version, e.g. `3.0.0`.

### Pins

| Pin | Use |
|---|---|
| ENA, ENB | Enable / PWM speed for channel A, B (from the Arduino, jumper removed) |
| IN1, IN2 | Direction for channel A |
| IN3, IN4 | Direction for channel B |
| M1, M2 | Channel A outputs (OUT1 / OUT2), analog volts |
| M3, M4 | Channel B outputs (OUT3 / OUT4), analog volts |
| ENA_5V, ENB_5V | 5 V pins next to ENA / ENB (wire to ENA / ENB to act as a jumper) |
| VCC, GND, MOTOR_V | Power pins |

| EN | IN1 / IN3 | IN2 / IN4 | Output |
|---|---|---|---|
| low | x | x | stop (coast), both outputs 0 V |
| PWM / high | H | L | forward: M1 = V x duty, M2 = 0 |
| PWM / high | L | H | reverse: M1 = 0, M2 = V x duty |
| PWM / high | same | same | brake: both outputs = V |

V = supplyVoltage - voltageDrop (default 12 - 2 = 10 V).

### Controls and attributes

Click the board while the simulation runs to change them, or set a starting
value in `"attrs"`:

| Id | Default | Meaning |
|---|---|---|
| `jumperENA` | 0 | 1 = ENA jumper fitted: channel A always enabled at full speed, the ENA pin is ignored |
| `jumperENB` | 0 | same for channel B |
| `supplyVoltage` | 12 | motor supply (V) |
| `voltageDrop` | 2 | loss across the bridge (V) |

The board picture shows the jumpers on the ends of the ENA...ENB header (black
cap when fitted), lights the header pins when high, and has a level bar and LED
per channel (green forward, yellow reverse, red brake).

### Example

```
{
  "version": 1,
  "author": "Darwin WasWrong",
  "editor": "wokwi",
  "parts": [
    { "type": "wokwi-arduino-uno", "id": "uno", "top": 125.4, "left": -0.6, "attrs": {} },
    { "type": "chip-moduleLN298", "id": "chip1", "top": 29.82, "left": 340.8,
      "attrs": { "supplyVoltage": "12", "voltageDrop": "2", "jumperENA": "0", "jumperENB": "0" } },
    { "type": "chip-motor", "id": "motor1", "top": 30, "left": 520, "attrs": {} }
  ],
  "connections": [
    [ "chip1:ENA", "uno:3", "green", [ "h0" ] ],
    [ "chip1:IN1", "uno:2", "green", [ "h0" ] ],
    [ "chip1:IN2", "uno:4", "green", [ "h0" ] ],
    [ "chip1:IN3", "uno:7", "green", [ "h0" ] ],
    [ "chip1:IN4", "uno:5", "green", [ "h0" ] ],
    [ "chip1:ENB", "uno:6", "green", [ "h0" ] ],
    [ "chip1:M1", "motor1:M1", "green", [ "h0" ] ],
    [ "chip1:M2", "motor1:M2", "green", [ "h0" ] ]
  ],
  "dependencies": {
    "chip-moduleLN298": "github:DarwinWasWrong/wokwi-LN298module-chip@3.0.0",
    "chip-motor": "github:DarwinWasWrong/wokwi-motor-chip@2.2.0"
  }
}
```

### Changes in 3.0.0

- New pins: ENA_5V, ENB_5V. Power pins renamed to VCC, GND, MOTOR_V
  (were 5V, GND, Motor V): update wires to those pins when upgrading.
- EN jumper controls (`jumperENA`, `jumperENB`) replace the old PWM sliders,
  with the jumpers drawn on the board.
- Board picture (100 x 70) with live header pins, level bars and LEDs.
- Fix: going from brake to coast no longer drives the motor in reverse at
  full voltage for a moment.

### Credits

Original chip by Darwin WasWrong. The 3.0.0 changes (EN jumpers, the board
picture and the brake/coast fix) were made by Claude (Anthropic's AI model,
using Claude Code), working with Darwin WasWrong.
