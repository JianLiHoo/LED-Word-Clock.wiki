Welcome to the LED-Word-Clock wiki!

![](https://github.com/JianLiHoo/LED-Word-Clock/blob/master/Word%20Clock/Pictures/FirstPic.jpg)

#Introduction

I started the Word Clock project before entering university back in (Month) 2014. I wanted to put to practice some of the electronics and programming skills I had put to rest for a good 2 years in the Army. Through this project I got to learn about laser cutting and vinyl cutting as well from [OneMaker Group](http://onemakergroup.sg/) (woohoo shameless plug!)

The design was heavily inspired by the [Javelin's Word Clock](http://www.instructables.com/id/Javelins-Word-Clock/) which works around the WS2812 LED Strip or more famously known as the NeoPixel LED strip. The WS2812 allows control of the colour and brightness of multiple LEDs (121 leds in my case!) individually with only 1 output pin from the microcontroller. More on the magic later. The Real Time Clock Module keeps track of the time and easy to set up, taking into account the calendar dates and "irregularities" such as leap years. I also challenges myself to built it around an IKEA photo frame I carelessly bought, something I lament to this day due to its very poor construction. I would have shelled out more for a custom case. But it was still interesting nonetheless.

#Parts and Materials (WIP)

Most of the materials were sourced in Singapore so some of the links provided will be for local shops.

1. IKEA RIBBA photo frame
2. WS2812 LED Strip 30 LEDs/m (121 LEDs ~ 4.04m)
3. Arduino Uno
4. Real Time Clock Module
5. Pushbuttons x 3
6. 3mm thick Acrylic (Black)
7. Translucent Plastic Sheet
8. Peg Mounts w/ adhesive base

![](https://github.com/JianLiHoo/LED-Word-Clock/blob/master/Word%20Clock/Pictures/20150331_194551.jpg)

#1. Planning the Grid

![](https://github.com/JianLiHoo/LED-Word-Clock/blob/master/Word%20Clock/Clock%20Face/Clock%20Face%20Planner.JPG)

I designed a grid on Microsoft Publisher. No big reason. Just had the program on my comp and went with it. You could use Adobe Illustrator. But in the end you will need it to be exported to a format that the vinyl cutter (or laser cutter) that you will be using can work with. For mine I used the [Silhouette CAMEO](http://www.silhouetteamerica.com/shop/machines/cameo) which has its proprietary software able to trace the outline from a jpeg file of the letters.

Back to the grid planning, I first decided on the words I would like to use. We have our hours (one to twelve), minutes (five, ten, quarter, twenty, twenty-five, half), "in-betweens" (past, to), "ends" (o'clock), AM/PM and finally some secret messages (Happy Birthday, :) ). I sorted them by the number of characters and started doing like a crossword puzzle. I have yet to figure a trick to it except just doing it till I was happy with it. To get it down to size I tried to link certain words together like a crossword puzzle. I did mine within an 11 x 11 grid. You will also notice that I numbered off the boxes in the grid as well. This is useful for programming as well. I will share more on that later.

By using the WS2812 strip i had little choice on the spacing between each LED. With the 60 LEDs/m strip, each LED was ~1.7cm (its actually 1.66 cm apart but I knew I couldnt produce that resolution and hence rounded it up). Hence I could then figure out the dimensions for the clock face.

In my first cut, I did not design for excess vinyl at the sides and hence was able to see gaps at the sides when the sheet was laid in the frame. I also did not flip the image such that it could be stuck on the inside of the glass rather than the outside. Doing so helps protect the vinyl sticker.

![](https://github.com/JianLiHoo/LED-Word-Clock/blob/master/Word%20Clock/Clock%20Face/Clock%20Face%20Template%20flipped.png)

Load your design into the cutting software and follow the instructions as indicated by the manufacturer.

![](https://github.com/JianLiHoo/LED-Word-Clock/blob/master/Word%20Clock/Pictures/silhouette-cameo-vinyl-cutter.jpeg)

#2. Transferring the vinyl sticker

This process was the most tedious one.

Once the cut vinyl is removed from the machine, separate it from the sticky mat (some machines do not require the use of a sticky mat). When removing from the sticky mat, avoid folding the vinyl by not pulling it upwards. Instead, try pulling the sticky mat away from the vinyl while pulling the vinyl taut as it separates.

Using an X-acto knife and tweezers, peel away the negatives. Use the pointy part of the X-acto knife to nudge it loose, taking care not the lift off adjacent details you need. Hold down small pieces with the tweezers to restrict its movement as you do the removal. When done, cut and paste transfer tape over the top side of the vinyl sticker. Transfer tape is like a bridge connecting your vinyl graphics to their final destination: the substrate. (The substrate is what you want to put your letters on; such as a window, car door, corplastic sign blank, etc.). Beat the transfer tape and vinyl sticker down with a mallet on a flat surface (bumps will show when you hit it on an uneven surface) to get the vinyl to stick to the transfer tape well. Yes, you read that right. People around you are gonna think you are mad more bashing a flat piece if material with a mallet. But it pays off later. Slowly remove the release liner from the vinyl sticker. Take care to ensure that the vinyl sticker is not lifted from the transfer tape as you peel it away. You are then ready to stick the vinyl onto your surface.

I used the glass provided with the photo frame for mine. I first cleaned it up then sprayed a layer of soapy water on the side that the sticker would be stuck on. The soapy water allows you to shift it in place when u place the vinyl onto the glass surface. Next, use a spreader to push out the soapy water between the layers. If the vinyl moves just simply shift it back into place. Remove the air bubbles buy pushing it out. I used a heat gun to help it dry quickly until it more or less could not move around and then left it to dry for at least half a day.

Whew.

#3. Baffling Baffles

It is important to isolate each LED such that they do not illuminate the adjacent characters unintentionally. Having no access to the laser cutter initially I settled on making my first iteration with some scrap greyboard cut with a scroll saw. The reciprocating motion and repeated cutting of each strip gave me a headache after that. I also had to clean up the edges with a pair of scissors.

![](https://github.com/JianLiHoo/LED-Word-Clock/blob/master/Word%20Clock/Pictures/greyboardbaffles1.jpg)

![](https://github.com/JianLiHoo/LED-Word-Clock/blob/master/Word%20Clock/Pictures/greyboardbaffles2.jpg)

![](https://github.com/JianLiHoo/LED-Word-Clock/blob/master/Word%20Clock/Pictures/greyboardbaffles4.jpg)

![](https://github.com/JianLiHoo/LED-Word-Clock/blob/master/Word%20Clock/Pictures/greyboardbaffles3.jpg)

To diffuse the light well, a standoff distance between the clock face and LEDs have to be introduced. Too close and the LED bulb will be obvious and too far behind will give unnecessary bulk to the clock. I used wooden blocks which I had cut to varying heights of 10mm and 15mm to see the difference. I chose the 10mm to make space for the other components. I added a translucent plastic sheet behind the clock face to help with the diffusion.

![](https://github.com/JianLiHoo/LED-Word-Clock/blob/master/Word%20Clock/Pictures/woodstandoffs.jpg)
![](https://github.com/JianLiHoo/LED-Word-Clock/blob/master/Word%20Clock/Pictures/woodstandoffs2.jpg)

Each baffle piece had slots in them so that they can fit together to form a grid. Once I learnt how to operate the laser cutter, I went ahead to design the pieces in DraftSight. It was a free 2D vector drawing program. You could use Inkscape or even Adobe Illustrator. I cut them out with the laser cutter from acrylic.

![](https://github.com/JianLiHoo/LED-Word-Clock/blob/master/Word%20Clock/Pictures/acrylicbaffle4.jpg)

The fitting for the pieces was a bit loose though. Looking back, I should have did a test fit on smaller pieces and tweak the tolerances for the fit. Also do note that you will have to take into account the removable protective layer on the acrylic. You could have them removed or leave them on, none of which really matters since its hidden behind the clock face. Since mine was loose, after fitting it together I put a bead of hot glue at each joint to keep it in place. For the large fonts, I broke off some of the pieces as the fonts take up two rows.

![](https://github.com/JianLiHoo/LED-Word-Clock/blob/master/Word%20Clock/Pictures/brokenbafflepiece.jpg)

#4. LED Matrix

![](https://github.com/JianLiHoo/LED-Word-Clock/blob/master/Word%20Clock/Pictures/lightscoring.jpg)

I arranged the LED strips in rows of 11, 1.7cm apart, to match the spacing between each LED along the strip. I lightly scored the 2mm black acrylic sheet with a penknife as guides. Before sticking them down, take note of the direction of the LED strip. On the strip you should see an arrow. All the strips should be connected in the direction of the arrow. The matrix should also correspond to your planning grid; the LED strip should start from the corner where the LED is "0". I then used the adhesive backing to secure the LED strip onto the acrylic. I made sure not to stick down the ends first.

![](https://github.com/JianLiHoo/LED-Word-Clock/blob/master/Word%20Clock/Pictures/LEDstripnear.jpg)
Note the arrows on the strip.
![](https://github.com/JianLiHoo/LED-Word-Clock/blob/master/Word%20Clock/Pictures/LEDmatrix.jpg)

To daisy chain the strips together into a continuous strip, I used wires. I prefer stranded wires over single core ones as they offer more flexibility and solder stays on better. I cut the wires to length and proceeded to solder them. I then stuck down the ends to the acrylic. I used a 5mm drill bit to make a hole near the start of the LED strip to run the wire through. I then crimped on female headers onto the wires at the start of the LED strip.

#5. The Electronics

![](https://github.com/JianLiHoo/LED-Word-Clock/blob/master/Word%20Clock/Pictures/20150331_194400.jpg)

On the other side of the black acrylic is the electronics such as the Arduino Uno, Real Time Clock module and an Interfacing circuit I made. The interfacing circuit has the components required for the pushbuttons, RTC module, LED strip and DC power jack to interface to the Arduino. Below are some of the componenets and circuits used for each component.

###5.1. LED Strip



A 1000uF (6.3V or higher) capacitor is added across the 5V and Ground(GND). This is to protect the LED strip from voltage surges when the clock is turned on. Male header pins for the wires with the female headers from the LED strip.

###5.2. RTC Module

![](https://github.com/JianLiHoo/LED-Word-Clock/blob/master/Word%20Clock/Pictures/rtcfront.jpg)

![](https://github.com/JianLiHoo/LED-Word-Clock/blob/master/Word%20Clock/Pictures/rtcback.jpg)

This was a simple routing of connections on the board without any components in between apart from headers. I just wanted a way for it to just plug in.

###5.3. Pushbuttons

I made a pull down resistor circuit for the pushbuttons. I used a pull down resistor circuit to prevent the logic at the pins to "float" and so that when the pushbutton is unpressed, logic at the input is "LOW" and vice versa. To make it easier, one can consider using the internal pull up resistors in the Arduino Uno. More info [here](https://www.arduino.cc/en/Tutorial/InputPullupSerial).

With the pull down resistor circuit alone I faced issues with the pushbuttons experiencing "bouncing". "Bouncing" occurs due to the springing action of the button contacts, causing the signal to oscillate. This short oscillation at times causes the Arduino input to react prematurely. To solve this, I turned to using an Resistor-Capacitor circuit(more info [here](https://learn.digilentinc.com/Documents/258)). The RC Circuit smoothens the bounce into a nice curve up to 5V or down to 0V when the button is pressed or released.

To find the resistor and capacitor combination I needed, I had to figure out the "bounce" profile of the pushbuttons. I used an oscilloscope for that. I then calculated the resistor and capacitor required with the formula for the time constant.

I recently found this Bounce library method. It may be easier than the hardware method and even the software method where you have to explicitly call for a check. Feel free to try it! <https://learn.digilentinc.com/Documents/257> Software method can be found [here](https://learn.digilentinc.com/Documents/256).

For the buttons I had them soldered to wires with female headers crimped on the other end. The interfacing board then had the male header pins on them for the pushbuttons as well.

###5.4. DC Power Jack

I initally planned for this to be either wall mounted or standing. Hence, I would need the power to be plugged in from 2 orientations; the back and the bottom. The DC power jack has a third leg which forms a simple switch to indicate if a plug has been inserted or not. This is important as what I wanted was to make sure that the clock can only be powered through one jack at a time. Below are the diagrams I had of my configuration.

[Diagram here]

This method is not the best. This is because there may be a chance where the switch does not work quick enough to break the circuits when both plugs are inserted at the same time. I still went ahead with it as the chances for that to happen is slim and since I am using it for myself.

![](https://github.com/JianLiHoo/LED-Word-Clock/blob/master/Word%20Clock/Pictures/cablemanagement.jpg)

I tested the circuit with a breadboard first and then proceeded when I felt the hardware was ready. I left the tweaking of the program later. I had the components laid out to see how they could be fitted and tried to find the neatest way to lay them and wire them as well. I could not use screws to secure them due to the LEDs on the other side and instead got myself some peg mounts which could be attached to the acrylic. Peg mounts for the Arduino had to be modified to be shorter as the Arduino was too thick; when put together prevented the cover to be flushed with the case. I also got some mounts with adhesive backing for the wires. These mounts had holes for a cable ties or twist ties to loop through, keeping wires in place.

I desoldered the existing female headers on the Arduino and replaces them with right angle male headers instead. I then measured the jumper wires required to make the connections to the various components, cut them, and then crimped the female headers on.

#6. Closing the Case

With the remaining thickness, I decided to make the back cover with a 5mm clear acrylic. The clear acrylic allows me to easily share the internals to others without having to open it up. I used the laser cutter to cut out the holes for the buttons and DC jack. Standoffs were added between the electronics board and the back cover.

The back cover is secured in place by 4 corner brackets. This was where I started regretting using the IKEA frame. The sides of the frame were actually hollow in the center and covered with the black sticker covering. Each bracket was held onto the frame with 4 wood screws each.

For the DC jack at the bottom, I marked out the shape and drilled away as much as i could before using a file to remove the rest of the material. I then used lacquer to seal up the MDF. I then used screws to secure it into the frame.

#7. The Program

