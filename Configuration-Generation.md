#Configuration Generation
This page explains how the configurations are generated to test the transformation depending on the framed features.
This solution is a simplified method inspired by [1]. It uses requirements that can be seen in the table _Requirements_ below. The requirements are tied to a configuration of its dependant feature. Features on which the require dont depend are not shown in the table. 
An algorithm goes through a list of the requirements and constructs complete configurations of requirements that dont contradict each other. This is done until every requirement is used once. The algorithm uses a set of a reduced number of features. This list can be seen in the table _Reduced feature list_. The value of the column _Index_ indicates the position of the feature in the string representation which is used in the source code.   

##Reduced feature list
|Index | Feature                               |
|:----:|:-------------------------------------:|
|    0 | Role_Properties/ Role_Behavior        |
|    1 | Role_Properties/ Role_Behavior        |
|    2 | Role_Properties/ Role_Behavior        |
|    3 | Role_Properties/ Role_Behavior        |
|    4 | Role_Properties/ Role_Behavior        |
|    5 | Role_Properties/ Role_Behavior        |
|    6 | Role_Properties/ Role_Behavior        |
|    7 | Role_Properties/ Role_Behavior        |
|    8 | Role_Properties/ Role_Behavior        |
|    9 | Role_Properties/ Role_Behavior        |
|   10 | Role_Properties/ Role_Behavior        |
|   11 | Role_Properties/ Role_Behavior        |
|   12 | Role_Properties/ Role_Behavior        |
|   13 | Role_Properties/ Role_Behavior        |
|   14 | Role_Properties/ Role_Behavior        |
|   15 | Role_Properties/ Role_Behavior        |
|   16 | Role_Properties/ Role_Behavior        |
|   17 | Role_Properties/ Role_Behavior        |
|   18 | Role_Properties/ Role_Behavior        |

Role_Properties, Role_Behavior<br>
	config[1] = Role_Inheritance<br>
	config[2] = Compartments<br>
	config[3] = Dates<br>
	config[4] = Role_Implication<br>
	config[5] = Role_Prohibtion<br>
	config[6] = Role_Equivalence<br>
	config[7] = Group_Constraints<br>
	config[8] = Occurence_Constraints<br>
	config[9] = Relationship<br>
	config[10] = Relationship_Cardinality<br>
	config[11] = Intra_Relationship_Constraints<br>
	config[12] = Inter_Relationship_Constraints<br>
	config[13] = Compartment_Types<br>
	config[14] = Compartment_Properties, Compartment_Behavior<br>
	config[15] = Compartment_Inheritance<br>
	config[16] = Playable_By_Defining_Compartment<br>
	config[17] = Data_Types<br>
	config[18] = Data_Type_Inheritance

##Requirements
|Requirement| Description                                   | Dependat Configuration                       | 
|:---------:|:---------------------------------------------:|:--------------------------------------------:|
| R1        | Role properties and operation are transformed |   |









[1] K.D. Scheidemann, Optimizing the selection of representative configurations in
verification of evolving product lines of distributed embedded systems, in:
Proceedings of the 10th International Software Product Line Conference
(SPLC’06), 2006, pp. 75–84.


