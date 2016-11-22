In this page shows the influence of the feature for transformation of the visuell model to the semantic model.

|Transformationrule      | Featuresetup        | Transformation                                                |
|:----------------------:|:-------------------:|:-------------------------------------------------------------:|
| CompartmentType        | Compartment_Types   | Standart: Transform CompartmentType with same Name, Attributes and Operations. Invoke Transformation for its child elements. |
|                        | !Compartment_Types  | Deviation: Do not transform Atrributes and Operations. |      
| DataType               | Data_Types          | Standart: Transform DataType with same name, attributes and operations. Invoke transformations for its child elements. |
|                        | !Data_Types         | Deviation: Do not transform DataType at all. Do not invoke transformations for its child elements |
| Fulfillment            |                     | |
| Group                  |                     | |
| CompartmentInheritance |                     | |
| NaturalInheritance     |                     | |
| RoleInheritance        |                     | |
| DataInheritance        |                     | |