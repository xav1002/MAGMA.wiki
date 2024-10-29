MAGMA utilizes MATLAB’s plotting features to generate plots of modeling results. MAGMA provides features for efficient specification of plot types and data that is present on plots. Once plots have been generated, the user can directly modify the styling with MATLAB’s plot interface. MAGMA can generate 2-dimensional (2D, scatter) and 3-dimensional (3D, surface) plots.

![image](https://github.com/user-attachments/assets/67ae5662-82da-41e4-9719-c9ed9d4e5742)
 
Fig. S12: MAGMA “Plot Customization” Tab while modifying a 2D plot.

Adding New Plots:
1. Click the “Add” button (Fig. S12, Box 1).
> A new plot will be initialized and set as the currently selected plot for modification.

Modifying Plot Titles:
1. Select the plot of interest by name with the “Plots” selector (Fig. S12, Box 2).
2. Input the appropriate plot title into the “Title” field (Fig. S12, Box 3).
> The title for the selected plot will automatically update.

Removing Plots:
1. Select the plot of interest by name with the “Plots” selector (Fig. S12, Box 2).
2. Click the “Remove” button (Fig. S12, Box 4).

Specifying Subplots:
A “subplot” is a standalone MATLAB window that displays one or more plots. The existing subplots are listed in the “Subplot” selector next to the “Add Subplot” and “Remove Subplot” buttons (Fig. S12, Box 5), and the number of plot rows and columns in each can be edited by the corresponding selectors (Fig. S12, Box 6). The subplot that each plot appears in can then be modified using the selectors in Fig. S12, Box 7.

Adding and Removing Variables on Plot Axes:
1. Select the plot of interest by name with the “Plots” selector (Fig. S12, Box 2).
2. Select the axis of interest in the “Axis Specification” panel (Fig. S12, Box 8).
> For 2D plots, 3 axis options are available: x-axis, left y-axis, and right y-axis.
> > The left and right y-axes can contain multiple variables.

> For 3D plots, 3 axis options are available: x-axis, y-axis, and z-axis.
> > The z-axis can contain multiple variables.
3. To add a variable to an axis:
> Select the desired variable in the left selection field (Fig. S12, Box 9).

> Click the “Add>>” button (Fig. S12, Box 10).
4. To remove a variable from an axis:
> Select the desired variable in the right selection field (Fig. S12, Box 11).

> Click the “<<Remove” button (Fig. S12, Box 12).

Setting Axes Display Limits:
1. Select the plot of interest by name with the “Plots” selector (Fig. S12, Box 2).
2. Select the axis of interest in the “Axis Specification” panel (Fig. S12, Box 8).
3. Enter appropriate display limits for the axis in the numerical fields in Fig. S12, Box 13.
> The user can also check the “Use Default Range” checkbox (Fig. S12, Box 14) to allow MAGMA to automatically determine the display limits for the axis.

Displaying and Downloading Plots:
1. In the “Select Plots” selection field (Fig. S12, Box 15), select the plots that should be displayed or downloaded.
2. Select a directory and file type for downloading plots to file (Fig. S12, Box 16).
3. Click the “Compile Model” button to run the simulation and display/download specified plots.

Specifying Plot “Hold”:
When the plot “hold” functionality (Fig. S12, Box 17) is enabled, the plot will not be cleared before displaying the new simulation output; this means that the output from the current simulation will be displayed together with the output from previous simulations on the same plot. When the plot “hold” functionality is disabled, the plot will be cleared before displaying the current simulation output. The plot “hold” is overridden when “Close Previous Plots” (Fig. S12, Box 18) is enabled; when enabled, this feature closes all existing plot windows and creates new plot windows (one for each subplot) for displaying the current simulation results.

Exporting Tabulated Simulation Results:
1. Select a directory and file name that MAGMA will export tabulated simulation results to (Fig. S12, Box 19).
2. Click the “Export Data” button.

# 2-Dimensional Plotting
Specifying Axis/Variable Units:
1. Select the plot of interest by name with the “Plots” selector (Fig. S12, Box 2).
2. Select the axis of interest in the “Additional Specifications” panel (Fig. S12, Box 20).
3. Input the appropriate units into the “Units” field (Fig. S12, Box 21).
4. Click the “Update” button in the “Additional Specifications” panel (Fig. S12, S22).

# 3-Dimensional Plotting

![image](https://github.com/user-attachments/assets/fdb3423d-e907-4159-a895-88c4ad0893fd)

Fig. S13: MAGMA “Plot Customization” Tab while modifying a 3D plot.
Plotting with Initial Conditions:
In cases where it is beneficial to visualize the effect of different initial conditions on simulation results, repeatedly editing initial conditions then running simulations to gather resulting trends can be inefficient. To streamline the process of generating plots showing simulation results at varying initial condition values for specified system variables, MAGMA includes a feature to generate 3D plots where the x- and/or y-axis are a range of initial condition values for a specified system variable. When this is the case, MAGMA will automatically run simulations for the required number of iterations to obtain simulation results for all specified initial condition values.

1. Select the plot of interest by name with the “Plots” selector (Fig. S13, Box 1).
2. Set the “Plot Dimensions” to “3-Dimensional” (Fig. S13, Box 2).
3. Add system variables to the appropriate axes.
> To specify the x- and y-axes as a range of initial conditions for a system variable, add the desired system variable from the selection field (Fig. S13, Box 3) that contains “~(IC)” in the name.
4. Specify the evaluation range and number of evaluation points for the axes that are ranges of system variable initial condition values.
> Select the axis of interest in the “Additional Specifications” panel (Fig. S13, Box 4).

> Input values for the “Lower Evaluation Limit”, “Upper Evaluation Limit”, and “Number of Evaluation Points (#Pts)” fields (Fig. S13, Box 5).

> Click the “Update” button (Fig. S13, Box 6).
5. Display or download plot(s) as previous described.

# Plot Style Specification
Plot styles cannot be specified directly with MAGMA; however, once the simulation has been run and plots displayed, the user can use MATLAB’s built-in plot styling editor to modify plot styles.
