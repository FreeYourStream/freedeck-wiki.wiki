After everything arrived the most fun part of the project can begin. This will explain the Through Hole Design, for all of you doing SMD, we don't think you need a guide on how to assemble your Freedeck

Picture with details on how to do everything will follow later.

# Step 1: Gathering components

Onces everything has arrived it's handy to gather everything so you don't have to search for it later. 
Needed tools:
 - Soldering iron
 - Tin
 - Cutting tool

Tools that mighty be useful during assambling
 - Soldering wick or Desoldering pump
 - Helping hands (PCB holder)
 - Tape
 - A screen with this wiki

![Components](https://raw.githubusercontent.com/FreeYourStream/freedeck-wiki/main/images/assembly/step1_gatherComponents.jpg)

# Step 2: Soldering the SMD buttons

We start with the hardest part of this build. Soldering the SMD buttons on to the PCB. 

Start with your blank PCB
![The blank PCB](https://raw.githubusercontent.com/FreeYourStream/freedeck-wiki/main/images/emptyPcb.jpeg)

Pre-tin the pads (those silver shiny parts) labeled beneath the SWx parts.
Grab the button with a pair of tweezers as shown below.
![How to pick up the buttons](https://raw.githubusercontent.com/FreeYourStream/freedeck-wiki/main/images/pickupButton.jpeg)

Now heat the pin of the button, and solder it to the PCB.
![Soldering 1 button](https://raw.githubusercontent.com/FreeYourStream/freedeck-wiki/main/images/assembly/step2a_solderButton.jpg)

Repeat this 6 times with all the buttons.
The result should look something like this.
![Result after step 1](https://raw.githubusercontent.com/FreeYourStream/freedeck-wiki/main/images/assembly/step2b_finishedState.jpg)

# Step 3: Solder the SD card reader

The SD card reader often comes with the headers bend 90 degrees. For use on the freedeck you should bend them back so they fit easily on the PCB. The reader should be on the side the buttons are not on!

Once you've placed the SD card, you can solder them. Do not use too much tin on those pins. The groundplane might be a bit harder to solder since it needs more time to warm up. Keep this in mind when soldering to give this pin some more time to flow.

The result should look like this:
![Result after soldering the SD reader](https://raw.githubusercontent.com/FreeYourStream/freedeck-wiki/main/images/solderSD.jpeg)

The pins should be trimmed, otherwise the screens wont fit. Try to cut it as close to the soldering joints as possible.
![clipped pins of the SD card](https://github.com/FreeYourStream/freedeck-wiki/blob/main/images/clippedSD.jpeg)

# Step 4: Soldering the multiplexers
(If you are uncertain about this step, you can also use IC-Sockets to solder, and mount the IC's in there)

The IC's should be soldered in the right orientation. If not, they wont work and you have the risk of blowing the multiplexers.
![How to position the multiplexers](https://raw.githubusercontent.com/FreeYourStream/freedeck-wiki/main/images/positionMultiplexers.jpeg)
On the multiplexers there is a little cut out on one of the ends. This should correpond with the chipout on the PCB layout.

Carefully turn around the PCB, and solder the multiplexers. Cut the access parts of the pins.
The result shoud look like this:
![soldered multiplexers](https://raw.githubusercontent.com/FreeYourStream/freedeck-wiki/main/images/solderedMultiplexers.jpeg)

# Step 5: Soldering the arduino headers
In step 5 we only solder the headers of the arduino to the PCB. Do not solder the arduino on to the PCB yet. Otherwise you can't solder the oleds in the next step.

The result:
![Solder headers](https://raw.githubusercontent.com/FreeYourStream/freedeck-wiki/main/images/solderedHeaders.jpeg)

# Step 6: Soldering the Oleds
If you want the freedeck enclosed with a self printed 3D enclosure, you should trim the header on top of the oleds so its flush with the top of the screen.

Then solder the screens to the PCB. Again, be careful with heating the headers. Oled screens are not heat resistant.

# Step 7: Soldering the arduino

After all the screens are soldered on, you can solder the arduino on to the headers.

# Next step
[Click here](https://github.com/FreeYourStream/freedeck-wiki/wiki/Flashing-the-Firmware-(Arduino)) 
