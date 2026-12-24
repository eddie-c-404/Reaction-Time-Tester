# Reaction-Time-Tester
Test your reaction time!

<img width="837" height="479" alt="Render_Front" src="https://github.com/user-attachments/assets/39a2b2eb-9263-4b32-9aab-9555e4c9fb36" />

This project was a simple but cool tool that I made for fun.
It measures your reaction time by using the built in timers on the ATmega328P and some buttons. You activate the test by pressing the "Start" button and after a random amount of time the light turns green and the buzzer plays a tone and it measures how long you take to press the "Stop" button. After you see your time you can reset the test by pressing the "Test" button.

<img width="447" height="534" alt="PCB_Top" src="https://github.com/user-attachments/assets/543fd877-797a-44b4-8b9c-c8f232100b80" />

If you want to flash your own firmware or add features, then you can use the ISP header located at the bottom to program it. The pinout is...

| +5V  | MOSI | GND |
|------|------|-----|
| MISO | CLK  | RST |

Also on this topic, at the top of the board, theres space for a 0.96" I2C to display your times. The wiring for that is...

| GND | +5V | SCL | SDA |
|-----|-----|-----|-----|

<img width="780" height="549" alt="Schematic" src="https://github.com/user-attachments/assets/668363ce-381a-4e2f-96e6-c8ca5177fd7f" />

Included above is an image of all the wiring on the schematic if you need it.

<img width="616" height="359" alt="PCB_Front" src="https://github.com/user-attachments/assets/ec0eded4-24e8-41b3-88e9-b46631eae3eb" />

Heres a short and simple BOM...

| Component | Name/MPN            | LCSC#    | Footprint             | Value       |
|-----------|---------------------|----------|-----------------------|-------------|
| U1        | ATmega328P          | C14877   | TQFP-32(7x7)          | N/A         |
| Y1        | X49SD16MSD2SC       | C16212   | HC-49S                | 16MHz       |
| C1/2      | 0805CG200J500NT     | C94472   | 0805                  | 20pF        |
| C3-6      | CC0805KRX7R9BB104   | C49678   | 0805                  | 100nF       |
| C7        | CL21A106KAYNNNE     | C15850   | 0805                  | 10uF        |
| R1/2      | 0805W8F3300T5E      | C17630   | 0805                  | 330Ω        |
| R3        | 0805W8F1002T5E      | C17414   | 0805                  | 10KΩ        |
| F1        | nSMD050             | C69688   | 1206                  | 500mA       |
| D3        | SS14                | C2480    | SMA(DO-214AC)         | N/A         |
| D1        | 333-2SYGD/S530-E2-L | C99697   | Through Hole,D=5mm    | Green       |
| D2        | 333-2SURD/S530-A3   | C87271   | Through Hole,D=5mm    | Red         |
| BZ1       | TMB12A05            | C96093   | Through Hole,D=12mm   | N/A         |
| SW1-3     | TS665CJ             | C393938  | Through Hole-4P,6x6mm | N/A         |
| J3        | 2.54-2*3            | C5116479 | Through Hole,P=2.54mm | N/A         |
| J2        | MICRO5.9mmusb       | C393940  | SMD                   | USB-Micro-B |

*Note that the 1x4 header at the top is omitted because your meant to solder any 0.96" I2C Oled directly on the PCB. 



