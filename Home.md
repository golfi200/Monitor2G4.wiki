Welcome to the Monitor2G4 wiki!

It is supposed to be a cheap spectrum analyzer (monitor) in the range 2360 - 2500 MHz with 1 MHz resolution and can detect any power in the BW of 1 MHz. The freq.sweep takes ~24ms for 100Mhz, so you can miss short signals <240us. Fortunately the frequency range can be limited for faster sweep. The scan-duration (power-integration) can be set from 0.25 sec to 10 sec. 

The HW is based on boards like "nice-nano_v2" or "SuperMini nRF52840" with USB cdc_acm serial interface and preloaded FW "Power Scanner 2.4 GHz". The serial data can be seen in any serial terminal on Windows/Linux/Android and iOS. The default view is a Spektrum-view in ASCII mode, but can be configured to JSON-mode for further usage, as for example a python GUI.
Simple commands are used to control the monitor to switch modes, limit the freq.range, etc.

![SuperMini_nrf52820_pinout](https://github.com/user-attachments/assets/f19d8fb0-ea66-4802-8a12-788969179ec8)


The monitor can detect and indicates any rf-power in the given frequency span, like: 
- propriatory 2.4GHz communication (drohnes, rc-toys)
- Microwave-oven (detect through walls that meal is ready)
- IoT-radios (zigbee, iee802.15.4, Bluetooth, BLE)
- Wifi/WLAN bands
- 3GPP 4G/5G band n40 and n41 signals
- Hoymiles nrf2G4 signals (like HM800)


Example screen shots:

## Spectrum Diagram in ASCII (default)
<img width="979" height="599" alt="Screenshot from 2025-11-29 10-07-36" src="https://github.com/user-attachments/assets/b181e9d8-f204-47f2-a47a-34e551e35c51" />

## Low Range Spectrum Diagram (ASCII)
<img width="952" height="545" alt="Screenshot from 2025-11-29 10-50-36" src="https://github.com/user-attachments/assets/05e356b7-fef0-4540-9709-c5b4f4916dbe" />

## Waterfall/heatmap in ASCII
<img width="951" height="645" alt="Screenshot from 2025-11-30 20-51-59" src="https://github.com/user-attachments/assets/f4547bc8-b6d1-4021-9f4c-485381980241" />

## JSON mode(input to other chip or Python GUI on PC)
<img width="1351" height="607" alt="Screenshot from 2025-12-03 18-06-23" src="https://github.com/user-attachments/assets/9380460d-11e7-4bad-bd49-757ad00e4184" />

### Python GUI example for the JSON-data on PC
The python code is shared in this project.
<img width="1220" height="794" alt="Screenshot from 2025-12-03 18-01-31" src="https://github.com/user-attachments/assets/77b1fde7-c21f-48c3-b6d9-8e1821db5e15" />





