> **⚠️ Warning!** Work on the documentation is ongoing; updates will be provided as progress continues.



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

⚠️ Disclaimer — Expertise Required

Building the timer on a standard Arduino Mega is intended only for advanced users with solid experience in electronics, hardware integration, and Arduino programming.

Because there is an endless variety of possible component choices, wiring layouts, and modifications, we are unable to provide individual support for this build option.
You will need to:

Perform all necessary code changes and adjustments yourself (for example, adapting pin assignments, enabling/disabling features, or modifying libraries).

Troubleshoot and validate your own hardware setup.

Ensure safe wiring and proper power distribution.

If you are new to Arduino or are looking for a ready-to-use solution, we strongly recommend waiting for or using the Custom-Made Airsoft Game Timer Module (Option 2), which is far more straightforward to assemble and maintain.

**Pin Assignments**
### Pin Connections (Base Arduino Mega 2560)

| Module         | Pin(s)         | Notes                       |
|----------------|----------------|-----------------------------|
| LCD module     | rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2 | No i2c backpack required |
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
If you are interested in obtaining the timer board, please drop an e-mail to airsofttimer<<at>>gmail<<dot>>com - your feedback will help prioritize production and availability.
If you have questions about which build is right for you, or if you need help adapting the firmware for your hardware, feel free to reach out or open an issue in the repository.

<img width="600" alt="TOP-3D-Preview" src="https://github.com/user-attachments/assets/4c5b4ba6-8d9d-4217-a10e-ea3610bf12c2" />
<img width="300" alt="TOP-with-LCD-3D-Preview" src="https://github.com/user-attachments/assets/f8212d91-1a69-4268-9acb-58279227c871" />
<img width="300" alt="BOTTOM-3D-Preview" src="https://github.com/user-attachments/assets/e6a2d5b5-ac30-4f5f-9280-5cd294e89432" />

## Required modules(for both build options)

**NFC module(1pc) and compatible cards(10pcs)**

The timer uses a commonly used PN532 NFC RFID Module 13.56MHz available on any online shopping platform like e-bay or aliexpress. Set dipswitches for i2c communication.
<img width="585" alt="PN532" src="https://github.com/user-attachments/assets/1bf97fe8-3b7a-4332-88ea-d5fb70a9a267" />


**LoRa Module**

Why LoRa? Becasue we are used to play outdoor - where usually we have poor or no mobile network coverage, the devices could be at 1-2km distance from each other (this excludes wifi) and I wanted to build a device which is not smartphone dependent; sometimes we are playing in mud, rain... 

The firmware has been developed to handle Ebyte - E32 modules. You will need to choose the frequency of the modules based on your country requirements. 
Example: where 433MHz allowed as open frequency you can opt for a E32 433T30D module. Check out [this](https://www.thethingsnetwork.org/docs/lorawan/frequencies-by-country/) list for further information about the Frequency Plans by Country. 

<img width="533" height="275" alt="ebyte" src="https://github.com/user-attachments/assets/11bbfcb9-994e-4cae-89f4-706362ebe982" />

**Keypad**
The usual 4x4 membrane keypad...
 
<img width="528" height="466" alt="keypad" src="https://github.com/user-attachments/assets/0c33d5bd-0905-457a-ae1a-0561fa0d940b" />

**12V Buzzer**
An **active** buzzer which supports 12V. The timer is intended to be used with 3S batteries, and the full voltage is sent to the buzzer in order to achieve a louder sound. (I opted for the SFM-27 buzzers but there are many others.)
   
<img width="540" height="506" alt="buzzer" src="https://github.com/user-attachments/assets/beeec33f-3a3c-4385-898b-acbc37612f77" />

**WS2811 pixel rings**

I've used also strips, the current logic supports 2x12pixel strips or circles.

<img width="497" height="397" alt="led-ring" src="https://github.com/user-attachments/assets/71bddc11-41b5-4130-91cb-97058d5b3f2f" />


**Wire connectors - banana plug sockets - 8pcs**
These sockets are used in the "Cut the wire" game mode, where the user will cut or unplug  the wires. Is not a mandatory solution, simple switches which have NC(normal closed) stages can be use as well. 
 
<img width="544" height="451" alt="banana" src="https://github.com/user-attachments/assets/f5212d03-d561-4719-a9df-6da6b724cd3e" />


