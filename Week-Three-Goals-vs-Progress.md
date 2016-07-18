# ## ### # ## **Goals for the Week:**
* Continue testing picture output resolution for camera
* Take pictures with existing Hyperspectral camera system 
* Begin coding a program to process raw images into 3D data cubes for viewing
* Continue to update GitHub Wiki with information from research 


## Actual Progress & Tasks Completed:
* **Took pictures**
Once all of the pieces were printed we were able to take pictures with it, but we had to print new pieces because the ones from last week started to break and fall apart. With these new pieces we had to paint the aperture with black pain in order for the picture to come out clearly because while the pieces are still gray extra light comes through and makes the pictures have poor quality, but when they are painted black the extra light can no longer come through.

* **Programmed Raspberry-pi**
We decided to program a raspberry-pi camera so the entire system could be combined and attach to the final case. The camera also gave us the opportunity to keep everything steady while we took pictures. Since the camera is so small we were able to connect it to the rail then connect the rail to a tripod so we were able to move the tripod around to the object that we wanted to take a picture of and so we don't have to move the rail whenever we moved a piece. 

* **Analyze pictures**
At first we tried to find a program that is able to break down the different wave lengths in the pictures that we took, but we found a option in Photoshop that allowed us to break up the different colors in the pictures. 

<p align="center">![](http://i68.tinypic.com/33c3uro.png)

Open the image in Photoshop. We are using Adobe Photoshop CC 2014. 
 
<p align="center">![](http://i63.tinypic.com/2qmqn9s.png)

Once the photo is opened in Photoshop we dragged guide lines onto the edges of the center box and set the measurement scale to pixels.
 
<p align="center">![](http://i68.tinypic.com/2zeczlt.png)

Measure the bottom of the box and divide it by two to find the center of the box. The measurement of the bottom of the box varies. The measurement of the line is at the top next to L1.
 
<p align="center">![](http://i68.tinypic.com/25t8apl.png)

Once the center is found we put a guide line marking the center and from this mark we use it as a common point in all of the pictures to measure the starting point of the blue wavelength and the starting point of the red wavelength. We are only measuring these two because the blue wavelength is the starting color of the spectrum and red is the ending color of the spectrum.

<p align="center">![](http://i64.tinypic.com/20jdoo.jpg)

To get to the exposure tool in Photoshop we went to Image then to adjustments. Once the adjustments tab is opened we go to exposure to open up the exposure menu.

<p align="center">![](http://i63.tinypic.com/10zxpo6.png)

Once the exposure menu is opened we put in 2.5 in exposure to brighten up the image and allowing us to see the pixels clearly. Then we put in -.5 in offset to make the background darker so we can see the pixels clearly.
 
<p align="center">![](http://i66.tinypic.com/ffcrpu.png)

This is how the image looks once we add the values. As you can see the different color wavelengths are easier to see and easier to pick them out. 
 
<p align="center">![](http://i65.tinypic.com/rh3mkg.png)

On the right hand side of the screen there are three tabs that are labeled Layers, Channels, and Paths. Click on the channels tab and it will show four colors RGB (Red, Green, and Blue). In this image I took off the red and green color so that only the blue wavelength (400-450 nm) is showing.

<p align="center">![](http://i68.tinypic.com/2hi6ow5.png)

In this image I took off the green and blue colors so that only the red wavelength (650-700 nm) is showing.
 
<p align="center">![](http://i67.tinypic.com/260wpok.png)

In this image it shows both the red and blue wavelengths 

<p align="center">![](http://i67.tinypic.com/w6trms.png)

Once we put the exposure on and we took out the green wavelength from the picture we put down guide lines on where the blue wavelength started and where the red wavelength started and as well and where the entire spectrum ended. Since the blue wavelength started by the edge of the center box we used the same guide line that marked the end of the box. To measure where the blue wavelength started we started the ruler tool at the center of the middle box and we ended it at the guide line that was where the blue wavelength started.
 
<p align="center">![](http://i68.tinypic.com/24gj9ft.png)

To measure where the red wavelength started we started the ruler tool at the center of the middle box and we ended it at the guide line that was where the red wavelength started.
 
<p align="center">![](http://i63.tinypic.com/2ltk0n9.png)

To measure the entire spectrum start the ruler tool where the blue wavelength starts and end it where the red wavelength ends.


* **Started on the lit reviews for the Siemens competition.**