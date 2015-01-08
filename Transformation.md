The FRaMED editor works with a separate model. This ensures the simplicity of the original CROM-Model. Moreover, it provides developers with more flexibility and freedom.

To close the gap between the two models of FRaMED and CROM, a model-to-model transformation is implemented. This is done by using the *Epsilon Transformation Language*.
  
# Transformation process
This part will contain some architecture documentation about the the transformation and its working process.

## Assumptions and Prerequisites
The transformation requires some labels, i.e., `NamedElement`s, to follow specific syntactic rules. This is necessary in order to be able to parse the given strings accordingly to their meaning in the graphical model. The assumed syntax is briefly defined in the following (using an EBNF-like notation).

``` Operation := <name> "(" {Parameter} ")" ":" <type> ```

``` Attribute := <name> ":" <type> ```

``` Parameter := Attribute ```

``` Cardinality := (<integer> | "*") [".." (<integer> | "*")] ```

Additional white spaces are ignored. `<name>` and `<type>` both stand for valid Java identifiers. The graphical front-end is responsible for assuring the correct format.

## Transformation Table

<table align="center">
  <thead><tr>
    <th width="20%">Graphical Element</th>
    <th width="40%">Graphical Model</th>
    <th width="40%">Semantic Model</th>
  </tr></thead>
  <tr>
    <td align="center">[[img/transformation/natural_type.png]]</td>
    <td>
    	A <code>Shape</code> with type <code>NaturalType</code>, which contains
    	<ul>
    	<li> a <code>NamedElement</code> for the type's name,
    	<li> a segment (first segment) containing zero or more <code>NamedElement</code>s as attributes,
    	<li> a segment (second segment) containing zero or more <code>NamedElement</code>s as operations.
    	</ul>
    </td>
    <td>A <code>NaturalType</code> with respective name, attributes, and operations.</td>
  </tr>
  <tr>
    <td align="center">[[img/transformation/compartment_type.png]]</td>
    <td>
    	A <code>Shape</code> with type <code>CompartmentType</code>, which contains
    	<ul>
    	<li> a <code>NamedElement</code> for the type's name,
    	<li> a segment (first segment) containing zero or more <code>NamedElement</code>s as attributes,
    	<li> a segment (second segment) containing zero or more <code>NamedElement</code>s as operations,
    	<li> a reference to a child model.
    	</ul>
    </td>
    <td>A <code>CompartmentType</code> with respective name, attributes, operations, and child reference.</td>
  </tr>
  <tr>
    <td align="center">[[img/transformation/role_type.png]]</td>
    <td>
    	A <code>Shape</code> with type <code>RoleType</code>, which contains
    	<ul>
    	<li> a <code>NamedElement</code> for the type's name,
    	<li> a segment (first segment) containing zero or more <code>NamedElement</code>s as attributes,
    	<li> a segment (second segment) containing zero or more <code>NamedElement</code>s as operations,
    	</ul>
    </td>
    <td>A <code>RoleType</code> with respective name, attributes, and operations.</td>
  </tr>
  <tr>
  	<td align="center">[[img/transformation/data_type.png]]</td>
    <td>
    	A <code>Shape</code> with type <code>DataType</code>, which contains
    	<ul>
    	<li> a <code>NamedElement</code> for the type's name,
    	<li> a segment (first segment) containing zero or more <code>NamedElement</code>s as attributes,
    	<li> a segment (second segment) containing zero or more <code>NamedElement</code>s as operations,
    	</ul>
    </td>
    <td>A <code>DataType</code> with respective name, attributes, and operations.</td>
  </td>
</table>

# Testing
To ensure variety in all of our tests without setting up separate models by hand in every one we implemented a parameterized test which loads test cases out of the **testcases** directory inside the **org.framed.transformation.test** plugin. To serialize those test cases a little emf model was build which consists of the **TestCase** case with the following attributes:
- title
- description
- framed model (Which will be transformed)
- crom model (the expected one which is used for comparing purposes)

So we just need to create a new file by using the default EMF-Editor implementation or FRaMED itself (for the framed model) to provide new tests.