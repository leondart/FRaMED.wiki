The following tables display which Palette Entry is influenced (i.e. made visible) by which Feature Expression.
For each status of the editor (Step-In / Step-Out) exists one table, as there are notable differences. The third table simply lists all Features, which have no impact on the Palette Entry visibility.  
Please note that we have the options **Always** and **Never**, which symbolize that the respective Palette Entry is not related to the selected Configuration (i.e. the selected Features). Furthermore, a palette entry can only be dependent on a single Feature, in which case the relevant Feature Expression is just a single literal.

# Step-Out Table (normal view/top-level view)
Each row contains the name of a Palette Entry, while columns contain Feature Expressions.  
To be read as: Palette Entry X is visible if Feature Expression Y can be evaluated to true.

|Palette Entry (Step-OUT)| Always  | Never | `Compartment_Types` | `Data_Types` |
|:----------------------:|:-------:|:-----:|:-------------------:|:------------:|
| Role Type              |         | **X** |
| Role Group             |         | **X** |
| Role Implication       |         | **X** |
|Relationship Implication|         | **X** |
| Relationship Exclusion |         | **X** |
| Role Equivalence       |         | **X** |
| Role Prohibition       |         | **X** |
| Relationship           |         | **X** |
| Reflexive              |         | **X** |
| Irreflexive            |         | **X** |
| Total                  |         | **X** |
| Cyclic                 |         | **X** |
| Acyclic                |         | **X** |
| Compartment            |         |       |       **X**        |
| Natural Type           |  **X**  |       |
| Data Type              |         |       |                    |**X**|
| Group                  |  **X**  |       |
| Fulfillment            |  **X**  |       |
| Operation              |  **X**  |       |
| Attribute              |  **X**  |       |
| Inheritance            |  **X**  |       |

# Step-In Table
Each row contains the name of a Palette Entry, while columns contain Feature Expressions.  
To be read as: Palette Entry X is visible if Feature Expression Y can be evaluated to true.

|Palette Entry (Step-IN)| Always | Never | `Group_Constraints` | `Role_Implication` | `Inter_Relationship_Constraints` |`Role_Equivalence` | `Role_Prohibition` | `Relationships` | `Intra_Relationship_Constraints` | ~~`Contains_Compartments`~~ | `(Role_Behavior OR Compartment_Behavior)` | `(Role_Properties OR Compartment_Properties)` |`(Role_Inheritance OR (Compartment_Inheritance`~~`AND Contains_Compartments)`~~`)` |
|:---------------------:|:------:|:-----:|:-------------------:|:------------------:|:--------------------------------:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
| Role Type             | **X**  |       |
| Role Group            |        |       |        **X**        |
| Role Implication      |        |       |                     |       **X**        |
|Relationship Implication|       |       |                     |                    |               **X**              |
| Relationship Exclusion|        |       |                     |                    |               **X**              |
| Role Equivalence      |        |       |                     |                    |                                  |**X**          |
| Role Prohibition      |        |       |                     |                    |                                  |                  |       **X**        |
| Relationship          |        |       |                     |                    |                                  |          |                    |       **X**     |
| Reflexive             |        |       |                     |                    |                                  |                   |                    |                 |             **X**             |
| Irreflexive           |        |       |                     |                    |                                  |                   |                    |                 |             **X**             |
| Total                 |        |       |                     |                    |                                  |                   |                    |                 |             **X**             |
| Cyclic                |        |       |                     |                    |                                  |                   |                    |                 |             **X**             |
| Acyclic               |        |       |                     |                    |                                  |                   |                    |                 |             **X**             |
| Compartment           |        |  (X)  |                     |                    |                                  |                   |                    |                 |                               |             Not Available Yet              |
| Natural Type          |        | **X** |
| Data Type             |        | **X** | 
| Group                 |        | **X** |
| Fulfillment           |        | **X** |
| Operation             |        |       |                     |                    |                                  |                   |                    |                 |                              |                             |         **X**         |
| Attribute             |        |       |                     |                    |                                  |                   |                    |                 |                              |                             |                      |             **X**              |
| Inheritance           |        |       |                     |                    |                                  |                   |                    |                 |                              |                             |                      |                                |  **X**|

# Features Without Impact on Palette Entry Visibility

|Feature Name       |Comment|
|:-----------------:|:-----:|
| Role_Types        |
| Role_Structure    |
| Playable          |
| Players           |
| Naturals          |
| Compartments      |
| Dependent         |
| On_Compartments   |
| On_Relationships  |
| On_Constraints    |
| Occurrence_Constraints|
| Relationship_Constraints|
| Relationship_Cardinality|
| Parthood_Constraints|
| Compartment_Structure|
| Participants|
| (Contains_Compartments)| Feature not yet selectable and therefore without impact, but in the above tables already used (and crossed out)|
| Playable_By_Defining_Compartment|
| Data_Type_Inheritance|