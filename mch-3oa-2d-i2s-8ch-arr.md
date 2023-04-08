# MCH 3OA 2D I2S 8CH Array

## Description

This is the documentation for the large cylindrical 2D array built using I2S microphones from Adafruit and the MCH Streamer from MiniDSP. This array was intended to be used together with a camera system but it also works for audio only. This build includes custom 3D models and filters from a measured system which can be applied to the microphone raw signals and the spherical harmonics. Alternatively one can simply download the JSON file for the microphone encoder which relies on the IEM MatrixMultiplier plug-in.

<p align="center">
  <img width="60%" height="60%" src="img/8ch.png">
</p>

## Costs
* MCH board $120
* 8 MEMS microphone $40
* Misc. materials $40

## Tools  
* Soldering iron
* Super glue
* Screw Drivers (HEX M2, Phillips M2)
* Masking tape (for labeling)
* Sharpie
* Solder

## Materials
* Perf board 4x6cm
* Solid Core 30AWG wire
* Stranded 30AWG wire
* I2S mics Adafruit (x8)
* MCH Streamer
* M2 Self-tap Screws 3mm long
* M2 Hex Screw 8mm long

## Instructions  
1. Acquire the CAD models printed from online service or DIY at your MakerSpace.
2. Prepare the perf board by creating four lines for G, V, and CLKs (2 Clocks). Use the core of the 30AWG solid wire to create common lines.
3. Solder the stranded 30AWG wire to the Adafruit boards, make sure the cables are facing away from the sound hole. Alternate between LR for the SEL pin (e.g., L, R, L, etc. > Low, High, Low, etc.).
4. Connect the various MEMS sensors to the perfboard. Channels 1/2 share one line, channels 3/4 share another etc. Pin 2 = CH1-2, Pin 4 = CH3-4, etc.
5. The Master clock is not being used in this design, tie the BCLK and LRCLK to the respective pins.
6. In order for the board to work load the firmware from the MiniDSP site corresponding to the I2S protocol.
7. Glue the mic holder to the bottom part of the 3D model.
8. Screw each MEMS mic to the enclosure, making sure to label each cable. Our channel 1 will be front left (22.5 degrees to the left), channel 2 front right (22.5 degrees to the right).
9. Screw the perf board to the top side of the enclosure and the board to the side part with the aperture for the USB cable.

Now the array is ready to go for octophonic recording/playback but for ambisonics we need to encode the array signals. Download the corresponding JSON file and use the IEM MatrixMultiplier VST to encode. There should be 16 channels in the track since we are working in 3OA. Only horizontal harmonics will be conserved (7 our of 16).

We have measured the array and created filter for A-format and B-format calibration. The filters can be download from this repository and work in conjunction with Kronlachner's Convolution plug-in (e.g., mcfx). These apply EQ unto the raw signals and the SH. The B-format equalization in particular significantly improves the quality of the reproduction.

## Links

* https://learn.adafruit.com/adafruit-i2s-mems-microphone-breakout/pinouts
* https://www.minidsp.com/products/usb-audio-interface/mchstreamer-lite
* https://www.shapeways.com/
* http://www.matthiaskronlachner.com/?p=1910
* https://plugins.iem.at/
* https://en.wikipedia.org/wiki/I%C2%B2S
* https://www.reaper.fm/

## Images
A plot of the P harmonic (ACN16) of the array at 2k, 3k and 4k, showing the validity of the design.

<p align="center">
  <img width="60%" height="60%" src="img/8ch-mch-ada-p.jpg">
</p>

## Audio Example (Binaural)
Using our custom AF and BF filters and custom encoding matrix. 

https://user-images.githubusercontent.com/11324880/230728978-b8405a04-c737-47d7-8649-04944d71cdfe.mov

## TODO
* Perhaps the Aalto plug-in for convolution would be better, more stable, more support.

## Contact
Gabriel Zalles Ballivian - gzalles at ucsd dot edu
