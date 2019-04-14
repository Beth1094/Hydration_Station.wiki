# List of hardware used

## Materials Required
* 5kg load cell
* screws & nuts: M4 x2, M3 x2
* chip board x2
* funnel
* water bottle with dispenser
* rubber "o" rings
* 12 V solenoid valve

## Surface Mount Components
##### Amplifier Circuit
* HX711 ADC
* 0.1 µF capacitors x5
* 10 µF capacitors x2
* transistor 
* 3.3 µH inductor
* 8.2 kΩ resistor
* 100 Ω resistor x2
* 10 kΩ resistor
* 20 kΩ resistor 

##### Solenoid Circuit
* 1.2 kΩ resistor
* 10 kΩ resistor

## Equipment required
* soldering iron
* hot glue gun

# How to build
## Digital Scale
* The two pieces of wood or chip board should be cut to size.
* Drill two holes in each piece of wood, lining them up with the holes in the load cell (note: the load cell used in this project had two different sizes of screws).
* Ensure all screws go fully into the wood so the top and bottom of it is flat.
* Screw the load cell into place, using the nuts to secure everything.
* Connect the load cell to the HX711 ADC and the Raspberry Pi.

![Loadcell](https://github.com/Beth1094/Hydration_Station/blob/master/hardware/loadcell.jpg)

## Water bottle and valve
* Secure one end of the solenoid valve to the neck of the water bottle (the end that the water flows out of) and secure a funnel to the other end, using the 'o' rings as required.
* Connect the solenoid to the PCB and power source.

![funnel](https://github.com/Beth1094/Hydration_Station/blob/master/hardware/funnel_solenoid.jpg)

## Final design
* The final design: 

 ![FinalDesign](https://github.com/Beth1094/Hydration_Station/blob/master/hardware/set_up.jpg)
