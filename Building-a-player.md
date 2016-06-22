For using the player, you will need an installation of [Logitech Media Server](http://wiki.slimdevices.com/index.php/Logitech_Media_Server) on your network. You can also install this on the player itself, but it is advisable to have a separate computer for that (a NAS for example).

Using the following components you can build a high quality & low-cost network audio player with a slick interface:

### Hardware components

* a Raspberry PI board with a power supply and SD card
* a DAC (sound card)
* a standard 2004 LCD
* a rotary encoder with switch
* two momentary switches
* and some basic electronic components (one trimpot and some resistors)

### Software components

* [piCorePlayer 2.06 or newer](https://sites.google.com/site/picoreplayer/home)
* Pikeyd
* LCDProc
* Slimmer

### Setup

First of all set up the piCorePlayer image on your Raspberry Pi. You can find its documentation [here](https://sites.google.com/site/picoreplayer/home/how-to-1).

If it is working, you can follow the steps below to create a user interface for the player.

1. Connect the LCD to the pins of the Pi. You can find many good tutorials on the net on that topic. Be careful when connecting a 5V LCD!
2. Log in to your Pi over ssh and do the following tasks:
3. Download the latest Slimmer binary bundle:
`wget .........`
4. 