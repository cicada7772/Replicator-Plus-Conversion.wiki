> [!TIP]
> Consider flashing your mainboard before mounting it! 

> [!TIP]
> Additional pictures can be found in the images folder in the root of the project for reference.

# Assembly

## Teardown
I found this step to be relatively straightforward, there is an official [Makerbot teardown guide](https://www.manualslib.com/manual/1824920/Makerbot-ReplicatorPlus.html).

**ONLY FOLLOW THE LISTED STEPS, FURTHER DISASSEMBLY COULD CAUSE IRREPARABLE DAMAGE!** 

Follow steps: 1, 2, 6, 7, 11

Make sure to hold onto the filament drawer, the bowden tube will be reused later on.

## Back
Remove all wiring for the motors and toolhead, leaving  only the Z-endstop and HDMI. 
## Toolhead
The toolhead can be completely disassembled, the 5015 blower fan is the only part needed, everything else can be scrapped.

## Replicator# Power Supply

Replicator++ skip to [Replicator++ Power Supply](https://github.com/cicada7772/Replicator-Plus-Conversion/wiki/The-Build#replicator-power-supply-1).

The power supply can be removed by flipping the printer in its front in order to access the bottom, and pushing the white nubs in (I used a screwdriver,) then the power supply can be easily unscrewed and pulled out.

The new power supply is mounted upright so the fan can better pull in air through the back panel. Cut off the three posts for the filament holder to be level with the grid pattern. To mount the power supply use the provided PSU-jig part, position it against the corner and slide it to be level with the second threaded insert on the back right side of the printer (shown below.) Then drill two 4.5mm holes 50mm apart in the back wall and countersunk them because the bed platform moves very close to the wall. The back of the printer should look like this (the screw holes for the power supply are circled in red):

![349610559-35a5e518-7c00-414d-841d-e33482b0326b](https://github.com/user-attachments/assets/e8420ad3-71dd-4904-ae01-db55647b9762)


I found it easier to wire the power supply while it was outside the printer. I used the instructions from the voron0 manual here.

![image](https://github.com/user-attachments/assets/72008d0c-4cfc-40e5-8b7f-7e6d6d973648)

![image](https://github.com/user-attachments/assets/d1c82bc5-2e61-4191-be15-346c2c3821ee)

Make sure that the voltage on your power supply is set correctly for your region, in the U.S this should be 115V. Connect 500mm 16AWG wires to both the V+ and V- terminals. Now that the power supply is wired, put two M4*16 FHCS into the holes drilled earlier, they should be flush with the plastic. Line up the power supply and screw it in (don't over tighten you risk bending the housing.)

## Replicator++ Power Supply

> [!Note]
> Replicator# skip this step.

>[!IMPORTANT]
>MAKE SURE THE POWER SUPPLY IS UNPLUGGED AND THE POWER SWITCH IS TURNED OFF BEFORE PROCEEDING!

Find the 20 pin connector, close to the connector, cut the yellow wire, green wire and any two of the black wires.

![20pin](https://github.com/user-attachments/assets/dd0d936f-9f6e-418e-9b49-e7008cc5ba2b)

Solder one of the black wires and the green wire together. The remaining black wire is the 12V- and the yellow wire is the 12V+, which will be connected to the mainboard later.

## Electronics
1. Mount the SKR Mini to the printed mount with M3*12 SHCS, such that the spacers are between the mount and the board.
2. Mount the Raspberry pi to its printed mount with M2x12 SHCS, using the spacers as before.
3. Line up the mounts in the positions shown below:

![Electronic mounts](https://github.com/user-attachments/assets/e93d7b2f-828a-4c03-b4f8-9df103eab655)\
(The rpi mount shown is outdated, but the position is the same.)

The boards should be oriented like so:
![complete electronics](https://github.com/user-attachments/assets/a2631261-f5f4-48d6-b92f-311ff1dbaa0e)

> [!TIP]
> You probably want to have a running OS on the pi before gluing it down!

The mounts should fit nicely into those positions. verify that they do fit, then put some hot glue in the slot on the mounts and attach them. 


## Extruder
This guide is for the E3D Hemera XS extruder. Make sure to also follow every step in the [Hemera XS manual](https://e3d-online.zendesk.com/hc/en-us/articles/360017204078-Hemera-Direct-V6-Assembly-Guide-Edition-2).

You likely want to extend the wires on the stock 5015 blower fan to reach the back of the printer.

Attach mount-2 to the metal plate that attaches the two rail carriages together on the printer by removing the four vertical screws from the X-carriage, lining up the mount where the screws were and inserting four M3*5mm SHCS.

![image](https://github.com/user-attachments/assets/a48691ce-e542-418e-832c-5395587e039f)

Insert two M3 hexnuts into the hexagon shaped holes in mount-2.

Use three M3*4mm SHCS to attach mount-2 to the side of the hemera extruder.

![image](https://github.com/user-attachments/assets/e4c5db1c-eb07-454b-a48f-c6f7f04e7fd5)

Attach mount-1 to the other side of the Hemera using four M3x4mm SHCS.

![image](https://github.com/user-attachments/assets/6acb4b0e-4600-463f-aa49-ff689cc263ee)

Use two M3x8mm SHCS to secure mount-1 to the top of the metal plate.

![image](https://github.com/user-attachments/assets/c24c803b-7896-4c96-a251-69de88053e0f)

Put the part cooling duct where the dovetail is in the mount 2, depending on your print tolerances you may need to secure it with an M2 screw. Place the rectangular exhaust of the 5015 blower fan in the top of the duct such that the fan blades are visible. Now secure the fan with two M3*20mm SHCS.

![image](https://github.com/user-attachments/assets/2839912e-15c3-423d-8b20-a10a1e76a5e5)

There are mounting holes on mount 1 for both an ADXL 345/343 accelerometer and a omron/eddy or bltouch style probe.

![image](https://github.com/user-attachments/assets/50ba690f-59a2-454e-8351-fc804708bfd2)
![image](https://github.com/user-attachments/assets/0131d2b5-cb12-4c0f-af5b-3af9c9fcc37a)

# Wiring
Everyone loves wiring! The following connections need to have 2 pin JST-XH connectors crimped onto them in order to attach to the SKR Mini E3:
* part cooling fan
* hotend thermistor
* Z endstop (if you do not have a probe)

You should put some sort of sheathing around the wires, expandable braided sleeving is recommended.

I have elected to use the wiring steps from the Voron0 assembly manual as they are the same for this build. 

* E - Extruder motor
* Z - Bottom center motor
* A - Top right motor
* B - Top left motor

![image](https://github.com/user-attachments/assets/fa05f192-9b6a-4e0f-870a-de0a07850161)

If your extruder motor makes a buzzing or clicking sound and does not spin, you probably have to swap the middle two wires on the connector (as I had to.) To do this simply use a pair of tweezers or another pointy object to lift the plastic tab of the connector and gently pull the wire at the same time, take care not to snap the plastic tabs off.

![pinswap](https://github.com/user-attachments/assets/8eaba71a-6b0d-40d0-82ff-9b6ea29c60d4)

## Replicator# Power Inlet
Depending on your inlet, you may have to print a housing with screw holes for mounting. Resize the hole in the back panel to fit my power inlet by cutting the slotted part. Lay the inlet over the hole so that the wires clear the sides, and mark the screw holes to be drilled. Drill out the holes and secure the inlet using M3*10 SHCS and M3 hexnuts. 

## Camera

If you wish to connect the built in camera to the print interface, Its pretty simple. 
1. Get any USB cable that has a USB A end that is long enough to reach your co-processor (USB 2.0 is recommended for simplicity, but newer cables will still work.)
2. Remove the camera from the printer by inserting a flathead screwdriver into the tab on the top of the camera and popping the clip out.
>[!TIP]
> The holes in the sides of the camera lead to the PCB, To avoid damaging the PCB do not use these holes to pry the camera out.
3. Disconnect the camera cable from the front of the printer, and pull the camera out.
4. Cut the end of the camera cable not attached to the camera.
5. Cut the end of the USB cable that is not USB A. 
6. Using wire strippers, remove about some of the shell of the USB cable. Depending on the type of usb cable you have, there could be between 4 and 24 cables, only the colored wires below are needed.
7. Do the same for the camera cable, and solder the two cables together according to the diagram below:
![image](https://github.com/user-attachments/assets/69cc02d4-46b2-447d-892c-21b185980341)

8. Route the wire along the top of the printer under the linear rail, make sure to secure it with glue or something.
9. Re-mount the camera by clipping it back into place and connect the USB to your co-processor.

# Reverse Bowden

Remove the red piece with the bowden tube by removing the two screws and pushing really hard on the tab, it should pop out. Place the red piece on the printed part such that the screw holes line up and the clip fits inside the recessed cavity. Secure it in place with the original screws. Put the groove of the 3d printed part over the protruding edge in the top middle the back panel. You may put glue in the groove to secure the part, or drill holes in the back panel for screws. The toolhead should be able to reach the opposite corner of the printer with a little bit of slack in the bowden tube, you may cut the tube to length and insert it into the extruder. The printed part also has a hole for an M6 threaded pneumatic fitting.

# Finishing touches
Ziptie or otherwise secure the wires to the bowden tube. Try to keep the probe wires away from the stepper motor wires. 

Put the back panel on with the original screws.

All done? Head over to [Software](https://github.com/cicada7772/ReplicatorPlusConversion/wiki/Software)!