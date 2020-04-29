### Semantic model figure
<p align="center">
    <a href="https://github.com/LUMC-BioSemantics/phenopackets-rdf-schema/blob/master/images/sample_tissue.png" target="_blank">
        <img src="https://github.com/LUMC-BioSemantics/phenopackets-rdf-schema/blob/master/images/sample_tissue.png">
    </a>
</p>

***

### ShEx

``` 
PREFIX : <http://purl.org/ejp-rd/phenopackets-rdf-schema/v010/shex/>
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX sio: <http://semanticscience.org/resource/>
PREFIX lnc: <http://purl.bioontology.org/ontology/LNC/> 

:sampleShape IRI {
  a [obo:NCIT_C43412];
  sio:SIO_000008  :sampleTissueShape
}
:sampleTissueShapeShape IRI {
  a [sio:SIO_000614];
  sio:SIO_000332 [obo:NCIT_C19697];  
  sio:SIO_000300 /^http:\/\/purl.obolibrary.org\/obo\/UBERON_/
}
```

***

### Example turtle

```ttl
@prefix : <http://purl.org/ejp-rd/phenopackets-rdf-schema/v010/example-rdf/> .
@prefix obo: <http://purl.obolibrary.org/obo/> .
@prefix sio: <http://semanticscience.org/resource/> .

:sample1 a obo:NCIT_C43412;
sio:SIO_000008  :sample_tissue1 .

:sample_tissue1
    a sio:SIO_000614; # attribute
    sio:SIO_000332 obo:NCIT_C17609; # is about
    sio:SIO_000300 obo:UBERON_0004260. # has value (upper arm blood vessel)
```

