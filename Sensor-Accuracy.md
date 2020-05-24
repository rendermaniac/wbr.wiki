# Stable ground log

As an experiment I wanted to see if the BM280 sensor can keep a stable ground level result. We can see from the plot that it wonders quite wildly. 

# Comparing barometric and hyposometric equations

https://physics.stackexchange.com/questions/333475/how-to-calculate-altitude-from-current-temperature-and-pressure

https://keisan.casio.com/has10/SpecExec.cgi?id=system/2006/1224585971

Both of these break down over an altitude of about 9km. I don't think we will need to worry about that for a while!

Effects of filtering

# Changing standby mode

By default the [enviro:bit driver](https://github.com/pimoroni/micropython-envirobit) assumes to be used for long running applications like a weather station, so the standby delay is set very long to 500ms (0.5 sec). This is a long time for a rocket and can mean we miss data or have a lot of latency.

I wrote a script based on the [Adafruit BM280 driver](https://github.com/adafruit/Adafruit_CircuitPython_BMP280/blob/0add342f1035bb521234c5694c56989f99bcaf83/adafruit_bmp280.py#L279) to work out the settings to set the standby delay to 0.5ms - which gives much better results. I may consider submitting this as a patch for the official driver.

# Calibration

We can see that on the ground we do stabilize around a height, but it is not zero. We need to include a calibration phase where we record the average offset and add this to our altitude result.

## Door frame test

## Stairwell test

We can now get accuracy within about 20cm (on ground tests). It will be interesting to see if the actual flight results are similar.

# Comparison of different barometric chips:

http://electronics-from-t.blogspot.com/2016/02/lps25h-vs-ms5611-vs-bmp180.html

# Future improvements

The atmospheric pressure is always changing slightly. We set the ground pressure during startup, but we could potentially get slightly more accurate results if we kept recording the ground level pressure with a microcontroller in the launch pad.

For bonus points this pressure could be transmitted to the rocket (possibly by Bluetooth is we aren't flying too high, but this this would require writing in Typescript on the Micro:bit) to compensate for atmospheric conditions.