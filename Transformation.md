<img align="left" width="256px" src="img/architecture/framed_transformation.png"/>
The FRaMED editor works with a separate model. This ensures the simplicity of the original CROM-Model. Moreover, it provides developers with more flexibility and freedom.

To close the gap between the two models of FRaMED and CROM, a model-to-model transformation is implemented. This is done by using the *Epsilon Transformation Language*.
  
# Transformation process
This part will contain some architecture documentation about the the transformation and its working process.

## Assumptions and Prerequisites
The transformation requires some labels, i.e., `NamedElement`s, to follow specific syntactic rules. This is necessary in order to be able to parse the given strings accordingly to their meaning in the graphical model. The assumed syntax is briefly defined in the following (using an EBNF-like notation).

``` 
  Operation := <name> "(" {Parameter} ")" ":" <type> 
```

```
  Attribute := <name> ":" <type> 
```

```
  Parameter := Attribute 
```

```
  Cardinality := (<integer> | "*") [".." (<integer> | "*")] 
```

Additional white spaces are ignored. `<name>` and `<type>` both stand for valid Java identifiers. The graphical front-end is responsible for assuring the correct format.

## Transformation Table

### Rigid and Anti-Rigid Types
<table align="center">
  <!-- Title ============================================================= -->
  <thead><tr>
    <th width="40%">Graphical Element</th>
    <th width="60%">Transformation</th>
  </tr></thead>
  <!-- Natural Type ====================================================== -->
  <tr>
    <td align="center" rowspan="2">
      [[img/transformation/natural_type.png]]
    </td>
    <td>
    	A <code>Shape</code> with type <code>NaturalType</code>, which contains
    	<ul>
      	<li> a <code>NamedElement</code> for the type's name,</li>
      	<li> a segment (first segment) containing zero or more <code>NamedElement</code>s as attributes,</li>
      	<li> a segment (second segment) containing zero or more <code>NamedElement</code>s as operations.</li>
    	</ul>
    </td>    
  </tr>
  <tr>
    <td>
      A <code>NaturalType</code> with respective name, attributes, and operations.
    </td>
  </tr>
  <!-- Compartment Type =================================================== -->
  <tr>
    <td align="center" rowspan="2">
      [[img/transformation/compartment_type.png]]
    </td>
    <td>
    	A <code>Shape</code> with type <code>CompartmentType</code>, which contains
    	<ul>
      	<li> a <code>NamedElement</code> for the type's name,</li>
      	<li> a segment (first segment) containing zero or more <code>NamedElement</code>s as attributes,</li>
      	<li> a segment (second segment) containing zero or more <code>NamedElement</code>s as operations,</li>
      	<li> a reference to a child model. The child model can contain parts with roles, relationships, and constraints.</li>
    	</ul>
    </td>    
  </tr>
  <tr>
    <td>
      A <code>CompartmentType</code> with respective name, attributes, operations, and child reference.
    </td>
  </tr>
  <!-- Data Type ========================================================== -->
  <tr>
  	<td align="center" rowspan="2">
      [[img/transformation/data_type.png]]
    </td>
    <td>
    	A <code>Shape</code> with type <code>DataType</code>, which contains
    	<ul>
      	<li> 
          a <code>NamedElement</code> for the type's name,
        </li>
      	<li> 
          a segment (first segment) containing zero or more <code>NamedElement</code>s as attributes,
        </li>
      	<li> 
          a segment (second segment) containing zero or more <code>NamedElement</code>s as operations.
        </li>
    	</ul>
    </td>
  </tr>
  <tr>
    <td>
      A <code>DataType</code> with respective name, attributes, and operations.
    </td>
  </tr>
  <!-- Role Type ========================================================== -->
  <tr>
    <td align="center" rowspan="2">
      [[img/transformation/role_type.png]]
    </td>
    <td>
      A <code>Shape</code> with type <code>RoleType</code>, which contains
      <ul>
        <li>
          a <code>NamedElement</code> for the type's name,
        </li>
        <li> 
          a segment (first segment) containing zero or more <code>NamedElement</code>s as attributes,
        </li>
        <li> 
          a segment (second segment) containing zero or more <code>NamedElement</code>s as operations.
        </li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>
      A <code>RoleType</code> with respective name, attributes, and operations.
    </td>
  </tr>
</table>

### Groups
<table align="center">
  <thead><tr>
    <th width="40%">Graphical Element</th>
    <th width="60%">Transformation</th>
  </tr></thead>
  <tr>
    <td align="center" rowspan="2">
      [[img/transformation/group.png]]  
    </td>
    <td>
      A <code>Shape</code> with type <code>Group</code>, which contains
      <ul>
        <li> a <code>NamedElement</code> for the group's name,</li>
        <li>a reference to a child model, which can contain arbitrary model elements.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>
      A <code>Group</code> with respective name, and a correctly transformed child model. The child model's elements are contained in the group.
    </td>
  </tr>
</table>

### Relations and Relationships
<table align="center">
  <thead><tr>
    <th width="40%">Graphical Element</th>
    <th width="60%">Transformation</th>
  </tr></thead>
  <tr>
    <td align="center" rowspan="2">
      [[img/transformation/inheritance.png]]
    </td>
    <td>
      A <code>Relation</code> of type <code>Inheritance</code>. The inheritance relation connects two elements of the same type, i.e., it is one of the following:
      <ul>
        <li><code>DataInheritance</code> between data types</li>
        <li><code>NaturalInheritance</code> between natural types</li>
        <li><code>CompartmentInheritance</code> between compartment types</li>
        <li><code>RoleInheritance</code> between role types</li>
      </ul>      
    </td>
  </tr>
  <tr>
    <td>
      The corresponding, specific inheritance type with <code>super</code> and <code>sub</code> references. Furthermore, the relation is added to the outgoing relations of the source, and to the incoming relations of the target type.
    </td>
  </tr>
  <tr>
    <td align="center" rowspan="2">
      [[img/transformation/relationship.png]]
    </td>
    <td>
      A <code>Relation</code> of type <code>Relationship</code>, with
      <ul>
        <li>a name,</li>
        <li>source and target elements,</li>
        <li>source and target label, specifying the cardinalities,</li>
        <li>referenced relations which further describe the type of the relationship,</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>
      The corresponding <code>Relationship</code> with correct name. The connected role types are referenced via <code>Place</code>s, which also hold the cardinalities. 
    </td>
  </tr>
</table>

<table align="center">
  <thead><tr>
    <th width="40%">Graphical Element</th>
    <th width="60%">Transformation</th>
  </tr></thead>
  <tr>
    <td align="center" rowspan="2">
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      
    </td>
  </tr>
</table>

### Constraints

# Testing
To ensure variety in all of our tests without setting up separate models by hand in every one we implemented a parameterized test which loads test cases out of the **testcases** directory inside the **org.framed.transformation.test** plug-in. To serialize those test cases a little emf model was build which consists of the **TestCase** case with the following attributes:
- title
- description
- framed model (Which will be transformed)
- crom model (the expected one which is used for comparing purposes)

So we just need to create a new file by using the default EMF-Editor implementation or FRaMED itself (for the framed model) to provide new tests.