# 16nx build guide

The 16nx is designed for (at least partial) machine assembly. It uses packages such as QFN, USON, 0402 passives, and is not designed for hand-assembly.

Through-hole componentry - faders, jack sockets, switch - _is_ designed for hand assembly.

## BOARD ORIENTATION

All the components go on the top of the board - with all the SMD pads on. The through-hole components are soldered on the other side.

## I2C PULLUPS

The board has two optional 4.7kΩ resistors as I2C pullups. You may or may not need these. If you do need them, join the solder pads near fader 1 and 2, using a blob of solder to connect top to bottom. This will engage the I2C pullups. To disable them, remove the solder with braid or a sucker to break the joint. If you don't plan on using I2C, ignore these.

## BUILDING THE ELECTRONICS

As ever, you want to build up your board in height order.

* The through-hole switch drops in and stands just off the board. Make sure it's as flush as it can be and solder it in.
* The stereo jack sockets for MIDI and I2C drop in; make sure they are flush as you solder them in.
* Now the 16 mono jacks. These should push in and stay flush, too - the hole is the size of the mounting pin. I recommend getting them in and soldering one pad of all of them. Then, check if they're flush; if not, heat the pad whilst pushing the jack down until it's flush against the board. When that's done, solder the other pads. Lots of solder to make a good connection.
* Finally, the faders. These should snap in to the board and rest against it vertically. They're hard to remove, so make sure you get them straight. Four pins at the top, two at the bottom.

That's all the electronics done. Before you assemble the hardware, you should **test the board.** To test it, we'll need to flash the firmware.

## FLASHING THE FIRMWARE

As you connect the board to a computer with a USB-C cable, hold down the BOOTSEL button on the left edge, near the USB-C connector; make sure you are using a _data_ cable, not just a charging cable that only supplies power.

You may need to give your computer permission to connect to the 16nx via a system pop-up.

If you've done this correctly, a drive called `RPI-RP2` should mount on your desktop. Get the `uf2` file of the latest version of the firmware, and drag this onto the drive. The file will copy over, and the drive unmount. Congratulations; your board is running the new firmware.

Your 16nx should be visible to MIDI software over USB as "16nx".

By default, I2C is not set up for 'leader' mode (ie: it will work with monome Teletype and similar, but **not** ER-301/Ansible. To make it work for ER-301, you need to enable 'leader' mode in the editor.

## TESTING THE 16NX

Once we've flashed the firmware, we can test the board, by connecting it to the [online editor](https://16n-faderbank.github.io/editor) using Chrome (or another browser that supports WebMIDI).

Again, you may have to give the browser permission to connect to MIDI devices.

## ASSEMBLING THE ENCLOSURE

The enclosure files can be found in `panel` - there are mechanical drawings and DXF files for the top and bottom. You could lasercut them, mill them, print them; up to you.

Once your board is working, assembling the rest of the hardware is pretty straightforward:

* short 5mm M-F hex standoffs go through the UNDERSIDE of the board, with the thread going through the hole.
* 10mm M-M spacers are on the TOP of the board.
* Line up the top and bottom panels, and, screw them in place with M2.5 screws.
* Attach fader knobs or rubber covers to taste - standard fader knobs with a 4mm slot will fit. Be careful about pushing these on _too_ hard - they can become difficult to remove should you need to. (I've broken a fader by exerting force on it to lever the top off, for instance).
* Attach rubber feet to base to taste.