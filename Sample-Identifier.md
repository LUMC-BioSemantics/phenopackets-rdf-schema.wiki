### Semantic model figure

<p align="center">
    <a href="https://github.com/LUMC-BioSemantics/phenopackets-rdf-schema/blob/master/images/sample_id.png" target="_blank">
        <img src="https://github.com/LUMC-BioSemantics/phenopackets-rdf-schema/blob/master/images/sample_id.png">
    </a>
</p>


***

### Example turtle

```ttl
@prefix : <http://purl.org/ejp-rd/phenopackets-rdf-schema/v010/example-rdf/> .
@prefix obo: <http://purl.obolibrary.org/obo/> .
@prefix sio: <http://semanticscience.org/resource/> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix dcterms: <http://purl.org/dc/terms/> .

:biosample_ a obo:OBI_0100051 ; # specimen
    dcterms:description  "Description of the sample" .

:biosample_id_ a sio:SIO_000115; # type identifier
    sio:SIO_000020 :biosample_ ; # denotes
    sio:SIO_000300 "sample1"^^xsd:string .

```


***

### ShEx

``` ShEx
PREFIX : <http://purl.org/ejp-rd/phenopackets-rdf-schema/v010/shex/>
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX edam: <http://edamontology.org/>
PREFIX sio: <http://semanticscience.org/resource/>

:sampleShape IRI {
  a [obo:OBI_0100051] ;
  dct:description xsd:string
 }

:sampleIdShape IRI{
  a sio:SIO_000115 ;
  sio:SIO_000020 @:sampleShape ;
  sio:SIO_000300 xsd:string 
}
```


