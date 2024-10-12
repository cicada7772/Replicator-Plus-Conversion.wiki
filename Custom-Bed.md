> [!NOTE] 
> This guide uses the 200x300mm reprap MK3 heated bed. Other heated beds can be installed with the same general process, just make sure to check that they fit in the printer first.

# Overview 
![IMG_20241012_151243](https://github.com/user-attachments/assets/10d4672a-bfe0-4ca3-885f-5b56f5d38b1a)

The bed is mounted by drilling holes into the stock plate. There is a gap of 8mm between the center of the holes on the bed, and the edge of the front of the stock plate. In order to mount the bed, you need a peice of extrusion or similar that has a standard height, and able to be drilled through. then you need spacers the same height as your extrusion, and some nylon washers. The nylon washers insulate the heated bed from the metal body of the bed platform, which significantly reduces time to heat up. You will need countersunk M3 screws with enough length to go through both plates and the spacers, plus 4mm on the end for a nut.

Required materials: 
* Silicone sealer
* M3 Hexnuts x6
* M3 countersunk screws x4
* M3 screws any, x2
* Nylon Washers x4
* 16AWG wire
* Thermistor

# Manufacturing
This part is before the wiring because I find it easier to do it while the bed is still flat on both sides.

1. Line up the back of the bed (the side with the solder pads,) to be parallel with the back of the stock plate, and leave a roughly 7.5mm gap between the edges. 
2. Making sure the pieces don't move, use a sharpie or center punch to mark the stock plate through the screw holes in the bed (only the back ones will line up at this point.) 
3. Now separate the plates and drill >3.5mm holes where the marks are. 
4. Place the extrusion you plan to use on the front part of the stock plate. 
5. Insert M3 countersunk screws into the holes on the bed that were marked, and stack a spacer and a washer on top.
6. Place the plates over each other so that the screws go all the way through. 
7. Position the extrusion such that it is parallel with the front edge of the stock plate, and there is complete coverage of the screw holes in the bed.
8. Hold the extrusion and the stock plate in that position, and remove the bed.
7. Drill 2 holes through the extrusion over the stock plate, this does not have to be exact, as long as they hold the two together.
8. Bolt the extrusion to the plate using M3 screws and hexnuts.
9. Replace the bed on top of the stock plate using the same method as before.
10. Slide washers under the front screw holes in the bed, and mark the extrusion underneath with sharpie or a center-punch.
11. Remove the bed plate and washers, drill out the extrusion where marked. 
12. Now reassemble as before, and check that all four screw holes line up with the bed.

# Wiring
If you do not have a MK3 heated bed, please refer to the documentation for your model of bed.

For the MK3 heater wiring read the section on reprap:
https://reprap.org/wiki/PCB_Heatbed#MK3_ALU-Heatbed_Dual_Power 

The thermistor should be placed in the little hole in the center of the bed. If there are pads next to the hole then solder it to them, if there are not then run the wires back to the rest of the wires at the back. If your bed has pads by the thermistor hole, the connections will be down by the other terminals. Secure the thermistor in place with silicone sealant.

# Final Assembly

Once the bed has beem soldered, reassemble the bed-plate sandwich from the manufacturing step, and bolt down all four corners with the countersunk screws and hexnuts.

Mount the stock plate back on the makerbot bed platform with the original screws and washers.

Refer to the following image from the voron0 manual for wiring on the SKR Mini E3 V3.

![image](https://github.com/user-attachments/assets/c9480222-2fc6-4190-88cd-05e29ccf1314)
