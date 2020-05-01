![Graph](https://raw.githubusercontent.com/hisashin/NinjaLAMP/master/NinjaLAMP_Arduino/images/graph.png)

NinjaLAMP sends its status by serial communication to your PC. The data can be rendered with `Tools > Serial Plotter` of Arduino IDE. The default baud rate is 9600.

![Graph](https://raw.githubusercontent.com/hisashin/NinjaLAMP/master/NinjaLAMP_Arduino/images/baud.png)

If you need precise numbers, open `Tools > Serial Monitor` instead.

## Change temperature while running

If your experiment has multiple stages, you can change the target temperature by sending numbers by serial communication.

![Graph](https://raw.githubusercontent.com/hisashin/NinjaLAMP/master/NinjaLAMP_Arduino/images/serial_send.png)