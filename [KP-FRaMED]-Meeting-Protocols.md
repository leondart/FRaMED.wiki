This page helps to keep everyone up to date according to the development process done during the complex lab _Software Technology/FRaMED_. Every meeting protocol should be uploaded here.

#Do. January-26 2017
##Assigned Tasks
###Kevin Kassin

* [ ] Create Wikipage about requirements used to generate configurations
* [X] Complete dokumentation in code
* [X] Add corner cases and one additional requirement for relationships
* [ ] Analyse 3 processes for the selection of test case configuration 

#Do. January-12 2017
##Assigned Tasks
###Kevin Kassin

* [X] Continue implementing model manipulation test generator
* [X] Change links of created file, to work on travis
* [X] Add CompartmentInheritance to baseTest
* [X] Implement RoleInheritance correctly and add it to baseTest
* [ ] Analyse 3 processes for the selection of test case configuration

#Do. January-05 2017
##Assigned Tasks
###Kevin Kassin

* [X] Refactoring
  * [X] Rename packet testgeneration
  * [X] Check validity of configurations with featureIDE
  * [X] Use a BitSet instead of a String to save configurations
  * [X] Change base of links (. to platform...)
  * [X] Change string manipulation to model manipulation to create test cases
  * [X] Trigger test case creation before load directory
* [X] Upload crom_dia file of BaseTest

#Do. December-15 2016
##Assigned Tasks
###Kevin Kassin

* [X] Read literature to find out how to automate tests for the transformation dependant on features
* [X] Start to implement solution for tests
    * [X] Testgenerator
    * [X] Create feature configurations

#Do. December-8 2016
##Assigned Tasks
###Kevin Kassin

* [X] Refactor transformations _Fulfillment_, _Compartment Type_ und _Group Constraint_ 
* [X] Implement features in transformations _Group Constraint_ und _Relationship_
* [X] Read literature to find out how to test the transformation dependant on features 

#Do. December-1 2016
##Assigned Tasks
###Kevin Kassin

* [X] Refactor dead code "RoleImpl.etl"
* [X] Finish wikipage to show influence of feature model to transformation 
* [X] Realize some influences of feature to transformation

#Do. November-24 2016
##Assigned Tasks
###Kevin Kassin

* [X] Refactor manually putting (key, value) in Map in ORM2CROM transformation
* [X] Elaborate wikipage to show influence of feature model to transformation

#Do. November-17 2016
##Assigned Tasks
###Kevin Kassin

Programming
* [X] Name of compartment type should be kept even if compartment type feature is not choosen.
* [X] Change Strings in code to avoid blanks.
* [X] Refactor name setting in factories and createShapeCommand (using shape.getName()==null)
* [X] change variable ~features in Tranformations from set to a map (feature->boolean)

Theory/ Preparation for programming
* [X] Create and elaborate wikipage to show influence of feature model to transformation

# Mi. November-9 2016
##Assigned/ Remaining/ Changed Tasks
###Kevin Kassin
Talked about problems concerning the second and third task determined at last meeting. Talked about implementation of create Rolemodel.
* [X] Function to create Rolemodels (Compartment with different name)
* [X] Change transformation for Compartmenttypes when !compartment (ignore attributes and operations)

# Fr. October-28 2016

##Assigned Tasks
###Kevin Kassin
* [X] Add SmallIcon for PaletteEntry "Role Model"
* [X] Function to create Rolemodels
* [X] Change transformation for Compartmenttypes when !compartment (ignore attributes and operations)

# Mi. October-19 2016

##Assigned Tasks
###Kevin Kassin
* [x] Add paletteEntry "Role Model", visible when !compartment_type

# Fr. June-14 2016

##Assigned Tasks
### Marc

* [ ] Introduce a label showing the current status (valid/invalid) of the configuration
* [ ] Implement Load&Store functionality for the crom_dia file with embedded feature list
* [ ] Find out if there are exclusion-constraints in the feature model
* [ ] Refactor
* [ ] Ask FeatureIDE Dev on how to integrated the FeatureIDE Update site into Travis/Maven
* [ ] Adjust Feature attributes in the Ecore file  (selected/automated)
* [ ] Read-only page for crom and crom_dia

Next meeting: 28.06.16 10:00 am

# Fr. June-07 2016

##Assigned Tasks
### Marc

* [x] Create prototype feature-selection page
* [x] Try to integrate FeatureIDE functionality into FRaMED
* [ ] Read-only page for crom and crom_dia

* [ ] ~~Find out how to create singleton elements in ecore file~~

Next meeting: 14.06.16 10:00 am


# Fr. May-20 2016

##Assigned Tasks
### Marc

* [ ] Create prototype feature-selection page
* [ ] Try to integrate FeatureIDE functionality into FRaMED
* [ ] Find out how to create singleton elements in ecore file
* [x] Create new plugin-Project for feature model
* [ ] Read-only page for crom and crom_dia
* [x] Play around!

Next meeting: 07.06.16 10:00 am

# Fr. May-05 2016

##Assigned Tasks

### Dung

* [ ] Export to Eclipse-Product

### Marc

* [ ] Create new plugin-Project for feature model
* [ ] Think about how a configuration (*.config) can be stored within FRaMED
    * Make a list of pros and cons


# Mon. May-02 2016

##Assigned Tasks

### Duc

* [X] Create issues for each unimplemented Feature
    * Gray out RelationshipConstraints, if no Relationship is selected (Improvement)
    * It is possible to create unjustifiable constraints (e.g., reflexive and irreflexive) (Bug)
* [X] Make release v2.0.3 ([hints](https://github.com/leondart/FRaMED/wiki/Developers#release))
* [X] Check release on a clean Eclipse instance

### Marc

* [X] Check javadoc completeness
* [X] Generate corresponding javadoc for the version (v2.0.3) in gh-pages
* [X] Create your own feature model only including the above features

## Next Meeting

* Mon. May-19 2016, 9:30, APB/2094

# Tue. Apr-26 2016

##Assigned Tasks

### Dung
- [X] Fix RelationshipConstraint Bug
- [X] Test the Editor, e.g. RelationshipConstraints
- [X] Create/delete constraint onClick palette entry


### Marc
- [X] Fix icons
- [X] [Fix file save](https://github.com/leondart/FRaMED/issues/79)
- [X] Install [RoSI_CROM](https://github.com/Eden-06/RoSI_CROM)
- [X] Inspect [Feature Model](model.xml) and [Feature Mapping](DeltaEcore.mapping)
- [X] Identify the features used in the mapping
- [ ] Create your own feature model only including the above features
- [ ] Think about how a configuration (*.config) can be stored within FRaMED

## Next Meeting

* Mon. May-2 2016, 9:00, APB/2094

# Tue. Apr-19 2016
## Assigned Tasks
- [X] GitHub update (Meeting protocol, Doku, push to developer branch, Transformations)
- [X] Create TestcaseGenerator (Generate testcases for Relationships and RelationshipConstraints)
- [X] Add comments to past implemented code
- [X] Adapt palette: Adding constraints by selection in palette

## Next Meeting
Tue. Apr-26 2016, 09:30, INF/2078

# Tue. Apr-12 2016
## Assigned Tasks
- [X] Manual transformation test
- [X] Create testcases for multiple relationships
- [X] Create testcases of multiple relationships with constraints
- [ ] Adapt palette: Adding constraints by selection in palette

## Next Meeting
Tue. Apr-19 2016, 09:30, INF/2078

# Tue. Apr-05 2016

## Assigned Tasks
- [X] Add constraint label to relationships
- [X] Adapt create constraint dialog for relationships connection (multiple polyline)
- [X] Solve mupltiple polyline bug
- [X] Adapt relationship/constraint handling for creating/deleting
- [X] Disable drawing additional constraint connection line
- [X] Enable multiple relationships between same compartments

## Next Meeting
Tue. Apr-12 2016, 09:30, INF/2078

# Tue. Mar-22 2016
## Assigned Tasks
- [ ] Add constraint label to relationships
- [X] Create multiple line for relationship description
- [ ] Add drag and drop for constraints
- [X] Add drag and drop for figures
- [ ] Create rule for adding multiple relations
- [ ] Standalone release

## Next Meeting
Tue. Apr-05 2016, 10:00, INF/2078

# Fr. Mar-10 2016

After a break, we met each other to discuss our further approach.

## Next Meeting
Mo. Mar-22 2016, 10:00, INF/2078

# Fr. Dec-11 2015

## Assigned Tasks
- [X] Update Wiki and Meetings Protocols
- [X] Study GEF Notation
- [X] Investigate EditPolicies for dynamic usage
- [X] Check where and when patterns (Editor.ORMDDirectEditManager) are used and how to rework

## Next Meeting
Fr. Dec-18 2015, 10:00, INF/2078

# Fr. Nov-20 2015

## Assigned Tasks
- [X] Update Wiki and Meetings Protocols
- [X] Move getRelationshipConstraints to Util
- [X] Change order of connections in ORMGraphicalEditorPalette
- [X] Add new icons for connections
- [X] Add rest of RelationshipExclusion Implementation
- [X] Add RelationshipExclusion to Wiki (NEED TO UPDATE IMAGE!!!)
- [X] Study GEF Notation
- [ ] Rework EditPolicy for dynamical usage

## Next Meeting
Fr. Dec-11 2015, 12:30, INF/2078

# Wed. Nov-11 2015
After first steps we are starting to get into FRaMED. For that we are getting specific tasks.

## Assigned Tasks
- [ ] Investigate ConstraintDialog Bugs
- [X] Update Wiki and Meetings Protocols
- [X] Change Type.getConstraints to Type.getRelationshipConstraints
- [X] Add RelationshipExclusion to FRaMED
- [X] Add tests for the transformation of Reflexive, Acyclic and
RelationshipExclusion in "transformation.test"
- [X] Study /org.framed.orm.ui/src/org/framed/orm/ui/editPolicy


## Next Meeting
Fri. Nov-20 2015, 14:00, INF/2094

# Wed. Oct-21 2015 - First Meeting
In this first meeting we met each other to talk in general about the project. We came up with several introductory tasks.

## Assigned Tasks
- [X] incorporation of FRaMED, GEF etc.
- [X] add constraints (Acyclic, Reflexive) to graphical model
- [X] implement handling of added constraints in editor
- [X] extend transformations with added constraints

## Next Meeting
Wed. Nov-11 2015, 14:00, INF/2094

# _Mo. Feb-9 2015 - Final Meeting_
Today, we finished up our project by stating that all due tasks were fulfilled yet. There are only minor changes to make:
- [ ] Update Wiki images to show FRaMED 2
- [ ] Correct Wiki link to Bank example (fix file extension)
- [ ] Perform a final merge and create a release (mail Thomas when it's done)
- [X] Push committed changes from David

# Mo. Jan-26 2015
We met the last time to state the current progress of the project and to discuss the final steps to take to finish up the project.

## Assigned Tasks
- [x] [Tobias] Generate JavaDoc after final To-Master-Merge
- [X] [David] Fix Input Validation (has to be integrated later on)
- [X] [David] Editor testing
- [x] [Tobias] Final Merge and Release when all changes are made
- [x] [Kay] Close deprecated issues in the issue tracker
- [x] [Kay] Slightly update the former created presentation slides
- [x] [Johannes] Change ORM to CROM_DIA extension
- [x] [Kay] Implement Relationship name label
- [ ] [all] Notify Tobias once all changes on the project are done and the final merge+release can be performed.

## Next Meeting
Mo. Feb-9 2015, 14:00, INF/2078

# Mo. Jan-12 2015
We met today to discuss the final steps of the project. According to our schedule, there are two weeks left for finalizing the project. We seem to surpass that goal.

## Assigned Tasks
- [x] [all] Write and improve JavaDoc (documentation)
- [x] [all] Update Wiki, i.e. presentation slides (documentation)
- [x] [Johannes] Change `.orm` file extension to `.crom_dia`
- [x] [Tobias+Johannes] Provide the bank example in the user section of the wiki
- [ ] [David] Editor testing (Edit policies and public methods)
- [ ] [David] Finalize input validation
- [x] [Kay] Realize RelationshipImplication (Optional)
- [x] Merge project into `master` branch, update versions
- [x] generate and push JavaDoc to gh-pages
- [x] review existing issues
- [x] release "FRaMED v2"

## Next Meeting
Mo. Jan-26 2015, 14:00, INF/2078

# Mo. Jan-12 2015
We met today to update ourselves about the current state of the project and re-assign some tasks to keep up the schedule properly. Nothing fundamental has changed. ;-) The project should be ready to start working within the next two weeks, and the next meeting shall be the first with a running editor.

## Assigned Tasks
* Finalize transformation (as before) [Johannes+Tobias]
* Work in Relations [Kay]
* Test Relations [David]
* Input validation for entered Strings (i.e. Attributes) [David]

## Next Meeting
Mo. Jan-19 2015, 14:00, INF/2078

# Tu. Jan-6 2015
We met to communicate the current state of the project, especially with the presence of Thomas. The editor has to be finalized as soon as possible which should be discussed with Kay during the next week. Tests according to the editor have to be written, too. The transformation part is going forward as planned. For better building purposes, the project should be transformed to Maven managed projects. This allows a proper building automatization respecting the dependencies.

Goal should be a major finalization of the project implementation itself till end of January (better: Jan-25).

## Assigned Tasks
* Finalize editor (David and Kay)
* Finalize transformation (Tobias and Johannes)
* Looking for Maven project transformation possibilities (Thomas)
* When Maven is set up, the Maven support should be enabled in each Eclipse environment in use (all)

## Next Meeting
Mo. Jan-12 2015, 14:00, INF/2078

# We. Dec-17 2014
We met to talk about the current state of the project. There are no new tasks to assign. Just one remark: The shape related tasks will be fulfilled by Kay now.

## Next Meeting
Tu. Jan-6 2015, 14:00, INF/2078

# Mo. Dec-8 2014
We met to give us a brief status report and planned the creation of a time schedule. The schedule will be elaborated until the next meeting based on the end of January as major goal to finalize the project. Ultimate goal will be the end of February as after that date not all team members are available in Dresden anymore for this winter term.

One design decision that has been done by the transformation team: The transformation will be based on the Epsilon-Transformation Framework.

## Assigned Tasks
* [Balint] Continue the shape development for the editor
* [Johannes+Tobias] Continue the transformation functionality development
* [David] Continue the relation development for the editor (refactoring, tests)
* [David] Create work plan/schedule for the rest of the project
* [Kay] Create tests for the editor (+ documentation work)

## Next Meeting
We. Dec-17 2014, 13:30, INF/2078

# Mo. Dec-1 2014
We met to give us a brief status report. The editor needs further implementation effort, but generally the project including the editor is executable. There are no new task assignments as the work can be continued as usual. The version numbering should be corrected, so that the master branch gets version 1.0 and the develop branch gets version 2.0.

## Next Meeting
Mo. Dec-8 2014, 14:00, INF/2078

# Mo. Nov-17 2014
We elaborated a work plan for the next two weeks (as can be seen in the assigned tasks section below) and fixed some project responsibilities as follows.
* Kay - contact person regarding the graphical model
* Johannes - test supervisor
* Tobias - documentation responsibility
* David - project and team structuring
* Team "Editor" (Balint+Kay+David) - responsible to renovate the graphical editor
* Team "Transformation" (Johannes+Tobias) - responsible to develop the transformation algorithm

Furthermore, we decided to communicate more flexible by means of Skype to become more flexible.

## Assigned Tasks
* [all] Send Skype user name to David
* [David] Distribute all Skype user names among the team
* [David] Import diagrams into project wiki
* [Johannes+Kay] Finalize the new graphical model and distribute a presentation on this model among the team
* [Balint+Kay+David] Renovate the editor based on the new graphical model
* [Tobias+Johannes] Elaborate a transformation algorithm for getting from a graphical notation to a semantic model

## Next Meeting
Mo. Dec-01 2014, 14:00, INF/2078

# Tu. Nov-11 2014
We already decided to separate the graphical model from the semantic model. An open question was, whether the sync between these models should be made instantly (with each change in the graph. model) or on demand (with a single transformation algorithm). We decided to implement the single transformation algorithm.

We want to make sure that there is no manual modification in the generated code.

We identified 4 steps to go through next:

1. Create the graphical model (this week)
2. Make the Editor run again (apprx. 2 weeks)
3. Develop a transformation algorithm (in parallel to step 2, but needs more time)
4. Testing, Bug Fixing, Stabilization

## Assigned Tasks
* [all] We want to assign task responsibilities to each team member. To do this during the next meeting, everyone should make up his mind about which kind of task would fit to him. And: Think about Ecore model transformation, SWT testing and jUnit testing.
* [Kay+Johannes] are now responsible for the graphical model.
* [David] will generate class diagrams for documentation purposes.
* [Balint+Tobias] will upload the generated JavaDoc and continue the documentation.

## Next Meeting
Mo. Nov-17 2014, 14:00, INF/2078

# Mo. Nov-3 2014
We mainly decided today that we will separate the semantic and editor model in our implementation. This leads to consistency issues that shall get resolved by introducing a consistency layer - a bidirectional mapping between the two models.

![Bord Shot Editor Model and 1-2-Model Comparison](img/20141103meeting.jpg)

## Assigned Tasks
* [David] Evaluate yED + Doclet in terms of automatic diagram generation out of the existing 1.0 code base
* [Johannes+Kay] Implement the initial Editor Model
* [Tobias+Balint+David] Identify solutions of how to modify the EditParts

## Next Meeting
Tu. Nov-11 2014, 13:00, INF/2078

# Mo. Oct-27 2014
We decided to continue developing the existing implementation of FRaMED instead of a complete re-implementation from scratch. This decision may change during the next few weeks, as it is hard to evaluate the efford objectively and correctly and if the changes to be made are overwhelmingly much so that a re-implementation becomes more sensible.

## Tasks for the next week
* [Kay] Branching FRaMED to a "development branch" that can be merged to the master later on (just because the branch will consist of errors and the master should be kept stable and executable)
* [Kay] Integration of the new CROM model into FRaMED (which will initially cause errors that should be resolved step by step later on)
* [Team] Update and completion of the documentation of the existing FRaMED implementation, i.e. creating easy to read and understand diagrams for describing the FRaMED structure and behavior.

## Next Meeting
Mo. Nov-03 2014, 14:50, INF/2078

# Mo. Oct-20 2014 - Kick-off Meeting

## Next Meeting
Mo. Oct-27 2014, 14:50, INF/2078