Consider flashing your mainboard before mounting it! Additional images can be found in the images folder in the root of the project.

# Teardown
I found this step to be relatively straightforward, there is an official [Makerbot teardown guide](https://www.manualslib.com/manual/1824920/Makerbot-ReplicatorPlus.html).

**ONLY FOLLOW THE LISTED STEPS, FURTHER DISASSEMBLY COULD CAUSE IRREPARABLE DAMAGE!** 

Follow steps 1, 2, 6, 7, 11

## Back
The power supply can be removed by flipping the printer in its front, and pushing the white nubs in (I used a screwdriver,) then the power supply can be easily unscrewed and pulled out. I removed all wiring for the motors and toolhead, leaving  only the z endstop and HDMI. 
## Toolhead
The toolhead should be completely disassembled, the 5010 blower fan is the only part needed, everything else can be scrapped.

## Bed
If you do not plan to replace the bed skip this step. otherwise remove to build surface by pulling the handle toward you, and remove the plate with all the holes in it by raising the bed all the way to the top of the printer and unscrewing the 3 hex screws from the underside.
# Modification
I chose to mount the new power supply upright so the fan could pull in air through the back panel. To achieve this I cut off the three posts for the filament holder to be level with the grid pattern. To mount the power supply I then drilled two 4.5mm holes 50mm apart in the back wall and countersunk them because the bed platform moves very close to the wall. the back of the printer should look like this (the screw holes for the power supply are circled in red):

![IMG_20240715_173330](https://github.com/user-attachments/assets/35a5e518-7c00-414d-841d-e33482b0326b)

# Assembly
The fun part
## Power supply
I found it easier to wire the power supply while it was outside the printer. I used the instructions from the voron0 manual here.

![image](https://github.com/user-attachments/assets/72008d0c-4cfc-40e5-8b7f-7e6d6d973648)

![image](https://github.com/user-attachments/assets/d1c82bc5-2e61-4191-be15-346c2c3821ee)

Make sure that the voltage on your power supply is set correctly, I am in the U.S so I am using 115V. Connect 500mm 16AWG wires to both the V+ and V- terminals. now that the power supply is wired, put two M4*16 FHCS into the holes drilled earlier, they should be flush with the plastic. line up the power supply and screw it in (don't over tighten you risk bending the housing.)
## Mainboard (skr mini e3 v3)
First orient the 3d printed mount as shown below and then line up the slot with the grid pattern on the back of the printer. 
 
![Screenshot from 2024-07-17 15-35-46](https://github.com/user-attachments/assets/ff2a5701-7def-4b3f-8401-63b707e84e9c)

Now press fit the slot into the back of the printer (you may need to use a hammer.) Now mount the mainboard using M3*8mm SHCS.
## Extruder
This guide is for the e3d Hemera xs extruder. Make sure to also follow every step in the [Hemera XS manual](https://e3d-online.zendesk.com/hc/en-us/articles/360017204078-Hemera-Direct-V6-Assembly-Guide-Edition-2).

You likely want to extend the wires on the stock fan to reach the back of the printer.

Start by attaching the Hemera to mount-1 with four M3*4mm SHCS as illustrated below.

![image](https://github.com/user-attachments/assets/a1a23b94-bc30-4fd2-8aca-730703e645ca)

Attach mount-1 to the metal plate that attaches the two rail carriages together on the printer by removing the four vertical screws from the x-carriage, lining up the mount where the screws were and inserting four M3*5mm SHCS.

![image](https://github.com/user-attachments/assets/34d7aef6-dc42-41d0-9a99-6d3efbea8d70)

Insert two M3 hexnuts into the hexagon shaped holes in mount-2.

Use three M3*4mm SHCS to attach mount-2 to the other side of the hemera extruder.

![image](https://github.com/user-attachments/assets/a764ff97-589d-4b8b-9f2c-eeed9741c413)

Use three M3x8mm SHCS to secure mount-2 to the top of the metal plate.

![image](https://github.com/user-attachments/assets/cc7778d4-8e15-4e90-8882-91424b7fa65a)

Put the part cooling duct where the dovetail is in the mount 2, depending on your print tolerances you may need to secure it with an M2 screw. Place the rectangular exhaust of the 5015 blower fan in the top of the duct such that the fan blades are visible. Now secure the fan with two M3*20mm SHCS.

![image](https://github.com/user-attachments/assets/4d77ca56-e06e-4e3b-8abf-ce298f068faa)

There are mounting holes on mount 1 for both an ADXL 345/343 accelerometer and a omron/eddy probe.

![image](https://github.com/user-attachments/assets/8e3d96a2-d51d-413c-bfaf-cce85995a58e)

# Wiring
Everyone loves wiring! The following connetions need to have 2 pin JST-XH connectors crimped onto them in order to attach to the SKR Mini E3:
* part cooling fan
* hotend thermistor
* Z endstop (if you choose to use it)

You should put some sort of sheathing around the extruder wires.

I have elected to use the wiring steps from the Voron0 assembly manual as they are the same for this build. 

* E - Extruder motor
* Z - bottom center motor
* A - top left motor
* B - top right motor

![image](https://github.com/user-attachments/assets/fa05f192-9b6a-4e0f-870a-de0a07850161)

If your extruder motor makes a buzzing or clicking sound and does not spin, you probably have to swap the middle two wires on the connector (as i had to.) to do this simply use a pair of tweezers or another pointy object to lift the plastic tab of the connector and gently pull the wire at the same time, take care not to snap the plastic tabs off.

# Finishing touches
Attach the bowden tube, there are holes in the top left of mount-2 for a ziptie in order to secure the wires in place. Try to keep the probe wires away from the stepper motor wires. I had to resize the hole in the back panel to fit my power inlet using pliers and a file to rip the slotted part out. slide the power inlet into the slot and put the back panel on.

All done? Head over to [Software](https://github.com/cicada7772/ReplicatorPlusConversion/wiki/Software)!