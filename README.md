![Joystick RC car • Wireless robotics](./cover.svg)

**Two ESP32 boards · ESP-NOW · Differential drive**

One board reads the joystick and sends control packets. The other translates them into direction and speed for the two motors.

| Board | Source | Diagram |
|---|---|---|
| Handheld controller | [Transmitter](For%20transmitter) | [Joystick wiring](Car%20Transmitter.png) |
| Car | [Receiver](For%20Receiver) | [Motor wiring](ESPNOW%20Car%20Receiver.png) |

## Follow a command

1. Copy each extensionless source into its own Arduino sketch. The transmitter reads X and Y on GPIO 32 and 33, with the switch on GPIO 25.
2. Set the transmitter’s `receiverMacAddress` to match the receiving board. Use the same packet layout on both boards.
3. Trace how the joystick dead band affects values near the center. Compare the two motor outputs during a turn.

The receiver tracks the last packet and sets a **1,000 ms** timeout. Check the timeout branch when reviewing how the car responds to a dropped link.

---

[**Sabbir Ahmed**](https://github.com/SabbirLab)　/　[Portfolio](https://sabbirlab.github.io/portfolio/)　/　[Interactive lab](https://sabbirlab.github.io/portfolio/#lab)
