For general issues identified and planned to be fixed see [the issue page](https://github.com/BuroHappoldEngineering/Robot_Toolkit/issues).

There are some known limitations with the Robot object model that might make some information get lost when pushing to the software. The known limitations are outlined below.

It is important that **all unique** section properties, materials, constraints and releases have a **unique name**, to be able to push all objects to Robot. Objects with the same name will be treated as the same object.

### Nodes
Missing Properties:
- Name  

[Node constraints](#Node-Constraints) below

### Bars
Missing properties:
- Name  

[Bar releases](#Bar-Releases), [materials](#Materials) and [Section properties](#Section-Properties) below

### Panel
Missing properties:
- Name

### FEMesh


### Material
Note that Robot will try to use pre-existing materials if name of the assigned material matches the name of a material in Robot. 

#### Steel
Missing properties:
- YeildStress
- UltimateStress
- EmbodiedCarbon

#### Concrete
Missing properties:
- CylinderStrength
- CubeStrength
- EmbodiedCarbon

**All other materials not yet supported!**

### Section Property
When pushing a section property, the adapter first tries to create a standard section based on the name of the section. Which of the section data bases that will be used depends on the RobotConfig. Read the [robot object relations page](https://github.com/BuroHappoldEngineering/Robot_Toolkit/wiki/BHoM-Robot-object-relations#section-properties) for more details.  
Missing properties:
- Corner, toe and fillet radii
- Weld size
- Reinforcement (On concrete sections)

Limitations:
- Name. Some names sometimes gets changed slightly due to matching with pre-existing sections from the database. (CHS 33.7x**4.0** => CHS 33.7x**4** etc.)
- Area and other related constants might get slightly changed due to the above mentioned missing radii and weld size properties

### Surface Property
Limitations:
- PanelType (Always set to 'Slab')

### Node Constraints
Limitations:  
- Available DOF Types: Free, Spring, Fixed

### Bar Releases
Missing properties:
- Name  

Limitations:  
- Available DOF Types: Free, Spring, Fixed

### Rigid Links
While BHoM `LinkConstraint` implements 12 different constraint types (`XtoX XtoYY XtoZZ XXtoXX YtoXX YtoY YtoZZ YYtoYY ZtoXX ZtoYY ZtoZ ZZtoZZ`), RobotOM only implements 6 in the `IRobotNodeRigidLinkData` (`RX RY RZ UX UY UZ`).
