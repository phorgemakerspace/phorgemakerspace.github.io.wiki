This maintenance should be performed approximately every _**600 - 800**_ print hours to prevent any possible issues

## Useful tools
Besides the usual tools, such as Allen keys, needle-nose pliers, and IPA + paper towels, you might need:

* **Lubricant**

> As for the type of lubricant, the best option is to use Prusa lubricant. Using oils such as the standard WD-40 is not optimal, as the thin substance may not bring as much lubrication as needed. WD-40 Specialist Lithium Grease (the one for hinges and bearings) is much better. Denser greases may accumulate dust over time, which may cause even more damage to the bearings at the end of the day.
>
> The best lubricant is a homogeneous, soft grease with lithium additives. As for some third party products, GLEIT-µ HF 400 and Mogul LV 2-EP are very good. In general, Super-lube or any other multi-purpose grease will do fine as well.

* **Compressed air**
> Also known as canned air. Be sure to **not** hold it upside down while spraying - otherwise, you could damage any electronic components while trying to clean them

* **Brush**
> A small brass brush is an ideal tool for cleaning the hobbed pulleys. If you don't have a brass brush any brush with hard bristles will do the job.

_During the maintenance, we will be dealing purely with mechanical parts. Please switch your printer off and unplug the power cable from the PSU._

## Visual check
First of all, you should check the printer as a whole. Check if you will see any of the following:

* scratches/grooves on the smooth rods - take each rod between two/three fingers and move them slowly from one end of the rod to another, while rotating the fingers around the rod. If you notice any scratch, verify it with your fingernail.
* damaged cables - either pinched or worn down - based on the amount of wear, consider replacing the part.
* loose screws and grub screws (set screws) - if you find any, tighten them.

Don't overtighten the screws on the back of the extruder (X-carriage-back) nor the U-bolts, as it might deform the bearings and cause scratches on the smooth rods.

* bits of filament around the threaded rods and around the belts should be immediately removed.

* furthermore, make sure the extruder idler screw (M3x40 with the spring on it) is not overtightened or too loose. Ideally, the screw should be protruding on both sides of the extruder, on the right side, it should be poking out of the hexagonal nut by approximately 0.5 mm (0.02 inches).

## Firmware and software
Always make sure you are using the latest stable firmware version for your specific printer model.

You should also use the latest version of Prusa Slicer.

## Fans
Dust or plastic build-up can decrease their efficiency or even damage them. Canned air will get the dust away, and tweezers can be used to take out any little plastic strands. Hold the propeller of the fan to prevent it from spinning while cleaning it with canned air. Otherwise, it could get damaged.

## Rods and bearings
After a few hundred print-time hours, or even in case the printer stands idle for a few weeks in a dusty room, the smooth rods should be cleaned with a paper towel. Then apply a little bit of lubricant on the smooth rods.

If you feel the heatbed or the extruder is not moving smoothly when pushing it by hand, you can dismount the Y or X-axis, remove the bearings from their smooth rods, and lubricate them on the inside. Be careful not to damage the bearings when inserting the smooth rod back.

_Please refer to the next section for more information about how to apply the lubricant._

## Extruder driver gear
The printer is equipped with two Bondtech drive gears on the extruder motor shaft, made of hardened carbon steel. Like any other mechanical part, they need regular cleaning and lubrication to reduce wear, lower friction, and reduce noise.

Open the Extruder idler door. You can see how to do it in the assembly manuals, in the E-axis assembly chapter.

* Both hobbed gears can have a build-up of filament shavings stuck in the grooves. Using the brush, clean what you can, then rotate the gear a few degrees and repeat until you do a full turn. If you're cleaning the gear inside the extruder without removing the extruder motor first, be sure to cover the PTFE tube to avoid any bits getting inside (you can use a cotton swab - it will reliably cover the tube without damaging it). After you're done cleaning, give it a good puff of air to clean any remains, while the PTFE tube is still covered.

* The two small bearings inside of the idler Bondtech gear don't need any maintenance. It is also important to check if the shaft of the idler gear is well centered and if it goes through both ears of the Extruder Idler plastic part.

![alt_text](https://raw.githubusercontent.com/phorgemakerspace/phorgemakerspace.github.io/main/wiki/images/mk3s/image01.jpg)

* The gears can be covered by rust. There is no need to worry: it is just rusted dust particles. The gears themselves should not be damaged. Clean them with a brass brush. Use tweezers or a needle to remove any problematic bits of filament. Afterward, use the brush again to clean the rest and apply the same lubricant that you used for the rods and bearings.

![alt_text](https://raw.githubusercontent.com/phorgemakerspace/phorgemakerspace.github.io/main/wiki/images/mk3s/image02.jpg)

**MAKE SURE THE LUBRICANT NEVER GETS INTO CONTACT WITH THE FILAMENT.**

Apply a tiny amount of the grease only to the teeth protruding outwards from the gear. Do not use oil-based grease as it may spread to the section where the filament is fed into the hotend.
 
## Electronics
Open the electronics casing and blow compressed air in between the cables to get rid of dust.

It is good practice to unplug and re-plug all of the wires on the EINSY RAMBo board (https://help.prusa3d.com/en/article/einsy-rambo-electronics-wiring-mk3-mk3s_2107/). Special attention should be paid to the cables from the PSU (power source) and heaters. Make sure they are inserted all the way in and well tightened.

## PEI print surface preparation
PEI can lose its adhesive powers after a couple of hundred hours. You can wash it with soap/dish soap and water; remember to wipe it dry afterward!

## Maintenance tips

### Cleaning and lubricating all the axes
The upcoming steps will take you through the process of cleaning and lubricating all smooth rods on the X, Y and Z axes.

For regular maintenance it is enough to apply the lubricant on the smooth rods. It will lubricate the inner surface of the linear bearings.

For the following steps, please prepare:
* Prusa lubricant or similar
* Several paper towels or cloths

_Approved lubricants: GLEIT-µ HF 400 or Mogul LV 2-EP_

![alt_text](https://raw.githubusercontent.com/phorgemakerspace/phorgemakerspace.github.io/main/wiki/images/mk3s/image03.png)

### Cleaning all the axes
First, let's clean the printer axes. We will use X-axis as an example, but you can apply a similar approach to the remaining axes. Keep in mind that the Z-axis should be moved using the printer's menu.

- Move the extruder head all the way to the left. This way you will expose most of the smooth rod.
- Clean the entire exposed rod and focus on the edge, where most of the dust is accumulated.
- Use a paper towel or any soft fabric cloth. Apply IPA or similar degreaser to remove any unwanted grease.
- Return to the extruder (first picture) and move it to the other side of the axis. Repeat the cleaning procedure and again focus on the edge of the axis.

Use the same technique for the Y and Z axes. Don't forget to use a different piece of the towel or you might spread the dust from the previously cleaned axis.

### Lubricating the X-axis
Assuming the X-axis is cleaned, let's move to the lubrication process. Open the tube and if needed perforate its protective cover.
Ensure the extruder is moved all the way to the side.

- Apply a small drop of the lubricant on both smooth rods. Using your finger or the towel spread the paste around the diameter of each rod. Don't apply too much of the paste, it will have the opposite effect.
- Move the extruder all the way to the other side.
- Apply an even smaller drop on the parts of the rods, which were previously covered with the extruder and move the extruder all the way back.
You should create a very thin layer of the lubricant on both rods, check for any significant excess of the paste and clean it, as it will catch a lot of dust over time.

### Lubricating the Y-axis
Assuming the Y-axis is cleaned, let's move to the lubrication process. Open the tube and if needed perforate its protective cover.
Ensure the heatbed is moved all the way to the side.

- Apply a small drop of the lubricant on both smooth rods. Using your finger or the towel spread the paste around the diameter of each rod. Don't apply too much of the paste, it will have the opposite effect.
- Move the heatbed all the way to the other side. Then back and forth several times.
- You should create a very thin layer of the lubricant on both rods, check for any significant excess of the paste and clean it, as it will catch a lot of dust over time.

### Lubricating the Z-axis
Assuming the Z-axis is cleaned, let's move to the lubrication process. Open the tube and if needed perforate its protective cover.

- Turn the printer on and using the printer's menu (press and hold the knob button, then rotate it) move the Z-axis, all the way down. Make sure won't damage the heatbed!
- Apply a small drop of the lubricant on both smooth rods. Using your finger or the towel spread the paste around the diameter of each rod. Don't apply too much of the paste, it will have the opposite effect.
- Move the Z-axis all the way up. Use the menu again.
- Apply an even smaller drop on the parts of the rods, which were previously covered with the X-ends and move the Z-axis all the way down.
- You should create a very thin layer of the lubricant on both rods, check for any significant excess of the paste and clean it, as it will catch a lot of dust over time.

![alt_text](https://raw.githubusercontent.com/phorgemakerspace/phorgemakerspace.github.io/main/wiki/images/mk3s/image04.png)

_**DON'T APPLY THE LUBRICANT ON THE LEAD SCREWS OR TR. NUTS!!!**_