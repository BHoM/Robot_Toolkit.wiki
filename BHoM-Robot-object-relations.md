The following outlines what BHoM type that corresponds to each of the Robot types supported

## Elements

|BHoM type | Robot type | Notes | Implementation |
|:-----------|:----------|:---------|:---|
| Bar  | Bar | | <ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| Node | Node | | <ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| FeMesh |  |  | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| RigidLink | Rigid Link  | BHoM - Robot relation: XtoX - UX; YtoY - UY; ZtoZ - UZ; XXtoXX - RX; YYtoYY - RY; ZZtoZZ - RZ | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| Panel | Panel | | <ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[ ] Delete </li></ul>  | 
| Surface | _NotSupported_ | The Robot adapter can not currently handle free-form panels as surfaces. Try meshing the surface and turn it into an FEMesh before pushing to Robot. | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 

## Properties

|BHoM type | Robot type | Notes | Implementation |
|:-----------|:----------|:---------|:---|
| IMaterialFragment | Material | see [Materials](#Materials) for more details |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| SteelSection | Standard or Parameteric Section | see [Section Properties](#Section-Properties) for more details | <ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| ConcreteSection | Parametric Section  | see [Section Properties](#Section-Properties) for more details |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| ExplicitSection | _NotImplemented_ | |<ul><li>[x] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| CableSection | _NotImplemented_ |  |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| CompositeSection | _NotSupported_ | |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| ConstantThickness | Thickness - Homogeneous | | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| LoadingPanelProperty | Cladding | | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| Waffle | Thickness - Orthotropic | | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| Ribbed | Thickness - Orthotropic | | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| LinkConstraint | Rigid Link Condition | | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 

### Materials
|BHoM type | Robot type | Robot material type | Notes | Implementation |
|:-----------|:----------|:---------|:---------|:---|
| Steel | Material | Steel | |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| Concrete | Material | Concrete | |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| Aluminium | Material | Aluminum | |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| Timber | Material | Timber | <ul>Due to limitations in the Material model for orthotropic Timber materials in Robot, the following assumptions have been made when converting the BHoM material to Robot:<li> Youngs modulus is set to the x-component of the vector in the BHoM material.</li><li> Youngs modulus transversal is set to the average of the y and z-component of the vector in the BHoM material</li><li>The ShearModulus (G) is set to the average value of all components of the vector in the BHoM material</li><li>The Thermal Expansion Coefficient is set to the x-component of the vector in the BHoM material</li><li> Poissons Ratio is ignored for timber materials.</li></ul> |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  |
| GenericIsotropicMaterial | Material | Other | |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| GenericOrthotropicMaterial | Material | Other | Robot does not support generic orthotropic materials. Material pushed will be treated as an isotropic material, only taking the x-component of the values into acount. This means the y and z-components of the vectors for YoungsModulus, ShearModulus, PoissonsRatio and ThermalExpansionCoeff will be ignored. |<ul><li>[x] Create</li><li>[ ] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 

### Section Properties

When pushing a section property, the adapter first tries to create a standard section based on the name of the section. Which of the section data bases that will be used depends on the [RobotConfig](https://github.com/BuroHappoldEngineering/Robot_Toolkit/wiki/Robot-specific-adapter-features#databasesettings). Bear in mind here that this will trump the numerical parameters of the section, that is, if the Section Name is equivalent to a standard section in Robot, the geometrical properties of the section being pushed will be ignored. 

#### Steel profiles

If a matching Standard section can't be found the following parametric section will get created. Note that some properties such as
- Corner, toe and fillet radii
- Weld size

will be lost when creating these parametric sections.

|BHoM Type | Robot Type | Notes | Implementation |
|:---|:---|:---|:---|
| AngleProfile | _NotSupported_ | This section can be created but is not fully supported by Robot. The section can be displayed but will have section constants set to 0 |<ul><li>[x] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BoxProfile |  Rectangular  |   |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| ChannelProfile |  C-Shape  |   |<ul><li>[x] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| CircleProfile|  Tube - Solid  |   |<ul><li>[x] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| FabricatedBoxProfile | Box-III  |   |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| FabricatedISectionProfile | I-monosymmetric  |   |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul> |
| GeneralisedFabricatedBoxProfile |  Box-III  |   |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  |
| ISectionProfile|  I-bisymmetric  |   |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| RectangleProfile | Rectanular - Solid  |   |<ul><li>[x] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  |  
| TSectionProfile |  T-Shape  |   |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| TubeProfile |  Tube - Holow  |   |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| _All other profiles_ |  _NotSupported_  | Area, moment of inertia and other properties will still be assigned as a custom section |<ul><li>[x] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 

#### Concrete profiles

The following concrete profiles are supported in robot:  

|BHoM Type | Robot Type | Notes | Implementation |  
|:---|:---|:---|:---|  
| RectangleProfile | Rectangular |  |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  |  
| CircleProfile | Circular |  |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  |  
| FabricatedISectionProfile | I-monosymmetric |  |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  |
| ISectionProfile | I-bisymmetric |  |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  |  
| TSectionProfile | T-Shape |  |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| _All other profiles_ |  _NotSupported_ or _NotImplemented_ | Area, moment of inertia and other properties will still be assigned as a custom section |<ul><li>[x] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 

## Loading

|BHoM Type | Robot Type | Notes | Implementation |
|:-----------|:----------|:---------|:---|
| Loadcase | Load Case | Loadcase can not have the same number as any other load case or load combination | <ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| LoadCombination | Load Case Combination | Load combination can not have the same number as any other load case or load combination | <ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| GravityLoad | Self-weight | | <ul><li>[x] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| PointLoad | Nodal Force | | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| PointDisplacement | Imposed displacement |  | <ul><li>[x] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul> | 
| PointAcceleration | Imposed acceleration | | <ul><li>[x] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| PointVelocity | Imposed velocity || <ul><li>[x] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BarUniformlyDistributedLoad | Uniform load/Uniform Moment | If both the Force and Moment vector has been set, two loads will be created in Robot for one BHoM load. | <ul><li>[x] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BarVaryingDistributedLoad | Trazoidel load (2p/3p/4p) | | <ul><li>[x] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BarPointLoad | Bar Force |  | <ul><li>[x] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BarPrestressLoad | Dilatation |  | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BarTemperatureLoad | Thermal load |   | <ul><li>[x] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| AreaUniformalyDistributedLoad | Planar load |   | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| AreaTemperatureLoad | _NotSupported_ | | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| GeometricalLineLoad | Linear Load 2p | | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  |
| ContourLoad | Planar load on contour | | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  |

## Results

|BHoM Type | Robot Type | Default Axis |Notes | Implementation |
|:-----------|:----------|:---------|:---|:---|
| NodeReaction |   | Global | | <ul><li>[x] Read </li></ul>  | 
| NodeDisplacement |   | Global | |  <ul><li>[x] Read </li></ul>  | 
| BarForce |   | Local | |  <ul><li>[x] Read </li></ul>  | 
| BarDisplacement |   | Global | |  <ul><li>[x] Read </li></ul>  | 
| BarDeformation |   | Local | |  <ul><li>[x] Read </li></ul>  | 
| BarStress |   | Local | |  <ul><li>[x] Read </li></ul>  | 
| BarStrain |   | Local | |  <ul><li>[ ] Read </li></ul>  | 
| MeshStress |   | Local |  |  <ul><li>[x] Read </li></ul>  | 
| MeshForce |   | Local |  |  <ul><li>[x] Read </li></ul>  |
| MeshVonMises |   | Local |  |  <ul><li>[x] Read </li></ul>  |
| MeshDisplacement |   | Global |  |  <ul><li>[x] Read </li></ul>  |
| GlobalReactions |   | Global |   |  <ul><li>[x] Read </li></ul>  | 
| ModalDynamics |   | - | |  <ul><li>[ ] Read </li></ul>  | 
