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
