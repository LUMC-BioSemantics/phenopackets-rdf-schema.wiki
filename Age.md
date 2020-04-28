### Semantic model figure

<p align="center">
    <a href="https://github.com/LUMC-BioSemantics/phenopackets-rdf-schema/blob/master/images/individual_age.png" target="_blank">
        <img src="https://github.com/LUMC-BioSemantics/phenopackets-rdf-schema/blob/master/images/individual_age.png">
    </a>
</p>


***

### ShEx

``` ShEx
PREFIX : <http://purl.org/ejp-rd/phenopackets-rdf-schema/v010/shex/>
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX sio: <http://semanticscience.org/resource/>

:individualShape IRI {
  a [obo:NCBITaxon_9606];
  sio:SIO_000008 @:ageShape
}

:ageShape IRI {
  a [sio:SIO_000614];
  sio:SIO_000332 [obo:NCIT_C25150];  
  sio:SIO_000300 xsd:string;
}
```

***

### Example turtle

```ttl
@prefix : <http://purl.org/ejp-rd/phenopackets-rdf-schema/v010/example-rdf/> .
@prefix obo: <http://purl.obolibrary.org/obo/> .
@prefix sio: <http://semanticscience.org/resource/> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .


:individual1 a obo:NCBITaxon_9606;
    sio:SIO_000008 :age1.

:age1 a sio:SIO_000614; # attribute
 sio:SIO_000332 obo:NCIT_C25150; # is about
  sio:SIO_000300 "P25Y3M2D"^^xsd:string . # has value

```

