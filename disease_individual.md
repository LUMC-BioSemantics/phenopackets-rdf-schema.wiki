### Semantic model figure

<p align="center">
    <a href="https://github.com/LUMC-BioSemantics/phenopackets-rdf-schema/blob/master/images/disease_individual.png" target="_blank">
        <img src="https://github.com/LUMC-BioSemantics/phenopackets-rdf-schema/blob/master/images/disease_individual.png">
    </a>
</p>


***

### Example turtle

```ttl
@prefix : <http://purl.org/ejp-rd/phenopackets-rdf-schema/v010/example-rdf/> .
@prefix obo: <http://purl.obolibrary.org/obo/> .
@prefix sio: <http://semanticscience.org/resource/> .
@prefix ordo: <http://www.orpha.net/ORDO/Orphanet_> .


:individual1 a sio:SIO_000498;
  sio:SIO_000008 :disease1. # Attribute

:disease1 a sio:SIO_000614 ;
  sio:SIO_000300 ordo:710; # Value
  sio:SIO_000332 obo:NCIT_C2991 .
```


***

### ShEx

```shex
PREFIX : <http://purl.org/ejp-rd/phenopackets-rdf-schema/v010/shex/>
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX sio: <http://semanticscience.org/resource/> 


:individualShape IRI {
  a [sio:SIO_000498] ;
  sio:SIO_000008 @:diseaseShape 
}

:diseaseShape IRI {
  a [sio:SIO_000614];
  sio:SIO_000300 /^http:\/\/www.orpha.net\/ORDO\/Orphanet_/;
  sio:SIO_000332 [obo:NCIT_C2991]
 }
```


