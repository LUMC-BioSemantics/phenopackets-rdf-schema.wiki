### Semantic model figure

<p align="center">
    <a href="https://github.com/LUMC-BioSemantics/phenopackets-rdf-schema/blob/master/images/sample_procedures.png" target="_blank">
        <img src="https://github.com/LUMC-BioSemantics/phenopackets-rdf-schema/blob/master/images/sample_procedures.png">
    </a>
</p>


***

### ShEx

``` ShEx
PREFIX : <http://purl.org/ejp-rd/phenopackets-rdf-schema/v010/shex/>
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX sio: <http://semanticscience.org/resource/>
PREFIX lnc: <http://purl.bioontology.org/ontology/LNC/> 

:sampleShape IRI {
  a [obo:NCIT_C43412];
  sio:SIO_000008  @:procedureShape
}
:procedureShapeShape IRI {
  a [sio:SIO_000614];
  sio:SIO_000332 obo:NCIT_C18020;  
  sio:SIO_000300 /^http:\/\/purl.obolibrary.org\/obo\/NCIT_/;
  sio:SIO_000253 @:bodysiteShape
}
:bodysiteShape IRI {
 a [lnc:MTHU017829];
 sio:SIO_000300 /^http:\/\/purl.obolibrary.org\/obo\/UBERON_/
}
```

***

### Example turtle

```ttl
@prefix : <http://purl.org/ejp-rd/phenopackets-rdf-schema/v010/example-rdf/> .
@prefix obo: <http://purl.obolibrary.org/obo/> .
@prefix sio: <http://semanticscience.org/resource/> .
@prefix lnc: <http://purl.bioontology.org/ontology/LNC/MTHU017829> 

:sample1 a obo:NCIT_C43412;
sio:SIO_000008  :procedure1 .

:procedure1
    a sio:SIO_000614; # attribute
    sio:SIO_000332 obo:NCIT_C18020; # is about (Diagnostic procedure)
    sio:SIO_000300 obo:NCIT_C28743. # has value (Punch biopsy)
    sio:SIO_000253 :bodysite1 .

:bodysite1
   a lnc:MTHU017829; #(body site)
   sio:SIO_000300 obo:UBERON_0003403 . 
```