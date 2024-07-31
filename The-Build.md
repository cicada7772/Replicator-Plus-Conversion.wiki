Consider flashing your mainboard before mounting it!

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

Make sure that the voltage on your power supply is set correctly, I am in the U.S so I am using 115V. Connect [INSERT LENGTH] 16AWG wires to both the V+ and V- terminals. now that the power supply is wired, put two M4*16 FHCS into the holes drilled earlier, they should be flush with the plastic. line up the power supply and screw it in (don't over tighten you risk bending the housing.)
## Mainboard (skr mini e3 v3)
First orient the 3d printed mount as shown below and then line up the slot with the grid pattern on the back of the printer. 
 
![Screenshot from 2024-07-17 15-35-46](https://github.com/user-attachments/assets/ff2a5701-7def-4b3f-8401-63b707e84e9c)

Now press fit the slot into the back of the printer (you may need to use a hammer.) Now mount the mainboard using m3*8 screws.
## Extruder
This guide is for the e3d Hemera xs extruder. 

You likely want to extend the wires on the stock fan to reach the back of the printer.

Start by attaching the Hemera to mount 1 with four M3*4 SHCS as illustrated below.

![image](https://github.com/user-attachments/assets/c6fe455d-0e5c-4358-8b16-08d6d377397c)

Attach the mount to the metal plate that attaches the two rail carriages together on the printer by removing the four vertical screws from the x-carriage, lining up the mount where the screws were and replacing the screws.

![image](https://github.com/user-attachments/assets/34d7aef6-dc42-41d0-9a99-6d3efbea8d70)

Now mount the 5015 blower on the mount 2 by inserting two M3 hexnuts into the mount, and running two M3x20mm SHCS through the fan.

![image](https://github.com/user-attachments/assets/09152720-baf0-413c-ad48-627bda217c58)

Use three M3*4mm SHCS to attach the duct mount 2 to the other side of the hemera extruder.

![image](https://github.com/user-attachments/assets/1eacdccc-a760-4b9b-b7e5-b85a7b02b06f)

Use the original screws to secure the mount 2 to the top of the metal plate.

![image](https://github.com/user-attachments/assets/ace0013b-5e2c-42d6-8147-0e03e44902bf)

Finally put the part cooling duct where the dovetail is in the mount 2, depending on your print tolerances you may need to secure it with an M2 screw, glue or not at all.

There are mounting holes on mount 1 for both an accelerometer and a omron/eddy probe.

# Wiring
Everyone loves wiring! Since wiring can potentially be dangerous and it's hard to make good wiring diagrams, I have elected to use the wiring steps from the Voron0 assembly manual as they are the same for this build. 

* E - Extruder motor
* Z - bottom center motor
* A - top left motor
* B - top right motor

![image](https://github.com/user-attachments/assets/fa05f192-9b6a-4e0f-870a-de0a07850161)

# Finishing touches
Attach the bowden tube and ziptie the extruder wires in place, try to keep the probe wires away from the stepper motor wires. I had to resize the hole in the back panel to fit my power inlet using pliers and a file to rip the slotted part out. slide the power inlet into the slot and put the back panel on.

All done? Head over to [Software](https://github.com/cicada7772/ReplicatorPlusConversion/wiki/Software)!