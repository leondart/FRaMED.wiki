[[HOME]] > [[DEVELOPERS]] > [[BEGINNERS INTRODUCTION]]

This section is intended as a guideline and starting point for novice *FRaMED* developers and contributors. Here you will find useful information about *FRaMED*'s architecture and the underlying technologies and frameworks.

## Setup Guide
The [[Setup Guide|setup_guide]] describes which Eclipse plug-ins are required and where you can get them.

## Structure of *FRaMED*
The architectural structure of *FRaMED* is based on the Eclipse Plug-in structure and (loosely) on the Model-View-Controller (MVC) pattern. The graphical representation of underlying EMF models is implemented using the GEF framework. 

[[img/architecture/framed_structure_overview.png | align=center]]

The figure above shows the conceptual architecture of *FRaMED*. The editor consists of three main parts, the __Editor UI__, the __Graphical Model__, and the __Transformation__. For further information go to the [[Architecture]] page.

More detailed information about the specific packages or modules can be found under [[Packages]].

## Underlying Frameworks and Technologies
We are using the [Eclipse Modeling Framework (EMF)](http://www.eclipse.org/modeling/emf/) and the [Graphical Editing Framework (GEF)](http://www.eclipse.org/gef/) for implementing the ORM editor. The transformation from ORM to CROM uses the [Epsilon Transformation Language (ETL)](http://eclipse.org/epsilon/doc/etl/).
* [GEF Documentation](https://eclipse.org/gef/documentation.php), [GEF Tutorials](http://www.vainolo.com/tutorials/gef-tutorials/), and [GEF Programmer's Guide](http://help.eclipse.org/kepler/index.jsp?topic=/org.eclipse.gef.doc.isv/guide/guide.html)
* [EMF Documentation](http://eclipse.org/modeling/emf/docs/)
* [The Epsilon Book](http://eclipse.org/epsilon/doc/book/)