# Known issues and limitations
For general issues identified and planned to be fixed see [the issue page](https://github.com/BuroHappoldEngineering/Robot_Toolkit/issues).

There are some known limitations with the Robot object model that might make some information get lost when pushing to the software. The known limitations are outlined below.

### Bars
Missing properties:
- Name

### Node Constraints
Missing properties:
- Translation and Rotation (X, Y, Z) properties will all be set to 'Fixed' (even 'Spring'!). Only property 'Free' will be set to 'Spring'

### Section Property
- Name. Some names sometimes gets changed slightly. (CHS 33.7x**4.0** => CHS 33.7x**4** etc.)
- Some section property values gets changed slightly 

### Material
- Material assigned to a bar is completely lost. 

### Releases
Missing properties:
- Name
- ReleaseTypes: Fixed, FixedNegative, FixedPositive, Free

### FEMesh
_Not Implemented_

### Panel Planar
Missing properties:
- Name
- PanelType (Always returned as 'Slab') 

