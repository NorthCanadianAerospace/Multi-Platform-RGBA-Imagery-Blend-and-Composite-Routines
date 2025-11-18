# Multi-Platform-RGBA-Imagery-Blend-and-Composite-Routines

Multi-channle RGBA and HSLA colour channel and alpha blending routines in easy-to-read Lazarus and Delphi Object Pascal code.

Every singe Red, Green, Blue and Alpha Channel in an RGBA pixel and in an HSLA pixel (Hue, Saturation, Luminance, Alpha) 
is able to be individually and in concert have their own blend value based upon a second RGBA or HSLA bitmap file. 

You can have an OVERALL IMAGE BLEND which blends the entire bitmap from 0-to-255 for 32-bit colour (8-bits per channel), 
0 to 1023 (10 bits per channel) for 40 bit images, and additional 12, 14 and 16 bits per channel imagery. This lets you 
do advanced image compositing and add half-pixel and full-pixel-value edge-feathering to make those composites TRULY 
seamless and "pretty looking"! 

I actually created the original source code using Object Pascal in the late 1987 but I've updated it to 2025 
with some fancy AMD/Intel 32/64-bit and ARM-32/64-bit assembler code accelerations, in addition to the multi-platform
pure Object Pascal code version. You can change teh compositing amount on EVERY colour channel individually AND add 
the Alpha Channel-specific overall compositing level.

Monday, November 17, 2025 - This file is just to explain what will be uploaded as a placeholder 
to get started on GitHub - The actual Fully-Free and Open Source Under GPL-3 Licence source Code
files are being uploaded ASAP sometime this week.
