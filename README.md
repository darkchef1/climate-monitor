# climate-monitor
ESP32-DevBoard Wi-Fi room climate monitor and auto-switch with a DHT22 sensor, 0.96" OLED display, touch controls, and a local web dashboard.

 - *Instructions for building at the bottom of the readme*

**I'm not going to connect the relay to anything but your more then welcome to**

### programing time :)))))
<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/941992be-22e0-4d3f-b5ec-5afcb05f681e" />

> Full code in the repo

[Time lapse of the build](https://lapse.hackclub.com/timelapse/wXdsYFk6iOIj)

 ### Final build
 <img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/99cbfa72-1d6c-4695-841d-2bdb06b14aff" />

 ### Web app
 <img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/5d8e5b9c-8fe6-420b-a4f8-c22b5eff842a" />

# [Bill of Materials (BOM)](https://github.com/darkchef1/climate-monitor/blob/main/ClimateBOM.csv) (click for .csv file)
| Item | Reference | Qty | Value | Description | Package / Footprint | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | U1 | 1 | ESP32 DevBoard | ESP32 Wi-Fi + BLE microcontroller development board | Module / DevKit (2.54mm pitch headers) | 3.3V logic |
| 2 | DS1 | 1 | 0.96" I2C OLED (SSD1306) | 0.96" 128x64 I2C OLED display module | 4-pin header (2.54mm pitch) | VCC, GND, SCL, SDA (3.3V) |
| 3 | U2 | 1 | DHT22 (AM2302) | Digital temperature and humidity sensor | 3-pin / 4-pin module or through-hole | 3.3V-5V; add 10k pull-up on data pin if bare sensor |
| 4 | SW1 | 1 | Capacitive Touch Module (TTP223) | Single-channel capacitive touch sensor module | 3-pin header (2.54mm pitch) | VCC, GND, I/O (3.3V-5V) |
| 5 | K1 | 1 | 5V Relay Module | 1-channel 5V relay module (optional) | 3-pin control + screw terminals | Optional; verify 3.3V trigger compatibility or use NPN/level shifter |
 
## Pinout
<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/8cc490f4-462a-4c57-b23c-b0e454a1b021" />

 
 # How to build?
 1. Open ArduinoIDE, Connect your ESP32 to your computer and select it
 <img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/10ccbd36-718f-411d-b6dd-24ce14f249e9" />
 
 2. [Paste the code](https://github.com/darkchef1/climate-monitor/blob/main/Code.cpp) (Don't forget to fill the SSID and Password Fields with your info)
 <img width="500" height="30" alt="image" src="https://github.com/user-attachments/assets/b7e28d57-dc8a-4239-9eec-e8baf512577e" />

 3. Verify and upload
 4. Disconnect ESP32 from computer and connect everything
 5. Connect to computer again
 6. press RST on ESP32, open serial monitor at 115200 baud
 7. You should see this, open google and put the IP in the search bar
 <img width="500" height="200" alt="image" src="https://github.com/user-attachments/assets/59e0f24f-9ec2-4743-80cc-72873d5b951b" />

 8. ENJOY!!!!!

# PCB
**I also designed a PCB for the monitor.**
- For the design i used Kicad 9.0

## Schematics
<img width="900" height="700" alt="image" src="https://github.com/user-attachments/assets/9268b909-fbd9-4b7a-b2db-7e8363fabeae" />

## PCB layout
<img width="900" height="700" alt="image" src="https://github.com/user-attachments/assets/47fe984c-8df4-4d24-a3c6-a6ce7e4d4427" />


 


