The following outlines what BHoM type that corresponds to each of the Robot types supported

## Elements

|BHoM type | Robot type | Notes | Implementation |
|:-----------|:----------|:---------|:---|
| Bar  | Bar | | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[x] Delete </li></ul>  | 
| Node | Node | | <ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| FeMesh |  |  | <ul><li>[ ] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| RigidLink | Rigid Link  |  | <ul><li>[x] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| PanelPlanar | Panel | | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 

## Properties

|BHoM type | Robot type | Notes | Implementation |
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

### Section Properties

When pushing a section property, the adapter first tries to create a standard section based on the name of the section. Which of the section data bases that will be used depends on the [RobotConfig](https://github.com/BuroHappoldEngineering/Robot_Toolkit/wiki/Robot-specific-adapter-features#databasesettings). Bear in mind here that this will trump the numerical parameters of the section, that is, if the Section Name is equivalent to a standard section in Robot, the geometrical properties of the section being pushed will be ignored. 

#### Steel profiles

If a matching Standard section can't be found the following parametric section will get created. Note that some properties such as
- Corner, toe and fillet radii
- Weld size

will be lost when creating these parametric sections.

|BHoM Type | Robot Type | Notes | Implementation |
|:---|:---|:---|:---|
| AngleProfile |   |   |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BoxProfile |  Rectangular  |   |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| ChannelProfile |  C-Shape  |   |<ul><li>[x] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| CircleProfile|  Tube - Solid  |   |<ul><li>[x] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| FabricatedBoxProfile | Box-III  |   |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| FabricatedISectionProfile | I-monosym.  |   |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul> |
| FreeFormProfile | _NotSupported_ | Area, moment of inertia and other properties will still be assigned as a custom section |<ul><li>[x] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| GeneralisedFabricatedBoxProfile |  Box-III  |   |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  |
| ISectionProfile|  I-bisym.  |   |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| KiteProfile | _NotSupported_  | Area, moment of inertia and other properties will still be assigned as a custom section  |<ul><li>[x] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| RectangleProfile | Rectanular - Solid  |   |<ul><li>[x] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  |  
| TSectionProfile |  T-Shape  |   |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| TubeProfile |  Tube - Holow  |   |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| ZSectionProfile |  _NotSupported_  |   |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 

#### Concrete profiles

The following concrete profiles are supported in robot.... _To be written_

## Loading

|BHoM Type | Robot  Type | Notes | Implementation |
|:-----------|:----------|:---------|:---|
| Loadcase |  | Loadcase can not have the same number as any other load case or load combination | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| LoadCombinations |  | Load combination can not have the same number as any other load case or load combination | <ul><li>[x] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| GravityLoad |   | | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| PointForce |   | | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| PointDisplacement |   |  | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| PointAcceleration |   | | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| PointVelocity |   || <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BarUniformlyDistributedLoad | | | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BarVaryingDistributedLoad | | | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BarPointLoad |   |  | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BarPrestressLoad |   |  | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BarTemperatureLoad |   |   | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| AreaUniformalyDistributedLoad |   |   | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| AreaTemperatureLoad |   | | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 

## Results

|BHoM Type | Robot  Type | Default Axis |Notes | Implementation |
|:-----------|:----------|:---------|:---|:---|
| NodeReaction |   | Global | | <ul><li>[x] Read </li></ul>  | 
| NodeDisplacement |   | Global | |  <ul><li>[x] Read </li></ul>  | 
| BarForce |   | Local | |  <ul><li>[x] Read </li></ul>  | 
| BarDeformation |   | Local | |  <ul><li>[ ] Read </li></ul>  | 
| BarStress |   | Local | |  <ul><li>[ ] Read </li></ul>  | 
| BarStrain |   | Local | |  <ul><li>[ ] Read </li></ul>  | 
| MeshResults |   | Local |  |  <ul><li>[x] Read </li></ul>  | 
| GlobalReactions |   | Global |   |  <ul><li>[ ] Read </li></ul>  | 
| ModalDynamics |   | - | |  <ul><li>[ ] Read </li></ul>  | 
