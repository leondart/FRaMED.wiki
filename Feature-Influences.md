In this page shows the influence of the feature for transformation of the visuell model to the semantic model. _Standart_ in the Coloumn _Transformations_ refers to a setup of features in which all later used features are checked. _Deviation_ refers to the standart feature setup with exception of the feature referenced in the coloumn _Feature_.

|Transformationrule | Feature          | Transformation                                                            |
|:-----------------:|:----------------:|:-------------------------------------------------------------------------:|
| CompartmentType        |                                | Standart: Transform _CompartmentType_ with same name, attributes and operations. Invoke transformations for its child elements. |
|                        | !Compartment_Types             | Deviation: Do not transform atrributes and operations. |
|                        | !Compartment_Properties        | Deviation: Do not transform attributes.
|                        | !Compartment_Behavior          | Deviation: Do not transform operations.     
| DataType               |                                | Standart: Transform _DataType_ with same name, attributes and operations. Invoke transformations for its child elements. |
|                        | !Data_Types                    | Deviation: Do not transform _DataType_. Do not invoke transformations for its child elements. |
| Fulfillment            | !Playable?                     | |
| Group                  |                                | Standart: Transform the group with the same name. Invoke transformations for its childs elements|
| CompartmentInheritance |                                | Standart: Transform the inheritance with transformed source and target. |
|                        | !Compartment_Inheritance       | Deviation: Do not transform the inheritance |
| NaturalInheritance     |                                | Standart: Transform with transformed source and target|
| RoleInheritance        |                                | Standart: Transform the inheritance with same source and target. |
|                        | !Role_Inheritance              | Deviation: Do not transform the inheritance |
| DataInheritance        |                                | Standart: Transform the inheritance with same source and target. |
|                        | !Data_Type_Inheritance         | Deviation: Do not transform the inheritance |
| NaturalType            |                                | |
| Relationship           |                                | Standart: Transform the _Relationship_ with same name, source, target, cardinality, intra and inter relationship constraints |
|                        | !Relationships                 | Deviation: Do not transform _Relationship_| 
|                        | !Relationship_Constraints      | Deviation: Do not transform cardinality, intra and inter relationship constraints |
|                        | !Relationship_Cardinality      | Deviation: Do not transform cardinality |
|                        | !Intra_Relationship_Constraint | Deviation: Do not transform intra relationship constraints| 
|                        | !Inter_Relationship_Constraint | Deviation: Do not transform inter relationship constraints|
| TotalRelation          | !Intra_Relationship_Constraint? | |
| CyclicRelation         | !Intra_Relationship_Constraint? | |
| IrreflexiveRelation    | !Intra_Relationship_Constraint? | |
| AcyclicRelation        | !Intra_Relationship_Constraint? | |
| ReflexiveRelation      | !Intra_Relationship_Constraint? | |
