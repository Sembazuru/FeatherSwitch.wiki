# Overview
There are two ways to turn off an AdaFruit Feather board, disconnect power (both USB and battery) or connect the EN pin to ground. I wanted a simple way to actuate the EN pin but the only GND pin is on the opposite side of the board. So, I designed this simple board that allows one to put a switch on the EN pin to easily turn off the feather even when the battery is attached.

Here is a top and bottom view of the board with a ruler for scale:
![Switch board top and bottom view with scale.](https://github.com/Sembazuru/FeatherSwitch/blob/master/Photos/IMG_3315-Web.jpg)
I had them manufactured by OSHPark using the 2oz copper method in order to get really thin boards.

The copper thickness isn't the important part, this design would be fine with 0.5oz copper. The important thing here is the 0.8mm (1/32") thick board fabrication so the board doesn't extend very far below the feather when soldered in it's intended place:
![Switch board extent below feather.](https://github.com/Sembazuru/FeatherSwitch/blob/master/Photos/IMG_3329-Web_042517_122807_AM.jpg)

If you want to order your own boards from OSHPark, here is an order button: <a href="https://oshpark.com/shared_projects/68Dy2ual"><img src="https://oshpark.com/assets/badge-5b7ec47045b78aef6eb9d83b3bac6b1920de805e9a0c227658eac6e19a045b9c.png" alt="Order from OSH Park"></img></a> I used their KiCAD design-file upload feature so I didn't bother to generate Gerbers. Feel free to download this project and generate your own Gerbers if you want to use your own board house.

# Assembly
This is a really simple board to assemble. Just the one switch, and then solder to the underside of a feather (or featherwing if that is your druthers).

1. The switch (designed for AdaFruit part number [805](https://www.adafruit.com/product/805)) is soldered to the side with the KiCAD logo:

![Board and part orientation](https://github.com/Sembazuru/FeatherSwitch/blob/master/Photos/IMG_3319-Web.jpg)

2. Solder the switch to the board and trim the pins:

![Switch soldered in place](https://github.com/Sembazuru/FeatherSwitch/blob/master/Photos/IMG_3321-Web.jpg)

3. Align the switch board to the bottom of a feather or featherwing. The solderable through-hole that is by itself (labeled "GND") should go over the "GND" pin of the feather. This should automatically align the through-hole labeled "En" over the feather's "En" pin. In my example, this feather has stacking headers installed. This process should work with regular headers as well:

![Switch board aligned on the underside of a feather board](https://github.com/Sembazuru/FeatherSwitch/blob/master/Photos/IMG_3322-Web.jpg)

4. Solder the 4 pins of the feather board to the switch board. The two unlabeled through-holes on the switch board are not electrically connected to anything, but they provide important structural integrity to keep the board on when using the slide switch.

![Switch board soldered to feather.](https://github.com/Sembazuru/FeatherSwitch/blob/master/Photos/IMG_3325-Web_042517_123242_AM.jpg)

If you are able to solder this switch board at the same time as the headers, you should be able to more easily ensure a flush install.

Something that I want to do eventually is to mark the switch. I plan on using fingernail polish (I don't have any, and haven't remembered to get any the last couple times I was at a store) to paint a red dot on the "OFF" side of the switch, a green dot on the "ON" side of the switch, and maybe a white dot on the top of the switch arm to make it easier to see.