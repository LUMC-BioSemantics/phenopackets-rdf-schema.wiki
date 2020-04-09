### Semantic model figure

<p align="center">
    <a href="https://github.com/LUMC-BioSemantics/phenopackets-rdf-schema/blob/master/images/sample_age.png" target="_blank">
        <img src="https://github.com/LUMC-BioSemantics/phenopackets-rdf-schema/blob/master/images/sample_age.png">
    </a>
</p>


***

### ShEx

``` ShEx
-TODO--

```

***

### Example turtle

```ttl
@prefix : <http://purl.org/ejp-rd/phenopackets-rdf-schema/v010/example-rdf/> .
@prefix obo: <http://purl.obolibrary.org/obo/> .
@prefix LNC: <http://purl.bioontology.org/ontology/LNC/> .
@prefix sio: <http://semanticscience.org/resource/> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

:sample1 a obo:NCIT_C43412;
 sio:SIO_000008  :age-at_collection1 .

:age-at_collection1 a sio:SIO_000614; # attribute
    sio:SIO_000332  LNC:MTHU016624; # is about
    sio:SIO_000300 "P25Y3M2D"^^xsd:string . # has value

```

