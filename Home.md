Welcome to the Monitor2G4 wiki!

It is supposed to be a cheap spectrum analyzer in the range 2360 - 2500 MHz with 1 MHz resolution, but can detect any power in the BW of 1 MHz. The freq.sweep takes ~24ms for 100Mhz, so you can miss short signals <240us. Fortunately the frequency range can be limited for faster sweep. The scan-duration (power-integration) can be set from 0.5 sec to 10 sec. 

The device is based on nice-nano_v2 board with nRF52840 and USB cdc_acm serial interface.
The data can be seen in any serial terminal on Windows/Linux/Android and likely iOS.
Simple commands are used to control the monitor. 

The monitor can detect and indicates any rf-power in the given frequency span, like: 
- propriatory 2.4GHz communication (drohnes, rc-toys)
- Microwave-oven (detect through walls that meal is ready)
- IoT-radios (zigbee, iee802.15.4, Bluetooth, BLE
- 3GPP 4G/5G band n40 and n41 signals
- old Hoymiles 2G4 HM800
- Wifi/WLAN etc.

## Spectrum Diagram
<img width="979" height="599" alt="Screenshot from 2025-11-29 10-07-36" src="https://github.com/user-attachments/assets/b181e9d8-f204-47f2-a47a-34e551e35c51" />

## Waterfall(heatmap) and pseudo-"MQTT" data (no TCP, but input to other chip or Raspi)
<img width="1052" height="609" alt="Screenshot from 2025-11-29 10-09-40" src="https://github.com/user-attachments/assets/6f659b7c-42e4-4165-beac-3874bf231db3" />

## Low Range Spectrum Diagram
<img width="952" height="545" alt="Screenshot from 2025-11-29 10-50-36" src="https://github.com/user-attachments/assets/05e356b7-fef0-4540-9709-c5b4f4916dbe" />


