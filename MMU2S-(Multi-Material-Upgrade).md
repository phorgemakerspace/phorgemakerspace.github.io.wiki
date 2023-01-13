![alt_text](https://raw.githubusercontent.com/phorgemakerspace/phorgemakerspace.github.io/main/wiki/images/mmu2s/image01.jpg)

## Cleaning

### Hobbed pulleys - centered, tight, clean

The pulleys may be grinding the filament and its dust may accumulate around them. The best practice is to clean the pulleys with a mini-brush or some similar tool every now and then. The pulleys also must be perfectly aligned with the filament holes, as shown on the photo below, and well tightened by the small black grub screw against the flat part of the Pulley motor axis.

![alt_text](https://raw.githubusercontent.com/phorgemakerspace/phorgemakerspace.github.io/main/wiki/images/mmu2s/image02.jpg)

### Clogged selector

Even a properly calibrated selector can be occasionally blocked with filament strings or dust or by a broken piece of filament. By pushing the right MMU button, move the selector fully to the right, to the service position. Use an interdental brush or any thin wire brush to push the waste through (still in service position). Use compressed air to clean any leftovers.


## Calibration


### Idler screws tension

Just like the extruder idler spring, its MMU2S counterparts need to be tightened just right. If the idler springs are over-tightened, it may cause the idler motor to skip. Over-tightening also causes the pulleys to be choked with the filament. To find the perfect tension, tighten the screw about 0.1 mm to 0.4 mm under the edge of the hole on both sides of the idler body, and then follow these steps:


1. All 5 filaments have to be loaded to the hobbed pulleys position.
2. Move the selector to the far right (5th filament position) and back.
3. If you hear clicking, loosen the screws a little bit and try to move the selector again.
4. Repeat until there is no more clicking.

    _If you have a permanent marker, you can make a thin line inside of the oval hole to mark the correct screw position._

If your MMU 2.0 makes a loud clicking noise as the selector changes position, and if you see that the idler barrel was unable to rotate into the correct position, the idler is likely over-tightened. Loosen the two screws (one on each side of the MMU2 unit) a little bit and try again.


### F.I.N.D.A. sensor calibration

See if the FINDA sensor is correctly calibrated as described in [FINDA setup and troubleshooting](https://help.prusa3d.com/en/article/finda-setup-and-troubleshooting_2250/). Always keep in mind the selector must be free of any leftover filament and dust.


### IR sensor calibration

Check that the sensor is working properly. _Open LCD menu -> Support -> Sensor info_ and you will see the IR value. If the filament is not loaded, the value should be “0”. If the filament is loaded in between the Bondtech gears, you should see “1”. If this is not the case, perform the [IR filament sensor calibration (MMU2S)](https://help.prusa3d.com/en/article/ir-filament-sensor-calibration-mmu2s_2245/).