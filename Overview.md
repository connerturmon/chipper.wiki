# Pre-planning

Before we can begin emulating our system (CHIP-8), we need to do a bit of planning.

The first thing you need to decide is which language you want to write your emulator in. This emulator is going to be written in C, mostly because that is my language of preference, but also because its performance is phenomenal.

Considering how extremely low powered the CHIP-8 is compared to modern technology, you can get away emulating it in pretty much any language (even interpreted languages like Python). I would suggest, however, to learn C if you plan on getting into more powerful system emulation such as the SNES, Playstation, Wii, etc.

## Development Planning

So you've selected your language and you're ready to go. All of the examples in this guide will be written in C, but I will explain the steps in detail so that it should be easily applicable to all languages.

First we need to determine the steps of emulation:

1. Load ROM file into a form our program can use.
2. Set up all our programs components *(CPU, GPU, SDL, etc.)*
3. Start the _**fetch, decode, execute**_ cycle.
4. Update any timers.
5. Draw graphics to the screen.
6. Rinse & Repeat from step 3.

So how do we turn this into actual code? This is where the tricky and time consuming part comes in, and it's not even the programming part.

## CHIP-8 References

* [Cowgod's CHIP-8 Reference](http://devernay.free.fr/hacks/chip8/C8TECH10.HTM) - In-depth CHIP-8 documentation including instructions.
* [CHIP-8 Documentation GitHub](https://github.com/mattmikolay/chip-8/wiki/CHIP%E2%80%908-Technical-Reference) - Essentially an updated Cowgod CHIP-8 Reference with better readability.
* [Chipper Source Code](https://github.com/connerturmon/chipper) - And of course, the source code for this wiki/emulator.

Using these resources you should be able to gather enough information about the CHIP-8 system to understand it inside and out, which is when you are finally ready to start implementing the components through software.

**Next Section:** [Beginning Programming](https://github.com/connerturmon/chipper/wiki/Beginning-Programming)