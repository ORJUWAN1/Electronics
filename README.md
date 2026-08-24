# 🤖 Arduino Motors Project — Servo & DC Motor

A small collection of Arduino circuits built in Tinkercad, covering LED/button basics, an LED matrix, a servo motor sweep, and a DC motor driven through an L293D H-bridge.

---

## 🧰 Components Used

- 🔵 Arduino Uno
- 🔴 LED + 220Ω resistor
- 🔘 Push button + resistor
- 🟥 5×5 LED matrix
- 🌀 Servo motor
- ⚙️ DC motor
- 🔌 L293D motor driver IC
- 🔋 9V battery

---

## 🌀 Servo Motor

**Wiring:** Signal pin → Digital Pin 9

**Behavior:** The servo sweeps continuously back and forth between 0° and 180°.

```cpp
#include <Servo.h>

int servoPin = 9;
Servo servo;
int angle = 0;

void setup() {
  servo.attach(servoPin);
}

void loop() {
  for (angle = 0; angle < 180; angle++) {
    servo.write(angle);
    delay(15);
  }
  for (angle = 180; angle > 0; angle--) {
    servo.write(angle);
    delay(15);
  }
}
```

✅ **How it works:**
- ↗️ Angle increases from 0° → 180°
- ↘️ Angle decreases from 180° → 0°
- ⏱️ `delay(15)` controls sweep speed

---

## ⚙️ DC Motor (via L293D)

**Wiring:** Motor control pins → Digital Pin 3 & Digital Pin 4 (through the L293D driver, powered by a 9V battery)

**Behavior:** The motor spins one direction for 5 seconds, then reverses direction for 5 seconds — repeating forever.

```cpp
void setup() {
  pinMode(3, OUTPUT);
  pinMode(4, OUTPUT);
}

void loop() {
  digitalWrite(3, HIGH);
  digitalWrite(4, LOW);
  delay(5000); // Forward for 5 seconds

  digitalWrite(3, LOW);
  digitalWrite(4, HIGH);
  delay(5000); // Reverse for 5 seconds
}
```

✅ **How it works:**
- ➡️ Pin 3 HIGH / Pin 4 LOW → motor spins **forward**
- ⬅️ Pin 3 LOW / Pin 4 HIGH → motor spins **backward**
- 🔁 Direction flips every 5 seconds

---

## 📌 Notes

- 🧪 Circuits were designed and simulated in **Tinkercad**.
- 🔋 The DC motor requires external power (9V battery) through the **L293D** since Arduino pins can't drive it directly.
- 🌀 The servo can be powered directly from the Arduino's 5V pin.

---

## 📂 Files

| File | Description |
|------|-------------|
| `servo_motor.ino` | Servo sweep code |
| `dc_motor.ino` | DC motor forward/reverse code |
| `servo_motor.png` | Servo circuit diagram |
| `dc_motor.png` | DC motor circuit diagram |

---

✨ Built with Arduino + Tinkercad ✨
