# Rocket Telemetry

Firing water rockets is a lot of fun, but the most obvious question is - how high has it gone? The most obvious solution is to buy an altimeter, but building one ourselves opens up a world of possibilities.

## The distraction

I started off on this journey by being a little too ambitious. My initial goal was to stream data to my phone in real time. The hardware we have - a BBC Microbit - already has onboard Bluetooth so that seemed the obvious choice.

This already puts several constraints on the software. The Microbit is incredibly underpowered (even for a micro controller) so Bluetooth is only supported in Typescript, C++ or Arduino - there isn't enough memory to run Python and Bluetooth at the same time.

We also needed an altitude sensor - as the Microbit doesn't come with this out of the box. I settled on an envirobit - mainly because it clips to the Microbit very simply with no soldering required. As well as the BM280 barometric sensor that we can use for altitude it comes with a few other handy sensors which might come in useful.

I started off with typescript as this is the simplest way to program a Microbit, and there is already an Android app to log sensor data from bitty software INCLUDE LINK HERE. However I quickly ran into limitations of the language. The first warning sign was that the typescript API does not have a function to get altitude directly. It turns out this is because it is not capable of doing the required maths (raising a number to a float power). One of the hardcore programmers at work came up with a very impressive approximation using only square roots, but alas the hardware did not support that either! The Makecode programming environment also comes with a Microbit simulator which confused things further as the equations worked when simulated, but not on the actual hardware. This turned out to be a known bug - most likely it will be fixed by breaking the simulator rather than fixing the language.

Another suggestion was to just transmit pressure data and do the conversion to altitude in the plotting software. This is a good idea, but means you need more customised Android software. I did briefly look into building a Processing application on my phone. This would build, but I couldn't get a Bluetooth connection working properly so abandoned this idea.

My next forray was with the Arduino programming environment. This was mostly due to the excellent documentation and libraries from Adafruit. There were a few frustrations here - mainly on the Android side. The Adafruit Bluefruit Connect software plotted my data perfectly, but has no way of saving that data. I briefly dabbled with Adafruit IO. This has a slick interface for collating data, but ultimately is designed for logging over long time periods and not very short ones like a rocket flight. I was very impressed with Adafruit and would definitely consider their hardware as an upgrade - in particular their Feather Sense board looks like a very capable flight computer. 

I also tried a couple of Bluetooth graph terminal apps, but could not get them working.
A notable exception was the of pfod app INSERT LINK HERE. This comes with a free app to build simple UIs. The UI data is then saved in the Arduino sketch and is built by transmitting data to the Android app. This is a neat approach and did have a plotting canvas with save capabilities, but in the end the Arduino code is a little hard to follow with the extra UI boilerplate code so I did not go down this route.

I did have a brief look at the option of using mbed C++. The Microbit API is based on mbed code, but I didn't want to go down this route right now.

## Getting (slightly) more sensible

At this point I scaled back my ambitions and decided to abandon broadcasting telemetry data and to store it locally instead.

The easiest way to do this is using MicroPython - which offers about 30kb of local storage. As I am most familiar with Python this reduced the learning curve significantly.

Working through the examples it was very easy to get an initial example logging a timestamp in milliseconds and the height from calling the envirobit API altitude function. I calibrated the pressure to the current ground pressure rather than sea level as I am only interested in altitude above ground, not absolute height.

Initially I used the built in buttons to start and stop recording (as storage space is quite precious), but realised I could optimise this further.

The next iteration used the altitude value to start recording at launch. I then used a simple 60 second timer to end recording. This is when I first ran out of memory.

It is possible to claw back space with some minification. Firstly only importing functions from modules that we need and aliasing them to smaller variable names. Then removing all comments and blank lines. And finally turning all variable names into single character names. A further optimisation can be made by assigning a function pointer to a single character (uppercase to distinguish from normal variables). This clawed back enough memory to get it to run, but at the expense of readability.

Switching to the Mu Code editor, this has an option of minimising when flashing into the Microbit TEST THIS

To transfer the data to computer for later plotting and analysis I use the brilliant MicroFS tool. This gives you a Unix FTP like interface for transferring files as they do not show up when the Microbit is mounted as a USB device. Being written in Python itself you can also use it as an API for writing utility scripts - my first one deletes all the data recorded on the device.

I did a few launches with this setup and got some good data. We had one ballistic launch where the parachute failed to open and one horizontal launch where the rocket was knocked over by the higher than optimal wind conditions. We also lost a camera - not from the flight - but presumably from someone stealing it. Unfortunately we didn't see this happen.

The flights with this software showed up a few issues with using altitude to trigger recording. It would often trigger a lot earlier than expected. I think there could be a few reasons for this:

Warm up time for the sensor. It may be some time before giving us an accurate signal. I am also using the indicator LEDs to show what state we are in, and this may be affecting the sensor temperature (but very unlikely as it is on a separate board).

The precision of the sensor may not be accurate enough to detect a small jump off of the ground. I might need to use an epsilon of about 0.5m, but that misses quite a large area of the launch.

But the most likely reason is because the atmospheric pressure is constantly changing a little anyway, so there will naturally be some variation in the calculated altitude. This was born out a little in static tests.

One interesting result is that often the final altitude is below the height of the intial pre launch height. This can be explained because the sensor is near the top of the avionics bay, so is quite high when standing up for launch. However the rocket lands on its side (due to the parachute) and so the sensor is now much closer to the ground. There was one case where the data does not follow this pattern - when the rocket landed on a nearby slope.

I went through a few iterations of the software IRON MAN SCENE including recording gyroscope data, but this has a lot of noise and doesn't seem that useful right now and wastes precious storage space.

I also remembered the other sensors available on the envirobit - one of which offers a much better way to detect launch - the microphone.

At this point we moved to work from home and my trusty 6 year old laptop died. This delayed the flight program (and video editing) for a while.

