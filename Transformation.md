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

```
  RoleGroupName := <name> "[" <Cardinality> "]"
```

Additional white spaces are ignored. `<name>` and `<type>` both stand for valid Java identifiers. The graphical front-end is responsible for assuring the correct format.

## Transformation Table

### Rigid Types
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
    	A <code>Shape</code> with type <code>NATURAL_TYPE</code>, which contains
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
    	A <code>Shape</code> with type <code>COMPARTMENT_TYPE</code>, which contains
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
    	A <code>Shape</code> with type <code>DATA_TYPE</code>, which contains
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
      A <code>Shape</code> with type <code>GROUP</code>, which contains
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

### Roles, Role Constraints & Fulfillment
<table align="center">
  <thead><tr>
    <th width="40%">Graphical Element</th>
    <th width="60%">Transformation</th>
  </tr></thead>
  <!-- Role Type ========================================================== -->
  <tr>
    <td align="center" rowspan="2">
      [[img/transformation/role_type.png]]
    </td>
    <td>
      A <code>Shape</code> with type <code>ROLE_TYPE</code>, which contains
      <ul>
        <li>
          a <code>NamedElement</code> for the type's name,
        </li>
        <li> 
          a segment (first segment) containing zero or more <code>NamedElement</code>s as attributes,
        </li>
        <li> 
          a segment (second segment) containing zero or more <code>NamedElement</code>s as operations,
        </li>
        <li>
          a <code>NamedElement</code> (description) for the occurence constraints of the role. 
        </li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>
      A <code>RoleType</code> with respective name, attributes, and operations.
    </td>
  </tr>
  <!-- Role Group ========================================================= -->
  <tr>
    <td align="center" rowspan="2">
      [[img/transformation/role_group.png]]  
    </td>
    <td>
      A <code>Shape</code> with type <code>ROLE_GROUP</code>, which contains
      <ul>
        <li> a <code>NamedElement</code> for the group's name which can contain a cardinality specification for the role group,</li>
        <li>
          a <code>NameElement</code> (description) for the occurence constraints of the role group. 
        </li>
        <li>a reference to a child model, which contains roles.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>
      Transformed to a <code>RoleGroup</code> with respective name (without cardinality), and a correctly transformed child model. The child model's elements are contained in the group.
    </td>
  </tr>
  <!-- Role Constraints =================================================== -->
  <tr>
    <td align="center" rowspan="2">
      [[img/transformation/role_inheritance.png]]

      [[img/transformation/role_prohibition.png]]

      [[img/transformation/role_equivalence.png]]
    </td>
    <td>
      A <code>Relation</code> with one of the following types:
      <ul>
         <li><code>RoleImplication</code></li>
         <li><code>RoleProhibition</code></li>
         <li><code>RoleEquivalence</code></li>
       </ul>
       The role constraint references to a source and target role.
    </td>
  </tr>
  <tr>
    <td>
      Transformed to the respective role contraint, i.e., <code>RoleInheritance</code>, <code>RoleProhibition</code>, or <code>RoleEquivalence</code>. The referenced roles are stored in <code>first</code> (source) and <code>second</code> (target).
    </td>
  </tr>  
  <!-- Fulfillment ======================================================== -->
  <tr>
    <td align="center" rowspan="2">
      [[img/transformation/fulfillment.png]]
    </td>
    <td>
      A <code>Relation</code> of type <code>FULFILLMENT</code>. The relation contains
      <ul>
        <li>a reference to a source shape (has to be a rigid type), and</li>
        <li>a list of referenced roles.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>
      Transformed to a list of <code>Fulfillment</code>s, where for each referenced role a new fulfillment object with source as <code>filler</code> and the respective role as <code>filled</code> attribute.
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
      A <code>Relation</code> of type <code>INHERITANCE</code>. The inheritance relation connects two elements of the same type, i.e., it is one of the following:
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
      A <code>Relation</code> of type <code>RELATIONSHIP</code>, with
      <ul>
        <li>a name,</li>
        <li>source and target elements,</li>
        <li>source and target label, specifying the cardinalities,</li>
        <li>referenced relation constraints which further describe the type of the relationship.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>
      The corresponding <code>Relationship</code> with correct name. The connected role types are referenced via <code>Place</code>s, which also hold the cardinalities. A reference to the transformed relationship is added to each constraint.
    </td>
  </tr>
</table>

### Relationship Constraints
<table align="center">
  <thead><tr>
    <th width="40%">Graphical Element</th>
    <th width="60%">Transformation</th>
  </tr></thead>
  <tr>
    <td align="center" rowspan="2">
      [[img/transformation/relationship_constraints.png]]
    </td>
    <td>
      A <code>Relation</code> with one of five types: <code>TOTAL</code>, <code>CYCLIC</code>, <code>ACYCLIC</code>, <code>REFLEXIVE</code> or <code>IRREFLEXIVE</code>.  
    </td>
  </tr>
  <tr>
    <td>
      Transformed to <code>Total</code>, <code>Cyclic</code>, <code>Acyclic</code>, <code>Reflexive</code> or <code>Irreflexive</code> intra-relationship contraint, respectively. The reference to the relation it constraints is set in the transformation of the relationship itself.
    </td>
  </tr>
  <tr>
    <td align="center" rowspan="2">
      [[img/transformation/relationship_implication.png]]
    </td>
    <td>
      A <code>Relation</code> of type <code>RELATIONSHIP_IMPLICATION</code>. The implication has a source and target relationship.
    </td>
  </tr>
  <tr>
    <td>
      Transformed to <code>RelationshipImplication</code> inter-relationship constraint. The relationship references <code>first</code> and <code>second</code> are set to source and target, respectively.
    </td>
  </tr>
<tr>
    <td align="center" rowspan="2">
      [[img/transformation/relationship_implication.png]]
    </td>
    <td>
      A <code>Relation</code> of type <code>RELATIONSHIP_EXCLUSION</code>. The implication has a source and target relationship.
    </td>
  </tr>
  <tr>
    <td>
      Transformed to <code>RelationshipExclusion</code> inter-relationship constraint. The relationship references <code>first</code> and <code>second</code> are set to source and target, respectively.
    </td>
  </tr>
</table>



# Testing
To ensure variety in all of our tests without setting up separate models by hand in every one we implemented a parameterized test which loads test cases out of the **testcases** directory inside the **org.framed.transformation.test** plug-in. To serialize those test cases a little emf model was build which consists of the **TestCase** case with the following attributes:
- title
- description
- framed model (Which will be transformed)
- crom model (the expected one which is used for comparing purposes)

So we just need to create a new file by using the default EMF-Editor implementation or FRaMED itself (for the framed model) to provide new tests.

## Test generator
For cover all possibilities for (n)-relationships and therefor the combinations of all constraints per relationship, we create a test generator. It is written in python and needs to be called through cmd/terminal. Its output is a new folder with all possible testcases.