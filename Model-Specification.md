# Model Components
The first step in creating kinetic models for biochemical reaction/bioreactor systems is to define the biological and chemical components that are relevant to the phenomena of interest within the system.

![image](https://github.com/user-attachments/assets/4100f421-0e36-4321-965f-d3acecdac4d5)

Fig. S1: MAGMA “Components” Tab.
To define a new component:
1. Enter a valid name (see below) for the component (Fig. S1, Boxes 1,2).
2. Input an initial concentration value and unit (Fig. S1, Boxes 3,4).
3. Click “Add/Update”.
To modify a component:
1. Select a component from dropdown (Fig. S1, Boxes 1,2).
2. Modify the initial concentration value and/or unit (Fig. S1, Boxes 3,4).
3. Click “Add/Update”.
To modify the Liquid-Gas equilibrium specification for chemical components:
1. Select a component from dropdown (Fig. S1, Box 2).
2. Toggle component partitioning into the Gas phase by toggling the “Volatile” box (Fig. S1, Box 5).
3. If component can partition into Gas phase, input the appropriate Henry’s Law constants (constants can be obtained via the NIST Webbook [1]).
4. Click “Add/Update”.
To set a component as a “Suspended Solid Sorbent”:
1. Select a component from dropdown (Fig. S1, Box 2).
2. Change the chemical “Type” to “Suspended Solid Sorbent” (Fig. S1, Box 6).
3. Click “Add/Update”.

![image](https://github.com/user-attachments/assets/3da14b6f-f3b7-4f69-85bd-64d90eb8d13d)

Fig. S2: Specification of Suspended Solid Sorbent Equilibrium Models.

To modify the Liquid-Suspended Solid Sorbent equilibrium specification for chemical components:
1. Select a component of type “Suspended Solid Sorbent” from dropdown (Fig. S2, Box 1).
2. Select the appropriate “Compatible Solute” and “Sorption Equilibrium Model”.
3. Input “Sorption Equilibrium Model” constants as needed (Fig. S2, Box 2).
4. Click “Add” (Fig. S2, Box 3) to add or “Remove” (Fig. S2, Box 4) to remove a “Compatible Solute” to the selected “Suspended Solid Sorbent”.
To remove a component:
1. Select a component from dropdown (Fig. S1, Box 1,2).
2. Click “Remove”.

Notes for all Components:

* The name of the component cannot be changed once added; to change the name of a component, remove then recreate the component.
* The symbol of components is automatically set by MAGMA and cannot be modified.

Notes for Biological Components:

* Biological components can only exist in the Liquid phase.

Notes for Chemical Components:

* Chemical components can partition into the Liquid, Gas, and Suspended Solid Sorbent phases.
* To modify molecular weight, density, and heat capacity, follow the steps in “To modify a component”.

# Environmental Conditions
Environmental conditions such as bioreactor geometry, incident light intensity (light intensity at surface of photobioreactor), and initial temperature/pressure/culture volume, etc. can be defined in the “Environment” tab. This tab also enables specification of the light attenuation model.

![image](https://github.com/user-attachments/assets/3f08f1d2-83bd-496d-a5c5-43a4f8eeec44)

Fig. S3: MAGMA “Environment” Tab.

Specifying Model Runtime, Initial Temperature, Initial Pressure, Initial Culture Volume, Initial pH:
1. Select the parameter of interest from the “Parameter” dropdown (Fig. S3, Box 1).
2. Input desired value for the parameter of interest (Fig. S3, Box 2).
3. Click either of the “Update” buttons.

Specifying Incident Light Intensity:
1. Input a value for incident light intensity into “I_0 (t)” field (Fig. S3, Box 3).
2. The incident light intensity can be a numerical constant (e.g., “1000”), or a function of the variable “t” (e.g., “500*sin(t*pi/24)” results in an incident light intensity function of I_0 (t)=500sin⁡(π/24 t)).
3. Click either of the “Update” buttons.

Specifying Bioreactor Geometry:
1. Select a Bioreactor Geometry (Fig. S3, Box 4).
2. Specify all relevant dimensions; based on the Bioreactor Geometry selection, MAGMA will provide input fields for all necessary dimensional specifications.
3. Click either of the “Update” buttons.

Specifying Light Attenuation Models:
1. Select a Light Attenuation Model (Fig. S3, Box 5). The function representing the model will be displayed upon selection.
2. Select the biological and/or chemical component(s) in the liquid phase that will have a light attenuation effect.
> E.g., if only “Biological Components” is checked, then the average light intensity will only be a function of bioreactor geometry and biomass concentration; if “Chemical Components (Liquid Phase)” is also checked, then the average light intensity will be a function of bioreactor geometry and biomass and chemical concentration.
3. Click either of the “Update” buttons.

Notes:
* The environmental parameters are summarized in the table (Fig. S3, Box 6).
* A schematic of the selected Bioreactor Geometry is displayed upon geometry selection (Fig. S3, Box 7).
* Average light intensity: light intensity averaged over the geometry of the photobioreactor.

# Input/Output Mass Flow Streams and Mass Transfer Kinetics
MAGMA enables users to define mass flow streams entering and exiting the bioreactor system boundary. Adding flow streams to a model enables simulation of fed batch and continuous bioreactor systems. During simulation, MAGMA assumes premixing of all mass input streams prior to the bioreactor system; thus, all input streams specified by the user will effectively be mixed into one combined stream to be inputted into the bioreactor. The composition of mass output streams will be equal to that of the well-mixed bioreactor. Currently, the flowrates of all streams are defined prior to simulation and cannot be adjusted during simulation (i.e., stream flowrates are constant and cannot be a function of any system variables).

MAGMA enables users to define interphase mass transfer functions for chemical components that exist in multiple phases (e.g., CO_2 may exist in the aqueous and gas phases). The phases that chemical components exist in, and the equilibrium phase partitioning definitions are specified on the “Components” Tab; mass transfer kinetic expressions for relevant components across phase boundaries are defined in the “Mass Transfer” Tab. For more details on the theoretical basis for the mass transfer expressions used in MAGMA, see "Miscellaneous"=>"More on Mass Transfer Theory Utilized in MAGMA".
 
![image](https://github.com/user-attachments/assets/3f1b0aa2-aa6a-427d-95e8-4d70047b901d)

Fig. S4: MAGMA “Mass Transfer” Tab.

Adding New Mass Flow Streams:
1. Select the direction and phase of the stream with the “Stream Type” selector (Fig. S4, Box 1).
> For streams containing suspended solid sorbents, use the “Liquid” phase.
2. Enter a name for the new stream (Fig. S4, Box 2), and click the “Add” button.
> If no name is specified (i.e., the “Stream Name” selector is empty or contains the name of another stream), then MAGMA will utilize a generic name for the new stream.
> Once the new stream is displayed in the stream table, it has been successfully added.

Modifying Mass Flow Stream Properties:
1. Select the direction and phase of the stream of interest with the “Stream Type” selector (Fig. S4, Box 1).
2. Select the name of the stream of interest with the “Stream Name” selector (Fig. S4, Box 2).
3. Select the stream solvent type (Fig. S4, Box 3).
> For liquid streams, the solvent will either be “Water” (default) or one of the suspended solid sorbent components.
> For gas streams, there is no solvent.
4. Select the stream flowrate (Fig. S4, Box 4).
> For liquid streams, this is defined as a volumetric flowrate.
> For gas input streams, this is defined as a mass flowrate.
> For gas output streams, this is defined as a rate of change of pressure within the bioreactor system.
5. Specify the stream composition (Fig. S4, Box 5).
> For liquid input streams, this is defined as a concentration (mass per volume) for each solute component in the stream.
> For gas input streams, this is defined as a mass fraction for each solute component in the stream.
> If mass fraction values greater than 1 are specified, MAGMA will normalize the mass fraction specifications with the sum of all mass fraction values.
> Output stream compositions are dependent on the composition of liquid, gas, and suspended solid sorbent phases within the bioreactor; thus, the user cannot directly specify these values.

Removing Mass Flow Streams:
1. Select the direction and phase of the stream of interest with the “Stream Type” selector (Fig. S4, Box 1).
2. Select the name of the stream of interest with the “Stream Name” selector (Fig. S4, Box 2).
3. Click the “Remove” button.

Specifying Interphase Mass Transfer Kinetics:
1. Select the chemical component that will transferring between phases (Fig. S4, Box 6).
2. Select Phase A (Fig. S4, Box 7).
3. Select Phase B (Fig. S4, Box 8).
4. Select the mass transfer kinetic expression (Fig. S4, Box 9).
5. Click the “Update” button.

Notes for Interphase Mass Transfer Kinetics Specification:
* The mass transfer function selected in Step 4 will define the rate of change of concentration of the chemical component in Phase A due to mass transport between Phase A and Phase B.
* Defining the mass transfer kinetic for a given Phase A/Phase B pair only defines the rate of change of a component’s composition within Phase A; to define the rate of change of a component’s composition within Phase B, the original Phase A and B must be swapped, and the mass transfer function defined. For example, if CO_2 transfers between the liquid and gaseous phases, the user must define the mass transfer function for CO_2 with the liquid phase as Phase A and the gas phase as Phase B, then define the mass transfer function for CO_2 with the gas phase as Phase A and the liquid phase as Phase B. The user also has the option to only define the mass transfer function for a single phase; however, this then may cause issues with mass balance.

# Biochemical Reactions
MAGMA enables users to customize the rate of change functions for biochemical reactions and biomass growth in the liquid phase. To assist with the specification of these reaction rate functions, MAGMA provides a table of system variables (including biological/chemical component concentrations, bioreactor environmental conditions, etc.) that can be used to define reaction rate functions. MAGMA also has a built-in library of biological growth models that the user can use to complex biomass growth rate equations that are functions of other system variables. As the user modifies reaction rate functions, MAGMA will pretty-print the user’s input for ease of reading. The user may desire to reuse a common expression in multiple reaction rate functions in the system; MAGMA allows the creation of “helper functions” that can define a large expression as a short symbol, allowing the user to create more concise reaction rate equations and reduce opportunities for user error.

![image](https://github.com/user-attachments/assets/95ef8c45-d608-4cfe-961c-3551ff2c2f64)
 
Fig. S5: MAGMA “Reactions” Tab.
Specifying Rate Functions for Biochemical Reactions and Biomass Growth:
1. Select the component of interest (Fig. S5, Box 1).
2. Input mathematical expressions to define the rate of change of component concentration (Fig. S5, Box 2).
> The rate of change can be defined using the system variable symbols listed in the table (Fig. S5, Box 3).
> Expressions in the pre-built library can be added by selecting the desired expression and clicking the “Add Expression” button (Fig. S5, Box 4).
> The pre-built reaction rate library can be accessed with the “Open Expressions Reference” button.
3. To save the reaction rate functions specified, click the “Update” button in the “Edit Functions” panel (Fig. S5, Box 5).

Adding a New Helper Function:
1. Click the “Add New” button in the “Helper Functions” Panel.
2. Input the helper function name (Fig. S5, Box 6), symbol (Fig. S5, Box 7), and function value (Fig. S5, Box 8).
3. Click the “Update” button in the “Helper Functions” panel.

Note:
* The helper function symbol will show up in the system variable symbol table as a symbol that can be used to define reaction rate functions. The helper function value can also contain system variable symbols.

Deleting a Helper Function:
1. Select the helper function of interest from the helper function selector (Fig. S5, Box 9).
2. Click the “Remove” button in the “Helper Functions” panel.

# Specifying Model Parameter Values
When constructing reaction rate functions, the user can input custom symbols representing parameters. Any symbols (alphabetical characters) inputted to function values that do not match system variable symbols will be recognized by MAGMA as constant parameters and compiled into tables in the “Parameters” Tab, where the user can define values for each parameter.

![image](https://github.com/user-attachments/assets/360191f5-c488-457f-9259-2c2998a6dcb2)

Fig. S6: MAGMA “Parameters” Tab.

Modifying Parameter Name, Value, and Units:
1. Select the component that the parameter of interest is relevant to (Fig. S6, Box 1).
2. Select the parameter by symbol or number (Fig. S6, Box 2).
3. Input values for the parameter name, value, and units (Fig. S6, Box 3).
4. Click the “Update” button.

Note:
* Some functions contain parameters that are set automatically by MAGMA and cannot be modified; for these parameters, the “Editable” column will be false.
