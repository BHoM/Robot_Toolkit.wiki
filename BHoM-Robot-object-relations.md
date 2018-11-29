The following outlines what BHoM type that corresponds to each of the Robot types supported

## Elements

|BHoM type | GSA type | Notes | Implementation |
|:-----------|:----------|:---------|:---|
| Bar  | Bar | | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[x] Delete </li></ul>  | 
| Node | Node | | <ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| FeMesh |  |  | <ul><li>[ ] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| RigidLink | Rigid Link  |  | <ul><li>[x] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| PanelPlanar | Panel | | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 

## Properties

|BHoM type | GSA type | Notes | Implementation |
|:-----------|:----------|:---------|:---|
| Material | Material |  |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| SteelSection | Standard or Parameteric Section | see [Section Properties](#Section-Properties) for more details | <ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| ConcreteSection | Parametric Section  | see [Section Properties](#Section-Properties) for more details |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| ExplicitSection | _NotImplemented_ | |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| CableSection | _NotImplemented_ |  |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| CompositeSection | _NotSupported_ | |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| ConstantThickness | Thickness - Homogeneous | | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| LoadingPanelProperty | Cladding | | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| Waffle | Thickness - Orthotropic | | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| Ribbed | Thickness - Orthotropic | | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| LinkConstraint | Rigid Link Condition | | <ul><li>[x] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 

## Section Properties

When pushing a section property, the adapter first tries to create a standard section based on the name of the section. Which of the section data bases that will be used depends on the [RobotConfig](https://github.com/BuroHappoldEngineering/Robot_Toolkit/wiki/Robot-specific-adapter-features#robotconfig). Bear in mind here that this will trump the numerical parameters of the section, that is, if the Section Name is equivalent to a standard section in Robot, the geometrical properties of the section being pushed will be ignored. 

If the creation of a catalogue section fails the toolkit will do slightly different things, depending on the section property used. 

- Explicit and Cable sections will be turned into explicit section (EXP)
- Concrete and Steel sections will be turned into Standard Section (STD)

For the standard sections (STD) some properties will be ignored. This will be true for both creating and reading, these properties are:
1. Any corner, fillet or toe radius
1. Any weld size

As the catalogue name will differ from code to code, only the STD representation is shown in the table below. As stated above, the ignored properties in the notes does not apply to the catalogue sections.

|BHoM Type | GSA Type | Notes | Implementation |
|:---|:---|:---|:---|
| AngleProfile | STD R | Toe and fillet radius ignored |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| BoxProfile | STD RHS | Inner and outer corner radius ignored |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| ChannelProfile | STD CH | Toe and fillet radius ignored |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| CircleProfile| STD C ||<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| FabricatedBoxProfile | STD RHS | 1. GSA does not support different flange thicknesses. If different an error will be thrown <br> 2. Weld size ignored </br> |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| FabricatedISectionProfile | STD I <br> STD GI </br>| 1. STD I for equal flange sections, STD GI for others <br> 1. Weld size ignored </br> |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| FreeFormProfile | _NotImplemented_ |  |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| GeneralisedFabricatedBoxProfile | _NotImplemented_ | |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| ISectionProfile| STD I | Toe and fillet radius ignored |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| KiteProfile | _NotSupported_  |  |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| RectangleProfile | STD R | Corner radius ignored |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| TSectionProfile | _NotSupported_ | |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| TubeProfile | STD CHS | |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| ZSectionProfile | _NotSupported_ | |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 

## Loading

|BHoM Type | GSA  Type | Notes | Implementation |
|:-----------|:----------|:---------|:---|
| Loadcase | Load case | | <ul><li>[x] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| LoadCombinations | Analysis Task + Analysis Case | Will create one Analysis Task [of a specified type](https://github.com/BuroHappoldEngineering/GSA_Toolkit/wiki/GSA-specific-adapter-features#load-combination-type) with one Analysis Case in it, matching the combination in the BHoM case. | <ul><li>[x] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| GravityLoad | Gravity Load | | <ul><li>[x] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| PointForce | Node Load | Will create one load per each non-zero component in the Force Vector and the same for the Moment vector| <ul><li>[x] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| PointDisplacement | Applied Displacement | Will create one load per each non-zero component in the Translation Vector and the same for the Rotation vector| <ul><li>[x] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| PointAcceleration | _Not Implemented_ || <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| PointVelocity | _Not Implemented_ || <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BarUniformlyDistributedLoad | Beam load - Uniform | Will create one load per each non-zero component in the Force Vector and the same for the Moment vector| <ul><li>[x] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BarVaryingDistributedLoad | Beam load - Tri-Linear | Will create one load per each non-zero component in the Force Vector and the same for the Moment vector| <ul><li>[x] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BarPointLoad | Beam load - Point | Will create one load per each non-zero component in the Force Vector and the same for the Moment vector| <ul><li>[x] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BarPrestressLoad | Beam Pre-stress | Offsets will be ignored, not yet implemented| <ul><li>[x] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BarTemperatureLoad | Beam Thermal | Only uniform temperature supported | <ul><li>[x] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| AreaUniformalyDistributedLoad | Face load - uniform | Will create one load per each non-zero component in the Pressure Vector | <ul><li>[x] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| AreaTemperatureLoad | _Not Implemented_ || <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 

## Results

|BHoM Type | GSA  Type | Default Axis |Notes | Implementation |
|:-----------|:----------|:---------|:---|:---|
| NodeReaction | Nodal Result - Reaction | Global | | <ul><li>[x] Read </li></ul>  | 
| NodeDisplacement | Nodal Result - Displacements | Global | |  <ul><li>[x] Read </li></ul>  | 
| BarForce | Beam Forces and Moments | Local | |  <ul><li>[x] Read </li></ul>  | 
| BarDeformation | Beam Displacements | Local | |  <ul><li>[x] Read </li></ul>  | 
| BarStress | Beam Stresses | Local | |  <ul><li>[x] Read </li></ul>  | 
| BarStrain | Beam Strains | Local | |  <ul><li>[x] Read </li></ul>  | 
| MeshResults | _Not Implemented_ | - | Mesh results not yet implemented |  <ul><li>[ ] Read </li></ul>  | 
| GlobalReactions | Total Reactions | Global | Will be taken as the sum of the reactions at Restraints, Spring Supports, Ground Springs and Soild Supports |  <ul><li>[x] Read </li></ul>  | 
| ModalDynamics | Global Results - Dynamic Summary | - | |  <ul><li>[x] Read </li></ul>  | 
