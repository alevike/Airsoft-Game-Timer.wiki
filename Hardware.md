The first aspect to clarify is which build path you want to follow. There are two main options:

## Option 1: Build Using a Standard Arduino Mega Development Board (for advanced users)

***
**Advantages:**
You can use your own components and source modules easily from the internet.
This approach is flexible and accessible for most makers.

**Limitations:**
Some functionalities will not work on a standard Arduino Mega board because certain physical pins required by the firmware are not exposed on the pin headers.
This mainly affects features such as software-managed power on/off and battery monitoring, which require dedicated circuitry not available in standard modules.
You may need to adapt the code or hardware to work around these limitations.

**Pin Assignments**
### Pin Connections (Base Arduino Mega 2560)

| Module         | Pin(s)         | Notes                       |
|----------------|----------------|-----------------------------|
| LCD module     | rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2 | No i2c backapck required |
| Keyboard (Keypad) | Rows: 37,36,35,34<br>Cols: 33,32,31,30 | 4x4 matrix keypad |
| LoRa Module    | AUX: 22, M0: 23, M1: 24 | Serial2 + custom pins |
| Buzzer         | 25             | Digital output              |
| NFC Module     | IRQ: 6, RESET: 7 | Standard i2c pins + IRQ/RESET   |
| LED Pixel (WS2812) | DATA: 23, Clock: 24      | NeoPixel/WS2812 strip/Apa102..     |
| Illuminated button leds | Red: 28, Green: 29 | | 
| Wire sensing pins | Wire1: 49 , Wire2: 48, Wire3: 47, Wire4: 46, Common: GND or 45| used in the "Cut the wire game mode" |

For full pin mapping and advanced features like battery monitoring or software managed power-on/off, refer to the source code.


## Option 2: Custom-Made Airsoft Game Timer Module
**Advantages:**
Supports all advanced functionalities, including software-managed power on/off and battery monitoring.
Wiring is greatly simplified; you only need to connect the external components (buzzer, buttons, NFC module, etc.) to the dedicated headers.
A detailed How-To guide will be provided in this wiki (*under construction).

**Limitations:**
The custom PCB is not yet available as a commercial product. It will be listed on Tindie once there is sufficient interest and demand.
If you are interested in obtaining the custom board, please let me know - your feedback will help prioritize production and availability.
If you have questions about which build is right for you, or if you need help adapting the firmware for your hardware, feel free to reach out or open an issue in the repository.

<img width="300" alt="TOP-3D-Preview" src="https://github.com/user-attachments/assets/4c5b4ba6-8d9d-4217-a10e-ea3610bf12c2" />
<img width="300" alt="TOP-with-LCD-3D-Preview" src="https://github.com/user-attachments/assets/f8212d91-1a69-4268-9acb-58279227c871" />
<img width="300" alt="BOTTOM-3D-Preview" src="https://github.com/user-attachments/assets/e6a2d5b5-ac30-4f5f-9280-5cd294e89432" />