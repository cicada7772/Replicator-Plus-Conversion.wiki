Consider flashing your mainboard before mounting it!

# Mainboard prep
Insert jumpers into the pins shown below

![jumpers](https://github.com/user-attachments/assets/983539a4-dbbc-4e22-97b7-d2b724d345a1)

These should be the ONLY jumpers on the board

# Teardown
I found this step to be relatively straightforward, there is an official Makerbot teardown guide.

**ONLY FOLLOW THE LISTED STEPS, FURTHER DISASSEMBLY COULD CAUSE IRREPARABLE DAMAGE!** 

Follow steps 1,2,6,7,11

(https://www.manualslib.com/manual/1824920/Makerbot-ReplicatorPlus.html)

## Back
The power supply can be removed by flipping the printer in its front, and pushing the white nubs in (I used a screwdriver,) then the power supply can be easily unscrewed and pulled out. I removed all wiring for the motors and toolhead, leaving  only the z endstop and HDMI. 
## Toolhead
The toolhead should be completely disassembled, the 5010 blower fan and the plastic housing are the only parts needed, everything else can be scrapped. The plastic housing should be reassembled to the state shown below.

![IMG_20240717_130408](https://github.com/user-attachments/assets/92706a0d-48ca-4d2f-8725-73b93bbaf8fb)
If you are so inclined you could glue the led back into place and extend the wires. 

## Bed
If you do not plan to replace the bed skip this step. otherwise remove to build surface by pulling the handle toward you, and remove the plate with all the holes in it by raising the bed all the way to the top of the printer and unscrewing the 3 hex screws from the underside.
# Modification
I chose to mount the new power supply upright so the fan could pull in air through the back panel. To achieve this I cut off the three posts for the filament holder to be level with the grid pattern. To mount the power supply I then drilled two 4.5mm holes 50mm apart in the back wall and countersunk them because the bed platform moves very close to the wall. the back of the printer should look like this (the screw holes for the power supply are circled in red):

![IMG_20240715_173330](https://github.com/user-attachments/assets/35a5e518-7c00-414d-841d-e33482b0326b)

# Assembly
The fun part
## Power supply
Start by wiring your power supply to your power inlet. I used the instructions from the voron0 manual here.

![image](https://github.com/user-attachments/assets/72008d0c-4cfc-40e5-8b7f-7e6d6d973648)

![image](https://github.com/user-attachments/assets/d1c82bc5-2e61-4191-be15-346c2c3821ee)

Make sure that the voltage on your power supply is set correctly, I am in the U.S so I am using 115V. Connect [INSERT LENGTH] 16AWG wires to both the V+ and V- terminals. now that the power supply is wired, put two M4*16 FHCS into the holes drilled earlier, they should be flush with the plastic. line up the power supply and screw it in (don't over tighten you risk bending the housing.)
## Mainboard (skr mini e3 v3)
First orient the 3d printed mount as shown below and then line up the slot with the grid pattern on the back of the printer. 
 
![Screenshot from 2024-07-17 15-35-46](https://github.com/user-attachments/assets/ff2a5701-7def-4b3f-8401-63b707e84e9c)

Now press fit the slot into the back of the printer (you may need to use a hammer.) Now mount the mainboard using m3*8 screws.
## Extruder
This guide is for the e3d Hemera xs extruder. 

You likely want to extend the wires on the stock fan to reach the back of the printer, and mount your duct before mounting the extruder.

Insert a M3*16 SHCS into the hole shown.

![image](https://github.com/user-attachments/assets/798f2425-941a-4455-9b51-07ccefed14a9)

Now turn the part over and insert M3\*16 SHCS in the two top holes and M3\*8 SHCS in the bottom holes. All the screws should sit flush, the bottom four screws should protrude 3.0mm +-0.25mm. Attach the hemera as shown below.

![image](https://github.com/user-attachments/assets/98c5892d-1b5f-45c8-9161-b392b8acd5a3)

Attach the mount to the toolhead shroud using M3*16 SHCS and M3 hexnuts as shown below.

[ PICTURE COMING SOON(TM) ]

Reattach the shroud with the clips and 3 screws.
# Wiring
Everyone loves wiring! Since wiring can potentially be dangerous and it's hard to make good wiring diagrams, I have elected to use the wiring steps from the Voron0 assembly manual as they are the same for this build. 

* E - Extruder motor
* Z - bottom center motor
* A - top left motor
* B - top right motor

![image](https://github.com/user-attachments/assets/fa05f192-9b6a-4e0f-870a-de0a07850161)

# Finishing touches
Attach the bowden tube and ziptie the extruder wires in place. I had to resize the hole in the back panel to fit my power inlet using pliers and a file to rip the slotted part out. Mount the power inlet and put the back panel on.

All done? Head over to [Software](https://github.com/cicada7772/ReplicatorPlusConversion/wiki/Software)!