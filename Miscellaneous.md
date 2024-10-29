# Sharing MAGMA Simulations

![image](https://github.com/user-attachments/assets/18cf4bed-e876-49a6-b9df-3693e99b6987)

Fig. S14: MAGMA "Home" Tab.
Users can use the “Home” Tab to create new models (i.e., set MAGMA UI back to default to start creating a model from scratch), load models from files, and save models to files. MAGMA models are saved as JSON files to enable convenient sharing between users. The “Home” Tab provides the user text fields to input a name, description, and literature references for the model. The table (Fig. S14, Box 1) summarizes the biological and chemical components in the model.

# More on Unit Specifications
Maintaining proper system variable units and conversions is critical to creating useful models. In the “Components”, “Environment”, and “Mass Transfer” Tabs, the user is inputting conditions and properties of the model. Many of these inputs have important unit contexts; on these Tabs, MAGMA will automatically perform unit conversions for the user inputs. On the “Parameters” and “Plot Customization” Tabs, all unit-related user inputs are purely cosmetic; MAGMA will not perform unit conversions for these units. On the “Parameters” Tab, the purpose of inputting units is to help the user keep track of how each parameter fits into the greater context of the model. On the “Plot Customization” Tab, all unit inputs are for display on plots that MAGMA generates; these units also have no impact on the model simulation. 

# More on Mass Transfer Theory Utilized in MAGMA
In MAGMA, interphase mass transfer can only occur between the liquid and gas phases, and between the liquid and suspended solid phases. The mass transfer rate is modeled as being proportional to the mass transfer driving force of a component in the liquid phase. The driving force is defined as the difference between the **concentration of a component in the liquid phase and the liquid phase concentration of that component that would be in equilibrium with the partial pressure (for liquid-gas transfer) or concentration (for liquid-suspended solid sorbent transfer) of that component in the non-liquid phase.** The mass transfer rate is the product of the driving force and a mass transfer coefficient; the user can select how MAGMA defines these coefficients.
Equilibrium partitioning of components between the liquid and gas phases is modeled using Henry’s Law and the Ideal Gas Law. Henry’s Law constants for many chemicals are listed in the NIST Webbook [1]; MAGMA’s Henry’s Law specification interface is designed to be used with the NIST Webbook tabulations of Henry’s Law constants. Equilibrium partitioning of components between the liquid and suspended solid sorbent phases is modeled with either a simple portioning coefficient (constant ratio of equilibrium concentrations) or with the Freundlich’s Adsorption Model [2]. MAGMA does not provide empirical parameters for partitioning coefficients and Freundlich’s Adsorption Model; the user must input the parameters to define these equilibrium partitioning models.
The user can define the interphase mass transfer kinetics of a component in multiple ways: 1. Define mass transfer kinetics based on the overall liquid phase mass transfer coefficient ($K_L$) and the liquid phase mass transfer driving force (described above); 2. Define mass transfer kinetics based on the overall liquid phase capacity coefficient ($K_L a$) and the liquid phase mass transfer driving force. Eq. 1 and 2 exemplify the mass transfer kinetic equations that model transfer of a component between the liquid and gas phases.

Equation 1: $\frac{dC_L}{dt} = K_L∙\frac{A}{V_L}∙(C_{G,eq}-C_L)$

Equation 2: $\frac{dP_G}{dt} =\frac{R∙T}{V_G∙MW}∙K_L∙A∙(C_L-C_{G,eq})$

Where: $K_L$ is the overall liquid phase mass transfer coefficient, A is the interfacial area between the phases, $C_{G,eq}$ is the liquid phase concentration that would be in equilibrium with the concentration (or partial pressure) in the non-liquid phase, $C_L$ is the concentration in the liquid phase, $\frac{dC_L}{dt}$ is the ROC of a component’s concentration in the liquid phase due to interphase mass transfer, and $V_L$ is the volume of the liquid phase, $\frac{dP_G}{dt}$ is the ROC of a component’s partial pressure in the gas phase, R is the universal gas constant $8.314∙10^{-5}$, $T$ is the temperature of the system, $V_G$ is the volume of the gas phase, and MW is the molecular weight of the component being transferred.
MAGMA utilizes Eq. 2 and 4 as the functions that govern the rate of liquid phase concentration and gas phase partial pressure change because of interphase mass transfer.
The $K_L a$ is defined as the quantity of mass that is transferred per time, per volume of the liquid phase, per magnitude of liquid phase driving force. Eq. 3 and 4 express the ROC functions of liquid phase component concentration and gas phase partial pressure with $K_L a$ (Eq. 1 and 2 did the same with $K_L$).

Equation 3: $\frac{dC_L}{dt} = K_L a∙(C_{G,eq}-C_L)$

Equation 4: $\frac{dP_G}{dt} = \frac{R∙T}{V_G∙MW}∙K_L a∙V_L∙(C_L-C_{G,eq})$

Interphase mass transfer functions between the liquid and suspended solid sorbent phases are based on the same principles as liquid-gas mass transfer. Eq. 5 and 6 display the ROC functions for a component in the suspended solid phase due to mass transfer with the liquid phase; Eq. 5 is based on $K_L$, and Eq. 6 is based on $K_L a$.

Equation 5: $\frac{dC_S}{dt} = K_L∙\frac{A}{V_S} ∙(C_L-C_{S,eq})$

Equation 6: $\frac{dC_S}{dt} = K_L a∙\frac{V_L}{V_S}∙(C_L-C_{S,eq})$

Where: $\frac{dC_S}{dt} is the ROC of a component’s concentration in suspended solid sorbent phase “S”, $K_L$ is the overall mass transfer coefficient between the liquid phase and phase “S”, $A$ is the interfacial area between the liquid phase and phase “S”, $V_S$ is the volume of phase “S”, $C_L$ is the component’s concentration in the liquid phase, $C_{S,eq}$ is the liquid phase concentration that would be in equilibrium with the concentration in phase “S”, $K_L$ a is the overall liquid phase capacity coefficient for mass transfer of the component between the liquid phase and phase “S”, and $V_L$ is the volume of the liquid phase.

In summary, MAGMA would utilize Eq. 1-6 (depending on the phases that mass is transferring between) to represent the ROC of component concentration or partial pressure in a phase due to interphase mass transfer.

# MAGMA Console                                                                                                         
The MAGMA console provides the user with status updates whenever the user makes an action. Near the bottom of the main MAGMA window, there are console control buttons. Click the “Clear Console” button to clear all existing text in the console. Click the “Show Console” or “Hide Console” button to toggle the visibility of the console. The “Console Active” and “Console Inactive” button toggles whether the console will appear with messages after critical user inputs or after warnings are generated.

# ChatGPT-4o Data Tabulation Workflow

![image](https://github.com/user-attachments/assets/ae93a5c3-9183-45dc-97e1-cd8925165a4c)

Fig. S15: Schematic of ChatGPT-4o data tabulation and MAGMA model fitting workflow. Data from published figures can be interpreted and tabulated using ChatGPT-4o; tabulated data can be inputted to MAGMA to fit kinetic models.

Currently, the ChatGPT-4o data tabulation and MAGMA model fitting workflow requires many instances of user intervention at intermediate steps in the process. MAGMA cannot develop kinetic models based purely on tabulated data input; model components, ROC functions, and other specifications must be defined by the user. Additionally, MAGMA has not yet implemented an automated ChatGPT-4o figure reading feature; users must input images of published figures to ChatGPT-4o to obtain tabulated data. Future development goals include automating reading of published literature and the model development workflow so that MAGMA can accept a set of literature and return fitted kinetic models without any user intervention in intermediate steps.

# Case Study 2: Analysis of Effect of Dilution Rate on Steady-State Concentration Profiles
Additional details for the continuous culture simulation based on case study 2 (RPET example) are provided. Equations 13-15 (corresponding to Eq. 13-15 in main article) show how the governing equations are modified from case study 2 to simulate continuous culture (see bolded terms). These equations correspond to the results shown in Fig. 4D in the main article.

RPET Biomass Concentration [OD600], Equation 13:

$\frac{dX_1}{dt} = μ_{max_{1}} X_1 \left(\frac{C_1}{K_{1_1}+C_1}\right)+μ_{max_{2}} X_1 \left(\frac{C_2}{K_{1_{2}}+C_2}\right)-k_d X_1+\frac{\dot V}{V} (X_{1_{in}}-X_1)$

TPA Concentration [mM], Equation 14:

$\frac{dC_1}{dt} = -Y_{1_{1}} μ_{max_{1}} X_1 \left(\frac{C_1}{K_{1_{1}}+C_1}\right)+\frac{\dot V}{V} (C_{1_{in}}-C_1)$

EG Concentration [mM], Equation 15:

$\frac{dC_2}{dt} = -Y_{1_{2}} μ_{max_{2}} X_1 \left(\frac{C_2}{K_{1_{2}}+C_2}\right)+\frac{\dot V}{V} (C_{2_{in}}-C_2)$
 
