# Atom-RAM-Expansion
A 32K RAM board for the Acorn Atom
<br>It uses a 62256 SRAM IC to give 32KiB of RAM.

<picture><img src="/Atom SRAM Expansion V2.png"></picture>

All of the original 2114 System SRAM ICs (not the Video RAM) are removed from the Atom's sockets, as well as decoder ICs 5, 6, 7, 8 and 49.
<br>This expansion board then connects to the required pins of their sockets and performs the address decoding done by all of these ICs.

## PLD
A 22V10 GAL PLD is used to do the address decoding.

Removing LK1 allows the RAM area provided by an original floppy disc controller at $0A00-$0AFF to be skipped so that the FDC will work as intended. The FDC's ROM area at $Exxx is also decoded.

RAM can be enabled for the SRAM range $0000 to $7FFF
<br>The VDG RAM area $8000-$9FFF is not enabled, allowing Dave Hoglet's 8K Video RAM board / noise killer to be used.

## Schematic
The Schematic and PCB were created in KiCAD, the design is provided here too.
