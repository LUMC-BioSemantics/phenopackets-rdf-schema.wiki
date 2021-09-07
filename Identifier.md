### Semantic model figure

<p align="center">
    <a href="https://github.com/LUMC-BioSemantics/phenopackets-rdf-schema/blob/master/images/individual_id.png" target="_blank">
        <img src="https://github.com/LUMC-BioSemantics/phenopackets-rdf-schema/blob/master/images/individual_id.png">
    </a>
</p>

***

### Example turtle

```ttl
@prefix : <http://purl.org/ejp-rd/phenopackets-rdf-schema/v010/example-rdf/> .
@prefix obo: <http://purl.obolibrary.org/obo/> .
@prefix sio: <http://semanticscience.org/resource/> .

:individual1 a sio:SIO_000498.

:individual1_id1 a sio:SIO_000115; # Identifier
  sio:SIO_000300 "patient:0";
  sio:SIO_000020 :individual1.

:individual1_alt_id1 a sio:SIO_000115, obo:NCIT_C90353; # Alternative identifier
  sio:SIO_000300 "patient:0 alt id";
  sio:SIO_000020 :individual1.
```
***

### ShEx

``` ShEx
PREFIX : <http://purl.org/ejp-rd/phenopackets-rdf-schema/v010/shex/>
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX sio: <http://semanticscience.org/resource/>

:individualShape IRI {
  a [sio:SIO_000498]
}

:identifierShape IRI {
  a [sio:SIO_000115 obo:NCIT_C90353];
  sio:SIO_000300 xsd:string;
  sio:SIO_000020 @:individualShape
}
```

