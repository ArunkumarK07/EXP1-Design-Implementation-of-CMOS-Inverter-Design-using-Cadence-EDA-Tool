# Ex No: 01     Design & Implementation of CMOS Inverter Design Using Cadence EDA Tools   

## Aim:

  To design and implement a CMOS inverter circuit using Cadence EDA tools, analyse its electrical characteristics, and understand the fundamental principles of CMOS technology, including the design process, layout, and simulation techniques.

## Tools Required:
•	Personal Computer
•	Cadence Virtuoso Software
  
## S C H E M A T I C S I M U L A T I O N - PROCEDURE FOR CREATING THE SCHEMATIC SIMULATION -Commands to get into Cadence

1.	Right Click and open the terminal window
2.	Type the following commands as follows and press enter.
•	csh
•	source /cadence/install/cshrc
•	virtuoso 
## Procedure for Schematic simulation using Cadence

1.	Now two windows must open i) virtuoso/command interpreter window ii)”Whats New…”
2.	Close the 2nd window
3.	Use 1st window i.e virtuoso window (CIW) for further processing.
i.	Create a New Library
ii.	Create Schematic Cell view.
iii.	Create the Symbol for schematic Cell view.
iv.	Create the test Cell view.
v.	Analog simulation by spectre


### i)	Procedure for Creating New Library.
•	File –New – Library
•	Name: Give name for ur library Ex: VLSILAB_EXP_1
•	Enable Attach to an existing technology library, Click OK
•	Attach the library to the technology library gpdk045.Click OK
### ii)	Create Schematic Cell view.
•	Go to 1st window i.e virtuoso (CIW)
•	File-New-Cell view
•	Setup the new file form
1. Library: Select the one you created.
2. Cell: Give the experiment name Ex: Inverter ViewSchematic
3. Type: Schematic press OK
•	Add the required components from the libraries and make the connections.
1.	Go to instance fixed menu or use shortcut key “I” from keypad to go instances
2.	Click on browse. This opens the library browser
3. Now select the appropriate library for components like 
4. Gpdk45 ------------------------nmos1v, pmos1v
5. Create Input and Output pins
6. Make the connections by using fixed narrow wire key
7. Click Check and Save button
![screenshot 6](https://github.com/user-attachments/assets/693a8959-d54c-4a47-9926-adc4efebcf8b)




 
### iii)	Creating the Symbol for schematic Cell view

•	In the schematic window, execute 
1. Create – Cell view – From Cell view
2. The cell view from cell view window appears
3. Check Lib Name, Cell Name, From View name must be schematic Press ok
•	Now Symbol generation form appears. Click Ok If No changes required
•	A new window with with default symbol is created.
•	Edit the symbol if you want to give actual symbol shape else continue.
•	Execute Create-Cell view-from cell view
•	Library Name and Cell Name must be same which you have used for schematic. Press OK
•	Check for the position of pin side.Prss OK
•	Edit for the shape by Create-Shape-Choose required options to edit.

 ![image](![screenshot 4](https://github.com/user-attachments/assets/70702ddf-fa89-4db2-8352-dc4c6f8238c5)



### iv)	Creating the new test cell view

•	Go to CIW window, Execute File-New-Cell view
1. Setup the new file form
2. Library: Select the one you created.
3. Cell: Cell name must be different from the name used in schematic cell view. Ex: Inverter_test
4. View: Schematic
5. Type: Schematic press OK
•	Follow the step 3(ii) d to make the required connections
![image](![screenshot 7](https://github.com/user-attachments/assets/a8306895-a9f7-47f0-81bf-afd8c82dafdb)



 
## Analog simulation by SPECTRE:
•	In test cell view window
•	Launch – ADE L(Analog Design Environment)
1. Execute Setup—Simulation/directory/Host A new window opens
2. Set the simulation window to spectre and click ok
3. Execute Analysis – Choose. A window opens.
4. Select the type and set the specifications and press OK
5. Execute Output s—to be plotted – Select on Schematic
6.	Then Select the INPUT WIRE(Vin ) and OUTPUT WIRE(Vout) from your test Schematic using mouse
•	Execute Simulation -- Net list and Run
 ![image]![screenshot-1](https://github.com/user-attachments/assets/4ef68ad2-f17c-4f46-99ad-1c90d27919d2)


## For Transient Analysis Settings and Output
 
 
 ![image](![WhatsApp Image 2024-09-04 at 7 02 05 PM](https://github.com/user-attachments/assets/0b0b2984-0fae-48c9-ae59-35fde50c6b83)


 ![image](![screenshot 3 (2)](https://github.com/user-attachments/assets/d5ab07e6-1967-4c9b-a0f6-e8a89694eed3)


## For DC Analysis Settings and Output
![image](![screenshot 3](https://github.com/user-attachments/assets/6c605618-3338-4d0b-8155-e8a8e55dceb7)


![image]![screenshot 2](https://github.com/user-attachments/assets/75dc8a8d-8383-44c0-8f95-70e362dc4d61)


 




 

## Results:
1.	Successfully designed the CMOS inverter schematic using Cadence EDA tools.
2.	The simulation results demonstrated the correct logic operation of the inverter, where the output voltage switches between high (Vdd) and low (0V) levels, corresponding to the input voltage transitions.
3.	The Voltage Transfer Characteristic (VTC) curve was plotted, showing the relationship between input and output voltages.











