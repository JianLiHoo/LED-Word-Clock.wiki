Welcome to the LED-Word-Clock wiki!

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

#1. Planning the Grid

I designed a grid on Microsoft Publisher. No big reason. Just had the program on my comp and went with it. You could use Adobe Illustrator. But in the end you will need it to be exported to a format that the vinyl cutter (or laser cutter) that you will be using can work with. For mine I used the [Silhouette CAMEO](http://www.silhouetteamerica.com/shop/machines/cameo) which has its proprietary software able to trace the outline from a jpeg file of the letters.

Back to the grid planning, I first decided on the words I would like to use. We have our hours (one to twelve), minutes (five, ten, quarter, twenty, twenty-five, half), "in-betweens" (past, to), "ends" (o'clock), AM/PM and finally some secret messages (Happy Birthday, :) ). I sorted them by the number of characters and started doing like a crossword puzzle. I have yet to figure a trick to it except just doing it till I was happy with it. To get it down to size I tried to link certain words together like a crossword puzzle. I did mine within an 11 x 11 grid.

By using the WS2812 strip i had little choice on the spacing between each LED. With the 60 LEDs/m strip, each LED was ~1.7cm (its actually 1.66 cm apart but I knew I couldnt produce that resolution and hence rounded it up). Hence I could then figure out the dimensions for the clock face.

In my first cut, I did not design for excess vinyl at the sides and hence was able to see gaps at the sides when the sheet was laid in the frame. I also did not flip the image such that it could be stuck on the inside of the glass rather than the outside. Doing so helps protect the vinyl sticker.

Load your design into the cutting software and follow the instructions as indicated by the manufacturer.

#2. Transferring the vinyl sticker

This process was the most tedious one.

Once the cut vinyl is removed from the machine, separate it from the sticky mat (some machines do not require the use of a sticky mat). When removing from the sticky mat, avoid folding the vinyl by not pulling it upwards. Instead, try pulling the sticky mat away from the vinyl while pulling the vinyl taut as it separates.

Using an X-acto knife and tweezers, peel away the negatives. Use the pointy part of the X-acto knife to nudge it loose, taking care not the lift off adjacent details you need. Hold down small pieces with the tweezers to restrict its movement as you do the removal. When done, cut and paste transfer tape over the top side of the vinyl sticker. Transfer tape is like a bridge connecting your vinyl graphics to their final destination: the substrate. (The substrate is what you want to put your letters on; such as a window, car door, corplastic sign blank, etc.). Beat the transfer tape and vinyl sticker down with a mallet on a flat surface (bumps will show when you hit it on an uneven surface) to get the vinyl to stick to the transfer tape well. Yes, you read that right. People around you are gonna think you are mad more bashing a flat piece if material with a mallet. But it pays off later. Slowly remove the release liner from the vinyl sticker. Take care to ensure that the vinyl sticker is not lifted from the transfer tape as you peel it away. You are then ready to stick the vinyl onto your surface.

I used the glass provided with the photo frame for mine. I first cleaned it up then sprayed a layer of soapy water on the side that the sticker would be stuck on. The soapy water allows you to shift it in place when u place the vinyl onto the glass surface. Next, use a spreader to push out the soapy water between the layers. If the vinyl moves just simply shift it back into place. Remove the air bubbles buy pushing it out. I used a heat gun to help it dry quickly until it more or less could not move around and then left it to dry for at least half a day.

Whew.

#3. Baffling Baffles

It is important to isolate each LED such that they do not illuminate the adjacent characters unintentionally. Having no access to the laser cutter initially I settled on making my first iteration with some scrap greyboard cut with a scroll saw. The reciprocating motion and repeated cutting of each strip gave me a headache after that.


