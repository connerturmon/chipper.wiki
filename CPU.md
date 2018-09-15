# CHIP-8 CPU

The first thing we are going to do is set up a **struct** that includes all of the CPU components of our CHIP-8:

```C
typedef struct CHIP8
{
    /* CHIP-8 Registers */
    Uint8  V[0xF]; /* General Purpose Registers */
    Uint8  ST;              /* Sound Timer */
    Uint8  DT;              /* Delay Timer */
    Uint8  SP;              /* Stack Pointer */
    Uint16 PC;              /* Program Counter */
    Uint16 I;               /* Holds Addresses */

    /* Current opcode */
    Uint16 opcode;

    /* CHIP8 Memory */
    Uint16 stack[16];
    Uint8  memory[4096];
    Uint32 graphics[64 * 32];
} CHIP8;
```
<sup>Note: It is highly recommended to make constants/macros for the array sizes (memory, stack, etc.). I did not do that here for the sake of readability.</sup>

If you are new to C, the `typedef struct` just allows us to declare variables of type `CHIP8` without having to prefix it with `struct`. The `CHIP8` at the very end of the struct following the semi-colon is necessary if we are using this `typedef` trick.

Let's go over this structure definition step by step so that you can understand each component.

### CPU Registers

```C
/* CHIP-8 Registers */
    Uint8  V[0xF];          /* General Purpose Registers */
    Uint8  ST;              /* Sound Timer */
    Uint8  DT;              /* Delay Timer */
    Uint8  SP;              /* Stack Pointer */
    Uint16 PC;              /* Program Counter */
    Uint16 I;               /* Holds Addresses */
```
<sup>Note: Those of you new to C may be unfamiliar with `Uint8`, `Uint16`, etc. These types simply mean Unsigned Integer of 8 bits, 16 bits, etc. These types are typedefs of the uint8_t, uint16_t, etc. types found in the `<stdint.h>` header.</sup>

These are our CHIP-8 CPU registers. This includes the 16 general purpose 8-bit registers *V0-VF* implemented through our 8-bit, or 1 Byte (`Uint8`), array titled `V`. It has a size of `0xF` because that is the hexadecimal representation of 16.

The CHIP8 structure also includes all of the other registers:
* `ST` : *Sound Timer* - Counts down at a rate of 60Hz (we'll get into timings later) and at 0, beeps.
* `DT` : *Delay Timer* - Counts down at a rate of 60Hz and at 0, stops delay.
* `SP` : *Stack Pointer* - Points to the top of the stack.
* `PC` : *Program Counter* - Points to current operation to be executed.
* `I`  : Register used to hold an address.

### Memory
```C
    /* Current opcode */
    Uint16 opcode;
```
Because our opcode is 2 Bytes long, we need a 16 bit Unsigned Integer type to hold it. This is the variable in which our opcode we fetch later will be stored.

```C
    /* CHIP8 Memory */
    Uint16 stack[16];
    Uint8  memory[4096];
    Uint32 graphics[64 * 32];
```
These are the necessary memory arrays we will need for subroutines, RAM, and graphics respectively. Our `stack` can hold 16 addresses for subroutines (addresses are 16 bits long), our `memory` has 4096 Bytes (4KB RAM), and our `graphics` holds all of the pixels for our drawing (*screen width* * *screen height*).

Now that we've got our main CPU structure set up, we can move on to preparing our graphics.

**Next Section:** [Preparing Graphics](https://github.com/connerturmon/chipper/wiki/Preparing-Graphics)