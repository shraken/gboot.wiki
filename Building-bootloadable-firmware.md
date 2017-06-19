Example projects targeting various EFM8 families with gboot bootloader support for Keil, sdcc, and Simplicity Studio is provided [here.](https://github.com/shraken/efm8_examples)

1. Keil
2. sdcc
3. Simplicity Studio

## Keil

1. In the project viewer, right click the project target and select Options for Target.
2. Click the C51 tab and set the Interrupt vectors at address option to `0x0400`.![Keil C51 tab options](http://i.imgur.com/LdEXVca.png)
3. Click the BL51 Locate tab and set the Code segment to `0x0400`.![Keil BL51 Locate tab options](http://i.imgur.com/LdEXVca.png)
4. Open the startup .A51 assembly file and modify the `CSEG AT 0h` to `CSEG AT 0400h`
![Keil A51 startup modification](http://i.imgur.com/84ErMeX.png)
5. Convert the Intel Hex firmware image to a binary file to remove the 0x400 code offset.
`srec_cat -Disable_Sequence_Warnings <input.hex> -Intel -offset -0x0400 -Output <output.bin> -Binary`

## sdcc

## Simplicity Studio