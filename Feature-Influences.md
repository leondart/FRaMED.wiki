This page shows the influence of the feature for transformation of the visual model to the semantic model. _Standart_ in the Coloumn _Transformations_ refers to a setup of features in which all later used features are checked. _Deviation_ refers to the standart feature setup with exception of the feature referenced in the coloumn _Feature_.

The following features are mandatory and not checked by code: _Role_Types_, _Playable_, _Players_, _Naturals_ and _Participants_. To guarantee a complete list, they are still shown in the table with their potencial effect. 

The features _Dependent_, _On_Compartments_ and _On_Relationships_ are not shown in the table. _On_Compartments_ equals _Compartment_Types_. _On_Relationships equals _Relationships_. _Dependent_ has no effect to the transformations. However it is choosen if one of the features _On_Compartments_ and _On_Relationships_ is choosen.

|Transformationrule| Feature          | Transformation                                                            | Done |
|:----------------:|:----------------:|:-------------------------------------------------------------------------:|:----:|
| CompartmentType        |                                | Standart: Transform _Compartment Type_ with same name, attributes and operations. Invoke transformations for its child elements. | |
|                        | !Compartment_Types/ !Compartment_Structure | Deviation: Do not transform atrributes and operations. | | 
|                        | !Compartment_Properties        | Deviation: Do not transform attributes. | |  
|                        | !Compartment_Behavior          | Deviation: Do not transform operations. | |    
| DataType               |                                | Standart: Transform _Data Type_ with same name, attributes and operations. Invoke transformations for its child elements. | |  
|                        | !Data_Types                    | Deviation: Do not transform _Data Type_. Do not invoke transformations for its child elements. | | 
| Fulfillment            |                                | Standart: Transform the _Fulfillment_ with same source and targets. | | 
|                        | !Playable / !Players           | Deviation: Do not transform any _Fulfillment_. | | 
|                        | !Naturals                      | Deviation: Do not transform _Fulfillments_ which source is a _Natural Type_.| | 
|                        | ~~!Roles~~ (Not yet implemented)| ~~Deviation: Do not transform _Fulfillments_ which source is a _Role_.~~ | | |
|                        | ~~Contains_Compartment~~ (not yet implemented)| | |
|                        | !Compartments                  | Deviation: Do not transform _Fulfillments_ which source is a _Compartment Type_. | | 
|                        | !Playable_by_Defining_Compartment | Deviation: Do not transform _Fulfillments_ which source equals its target. | | 
|                        | !Dates                         | Deviation: Do not transform _Fulfillments_ which source is a _Data Type_. | | 
| Group                  |                                | Standart: Transform the _Group_ with same name. Invoke transformations for its childs elements. | | 
| CompartmentInheritance |                                | Standart: Transform the _Inheritance_ with same source and target. | | 
|                        | !Compartment_Types/ !Compartment_Structure/ !Compartment_Inheritance | Deviation: Do not transform the _Compartment Inheritance_. | | 
| NaturalInheritance     |                                | Standart: Transform the _Inheritance_ with same source and target.| | 
| RoleInheritance        |                                | Standart: Transform the _Inheritance_ with same source and target. | | 
|                        | !Role_Types/ !Role_Structure/ !Role_Inheritance | Deviation: Do not transform the _Role Inheritance_. | | 
| DataInheritance        |                                | Standart: Transform the _Inheritance_ with same source and target. | | 
|                        | !Data_Types/ !Data_Type_Inheritance | Deviation: Do not transform the _Data Inheritance_ | | 
| NaturalType            |                                | Standart: Transform the _Natural Type_ with same name, attributes and operations.| | 
| Relationship           |                                | Standart: Transform the _Relationship_ with same name, source, target, cardinality, intra and inter relationship constraints.| | 
|                        | !Relationships                 | Deviation: Do not transform _Relationship_.| |  
|                        | !Relationship_Constraints      | Deviation: Do not transform cardinality, intra and inter relationship constraints.| | 
|                        | !Relationship_Cardinality      | Deviation: Do not transform cardinality. | | 
|                        | !Intra_Relationship_Constraints| Deviation: Do not transform intra relationship constraints.| |
|                        | !Inter_Relationship_Constraints| Deviation: Do not transform inter relationship constraints.| | 
|                        | ~~!Parthood_Constraints~~ (Not yet implemented.) | | |
| TotalRelation/ CyclicRelation/ IrreflexiveRelation/ AcyclicRelation/ ReflexiveRelation | | Standart: Transform the intra relationship constraint with same source and target.| | 
|                        | !Intra_Relationship_Constraint/ !Relationships/ !Relationship_Constraints | Deviation: Do not transform the intra relationship constraint.| | 
| RelationshipExlusion / RelationshipImplication |        | Standart: Transform the inter relationship constraint with same source and target.| | 
|                        | !Inter_Relationship_Constraints| Deviation: Do not transform the inter relationship constraint | | 
| !RoleConstraint        |                                | Standart: Transforms any _Role Constraints_ with same source and target. | | 
|                        | !Role_Constraints              | Deviation: Do not transform any _Role Constraints_. | |
|                        | !Role_Implication              | Deviation: Do not transform _Role Constraints_ of type _Role Implication_. | | 
|                        | !Role_Prohibtion               | Deviation: Do not transform _Role Constraints_ of type _Role Prohibition_. | | 
|                        | !Role_Equivalence              | Deviation: Do not transform _Role Constraints_ of type _Role Equivalence_. | | 
| RoleImplication        |                                | Standart: Transform the _Role Implication_.| | 
|                        | !Role_Constraints/ !Role_Implication | Deviation: Do not transform the _Role Implication_.|X| 
| RoleProhibition        |                                | Standart: Transform the _Role Prohibition_.| | 
|                        | !Role_Constraints/ !Role_Prohibition | Deviation: Do not transform the _Role Prohibtion_.|X| 
| RoleEquivalence        |                                | Standart: Transform the _Role Equivalence.| | 
|                        | !Role_Constraints/ !Role_Equivalence | Deviation: Do not transform the _Role Equivalence_.|X| 
| RoleGroup              |                                | Standart: Transform the _Role Group_ with same name and group constraint. Invoke transformations for its child elements.| | 
|                        | !Role_Constraints/ !Group_Constraints | Deviation: Do not transform the group constraint.| |
| RoleType               |                                | Standart: Transform _Role Types_ with same name, attributes , operations and occurrence constraints.| |
|                        | !Role_Types                    | Deviation: Do not transform _Role Types_.|X| 
|                        | !Role_Structure                | Deviation: Do not transform attributes and operations.|X| 
|                        | !Role_Properties               | Deviation: Do not transform attributes.|X| 
|                        | !Role_Behavior                 | Deviation: Do not transform operations.|X| 
|                        | !Occurrence_Constraints        | Deviation: Do not transform the occurrence constraint | | 