MAGMA provides a graphical user interface designed to simplify the process of fitting models to experimental data with nonlinear regression. Nonlinear regression is performed using the “Regression” Tab and associated sub-windows.

![image](https://github.com/user-attachments/assets/6f07ab3f-47dc-44a5-a941-82dd66db7996)
 
Fig. S7: MAGMA “Regression” Tab.

# Importing Data
MAGMA can accept spreadsheet (.xlsx, .csv file extensions) files for data import. Each column will be recognized as a data series; for example, it is recommended that time series data be provided such that each subsequent observation is a row, and that each data series (i.e., measured experimental variables, e.g., time, biomass concentration, substrate concentration, etc.) is a column. MAGMA can accept spreadsheet files with multiple sheets; the user can select which sheet to import data from. The user can also select which data series (columns) to import from a given sheet. To import data, click the “Import Data” button (Fig. S7, Box 1); a sub-window will appear with all necessary functionality to properly import experimental data into MAGMA.

# Selecting Parameters to be Varied in Regression
Parameters Varied in Regression (PVR) are model parameters that the nonlinear regression solvers will vary to fit the model to experimental data. In many cases, attempting to fit a model by varying all model parameters causes the regression problem to have too many degrees of freedom (DoF) (also known as an “underdetermined” problem). The results of underdetermined problems may include an “overfitted” model, meaning the model is too specific to the training data (experimental data used to perform regression) and not generalizable to conditions other than the training data (see Section 3.5.). While increasing the number of data series (measured experimental variables) can decrease the DoF of the regression problem, often it can be difficult to obtain enough data series to properly constrain problems with many PVR. MAGMA enables the user to “register” (select) model parameters as PVR, while “unregistered” parameters are held constant. The most appropriate combination of PVR depends on the model and available training data, and in nonlinear systems it can be difficult to predict the PVR combination that provides the most useful well-determined model. MAGMA’s interface enables the user to easily “guess-and-check” to find the best PVR combination for their application, by repeatedly updating the PVR list, running regression, and observing the regression quality.

Registering and Unregistering PVR:
1. Select the component whose model function contains the parameter of interest (Fig. S7, Box 2).
2. Select the parameter of interest (Fig. S7, Box 3).
3. Click the “Add” or “Remove” button to register and unregister PVRs, respectively (Fig. S7, Box 4).

# Initial Parameter Guesses
In regression problems, the initial guesses for parameter values can have a significant impact on the parameter estimation results and quality. The user can set the initial guesses for parameters varied in regression in two ways: 1. When the user registers a PVR (see "Selecting Parameters to be Varied in Regression"), the value of the parameter as it appears on the “Parameters” Tab at that time will be the initial guess for that PVR; 2. The user can modify the initial guess for parameter values using the regression solver specification sub-window (see "Regression Solver Specifications").

# Regression Solver Specifications

![image](https://github.com/user-attachments/assets/eb1658a9-b418-4c41-8759-f78b94fa11f2)

Fig. S8: MAGMA “Regression Specifications” window.
MATLAB provides a variety of nonlinear regression solvers, and each solver gives the user many options to control the solver behavior. MAGMA implements the MATLAB “lsqcurvefit” and “nlinfit” nonlinear regression solvers; additional details on the options for these specific solvers can be found on the MATLAB Documentation pages for these two solvers. The “Regression Specifications” window (Fig. S8) provides an interface to choose a nonlinear regression solver, set the options for that solver, and modify the initial guess values for PVRs. To open the “Regression Specifications” window, click the “Regression Specifications” button (Fig. S7).

# Performing Regression
Once all PVRs and regression specifications have been made, the regression problem can be solved by clicking the “Run Regression” button. Once the regression solver has completed its run, the plot on the “Regression” Tab (Fig. S7) will display the first series of training data (circles) and the fitted model to that data series. The user can then choose to plot other training data series with corresponding fitted models to graphically observe the quality of regression (Fig. S7, Box 1). The user can also save the individual or all regression-estimated values for the PVRs (Fig. S7, Box 2).

# Regression Analysis

![image](https://github.com/user-attachments/assets/ac0f3cf6-7b34-48c0-ae78-c7ca85d69bc9)

Fig. S9: MAGMA “Regression Analysis” window.
In MAGMA, regression analysis helps the user evaluate how well their model describes the training data (goodness-of-fit), and the quality of parameter estimations from the regression. Goodness-of-fit is a measure of how accurate the fitted model is to the training data. The metrics that MAGMA uses for goodness-of-fit are the normalized root mean squared error (NRMSE) and the coefficient of determination (R2) of the fitted model relative to the training data (as goodness-of-fit increases, NRMSE approaches 0 and R2 approaches 1). When the goodness-of-fit is low, the model may be “over-constrained”, meaning there is not enough flexibility (PVRs) for the regression solver to vary to make the model accurate to the training data. When goodness-of-fit is high, it means the model is accurate to the training data; however, in cases where a model is “overfitted”, meaning it is too specific to the training data (and non-generalizable to other conditions/datasets), the goodness-of-fit can also be high. 

To assess whether a model is overfitted, it can be useful to evaluate the PVR estimation confidence intervals (CI). MAGMA provides features to calculate the CIs for all PVRs in a regression problem. In overfitted problems, it is likely that one or more PVR CIs will contain the value 0 within its bounds; given the CI is of a sufficiently high confidence level, this means one or more of the PVR estimation values are not significantly different from 0 and that one or more of the PVRs in the problem may be unnecessary for the model to appropriately fit the training data (indicating an overfit model). To resolve this, the user can unregister one or more PVRs to decrease the DoF of the regression problem. A well fit model should have a high goodness-of-fit and PVRs that have estimated values significantly different from 0. MAGMA can also calculate model prediction CIs, to help users assess how useful the model predictions can be for new system conditions.
