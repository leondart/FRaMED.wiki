In this page shows the influence of the feature for transformation of the visuell model to the semantic model. _Standart_ in the Coloumn _Transformations_ refers to a setup of features in which all later used features are checked.

|Transformationrule      | Feature                   | Transformation                                                |
|:----------------------:|:-------------------------:|:-------------------------------------------------------------:|
| CompartmentType        |                           | Standart: Transform CompartmentType with same Name, Attributes and Operations. Invoke Transformation for its child elements. |
|                        | !Compartment_Types        | Deviation: Do not transform Atrributes and Operations. |
|                        | !Compartment_Properties   | Deviation: Do not transform Attributes.
|                        | !Compartment_Behavior     | Deviation: Do not transform Operations.     
| DataType               |                           | Standart: Transform DataType with same name, attributes and operations. Invoke transformations for its child elements. |
|                        | !Data_Types         | Deviation: Do not transform DataType at all. Do not invoke transformations for its child elements. |
| Fulfillment            |                     | |
| Group                  |                     | |
| CompartmentInheritance |                      | |
| NaturalInheritance     |                     | |
| RoleInheritance        |                     | |
| DataInheritance        |                     | |