To succesfully import SKOS structures into OpenSKOS, use the following XML template. Tags are, of course, repeatable, so you can add multi lingual data if necessary. URL's used in this template are just examples, you can use AnyURI.


```xml
<rdf:RDF 
  xmlns:owl="http://www.w3.org/2002/07/owl#" 
  xmlns:rdfs="http://www.w3.org/2000/01/rdf-schema#" 
  xmlns:dc="http://purl.org/dc/elements/1.1/" 
  xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#" 
  xmlns:dcterms="http://purl.org/dc/terms/" 
  xmlns:skos="http://www.w3.org/2004/02/skos/core#"
>
  <owl:Ontology rdf:about="http://example.com/scheme-name"/>
  <rdf:Description rdf:about="http://example.com/scheme-name">
    <rdf:type rdf:resource="http://www.w3.org/2004/02/skos/core#ConceptScheme"/>
    <dc:title xml:lang="en">Title of your Scheme</dc:title>
    <dc:creator xml:lang="en">Name of the Creator of your Scheme</dc:creator>
    <dc:description xml:lang="en">Description of your Scheme...</dc:description>
    <skos:hasTopConcept rdf:resource="http://example.com/scheme-name/1234567"/>
 </rdf:Description>
  <rdf:Description rdf:about="http://example.com/scheme-name/1234567">
<!-- 
here you can use any of the SKOS classes, see http://www.w3.org/TR/2009/REC-skos-reference-20090818/ 
It is also possible to add <dc:...>, <dcterms...> or <owl:...> tags, the will be indexed as well
-->
    <rdf:type rdf:resource="http://www.w3.org/2004/02/skos/core#Concept"/>
    <skos:notation>1234567</skos:notation>
    <skos:scopeNote xml:lang="en">Scopenote of this concept.</skos:scopeNote>
    <skos:prefLabel xml:lang="en">My Preferred Label</skos:prefLabel>
    <skos:inScheme rdf:resource="hhttp://example.com/scheme-name"/>
    <skos:topConceptOf rdf:resource="http://example.com/scheme-name"/>
    <skos:example xml:lang="en">A example of the usage of `My Preferred Label`</skos:example>
    <dcterms:dateAccepted>2007-11-23T15:27:30</dcterms:dateAccepted>
    <dcterms:modified>2010-10-19T16:17:36</dcterms:modified>
    <dcterms:dateSubmitted>2007-11-23T15:27:30</dcterms:dateSubmitted>
  </rdf:Description>
  <!-- add more Concepts if you like. Remember that large XML files require lots of PHP assigned memory! -->
</rdf:RDF>
```