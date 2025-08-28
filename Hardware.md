The first aspect to clarify is which build path you want to follow. There are two main options:

## Option 1 – Build Using a Standard Arduino Mega Development Board and Off-the-Shelf Modules
### Advantages:
You can use your own components and source modules easily from the internet.
This approach is flexible and accessible for most makers.

### Limitations:
Some functionalities will not work on a standard Arduino Mega board because certain physical pins required by the firmware are not exposed on the pin headers.
This mainly affects features such as software-managed power on/off and battery monitoring, which require dedicated circuitry not available in standard modules.
You may need to adapt the code or hardware to work around these limitations.

## Option 2 – Use the Custom-Made Airsoft Game Timer Module
### Advantages:
Supports all advanced functionalities, including software-managed power on/off and battery monitoring.
Wiring is greatly simplified; you only need to connect the external components (buzzer, buttons, NFC module, etc.) to the dedicated headers.
A detailed How-To guide will be provided in this wiki (*under construction).

### Limitations:
The custom PCB is not yet available as a commercial product. It will be listed on Tindie once there is sufficient interest and demand.
If you are interested in obtaining the custom board, please let me know—your feedback will help prioritize production and availability.
If you have questions about which build is right for you, or if you need help adapting the firmware for your hardware, feel free to reach out or open an issue in the repository.