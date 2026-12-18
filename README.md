# Ex-12 Mini Project: Smart Parking Assistant using Ultrasonic Sensor

## Aim
To design a smart parking assistant using an Arduino UNO, an ultrasonic sensor, LEDs and a buzzer that warns the driver as the vehicle gets closer to an obstacle.

## Components Required
| S. No. | Component                    | Quantity    |
| ------ | ---------------------------- | ----------- |
| 1      | Arduino UNO                  | 1           |
| 2      | Ultrasonic Sensor (HC-SR04)  | 1           |
| 3      | Green LED                    | 1           |
| 4      | Yellow LED                   | 1           |
| 5      | Red LED                      | 1           |
| 6      | Buzzer                       | 1           |
| 7      | Resistor (220 Ω)             | 3           |
| 8      | Breadboard                   | 1           |
| 9      | Jumper wires                 | As required |
| 10     | USB cable                    | 1           |

## Software Required
- Arduino IDE / Tinkercad

## Theory
The HC-SR04 ultrasonic sensor sends out a high-frequency sound pulse from its TRIG pin. When the pulse hits an object, it bounces back and is received on the ECHO pin. The Arduino measures the time taken for the echo to return and calculates the distance using:

**Distance (cm) = (Time × 0.0343) / 2**

Based on the distance, the system shows the parking status:
- **Above 50 cm** → Green LED ON (Safe)
- **20 cm to 50 cm** → Yellow LED ON and slow beeping (Caution)
- **Below 20 cm** → Red LED ON and continuous buzzer (Stop)

## Circuit Connections
| Component       | Arduino Pin |
| --------------- | ----------- |
| HC-SR04 VCC     | 5V          |
| HC-SR04 GND     | GND         |
| HC-SR04 TRIG    | D9          |
| HC-SR04 ECHO    | D10         |
| Green LED (+)   | D5 (via 220 Ω) |
| Yellow LED (+)  | D6 (via 220 Ω) |
| Red LED (+)     | D7 (via 220 Ω) |
| Buzzer (+)      | D8          |
| All LED (−) and Buzzer (−) | GND |

## Procedure
1. Place the Arduino UNO, ultrasonic sensor, LEDs and buzzer on the workspace / breadboard.
2. Connect VCC and GND of the HC-SR04 to 5V and GND of the Arduino.
3. Connect the TRIG pin to D9 and the ECHO pin to D10.
4. Connect the Green, Yellow and Red LEDs to pins D5, D6 and D7 through 220 Ω resistors.
5. Connect the buzzer positive terminal to D8 and the negative terminal to GND.
6. Open the Arduino IDE and type the program given below.
7. Select the correct board and COM port, then compile and upload the program.
8. Open the Serial Monitor at 9600 baud.
9. Move an object towards and away from the sensor.
10. Observe the LEDs, buzzer and distance values on the Serial Monitor.

## Program
```cpp
#define TRIG_PIN 9
#define ECHO_PIN 10
#define GREEN_LED 5
#define YELLOW_LED 6
#define RED_LED 7
#define BUZZER 8

void setup() {
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);
  pinMode(GREEN_LED, OUTPUT);
  pinMode(YELLOW_LED, OUTPUT);
  pinMode(RED_LED, OUTPUT);
  pinMode(BUZZER, OUTPUT);
  Serial.begin(9600);
}

float getDistance() {
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);

  long duration = pulseIn(ECHO_PIN, HIGH, 30000);
  if (duration == 0) return 400;   // no echo = treat as far away
  return (duration * 0.0343) / 2;
}

void allOff() {
  digitalWrite(GREEN_LED, LOW);
  digitalWrite(YELLOW_LED, LOW);
  digitalWrite(RED_LED, LOW);
  noTone(BUZZER);
}

void loop() {
  float distance = getDistance();

  Serial.print("Distance: ");
  Serial.print(distance);
  Serial.print(" cm  ->  ");

  allOff();

  if (distance > 50) {
    digitalWrite(GREEN_LED, HIGH);
    Serial.println("SAFE");
    delay(200);
  }
  else if (distance > 20) {
    digitalWrite(YELLOW_LED, HIGH);
    Serial.println("CAUTION");
    tone(BUZZER, 1000);
    delay(150);
    noTone(BUZZER);
    delay(350);
  }
  else {
    digitalWrite(RED_LED, HIGH);
    Serial.println("STOP");
    tone(BUZZER, 2000);
    delay(200);
  }
}
```

## Output
| Distance       | LED Status  | Buzzer          | Message  |
| -------------- | ----------- | --------------- | -------- |
| Above 50 cm    | Green ON    | OFF             | SAFE     |
| 20 cm – 50 cm  | Yellow ON   | Slow beeping    | CAUTION  |
| Below 20 cm    | Red ON      | Continuous beep | STOP     |

**Serial Monitor:**
```text
Distance: 85.40 cm  ->  SAFE
Distance: 42.10 cm  ->  CAUTION
Distance: 27.65 cm  ->  CAUTION
Distance: 12.30 cm  ->  STOP
```

## Result
Thus, the Smart Parking Assistant using an ultrasonic sensor was designed and implemented successfully. The system measured the distance to the obstacle and warned the driver using LEDs and a buzzer.
