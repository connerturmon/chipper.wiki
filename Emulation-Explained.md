# Emulation vs. Simulation

What exactly is emulation and how is it different than a simulation?

A **simulation** is for all intents and purposes a recreation or interpretation of something that exists. For example, you could create a Pacman clone by writing your own functions that mimic the gameplay of Pacman, and even go as far as to use its assets, but this would simply be a simulation since it does not use the original game's Read Only Memory (or ROM).

An **emulation**, on the other hand, is when you recreate the hardware of the system through software so that it can interpret the data from a ROM file and execute the original game.

## How Do You Emulate?

In order to emulate a system you must understand the technical aspects of it, so that you can write code that reflects the way it operates. This includes writing software to emulate these components:
* Central Processing Unit (CPU) / Registers
* Timing
* Graphics Processing Unit (GPU)
* Audio Processing Unit (APU)
* Memory Management Unit (MMU)
* and more depending on the system.

In this guide I will cover how to do this for the CHIP-8 so that you can create your own, and hopefully any other kind of emulator.

**Next Section:** [Overview](https://github.com/connerturmon/chipper/wiki/Overview)