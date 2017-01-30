This page explains how the configurations are generated to test the transformation depending on the framed features.
This solution is a simplified method inspired by [1]. It uses requirements that can be seen in the table below. The requirements are tied to a configuration of its dependant feature. Features on which the require dont depend are not shown in the table. An algorithm goes through a list of the requirements and constructs complete configurations of requirements that dont contradict each other. This is done until every requirement is used once.


|Requirement| Description                                   | Dependat Configuration                       | 
|:---------:|:---------------------------------------------:|:--------------------------------------------:|
| R1        | Role properties and operation are transformed |   |









[1] K.D. Scheidemann, Optimizing the selection of representative configurations in
verification of evolving product lines of distributed embedded systems, in:
Proceedings of the 10th International Software Product Line Conference
(SPLC’06), 2006, pp. 75–84.


