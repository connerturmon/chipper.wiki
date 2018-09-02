# Pre-planning

Before we can begin emulating our system (CHIP-8), we need to do a bit of planning.

The first thing you need to decide is which language you want to write your emulator in. This emulator is going to be written in C, mostly because that is my language of preference, but also because its performance is phenomenal.

Considering how extremely low powered the CHIP-8 is compared to modern technology, you can get away emulating it in pretty much any language (even interpreted languages like Python). I would suggest, however, to learn C if you plan on getting into more powerful system emulation such as the SNES, Playstation, Wii, etc.

## Development Planning

So you've selected your language and you're ready to go. All of the examples in this guide will be written in C, but I will explain the steps in detail so that it should be easily applicable to all languages.

First we need to determine the steps of emulation:

* Load ROM file into a form our program can use.
* Set up all our programs components *(CPU, GPU, SDL, etc.)*
* Start the fetch, decode, execute cycle.
* Update any timers.
* Draw graphics to the screen.
* Rinse. Repeat.

