Welcome to the Monitor2G4 wiki!

It is supposed to be a cheap spectrum analyzer (monitor) in the range 2360 - 2500 MHz with 1 MHz resolution, but can detect any power in the BW of 1 MHz. The freq.sweep takes ~24ms for 100Mhz, so you can miss short signals <240us. Fortunately the frequency range can be limited for faster sweep. The scan-duration (power-integration) can be set from 0.5 sec to 10 sec. 

The device is based on nice-nano_v2 board with nRF52840 and USB cdc_acm serial interface.
The data can be seen in any serial terminal on Windows/Linux/Android and likely iOS or the json data can be easily evaluated further.
Simple commands are used to control the monitor to switch modes, limit the freq.range, etc.

![SuperMini_nrf52820_pinout](https://github.com/user-attachments/assets/f19d8fb0-ea66-4802-8a12-788969179ec8)


The monitor can detect and indicates any rf-power in the given frequency span, like: 
- propriatory 2.4GHz communication (drohnes, rc-toys)
- Microwave-oven (detect through walls that meal is ready)
- IoT-radios (zigbee, iee802.15.4, Bluetooth, BLE
- 3GPP 4G/5G band n40 and n41 signals
- old Hoymiles 2G4 HM800
- Wifi/WLAN etc.


Example screen shots:

## Spectrum Diagram (ASCII)
<img width="979" height="599" alt="Screenshot from 2025-11-29 10-07-36" src="https://github.com/user-attachments/assets/b181e9d8-f204-47f2-a47a-34e551e35c51" />

## Low Range Spectrum Diagram (ASCII)
<img width="952" height="545" alt="Screenshot from 2025-11-29 10-50-36" src="https://github.com/user-attachments/assets/05e356b7-fef0-4540-9709-c5b4f4916dbe" />

## Waterfall(heatmap in ASCII)
<img width="951" height="645" alt="Screenshot from 2025-11-30 20-51-59" src="https://github.com/user-attachments/assets/f4547bc8-b6d1-4021-9f4c-485381980241" />

## JSON mode(input to other chip or Raspi)
<img width="945" height="408" alt="Screenshot from 2025-11-30 20-53-05" src="https://github.com/user-attachments/assets/f9825959-ff08-4ad6-855c-81023ca90367" />


### Python GUI for the JSON-data on PC
<img width="1220" height="794" alt="Screenshot from 2025-11-30 20-55-47" src="https://github.com/user-attachments/assets/90df9b32-b265-4207-a65b-b83a3553a074" />




