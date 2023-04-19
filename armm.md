ARMM = automatic rotating mic mount

The current measurement system consists of an Arduino Uno with a [shield](https://www.adafruit.com/product/1438) which allows controlling the system with MATLAB. The code has not yet been ported to Octave and the version of the code being used is not ScanIR V2, we will share our version of the app. In order to connect the microphone boom to the stepper Yigal Kamel made a custom metal part which we are replacing with a 3D printed part (CAD model to come). We need a few microphone booms in order to position the microphone correctly. 

In total, we use three, which allows us to get basically any angle we want. Unfortunately, we don't have an automated robotic system, so we have to adjust the pose of the system manually, but once the array is positioned the code can capture 360 degrees of measurements. In order to hold the stepper motor we use a clamp-on vise. It is important to use the correct power supply for the stepper. Our stepper motor is a NEMA 23 which draws 3 amps, if the current supplied is unsuitable the Arduino will consistently get disconnected. 

The code allows us 30 seconds before it begins to measure the system so we can exit the room. We use 10-second-long ESSs. Each set of measurements takes one hour. Depending on the array you either want a spring microphone clip or a shock mount. For some designs you don't need either as they screw in directly to booms. We set the array 2m away from the source. The input in our version of ScanIR is the system default. The new version of ScanIR has not been tested yet. 

Tips:
- Use a gyro app on your phone to set the system for 45-degree measurements.
- Make sure your USB cables are long enough to do all 360 degrees.  
- Make sure there are no obvious reflection surfaces that might affect your measurements, if so try to cover them. 
