BrgCalc {#bearing}
=====================
BrgCalc (Bearing Calculator) designs the bearing pad for an rectangular elastomeric bearing per AASHTO LRFD specification.

## Defining the Bearing
The bearing geometric properties, loads, and boundary conditions are defined in the input window. Parameters are used in both Method A and Method B analysis.

![](input.png)

For Method B, select **Use specified G (73 F)** and enter the specified elastomer shear modulus. New bearings start with a specified modulus of 165 psi. BrgCalc uses the specified value to calculate the minimum and maximum design moduli and checks it against LRFD 14.7.5.2. Select **Update** to apply the input to the report.

Older Method B files use their stored minimum and maximum values until you select **Use specified G (73 F)** and enter a value. For Method A, enter the minimum and maximum design values directly.

Files saved with a specified modulus include the calculated range for earlier versions. If an earlier version saves the file, reopening it uses that range as stored minimum and maximum values.

## Design Report
The design report includes the complete calculations leading to the results of the design. References to the AASHTO LRFD specification are included.

![](output.png)


