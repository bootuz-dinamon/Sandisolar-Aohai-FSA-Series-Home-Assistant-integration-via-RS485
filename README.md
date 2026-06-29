# Sandisolar-Aohai-FSA-Series-Home-Assistant-integration-via-RS485
Sandisolar Aohai FSA Series Home Assistant integration via RS485

![Sandisolar Aohai FSA-4.2K1P-BL](https://github.com/bootuz-dinamon/Sandisolar-Aohai-FSA-Series-Home-Assistant-integration-via-RS485/blob/main/aohai.png)

Source: https://bootuse.com/forum/viewtopic.php?p=25#p25

If you have established communication with the battery via CAN, then you still have free RS485 and it can be used for integration into Home Assistant.

Off-grid solar inverter Sandisolar 4.2kW - https://s.click.aliexpress.com/e/_c3XpEOv3

The inverter's rated output power is 3300W from battery only, and 4200W from battery and PV.
The inverter does not have the Neutral formation function in off-grid mode if Grounding is present.

You will need an RS485-TTL adapter and an esp32 (I use an esp32c6 but the correct one).
RS485-TTL adapter power supply - 5V, connection to the inverter - only lines A and B (without GND).
- RS485-TTL - https://s.click.aliexpress.com/e/_c3yN9U9d
- esp32c6 - https://s.click.aliexpress.com/e/_c3HYdofD

Or you can use Weact CAN485 - https://fas.st/xpwGa

Pinout RJ45 Sandisolar Aohai FSA-4.2K1P-BL:
BAT_NTC and GND - you can connect a 10kΩ NTC to these pins to measure battery temperature.
If you don't need this, comment out the "Temp External NTC" sensor.

![Pinout](https://github.com/bootuz-dinamon/Sandisolar-Aohai-AO-6KSL-G3-Home-Assistant-integration/blob/main/rj45.jpg)

Sensors:

![Sensors](https://github.com/bootuz-dinamon/Sandisolar-Aohai-AO-6KSL-G3-Home-Assistant-integration/blob/main/Sensor1.jpg)
![Sensors](https://github.com/bootuz-dinamon/Sandisolar-Aohai-AO-6KSL-G3-Home-Assistant-integration/blob/main/Sensor2.jpg)
![Sensors](https://github.com/bootuz-dinamon/Sandisolar-Aohai-AO-6KSL-G3-Home-Assistant-integration/blob/main/Sensor3.jpg)

Settings:

![Settings](https://github.com/bootuz-dinamon/Sandisolar-Aohai-AO-6KSL-G3-Home-Assistant-integration/blob/main/Setting1.jpg)
![Settings](https://github.com/bootuz-dinamon/Sandisolar-Aohai-AO-6KSL-G3-Home-Assistant-integration/blob/main/Setting2.jpg)
![Settings](https://github.com/bootuz-dinamon/Sandisolar-Aohai-AO-6KSL-G3-Home-Assistant-integration/blob/main/Setting3.jpg)

