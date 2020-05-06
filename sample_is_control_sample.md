### Semantic model figure
<p align="center">
    <a href="https://github.com/LUMC-BioSemantics/phenopackets-rdf-schema/blob/master/images/sample_is_control_sample.png" target="_blank">
        <img src="https://github.com/LUMC-BioSemantics/phenopackets-rdf-schema/blob/master/images/sample_is_control_sample.png">
    </a>
</p>

***

### ShEx

``` 
PREFIX : <http://purl.org/ejp-rd/phenopackets-rdf-schema/v010/shex/>
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX sio: <http://semanticscience.org/resource/>

:sampleShape IRI {
  a [obo:NCIT_C43412];
  sio:SIO_000008  @:sampleControlShape
}
:sampleControlShape IRI {
  a [sio:SIO_000614];
  sio:SIO_000332 [obo:ncit_C61299];  
  sio:SIO_000300 [obo:ncit_C68850 obo:ncit_C68851]  # True or false
}
```

***

### Example turtle

```
@prefix : <http://purl.org/ejp-rd/phenopackets-rdf-schema/v010/example-rdf/> .
@prefix obo: <http://purl.obolibrary.org/obo/> .
@prefix sio: <http://semanticscience.org/resource/> .

:sample1 a obo:NCIT_C43412;
sio:SIO_000008  :sample_diagnosticmarker1 .

:sample_is_control_sample1
    a sio:SIO_000614; # attribute
    sio:SIO_000332 obo:ncit_C61299; # is about
    sio:SIO_000300 obo:ncit_C68850. # has value (true or false)

```

