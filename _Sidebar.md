Welcome to my project,

I have been trying to develop open-source ambisonic microphones for a while now. I have created CAD models that fit easy-to-use Adafruit parts and I am working on some custom PCBs. I am relying on MCH Streamer Kit and favoring digital MEMS (PDM, TDM, I2S). The repo also has code if you are interested in working in this field. If you want to make an array for personal use the process is fairly straightforward, and the instructions are in the other pages in this wiki. 

The basic process is:
- Get the CAD models, microphones, and wire.
- Use a perf board to hook up the microphones to the MCH board using the instructions specific to each design. 
- Mount all the parts using screws and load up the firmware. 
- Download the template for the corresponding design. 

That's it. 

If the filters we measured and encoding matrices are not loading automatically, these can be downloaded from the repo separately. 

---

The code uses measurements acquired using the ScanIR software from NYU and an Arduino stepper system. It calculates decoding matrices for the various arrays and generates calibration filters for these using the Diffuse-Field Response. Each measurement is a 1024-length vector of complex values, multiplied by the number of steps (200), times the number of sensors (up to 16). MEMS are favored in this project for their part-to-part consistency +/-1 dB. 

--- 

Future directions:
* I want to continue developing these microphones but my background is not in EE or CSE so I would love support. 
* Working on smaller arrays with TDM MEMS mics.
* Also figuring out how I can use these together with FOS 360-degree camera systems. 


