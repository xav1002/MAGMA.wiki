# Model Components
The first step in creating kinetic models for biochemical reaction/bioreactor systems is to define the biological and chemical components that are relevant to the phenomena of interest within the system.

![image](https://github.com/user-attachments/assets/9ddd3139-1b26-4130-9968-51a89a088fdb)

Fig. 1: MAGMA “Components” Tab.
To define a new component:
1.	Enter a valid name (see below) for the component (Fig. 1, Boxes 1,2).
2.	Input an initial concentration value and unit (Fig. 1, Boxes 3,4).
3.	Click “Add/Update”.
To modify a component:
1.	Select a component from dropdown (Fig. 1, Boxes 1,2).
2.	Modify the initial concentration value and/or unit (Fig. 1, Boxes 3,4).
3.	Click “Add/Update”.
To modify the Liquid-Gas equilibrium specification for chemical components:
1.	Select a component from dropdown (Fig. 1, Box 2).
2.	Toggle component partitioning into the Gas phase by toggling the “Volatile” box (Fig. 1, Box 5).
3.	If component can partition into Gas phase, input the appropriate Henry’s Law constants (constants can be obtained via the NIST Webbook [1]).
4.	Click “Add/Update”.
To set a component as a “Suspended Solid Sorbent”:
1.	Select a component from dropdown (Fig. 1, Box 2).
2.	Change the chemical “Type” to “Suspended Solid Sorbent” (Fig. 1, Box 6).
3.	Click “Add/Update”.
To modify the Liquid-Suspended Solid Sorbent equilibrium specification for chemical components:

![image](https://github.com/user-attachments/assets/da61bae6-96c3-40d3-95f9-bca7d08c2bee)

Fig. 2: Specification of Suspended Solid Sorbent Equilibrium Models.
1.	Select a component of type “Suspended Solid Sorbent” from dropdown (Fig. 2, Box 1).
2.	Select the appropriate “Compatible Solute” and “Sorption Equilibrium Model”.
3.	Input “Sorption Equilibrium Model” constants as needed (Fig. 2, Box 2).
4.	Click “Add” (Fig. 2, Box 3) to add or “Remove” (Fig. 2, Box 4) to remove a “Compatible Solute” to the selected “Suspended Solid Sorbent”.
To remove a component:
1.	Select a component from dropdown (Fig. 1, Box 1,2).
2.	Click “Remove”.

Notes for all Components:

* The name of the component cannot be changed once added; to change the name of a component, remove then recreate the component.
* The symbol of components is automatically set by MAGMA and cannot be modified.

Notes for Biological Components:

* Biological components can only exist in the Liquid phase.

Notes for Chemical Components:

* Chemical components can partition into the Liquid, Gas, and Suspended Solid Sorbent phases.
* To modify molecular weight, density, and heat capacity, follow the steps in “To modify a component”.
