# Memory

The BBC Microbit has very little free memory. This is one of the reasons that you cannot use Bluetooth from Python - as the Python interpretter uses too much memory to run Bluetooth as well.

Running out of memory is very easily done. This is usually because the uploaded file needs to be compiled on the device before it runs and this is compounded by the Microbit not supporting precompiled .mpy files Using [mpy-cross](https://pypi.org/project/mpy-cross/).

To reduce compile time memory usage, reducing the file size is key:

* Only import modules you are actually running, and only import specific methods from them.
* You can also alias methods to smaller variables using the Python "as" keyword
* Use the Micropython const module (unless you don't have enough space to import it!)
* Remove any blank lines
* Remove any comments
* Uses much shorter variable names - even down to single characters

If using the [Mu Python editor](https://codewith.mu/), it does have the option to minimize the script before upload. This is available by clicking on the cog icon in the lower right corner to open the Mu Administrator settings. Under BBC Micro:bit Settings choose "Minify python code before flashing".

There are many more options which can be found in the Micropython [docs](https://docs.micropython.org/en/latest/reference/constrained.html)

I have noticed that memory errors can appear at random. Often you flash the Micro:bit with a program, run it, then flash it again after you have removed some code, and you get memory errors. I cannot explain this.

# Disk Size

The amount of usaeble flash storage on the Mirco:bit is very small. It is very easy to use all the available space if you are logging data too much data, too frequently, or too many times.

The storage space is also not directly accessible when connected to a PC by USB. Instead you need to use [Micro FS](https://microfs.readthedocs.io/en/latest/). This is a great tool, but it does add an extra level of complexity to accessing your data.

# Solutions

Ultimately using better hardware is the answer to the Micro:bit limitations. Something like the [Adafruit Clue](https://learn.adafruit.com/adafruit-clue) offers several advantages over the Micro:bit, whilst retaining the form factor:

* More powerful processor and memory
* Even if you have memory problems, you can use precompiled python files
* A better display for post flight information
* Built in sensors with a better supported system eg CircuitPython. This also means less weight
* Files are directly accessible as a USB disk mount