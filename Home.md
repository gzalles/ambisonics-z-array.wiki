# Welcome to the MEMS Z Array wiki!

## About
This is a repository containing the documentation, code, CAD models, PCBs and other configuration files for the z-array family of ambisonic microphones. The repo contains Octave GNU code which one can use to calibrate ambisonic microphones, various CAD models for multiple microphone prototypes, filters corresponding to previously measured systems and instructions on how to build your own arrays. The goal of this project is to democratize ambisonic recording by creating an open-source design using MEMS capsules, which can easily be reproduced at a relatively low price point.

## Why

Ambisonic hardware is extremely expensive and hard to come by. MEMS capsules are cool because they have great part-to-part consistency making individual array calibration less necessary. Over the years MEMS capsule's SNR and frequency response have improved drastically. With a little bit of processing before encoding we can get a decent ambisonic recording that's made from parts costing around $200.

The size of these capsules also make it possible to theoretically achieve distortion free pressure gradients well above 20kHz because of their diminutive form factor. Their low-end frequency response is reliable above 75Hz. These capsules also suffer from resonances above 10kHz but these can be mitigated with an FIR filter. The SNR of one ICS-40720 (for example) is 70dB. Newer designs, like the ICS-40730 have 74dB SNR.

The response of these MEMS mics is generally omni, but the enclosure induces a direction response, making them suitable for ambisonic recording.

## What

1. CAD models (to make enclosures)
2. Gerber files (to make PCBs)
3. Matlab/Octave GNU functions (processing and plotting)
4. Instructions/suggestions (to build and measure)

## Before you move forward

These designs are centered around the MiniDSP MCH Streamer which costs ~$100. Besides this you will need to have access to a 3D printer (or online service) and have soldering supplies. Recording and processing higher order ambisonics also requires a fairly powerful computer. We are using the Reaper DAW for most of our recording and playback. The other components needed for each build depend on the number of capsules. The miniDSP boards are compatible with Linux, MacOS and Windows. Reaper is also compatible with all three Operating Systems.

## Materials

1. [30 gauge AWG wire](https://www.ebay.com/itm/202691806753?epid=5032149581&hash=item2f315f8621%3Ag%3AmHEAAOSwuTdc7N9n&amdata=enc%3AAQAHAAAA4L8P%2BJDFMb85GyIO6a2aknRnWeBSf5qh6SgMafuil9utoRaFqBOYFJGRmhzATN0FYTLd6RyNcKVO3ywrO9ohbsWSilfaeURuIcJcG2KfW4ImX%2F%2Bq7hF1%2BdV%2BVHC%2FDbF9a76lyD63sePKJga5lXD76FPESskAd3VOw9BLYHs0Mqub87Y7BFifrgobVRy3FneqgWpRrpXZXVVoX0M8f5k7T0q%2Ffm5ugSCGQWx23OP1nu%2FpKQ8xPkjbb8xTCTlnd8yNoo0xYgIkAgBrQjPTur6n%2FRv%2BQ5KR1TCmmN23XeWJoExO%7Ctkp%3ABFBM0rvRw-th&LH_BIN=1)
  * Used to connect multiple PCBs with mounted MEMS to perf board.
  * Having a color scheme helps a lot.
2. [Perf board](https://www.ebay.com/itm/155168559244?hash=item2420c4508c%3Ag%3A6JcAAOSw7WJjJyFC&amdata=enc%3AAQAHAAAAwGKulF2WQMXYhb8hrC5AD%2BQ9T0XaKZK7hFF9BdQcXP3kdobcgre3V1mCZ3Q0svgXae%2Ba1YW%2F%2FI2HceQOfvhFSlLfcLvn60v4MIHe3gZ%2FZ7IfG4MDP9yo2G%2FVa0ryZfo1fjZrVYUy%2B%2FvBeV1tBXtVKM2eMF1Y3y%2FXkdn6XNTAqd%2FfCfoSNT6EkQODEmSabrABlYpjc8g8wvzTsIiPoiZ3jyMqd87qW3P9uKM0ez9nOEveptFC0IHsymDJ7C3YaNUm9w%3D%3D%7Ctkp%3ABk9SR7C9_8PrYQ&LH_BIN=1)
  * Used to connect MEMS boards to the MCH board.
  * Used solid core 30AWG wire to create common grund, voltage, and clock lines.
  * Depending on the array type the data signals will have 2 channels per pin, or 8.
  * Depending on the array type we will have one or more clocks.
3. [M2 8mm Hex Screw](https://www.ebay.com/itm/183384950118?hash=item2ab2984566:g:9hsAAOSwTphd55bV&amdata=enc%3AAQAHAAAA4MA1kUcmew3E7fJlow3tnJyc5z9qs639XYrd1ObjFhFMWczWO4qr3CCDG0CZcqkoG8xGSQOJKn4f7b1MURFzJ85Q77QBgvSNddMVFGX5um64qTZzei3YhHVCIts3APNc5E6u0FTkLSCHKtlyKw7CXOAEzisWlU6HZwcTe0RhDohD6n%2Fzk%2Bkv0JrT0M01HgqIsllGu4c%2BBtMgqFv8HkN6Otwmm%2FMF7ejS6ePcwMtg89GQfCayRWsIqBoHCjznwnHsrc5dajX6vGmqz7GzA9e5T2Dcrv97P6myC6s4P%2B5qdVDx%7Ctkp%3ABFBMutKpxOth)
  * To screw the board to the CAD models.
4. [M2 Self Tap Screws](https://www.ebay.com/itm/185476637916?hash=item2b2f44e4dc:g:cckAAOSwLS5bM7S~&amdata=enc%3AAQAHAAAA4Lf3AtmNBDl8r9raeStBiBwMTw2WgIqqvXJ5YiYkRu5I9J4WlT4OrVbydumqYmUEWXKxjJ7%2FtqPYdBh9PRSGGHNz2wmI9WMsGBHJ60eft8vUhKhpimEkMFGrcnNdLn2lLJFpSJjAi%2B2lHEZ1PTsYXFyKzFVNPrrhSCnajqNX9boPZYd%2FisMlZ0RBs%2FpsR%2FTjvh7ZVbNUKdyMWwhUAkp%2FzpGXim6yOTLkVKORkTnvPg6yBlKlHlQLKAjmHavWLfAciWeUV1Y76dyEfBVeMjh7bthv0q0uBj54lI42vhr0Gv%2FK%7Ctkp%3ABFBM7KG9xOth)
  * I use 3mm length and 5mm length for different arrays. These are used to screw the MEMS PCBs to the CAD models.
5. [UMIK](https://www.minidsp.com/products/acoustic-measurement/umik-1)
  * We can use a calibrated microphone and REW to measure the effects of the speaker on our measurement system.
6. [NEMA23](https://openbuildspartstore.com/nema-23-stepper-motor/) the stepper motor we are using for our measurement system.
  * Also relies on Arduino UNO and the Adafruit Motor Shield
  * [Link to shield](https://learn.adafruit.com/adafruit-motor-shield-v2-for-arduino)

## Links
* [Shapeways](https://www.shapeways.com/) for 3D printing.
* [Prusa](https://www.prusa3d.com/category/original-prusa-mini/) buy your own 3D printer.
* [Reaper](https://www.reaper.fm/) best DAW for ambisonics.
* [IEM Plug-in Suite](https://plugins.iem.at/) best ambisonic plug-ins for artists.
* [OSH Park](https://oshpark.com/) favorite PCB manufacturer in USA. They also make stencils. For the MEMS PCBs we usually get the 0.8mm thickness.
* [Sparta Plug-ins](http://research.spa.aalto.fi/projects/sparta_vsts/plugins.html) bests VSTs for advanced users.
* [Ambix Plug-ins](http://www.matthiaskronlachner.com/?p=2015) a good (albeit old) VST toolkit. Slightly outdated, might not work on M2 chips.
* [Adafruit](https://www.adafruit.com/) easy to use parts for beginner-level builders. Use Digikey for other specific components.
* [HOAST](https://hoast.iem.at/) a JS library for sharing ambisonic audio/video online (open-source).

<!--
2. [Four pin housing/connectors](https://www.amazon.com/OCR-Connector-Housing-Assortment-640Pcs-Set/dp/B071JLCFT6/ref=sr_1_1_sspa?keywords=housing+connectors&qid=1556571909&s=gateway&sr=8-1-spons&psc=1)
  * Used to connect each microphone to BoB. This way only one BoB is needed for all three mics. The mics can be connected and disconnected. If the BoB breaks a new one can easily be made. Make sure the size you buy fits your PCB. We use 2.54mm ones.
3. [Right angle mini XLR connectors](https://www.mouser.com/ProductDetail/Switchcraft/TRAPC3MX?qs=sGAEpiMZZMv0W4pxf2HiV8A0R3F5127qpI46s22ojyQ%3D) {not same I used but should work}
  * Go on the BoB. Send signals to audio interface for recording.
4. [Mini XLR to XLR cables (x4)](https://www.amazon.com/dp/B07GMF5JVY/ref=sspa_dk_detail_0?psc=1&pd_rd_i=B07GMF5JVY&pd_rd_w=LiEZH&pf_rd_p=8a8f3917-7900-4ce8-ad90-adf0d53c0985&pd_rd_wg=OUh9o&pf_rd_r=WG689DARFN3HMFGHV3NJ&pd_rd_r=9c7e717b-6ac3-11e9-b12e-253105b62179) {not the same ones I used but should work}
  * To connect the BoB to the audio interface. This is the expensive bit. XLR connectors would not fit on the protoboard 😢
  * Make sure to label the heck out of everything.
  * In the image you can see the Adafruit BoB for the 3.3V coin cell battery soldered unto the protoboard. The four pin housing units are also soldered and connected to the mini XLR adaptors. In this project we used the ICS-40720 in single-ended mode so no CMR was used. This is ok since the distance is really short. The reason we did this was because we could not see signal out of the second channel, and we don't trust what we can't see. There are a couple extra cables soldered below. [This site](http://www.clarkwire.com/pinoutxlrbalanced.htm) shows the pinout for the XLR protocol. Make sure you use consistent coloring schemes.

    <p align="center">
      <img width="60%" height="60%" src="img/BoB.JPG">
    </p>


5. [3V coin cell BoB from Adafruit + headers.](https://www.adafruit.com/product/1870?gclid=CjwKCAjwwZrmBRA7EiwA4iMzBP3FB21Aru9Q0nQUxxH0qUOuSwB5bc1OHON3UCgyggRGDbX4wH-0ExoCb90QAvD_BwE)
  * Naturally you'll want some batteries as well. You can buy these anywhere, they are fairly ubiquitous. They are called CR2032's.
  * The adafruit BoB was soldered to the protoboard.
  * In the future we want to make our own custom board.
6. [A standard double-sided PCB to mount the coin cell BoB](https://www.amazon.com/Gikfun-Solder-able-Breadboard-Plated-Arduino/dp/B071R3BFNL/ref=sr_1_4?keywords=protoboard&qid=1556572543&s=gateway&sr=8-4)
  * I ended up buying a "proto-board" since I'm a newby. That way you can build your circuit on a breadboard and then just replicate it exactly as is on the PCB.
7. [A four channel audio interface](https://www.sweetwater.com/store/detail/UMC404HD--behringer-u-phoria-umc404hd-usb-audio-interface)
  * I bought a Behringer U-Phoria UMC404HD for $150. The only problem is that the knobs for the gain are analog, if you can get a cheap one with digital gain control that'd be better.
  * Make sure to never turn on phantom power, I am not sure what happens but I don't want to find out.

8. [The PCB files we are using](https://github.com/gzalles/MEMS_FOA_Mic/tree/master/pcb) + [online service to produce them](https://jlcpcb.com/) (these are very small I doubt a DIY mill can do it).
  * Download them from this repo and send them to your service of choice. There are services that do the assembly for you but those can be very expensive. Part of the fun is mounting these but if you can't I might be able to send you some. Ask me to put my product on Tindie so you can buy these. It should only be like $5...
  * We recommend [this service](https://jlcpcb.com/quote), they will send you the boards but you'll still likely want to assemble yourself.
9. [Some MEMS IC40720](https://www.digikey.com/product-detail/en/tdk-invensense/ICS-40720/1428-1120-1-ND/6148222)
  * Download the data-sheet to get the heat profile for the reflow oven.
  * Apply the paste to the PCBs and use tweezers to gently lay the capsules on, don't press down, the heat from the oven should take care of everything.
  * Again, look on youtube for alternate reflow solutions. There are a myriad of videos of inventive people surface mounting without reflow ovens.
10. [Solder paste](https://www.amazon.com/Clean-Lead-Solder-Paste-Grams/dp/B017RTTR14/ref=asc_df_B017RTTR14/?tag=hyprod-20&linkCode=df0&hvadid=312039830589&hvpos=1o1&hvnetw=g&hvrand=7899694229947333250&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9053667&hvtargid=pla-845853512152&psc=1&tag=&ref=&adgrpid=63202739518&hvpone=&hvptwo=&hvadid=312039830589&hvpos=1o1&hvnetw=g&hvrand=7899694229947333250&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9053667&hvtargid=pla-845853512152)
  * Used to surface mount the capsules unto the PCBs.
  * Careful, this can be toxic. Work in a well ventilated area.
11. [A reflow oven or home solution to surface mounting](https://www.manncorp.com/reflow-ovens-bench-top-mc-301.html) {search for one at your university}
  * Note: unfortunately these are very hard to mount since the pads are not exposed during soldering. The best way to do it without a reflow oven is with an electric hot plate (as far as I know, have not tried it yet).
  * Some known solutions include: hot plates, DIY reflow ovens made from convection ovens and heat guns (that last one might be tricky for this).
12. [A soldering station + solder](https://www.amazon.com/Soldering-Electronics-Adjustable-Temperature-Desoldering/dp/B06XFT1TPJ/ref=asc_df_B06XFT1TPJ/?tag=hyprod-20&linkCode=df0&hvadid=312111858656&hvpos=1o1&hvnetw=g&hvrand=4169765281798860709&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9053667&hvtargid=pla-571061621463&psc=1).
  * You will use this to solder every component that needs soldering other than the MEMS capsule and the surface mounted capacitor.
  * It helps to have thin solder since the leads can get quite small and the thinner the solder the easier it will melt. Also recommend getting some "helping hands" to prop stuff up.
13. [A 3D printer](https://formlabs.com/3d-printers/form-2/) or a [3D printing service](https://www.3dhubs.com/).
  * The are a ton of services online so if you don't have access to an SLS printer don't sweat. You might need to wait a few days for them to ship you the models however.
  * The better the 3D printer the easier your life. We have tried many different printers some work better than others. Try finding a Form2 3D printer. If you can't then order online. If it's too expensive a cheaper printer will work but it will take some trial and error.
  * [Here is another one](https://www.shapeways.com/). Shapeways actually has educational discounts if you have a .edu email.
14. [A laser cutter](https://www.epiloglaser.com/) or a [laser cutting service](https://make.ponoko.com/)
  * We will use this to make foam rings that keep the PCBs in place.
  * If you need some ask me to mail you some. I will just ask for shipping.
15. [The foam for the rings](https://www.amazon.com/Bulk-Buy-Foamies-10-Pack-1199-21/dp/B00KDMQB4Y/ref=pd_bxgy_201_img_2/147-7770462-0925407?_encoding=UTF8&pd_rd_i=B00KDMQB4Y&pd_rd_r=331578be-6c41-11e9-93e4-9f5b0bbd650f&pd_rd_w=HrmuL&pd_rd_wg=hguFt&pf_rd_p=a2006322-0bc0-4db9-a08e-d168c18ce6f0&pf_rd_r=DBR6TS2W0TAWFFXTYNB8&psc=1&refRID=DBR6TS2W0TAWFFXTYNB8)
  * I bought some 2mm foam from Amazon. Beware when laser cutting. Fumes can be toxic. I am uncertain about the flammability of this material but I’ve laser cut it before successfully. [to do: laser cutter settings]
16. [Reaper](https://www.reaper.fm/)
  * Best DAW for this kind of work
17. [Free ambisonic decoder](https://facebook360.fb.com/spatial-workstation/) (binaural is best IMO)
  * You can use something else if you prefer. There are plenty of ambisonic tools out there.
  * FB Spatial Workstation comes with a Reaper template. You can either use encoded audio or use Sennheiser's A-to-B encoder.
  * I also have a repo with a naive encoder as a MATLAB GUI.
18. [0.1uF surface mounted capacitors](https://www.digikey.com/product-detail/en/kemet/C0805C104K5RACTU/399-1170-1-ND/411445) {pretty sure these are the ones}
  * I am pretty sure they are diaelectric so it does not matter which direction you mount them in.
-->

## Instructions

The instructions for building each array are found in individual documents (e.g., pages) in this wiki. The general process is:

1. Get the 3D printed parts.
2. Get the MEMS PCBs (you might need to surface mount yourself).
3. Solder necessary wires to MEMS boards and label as you go. We recommend using a color scheme if possible.
4. Prep the perf board which will connect the MCH board to the MEMS capsules.
5. Label the wires from the MCH and solder the wires to the perf board. Solder the MEMS sensors to the perf board as well.
6. Screw all the components to the 3D printed parts (e.g., MEMS, MCH and perf board).
7. Download the JSON microphone encoder preset and use IEM MatrixMultiplier VST in Reaper to encode.
8. Optionally, also download the calibration filters and config files for the mcfx convolution VST by Kronlachner.

<!--
* Use paste to solder MEMS capsule and capacitor in the reflow oven. Use the spec sheet to get the right heat curve, ensuring that no components are damaged. This is by far the hardest part of the process so do it first. It takes patience and perseverance. If you get a stencil it should be easier. I will try to upload a stencil but it should not be hard to get/make one though. Use the gerber files. If you are SMDing indoors try using leadless paste, it will take longer but it will be safer. Make sure you check the heat points of both the paste and components. Some people use a toothpick for the paste application. I think it is a good suggestion.

<p align="center">
  <img width="60%" height="60%" src="img/memsPCB_paste.jpg">
</p>

* Check that the capsules are working by connecting them to a an oscilloscope and voltage generator. If you don't have either of these plug them into the battery and to a soundcard. You don't want to solder cables until you have confirmed your capsules are working. It is a waste of time. I have gotten lucky finding oscilloscopes. You can buy some cheap oscilloscope kits online. Then connect ground to ground and signal to the other probe. We have consistently found a problem with the + signal in our boards so the MEMS is working in single-ended mode.

* Solder wires to the PCBs. We recommend having a consistent color code to make things easier. Also, the sound is going to be coming in from the "sound hole" opposite the capsule, so make sure your cables are pointed away. Whatever colors you have just be consistent and keep track of what color you are using for what purpose. You might prefer to feed the cables through the enclosure first. It is up to you to decide what's easiest. Step four has more details...

  * We used this scheme:
    * Black = GRND
    * Red = V
    * White = +
    * Yellow = -


* (You might have already done this...) After the cables have been soldered you have to feed them through the mic housing and careful fit the PCBs inside. It is important to label which capsule is going into what port. You should use tape and a sharpie for this step. The reason for this is that it will be impossible to trace the cables once inside the housing, and we will need to know which cables correspond to which capsule. Here is the capsule naming scheme that we use. FLU = front left up, BLD = back left down, you can figure the rest out. L/R is from the engineer's perspective and F/B is from the musicians perspective. I hate that it's so but this is "standard".

<p align="center">
  <img width="60%" height="60%" src="img/yigal_mark2_crop.JPG">
</p>

* After that we make a cheap little BoB for the voltage supply. It is our little black box were zero magic is happening (laughs nervously). We made it so we can disconnect any capsule that might not be working and can replace it if need be. Getting the XLR pins is a bit tricky too but they have diagrams for that online (we shared a link before...). We used mini XLRs to make the whole thing a bit neater.

* Connect wires to a breakout board and battery to the circuit.

* Connect audio signal to mini  XLR cables.

* Record ambisonics A-format signals.

For even more information, [check out our research](https://pdfs.semanticscholar.org/2975/2fc2fa93e4b208502d6ea4fc1a83461f4cd9.pdf)!
-->

## Measuring

Currently our measurement system relies on ScanIR by Boren, Roginska, Vanesse and Genovese at NYU. We use an Arduino to communicate between MATLAB and the stepper motor. We are working on providing the details of this measurement system so that other may build it themselves but not all the parts are yet available to the public. Here is the general outline of the measuring process:

1. Find the optimal position and location for measurements (e.g., center of a large room, with no reflections and no noise.)
2. Get the IR of the room and speaker using the UMIK with REW making sure to apply the calibration filter for the mic.
3. Place your array in same location and capture 200 IRs using yaw = 0 (e.g., horizontal harmonics).
4. If your array has vertical information measure using yaw = 90. The center of the array should be on-axis with the rotation center of the stepper.
5. If the array is of third order we will also need yaw = 45 to sample harmonics O and N, these harmonics have nulls at yaw = 0 and yaw = 90.

The system relies on 3 mic booms to position the array in these various configurations and a custom part to attach the boom to the stepper. The custom MATLAB ScanIR version allows us to connect the Arduino to MATLAB and gives us 30 seconds to exit the room before measurements begin. Using 10 second long ESS it takes about an hour to acquire each set of measurements, this includes the wait time for saving files and for the array to stabilize after each step.

Image showing measurement system below.

<p align="center">
  <img width="60%" height="60%" src="img/yaw-90.jpg">
</p>

## Code

Our Octave GNU functions take the ScanIR data and create A-format (AF) and B-format (BF) calibration filters. The code also provides a way to create and export encoding matrices. The AF calibration filters currently are based on the Diffuse Field Response (DFR) of the array (Middlicott 2019) while the BF calibration filters are based on the response of the SH peaks (Lopez-Lezcano 2018). We are experimenting with other methods to see if we can achieve better results (e.g., on-axis for AF and DFR for BF). The resulting filters are applied via the mcfx convolution plug-in by Kronlachner. Associated configuration files are provided. Small .wav files corresponding to these filters are also provided in this repo. Each page also has a binaural audio sample of the microphone array for reference.

TODO: create and share Reaper sessions for each array.

## Resources
http://www.creativefieldrecording.com/2017/03/01/explorers-of-ambisonics-introduction/
https://wiki.xiph.org/Ambisonics
https://cm-gitlab.stanford.edu/ambisonics/SpHEAR/
https://en.wikipedia.org/wiki/List_of_Ambisonic_software
https://github.com/greekgoddj/ambisonic-lib

## 3D Printing

The quality of the 3D printer will be of importance. SLS printers are far better quality but more expensive. FDM printers have gotten much better in the last 5 years and for many of these designs, these are satisfactory. Generally speaking, the smaller the array the better the 3D print required. For high spatial aliasing frequency we want a dense and small array, however, there is a trade-off with the accuracy of SH sampling at lower frequencies. Some of these arrays are intended to be used with camera systems which explains their geometry, size and overall design.

## Other Resources

* EasyEDA: for PCB editing, free and online.
* TinkerCAD: for 3D modeling, free and online.

<!-- ## More images

<p align="center">
  <img width="60%" height="60%" src="img/3mics.JPG">
  <figcaption>

  The three mics used for our experiment. Weirdly enough all three mics were printed with different 3D printers. The SLS printer was by far the best but it set us back $20 😢

  </figcaption>
</p> -->


<!--
<p align="center">
  <img width="60%" height="60%" src="https://upload.wikimedia.org/wikipedia/en/thumb/f/f6/AmbisonicLogo.svg/1200px-AmbisonicLogo.svg.png">
</p> -->
