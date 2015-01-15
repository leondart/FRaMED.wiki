[[USERS]] > [[FIRST STEPS]]

## Starting The Editor

Starting the ORM Editor is easy after you have set up the project (using the [[Setup Guide]]): just make a right-click on the `org.framed.orm.model.editor` project in the project manager and select _"Run As" -> "Eclipse Application"_ in the context menu. A new Eclipse instance will be opened with the ORM Editor.

![](https://github.com/leondart/FRaMED/wiki/img/StartORMEditor.png)

## Creating A New Role Model

1. Create an empty project: 
 1. Right click in the project manager
 2. "New" -> "Project..."
 3. Choose the preselected general project
 4. Type in a project name and finish the wizard. A new project should appear in your project manager.
2. Create the Role Model
 1. Right click on the new created project in the project manager
 2. "New" -> "Other..." -> "Example EMF Model Creation Wizards" -> "Orm Model" -> Next
![](https://github.com/leondart/FRaMED/wiki/img/CreateORM.png)
 3. Choose a filename and click on Finish

Now the editor will be opened and you can start creating your role model.

## Saving A Role Model
Saving a role model will create (or update) two files - the graphical model and the corresponding semantic model. During the save action, the model transformation (cf. [[Transformation]]) is triggered, and the graphical representation is transformed into a *CROM* model.