# MCH 3OA 3D PDM 16CH Array

## Description

This is the documentation for the large 3D array built using PDM microphones from Adafruit and the MCH Streamer from MiniDSP. This array was intended to be used together with a camera system but it also works for audio only. This build includes custom 3D models and filters from a measured system which can be applied to the microphone raw signals and the spherical harmonics. Alternatively one can simply download the JSON file for the microphone encoder which relies on the IEM MatrixMultiplier plug-in.

In contrast to the 8ch cylindrical array this design has PDM microphones and 8 addition sensors pointed upwards to capture height information. Its design is loosely inspired by the new Atmos formats which feature height speakers directly above the listener. In this design the top 8 capsules are split into small modular parts so that a failed print job will be easy to re-do.

<p align="center">
  <img width="60%" height="60%" src="img/16ch.png">
</p>

## Costs
* MCH board $120
* 16 MEMS microphone $80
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
* PDM mics Adafruit (x16)
* MCH Streamer
* M2 Self-tap Screws 5mm long
* M2 Hex Screw 8mm long

## Instructions  
1. Acquire the CAD models printed from online service of DIY at your MakerSpace.
2. Prepare the perf board by creating four lines for G, V, and CLK (1 Clock). Use the core of the 30AWG solid wire to create common lines.
3. Solder the stranded 30AWG wire to the Adafruit boards, make sure the cables are facing away from the sound hole. Note this MEMS is top port, not bottom port. Alternate between LR for the SEL pin (e.g., L, R, L, etc. > Low, High, Low, etc.).
4. Connect the various MEMS sensors to the perfboard. Channels 1/2 share one line, channels 3/4 share another etc. Pin 3 = CH1-2, Pin 4 = CH3-4, etc.
5. The MCH board has two clocks which are identical for the PDM protocol, only one is needed.
6. In order for the board to work load the firmware from the MiniDSP site corresponding to the PDM protocol.
7. Glue the mic holder to the bottom part of the 3D model.
8. Screw each MEMS mic to the enclosure, making sure to label each cable. Our channel 1 will be front left (22.5 degrees to the left, 20 degrees elevation), channel 2 front right (22.5 degrees to the right, 20 degrees elevation). Channel 9 is 22.5 degrees left, 0 degrees elevation. Etc.
9. Screw the perf board to the top side of the enclosure and the board to the side part with the aperture for the USB cable.

Now the array is ready to go for 16 channel recording/playback but for ambisonics we need to encode the array signals. Download the corresponding JSON file and use the IEM MatrixMultiplier VST to encode. There should be 16 channels in the track since we are working in 3OA. This microphone can capture height information.

We have measured the array and created filter for A-format and B-format calibration. The filters can be download from this repository and work in conjunction with Kronlachner's Convolution plug-in (e.g., mcfx). These apply EQ unto the raw signals and the SH. The B-format equalization in particular significantly improves the quality of the reproduction.

Since this array has vertical and horizontal harmonics it was measured using 3 poses: yaw = 0, 90, and 45 degrees.

## Links

* https://learn.adafruit.com/adafruit-pdm-microphone-breakout/pinouts
* https://www.minidsp.com/products/usb-audio-interface/mchstreamer-lite
* https://www.shapeways.com/
* http://www.matthiaskronlachner.com/?p=1910
* https://plugins.iem.at/
* https://en.wikipedia.org/wiki/Pulse-density_modulation
* https://www.reaper.fm/
* https://www.dolby.com/about/support/guide/speaker-setup-guides/

## Images
A plot of the N harmonic (ACN15) of the array at 2k, 3k and 4k, showing the validity of the design.

<p align="center">
  <img width="60%" height="60%" src="img/16ch-mch-ada-n.jpg">
</p>

## Audio Example (Binaural)
Using our custom AF and BF filters and custom encoding matrix. 

https://user-images.githubusercontent.com/11324880/231230305-bab3e061-4589-45a2-81ca-c38699b7d7c7.mov

## TODO
* Perhaps the Aalto plug-in for convolution would be better, more stable, more support.
* Since this MEMS is top port the CAD model should be edited to fit the capsule inside the enclosure.
