# Overview

Ritchey–Chrétien (RC) telescopes are excellent tools for astrophotography. After all, Hubble Space telescope, the Keck telescopes, and the ESO Very Large Telescope are all using this optical design ([the link](https://en.wikipedia.org/wiki/Ritchey%E2%80%93Chr%C3%A9tien_telescope)).  With a right flattener ([this inexpensive flattener](https://www.firstlightoptics.com/stellamira-telescopes/stellamira-2-adjustable-field-flattener-with-m48-adapter.html) works very well with my RC8 scope), they can provide a large field of view with almost no aberrations (chromatic, spherical, coma, or astigmatism). But they also have a reputation for being hard to tune (collimate). 

The big part of it is due to the fact that people use wrong tools or methods for collimating these telescopes. This is in part because most of existing collimation tools or methods assume some form of geometric/mechanical perfection in these telescopes. Things like: assuming that the optical center coincides with the geometric center for the primary and secondary mirrors; assuming that the mirrors are located exactly at the center of the telescope tube; etc. These assumptions are not exactly true even for very expensive, research grade telescopes. And they are very much untrue for cheapest RC telescopes such as GSO and iOptron.

I strongly believe that the only proper methods of collimating RC telescopes are the ones using real stars (unless you have an access to an interferometric optical bench at a factory), and specifically methods which do not assume any geometric/mechanical perfection, and rely solely on the optical properties of the scope. The well known example of this is so called DSI method, [described in detail](https://www.google.com/url?sa=t&source=web&rct=j&opi=89978449&url=http://www.deepskyinstruments.com/truerc/docs/DSI_Collimation_Procedure_Ver_1.0.pdf) by Rich Simons from Deep Sky Instruments in 2011.

The DSI method does work, and will result in a proper optical collimation of an RC scope, but it can be rather tricky or even frustrating, as you are dealing with out-of-focus images of real stars constantly deformed by the air turbulence (the seeing). I always wanted to come up with some form of automation when using this method, to make it much easier and more straightforward. 

And that's what you have here. With me providing the detailed algorithm and Claude.ai doing the low level programming in Python, the outcome is the Python script which partially automates collimation of both primary and secondary mirrors of RC telescopes, using out-of-focus images of real stars.

I made an important change to the DSI method. Specifically, I found it to be more convenient to work with an inside focusing point (focuser is moved closer to the telescope, relative to the perfect focus position), versus the DSI's outside focusing point choice.

I did this primarily because this makes the secondary mirror collimation more straightforward, especially when using a large sensor camera. Look at this image made with my full-frame DSLR with my iOptron RC8 telescope, using the inside focus position:

<img width="1000" alt="secondary_mirror" src="https://github.com/user-attachments/assets/add2e309-c860-429d-985f-4acbde32b2c9" />

In this particular case, the secondary mirror's optical axis (the orange dot) is not coinciding with the image center (the blue dot), so some collimation is needed (the secondary mirror screws need to be adjusted until the orange dot coincides with the blue dot). And one can easily see the important pattern here: stars near the optical axis are round, and become increasingly more elongated as you are moving away from the optical axis. Importantly, they are stretched in the way that they appear to be spinning around the optical axis. Also, if you look closer, stretched stars near the edges of the frame are asymmetric, with the brighter side always facing the optical axis point. These are the properties which my collimation script is using to detect the current location of the optical axis.

In terms of the primary mirror collimation, my script implements the original DSI approach, with the only correction being the image is taken from the inside focusing point (so the star is distorted in the opposite direction).

Here is an example of a relatively bright out-of-focus star placed at the center of the image, using the inside focusing point, for a poorly collimated primary mirror:

<img width="750" height="750" alt="image" src="https://github.com/user-attachments/assets/7d9b3df3-ca87-4d20-b631-5c6e70d206be" />

The most informative part here is the fact that one side of the star image is significantly brighter than the opposite side. The direction of the asymmetry (the cyan arrow) can be used to figure out which primary mirror screws to adjust. The strength of the effect tells you how significant the adjustment should be.

With a well collimated primary mirror you should see a picture like this:

<img width="750" height="750" alt="image" src="https://github.com/user-attachments/assets/c543264d-52b2-47c3-9cdf-c622de4efaba" />

What you can also see here is how much the star image is distorted by the seeing. If no assistance scripts are used, figuring out which way to adjust the screws can be rather tricky and slow (lots of trial and error), especially as one is converging to a good collimation.

A significant advantage of my script that it is much more accurate than eyeballing the star shape, as it computes averaged quantities using all the pixels from the star image. This minimizes the trial and error frustration, and allows you to move toward a perfect collimation with just a few steps (typically ~4 steps in my experience).

The script works with FITS files, and with all raw image files supported by rawpy Python library. If the image contains the information on the image bias, it will be used during the processing. Otherwise you will have to set it manually using the --bias command line argument (see the section *Customizing the script* below).

The script works well even if parts of your image have server vignetting.


# Installation

I have been testing this script under Windows (both native, and under WSL), and under Linux. This should also work under MacOS, but the installation instructions may be slightly different.

**Make sure Python is installed on your computer, and both python and the bundled tool pip can be run from a terminal window.** For Windows, one can either use the Python from the Microsoft App store, or use [the official Python installer](https://www.python.org/downloads/). In both cases, the "pip" tool will also be installed.

In a native Windows environment, open the terminal (cmd) and run the following command:

`pip install rawpy numpy scipy scikit-image matplotlib astropy`

If you are using WSL under Windows, in addition run the following commands (the last two commands are optional, they enable GPU acceleration, which can make the code slightly faster):

`sudo apt install python3-tk`

`sudo apt install -y nvidia-container-toolkit`

`pip install cupy-cuda13x`

I believe the same is true for a Mac computer (only the first pip command is needed), but I don't own a Mac. I tested it once on a someone else's Mac, and it worked.

If you are using Windows, and prefer not to run my script by typing commands into the terminal, you can use my script rc_collimate.bat to point the script to the folder where your image acquisition software is storing images, but **you have to customize it** (it will not work as provided.) If you are (like myself) using NINA for taking images, the batch file just needs a slight customization (you need to modify the folder name for the snapshots). The beauty of this script is that you do not need to run the script manually - just double-click on the batch file, and it will start processing the images in the predefined folder.


# RC telescope collimation

Collimation is an iterative process: you do one mirror (primary or secondary) first (in a few steps, until you get almost perfect collimation), then the other mirror, then the first one etc until the process converges. 

It doesn't really matter which mirror to collimate first, but if you suspect it is mainly your primary mirror which needs a collimation (e.g. because you just washed it), then start from the primary mirror. The opposite is true as well - if the secondary mirror is the main suspect, start with it first.

You need:
* A clear night (up to an hour of your time)
* The RC scope on a tracking mount (do no use active guiding)
* An astro camera - the larger the sensor, the easier is the process. If you have a DSLR or more generally an interchangeable lens camera (Canon, Sony etc), use it. In addition to having a large sensor, you can use the Live View feature inside NINA (or other astro imaging software), which makes the process faster and more convenient.
* A laptop to take images and operate your mount.

Use Stellarium software (in advance) to find a suitable star field for collimation. The exact details depend on your telescope/camera combination. For my RC scope with Canon 6D DSLR I found that the central (brighter) star magnitude for your field should be ~6 mag. Pick it in some dense Milky Way field, so there would be hundreds of fainter stars in the field. The brighter star will be used for the primary lens collimation, the rest of the stars - for the secondary mirror collimation.

Read your scope manual, in regards to what is the proper procedure for adjusting the collimation screws, both for the primary and the secondary mirrors. In my telescope, one first has to unscrew the locking (small black) screws, before making any adjustments to the collimation (larger silver) spring-loaded screws of the primary mirror. For my secondary mirror, an adjustment of one screw should be accompanied by an opposite adjustment for the other two screws, to keep the mirror fixed.

## Preliminary steps
* Rotate your camera until one of the three primary mirror screws ("B") is at the bottom of the image, with the other two screws ("C" and "A") being at the top symmetrically on the left and right side, respectively. You don't need to be very precise (5-10 degrees accuracy is all that is needed). This is quite easy with a photo camera, as it is clear which way the sensor is oriented:

<img width="600" alt="primary" src="https://github.com/user-attachments/assets/01cfab21-20c7-4a4b-aa23-3af5dd128d0e" />

* In my telescope (iOptron RC8), in this camera orientation, the secondary mirror screws (when viewed from behind the scope) are oriented as follows: the screw "X" is at the top, and the screws "Z" and "Y" are symmetric at the bottom, on the left and right sides, respectively (when viewed from behind the telescope). If in your scope the secondary mirror screws are oriented differently, you will need to adjust the parameter ANGLE_SECOND near the top of the python script until you get the correct picture (the parameter is in angular degrees, measured clockwise).
* Focus your camera on stars.
* Bring the star you chose to be the brighter star to the center of the frame. Use plate solving if needed. In NINA, turn on the Live View (if you are using a photo camera), enable the Crosshair feature (an icon in the top right corner of the image) inside the Imaging tab, and use your remote telescope controlling software (or a dedicated remote controller gadget) to bring the star exactly to the center of the frame.
* De-focus the scope by moving the camera **closer** to the scope until the bright star's donut becomes **~30 pixels across**. In my setup (RC8 + Canon 6D) I had to move the camera inward by ~1.3mm. If your star donuts are significantly larger, you will get fewer stars, and this will make the secondary mirror collimation less reliable. 
* For the primary mirror collimation, choose the gain/ISO when your central star is not saturated when you take 15 seconds exposures. For my Canon 6D, it was the lowest ISO (100). If it is saturated even at the lowest gain/ISO setting, you may reduce the exposure somewhat (but don't go below 5 seconds), but ideally you better find another central star, a bit fainter, which will not saturate at 15 seconds exposures. The 15 seconds is usually the best exposure as it minimizes the impact of the seeing, while still being short enough that your mount unguided tracking doesn't distort the star shapes. If your tracking is not very good, you may have to use shorter exposures though. Important: during the secondary mirror collimation, you can (and probably should) increase the gain / ISO setting for your camera, to increase the number of stars visible in the image. **It is ok if the central star gets saturated during the secondary mirror collimation.**
* Double-click on the rc_collimate.bat script (if you are using Windows). **Make sure to customize the script to your circumstances first** - see the Installation section above. Alternatively, open a terminal window, and run the command like this

`python collimate_rc.py --cutoff 2 --secondary PATH_TO_THE_IMAGE_FOLDER`

For both primary and secondary mirror plots, the following rule applies: a screw closest to the cyan arrow head should be turned counterclockwise, and a screw closest to the dashed end of the cyan arrow should be turned clockwise:

<img width="385" height="258" alt="screw_diagram" src="https://github.com/user-attachments/assets/99e26213-2007-46fa-850f-3d91b311fb78" />


## Primary mirror collimation
1. Make sure that the out-of-focus brighter star is exactly at the center of the image (use LiveView; correct using the mount's controls if needed).
2. Take an exposure (15 seconds, or another value if 15 seconds doesn't work for you).
3. ~10 seconds later, the window generated by the Python script will pop up. As we are doing the primary mirror collimation, for now ignore the bottom image, and focus on the top image inside the window. It will look like this:

<img width="400" src="https://github.com/user-attachments/assets/3f8248ac-ec0c-4989-af4e-ce2946e8bcc9" />

4. The cyan arrow in the top image points in the direction where the star donut is brightest. The number at the bottom ("distortion") tells you how severe the asymmetry is. If the number is <0.1, your mirror might be already very close to an ideal collimation. The distortions 0.1-0.5 are minor, 0.5-1.0 are moderate, and anything >1.0 suggests a severe mis-collimation.
5. You may want to take another image or two, to see if you are getting a consistent picture (similar values of the distortion, and the arrow is pointing roughly in the same direction.)
6. If the mirror requires collimation, find the screw (A or C) which is closest to either pointy side of the arrow, or the dashed rear side of the arrow.
  - If the pointy side is the closest one to either A or C, adjust the corresponding primary mirror screw **counterclockwise** (CCW). Don't use rotations > 1/8 of the full 360 degrees rotation, unless the collimation is way off (and even then, don't rotate by more than 1/4).
  - If it is the dashed rear end of the arrow which is closest to either A or C, adjust the corresponding primary mirror screw **clockwise** (CW).
  - If either the front or the rear of the arrow is roughly at the same distance from A and C, adjust both A and C by the same amount (use the CCW rotations when dealing with the pointy arrow end, and CW rotations with the dashed end of the arrow).
  - **Never touch the screw "B"**, to prevent the primary mirror "creep".
    - In the picture shown above, one would think that the screw "B" is the one to be rotated, CW (because it is closer to the arrow end than the arrow's head is to A). But we are not touching B, so the correct step is to rotate A CCW. The distortion is moderate, so I'd rotate by 1/8 of the full turn.
7. Go back to step #1.

The above iterative loop should be stopped once you are consistently getting the distortion under 0.1.

## Secondary mirror collimation
1. Make sure that the out-of-focus brighter star is exactly at the center of the image (use LiveView if available; correct using the mount's controls if needed).
2. Take an exposure (15 seconds, or another value if 15 seconds doesn't work for you).
3. ~10 seconds later, the window generated by the Python script will pop up. As we are doing the secondary mirror collimation, for now ignore the top image, and focus on the bottom (larger) image inside the window. It will look like this:

<img width="800" src="https://github.com/user-attachments/assets/51548831-55bd-4376-8b01-88893b5cfea3" />

  - If you are getting too few stars (ideally you want to have >100 faint stars), you may have to use a larger ISO/gain value during the secondary mirror collimation. (Don't worry if this will make the central star saturated - it is actually not used in the secondary mirror collimation computations.) You can also try to make the star donuts smaller (by slightly moving the camera away from the telescope, towards the perfect focus point.)  If you are still getting too few stars (<100), you may have to look for a denser star field, or use a larger sensor camera.
4. The cyan arrow points to the area where the script thinks the current optical axis is located. The orange dashed circle gives you an idea of how large the uncertainty of the optical axis detection is. (Typically, the more stars are detected, the smaller the orange circle becomes.) The number at the bottom ("displacement") tells you how far is the optical axis from the image center, in image height units. The numbers <0.1 typically mean a well collimated secondary mirror (but this will depend on how large your sensor is).
  - Occasionally the optical axis detection algorithm fails, by suggesting that the optical center is way outside the image, where in fact it is not the case. Simply repeat the exposure, may be first increasing the ISO value to get more stars.
5. If the mirror requires collimation, find the screw (X, Y or Z) which is closest to either the pointy side of the arrow, or the dashed rear side of the arrow.
  - If the pointy side is the closest one to a screw, adjust the corresponding secondary mirror screw **CCW** (same rule as for the primary mirror). Don't use rotations > 1/8 of the full 360 degrees rotation, unless the collimation is way off (and even then, don't rotate by more than 1/4).
  - If it is the dashed rear end of the arrow which is closest to one of the three screws, adjust the corresponding secondary mirror screw **CW**.
  - In my telescope, there is no danger of a secondary mirror creep, so all three screws can be adjusted. This may not be the case for your telescope - check your scope's manual.
6. Go back to step #1.

The above iterative loop should be stopped once you are consistently getting the displacement vector values <0.1, and the image center being within the orange circle.


# Examples

This is from my latest collimation session.

I started with the following state (three images in a row, showing how the measurements change from image to image, due to the change in seeing etc):

<img width="600" src="https://github.com/user-attachments/assets/4737b73c-94eb-4949-9760-7fa320c90dc8" />



At the end, I had this well collimated state (again, showing three images in a row):

<img width="600" src="https://github.com/user-attachments/assets/b5494a5d-a058-4aa8-b246-7fd32ae8afdf" />


# Customizing the script
## Command line arguments

To see the full list of the command line arguments, run the script without any arguments. For the detailed description of the arguments, run the script with "-h".

* **--cutoff value**: the lower cutoff for the pixel brightness, to separate the signal (stars) from the noise, in the units of the std of the noise. A good initial value is 2. Increase it to 3-4 if you are getting too many fake stars (noise artifacts). You can decrease it a bit (may be down to 1.5) if you are getting too few stars in your image, but you will be at risk of getting lots of fake stars.
* **--star_edge value**: the relative brightness (in the brightest pixel units for the star) of the contour to draw around each star. The good value is 0.2. When the value is lower, the contours will get larger, but also more round, and more noisy. With the larger value, the contours will be more compact.
* **input**: the last argument. Should either be an image name (optionally with the path), or a folder (directory) name. In the latter case, the script will continuously monitor that folder, and update the plot every time a new image is added to the folder.
* **--secondary**: will plot the secondary mirror plot at the bottom. Normally should always be used.
* **--output OUTPUT**: the name of the output PNG file containing the plot. If not used, the default image name is collimation.png.
* **--no-show**: do not open a pop-up window; only save --output image file
* **--poll-interval POLL_INTERVAL**: poll interval for the watched folder in seconds (1 second by default)
* **--log-file LOG_FILE**: path to the stdout log file (default: alongside --output, or inside the watched folder)
* **--bias BIAS**: the camera bias value. Normally this is derived automatically from the input images (FITS, CR2 etc). Use this argument to override the value from the camera, or if the image file contains no bias information. The BIAS values are in the range 0..65,535. This parameter is very important - if it is incorrect, you may end up getting no stars in the plot (100% of the pixels masked).


# Additional info

* [Discussion on CloudyNights](https://www.cloudynights.com/forums/topic/1005012-rc-collimation-assistance-scripts).
* [DSI collimation procedure (2011)](https://www.google.com/url?sa=t&source=web&rct=j&opi=89978449&url=http://www.deepskyinstruments.com/truerc/docs/DSI_Collimation_Procedure_Ver_1.0.pdf)