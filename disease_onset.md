### Semantic model figure

<p align="center">
    <a href="https://github.com/LUMC-BioSemantics/phenopackets-rdf-schema/blob/master/images/disease_onset.png" target="_blank">
        <img src="https://github.com/LUMC-BioSemantics/phenopackets-rdf-schema/blob/master/images/disease_onset.png">
    </a>
</p>


***

### Example turtle

```ttl
@prefix : <http://purl.org/ejp-rd/phenopackets-rdf-schema/v010/example-rdf/> .
@prefix obo: <http://purl.obolibrary.org/obo/> .
@prefix sio: <http://semanticscience.org/resource/> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

:individual1 a sio:SIO_000498;
  sio:SIO_000008 :diseaseonset1. # Attribute
  
:diseaseonset1 a sio:SIO_000614; # attribute
    sio:SIO_000332 obo:HP_0003674; # is about
    sio:SIO_000300 "P25Y3M2D"^^xsd:string . # has value
```


***

### ShEx

``` ShEx
PREFIX : <http://purl.org/ejp-rd/phenopackets-rdf-schema/v010/shex/>
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX sio: <http://semanticscience.org/resource/>

:individualShape IRI {
  a [sio:SIO_000498];
  sio:SIO_000008  @:diseaseOnsetShape
}
:diseaseOnsetShape IRI {
  a [sio:SIO_000614];
  sio:SIO_000332 [obo:HP_0003674];  
  sio:SIO_000300 xsd:string;
}
```


