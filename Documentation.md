- [Transformation Specification Rule Documentation](#transformation-specification-rule-documentation)
  - [**Transformation Document Structure**](#transformation-document-structure)
  - [**Transformation elements**](#transformation-elements)
    - [**Configuration Element**](#configuration-element)
    - [**Transformation Rule Element**](#transformation-rule-element)
      - [Flags](#flags)
    - [**Condition Element**](#condition-element)
    - [**Search Element**](#search-element)

# Transformation Specification Rule Documentation

## **Transformation Document Structure**

A transformation specification rule document is compound by multiple transformation elements. Each transformation element has a different meaning and a different participation in the transformation process. The section below describes each transformation element, its characteristics.

## **Transformation elements**

There are four different types of elements: configuration element, transformation rules elements, condition elements and search elements.

### **Configuration Element**

This type of element is used to specify general configuration to be used during the transformation process. This type of element is **mandatory** and each transformation document shall contain **only one** configuration element. This element is structured as follow: 

~~~~
config_element { 
    <specifications>
}
~~~~

The `<specification>` represents one or more specifications allowed inside the `config_element`. All the specifications allowed are presented below:

* `"default_baseIRI" = "http://www.example.com"`
  * **(Mandatory. One occurrence allowed)** Defines the base IRI to be used during the creation of RDF nodes.

* `"export_syntax" = "RDF/XML"`
  * **(Optional. One occurrence allowed)** Defines the tripleset syntax to be exported at the end of the transformation process. Possible values: "RDF/XML", "Turtle" or "N-Triples". In case of absence, the default value is RDF/XML.

* `"has_non_processable_header" = "true"`
  * **(Optional. One occurrence allowed)** Defines if the provided semi-structured data (SSD) files contain a header for each column or not. Possible values: "true" or "false". In case of absence, the default value is "true".

* `"namespace" = "acronym" refers_to "http://www.example.com"`
  * **(Optional. Multiple occurences allowed)** Defines a namespace for a provided ontology in order to facilitate the specification of ontology classes and properties in the transformation rule elements. In case of absence, no namespace is created.

The blockcode below presents a real use of the configuration element:

~~~~
config_element {
    "default_baseIRI" = "http://example.org/onto/individual/",
    "export_syntax" = "N-Triples",
    "has_non_processable_header" = "true",
    "namespace" = "ro" refers_to "http://purl.obolibrary.org/obo/RO",
    "namespace" = "uniprot" refers_to "http://purl.uniprot.org/core/"
}
~~~~


### **Transformation Rule Element**

There are two types of transformation rule: `column_based_rule` and `row_based_rule`. Both types are used to specify the semantic equivalence between the SSD and ontology classes. Both types follow the general syntax presented below (all elements are mandatory, except `<flags>`): 

~~~~
<rule_type> <rule_identifier> [ <SSD_column> <flags> is_equivalent_to <ontology_class> ]{
	<rule_body>
}
~~~~

The `<rule_type>` represents `column_based_rule` or `row_based_rule` rule type. The `<rule_identifier>` is a unique identifier name for this specific rule. The content between the square brackets specify the RDF subject. The `<SSD_column>` is the SSD column name where the RDF subject should be extracted. The `<ontology_class>` is the ontology class that semantically represents the content from the `<SSD_column>`. The `<flags>` are special operations to be performed on the extracted data item (from the SSD Column) and will be further explained later. The `<rule_body>` is the specification of the RDF triple predicates and objects and will be further explained later.

The difference between these types is how the data is retrieved from the SSD files and creates the LOD triples. A column-based rule creates a set of LOD triples by associating a single data item (the first data item of a source column) to a set of data items provided by a target column, whereas a row-based rule creates a set of LOD triples by associating data items provided by a source column to corresponding data items provided by a target column (one association for each existing row of the source column). The figure below illustrate the difference between the rules types where `(a)` refers to `column_based_rule` and `(b)` refers to `row_based_rule`.

![](https://github.com/gcsgpp/SSD2LOD/blob/master/rule-flow-demonstration-alternative.jpg "(a) represents column_based_rule. (b) represents row_based_rule")

The blue rectangle presented in the image above represents the RDF triple subject, the arrow represents the RDF triple predicate and the red rectangle represents the RDF triple object.

The `<rule_body>` specifies the RDF triple predicates and objects and has the following syntax:

~~~~
links_to <triple_object> <flags> using <ontology_predicate>
~~~~

This statements can appear multiple times inside a transformation rule representing multiple relationships between a same triple subject (represented before by the `<SSD_column>` and the `<ontology_class>`) and different triple objects specified in each statement. 

The `<triple_object>` can be either a SSD column header name either the unique identifier of another transformation element. In case a SSD column is provided, the transformation process assumes that the triple object is a primitive object (usually a string). In case a unique identifier of another transformation element is provided, the transformation process assumes that the triple object is the subject node of the specified transformation rule.

In order to facilitate the understanding of the types of rules, the blockcode below presents an example of the `column_based_rule` and of the `row_based_rule` transformation rules.

~~~~
column_based_rule investigation [ "Experiment Identifier" is_equivalent_to "investigation"]{
	links_to "Researcher Names" using "Contributor",
	links_to organismTransformation using "has participant"
}

row_based_rule organismTransformation [ "List of Organisms" is_equivalent_to "organism"]{
	links_to "List of Organisms" using "label",
}
~~~~

The example above presents a `column_based_rule` identified as *investigation*. The triple subject of this rule is the content extracted from the SSD Column *Experiment Identifier* and the RDF node is of type *investigation* (ontology class). This rule contains two rule statements. The first statement links the triple subject to each data item found in the SSD Column *Researcher Names* using the predicate *Contributor*. The second statement links the triple subject to each subject created in the *organismTransformation* rule using the *has participant* predicate.

The `row_based_rule` is identified as *organismTransformation*. This rule transform each data item found in the SSD Column *List of Organisms* into RDF node and use them as triple subject (of type *organism*). Each triple subject created will link to the data item found in the SSD Column *List of Organisms* of its respective SSD line using the predicate *has participant*. 

Additionally, the extracted data item can be modified/manipulated by defining flags.

#### Flags

Flags are special operations that are executed over the extracted data from a `<SSD_column>`. Flags can appear in different places in the transformation specification rule document and are applied to the prior stated `<SSD_column>`. All flags are optional and are listed below:

 * `/NM`
   * `/NM` specifies that the name specified in the `<SSD_column>` it is not a column name but instead is the first data item of the column. In practice this flag overrides the general configuration about the processable header but only for this occurence and not the entire transformation process.
 * `/SP("<character>")` or `/SP("<character>", <position>)`
   * `/SP` specifies that the extracted data item should be exploded by a the specified character. This flag is useful for data item that are concatened by commas, dots, dashs and other characters. In this case, all data item are considered for the transformation process, creating a new RDF triple for each data item.
   * This flag has a variation that allows the specification of each data item (after exploded) the one wants to consider for the transformation process, excluding the others. In this case, the position is a integer number indicating the position of the data that should be used in the trasnformation data. E.g. number 3 indicating the third data item (after exploded by the specified character).
 * `/BaseIRI("<IRI>", "<acronym>")`
   * `/BaseIRI` is used to specifies a custom IRI to be used as basis for the creation of the node IRI, instead of using the base IRI specified by the configuration element. The `<acronym>` is used to specify a namespace in the exported tripleset document.
 * `/DefaultValue("<value>")`
   * `/DefaultValue` is used to replace the extracted data by the specified value. This is useful when one wants to nodes with static content.
 * `/DT("<datatype>")`
   * `/DT` specifies which XML Schema Definition datatype the triple object should be defined in the exported tripleset. Any [primitive XSD datatype](https://www.w3.org/TR/xmlschema11-2/#built-in-primitive-datatypes) available can be used in the `<datatype>`
 * `/ID("<value>")`
   * `/ID` specify a custom value to be appended in the base IRI to create a unique IRI. The default behaviour is to use the data item extracted from the SSD file to append in the base IRI.
 * `/COL("<column_number>", "<filename>")`
   * `/COL` specify the column position in the SSD file to be extracted. This flag is useful when the SSD file contain multiples columns with same header name what will make a unexpected behaviour since the header name must be unique.
 * `/CE("<condition_element_identifier>")`
   * `/CE` specify the Condition Element to be executed during the transformation process. Condition Element is a element to assert that the data item is valid according to few conditions defined. This element will be further explained later. The `<condition_element_identifier>` is the unique identifier of one of the Condition Element specified in the transformation specification rule document.
 * `/SE("<search_element_identifier>", <SPARQL_variable>)`
   * `/SE` specify the Search Element to be executed during the transformation process. Search Element is a element to retrieve external node IRI and reuse it. This element will be further explained later. The `<search_element_identifier>` is the unique identifier of one of the Search Element specified in the transformation specification rule document. The `<SPARQL_variable>` is the specification of the SPARQL variable to be replaced by the data item retrieved from the SSD file, allowing the use of data item as part of the search of external node IRI.
 * `/NODE("<ontology_class>")`
   * `/NODE` states that the triple object specified in the rule statement is a node and not a primitive triple object. This flag is useful when one wants to create a triple object as a node without pointing to another transformation rule element. The `<ontology_class>` specify which type (is a relation) the object node should be.

### **Condition Element**

Condition elements are a mechanism to create data conditionals to be asserted during the transformation process. Condition elements can specify multiple conditionals considering different SSD data items and have a positive return if and only if all the condition statements are true. The condition elements are structured as follow:

~~~~
condition_element <condition_element_identifier>{
	<condition_statement>
}
~~~~

The `<condition_element_identifier>` is a string to unique identify this specific condition element to be later referred by the `/CE` flag in a transformation rule. A `<condition_statement>` is structure as follow:

~~~~
<SSD_column> <flags> <operator> <value>
~~~~

All the terms stated above are mandatory, except the `<flags>` that is optional. The `<SSD_column>` represents the SSD column header name that the SSD data item will be extracted to be asserted. The `<operator>` specify which type of comparisson have to be used. There are six operator available: "==" (equal), "!=" (different), "<" (less than), "<=" (less then or equal to) ">" (greater than), ">=" (greater than or equal to). The `<value>` is the value to be compared to the extracted SSD data item.

When a condition element flag is stated in a transformation rule, it is asserted if all condition statements are true. In case one of the statements are false, the transformation statement is not executed. The conditions statements are asserted considering the SSD file line being processed in time, that is, a condition element is executed as many times as a transformation statement is executed.

The blockcode below presents a example of condition element.

~~~~
condition_element livesInNewYorkAndOver21{
	"people city" == "new york city",
	"people age" > "21"
}
~~~~

### **Search Element**

Search Element is a mechanism to allow the reuse of RDF nodes already published in the web. This mechanism is one based in one of the most important principles of Linked Open Data (LOD) that is to reuse RDF node rather than create RDF node. Search Elements are structured as follows:

~~~~
search_element <search_element_identifier>[<URL>]{$
	<SPARQL_query>
$}
~~~~

The `<search_element_identifier>` is a unique identifier to be later referred. The `<URL>` specify the SPARQL Endpoint URL to be queried remotely. The `<SPARQL_query>` is a SPARQL query written by one that will be send to the provided SPARQL Endpoint in order to retrieve the desired RDF node IRI. 

A Search Element as well as Condition Element is referred using a flag. The `/SE` flag indicates which search element in the transformation specification rule document should be used to retrieve the external node IRI. The second parameter of the `/SE` is a SPARQL veriable that should be replaced by the SSD data item extracted allowing the use of SSD data item as part of the SPARQL query making a adaptive query for each data item being processed.


