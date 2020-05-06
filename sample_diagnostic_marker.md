### Semantic model figure
<p align="center">
    <a href="https://github.com/LUMC-BioSemantics/phenopackets-rdf-schema/blob/master/images/sample_diagnostic_marker.png" target="_blank">
        <img src="https://github.com/LUMC-BioSemantics/phenopackets-rdf-schema/blob/master/images/sample_diagnostic_marker.png">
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
  sio:SIO_000008  @:sampleDMShape
}
:sampleDMShape IRI {
  a [sio:SIO_000614];
  sio:SIO_000332 [obo:ncit_C15607];  
  sio:SIO_000300 [/^http:\/\/purl.obolibrary.org\/obo\/NCIT_/] 
}
```
OR
``` 
PREFIX : <http://purl.org/ejp-rd/phenopackets-rdf-schema/v010/shex/>
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX sio: <http://semanticscience.org/resource/>

:sampleShape IRI {
  a [obo:NCIT_C43412];
  sio:SIO_000008  @:sampleDMShape
}
:sampleDMShape IRI {
  a [sio:SIO_000614];
  sio:SIO_000332 [obo:ncit_C15607];  
  sio:SIO_000300 [obo:ncit_C100420 obo:ncit_C102282 obo:ncit_C106575 obo:ncit_C111327 obo:ncit_C112947 obo:ncit_C114225 obo:ncit_C117861 obo:ncit_C117866 obo:ncit_C119269 obo:ncit_C120624 obo:ncit_C120663 obo:ncit_C120666 obo:ncit_C121183 obo:ncit_C122113 obo:ncit_C122155 obo:ncit_C122159 obo:ncit_C122175 obo:ncit_C122838 obo:ncit_C122839 obo:ncit_C125949 obo:ncit_C125950 obo:ncit_C127613 obo:ncit_C127636 obo:ncit_C127771 obo:ncit_C129766 obo:ncit_C129771 obo:ncit_C130101 obo:ncit_C130102 obo:ncit_C16859 obo:ncit_C17241 obo:ncit_C17635 obo:ncit_C17755 obo:ncit_C18307 obo:ncit_C18687 obo:ncit_C20043 obo:ncit_C61045 obo:ncit_C61046 obo:ncit_C61047 obo:ncit_C61048 obo:ncit_C61049 obo:ncit_C62673 obo:ncit_C64470 obo:ncit_C64807 obo:ncit_C64814 obo:ncit_C64816 obo:ncit_C64858 obo:ncit_C70617 obo:ncit_C74682 obo:ncit_C74683 obo:ncit_C74684 obo:ncit_C74718 obo:ncit_C74719 obo:ncit_C74747 obo:ncit_C74748 obo:ncit_C74749 obo:ncit_C74750 obo:ncit_C74751 obo:ncit_C74756 obo:ncit_C74757 obo:ncit_C74758 obo:ncit_C74759 obo:ncit_C74775 obo:ncit_C74776 obo:ncit_C74793 obo:ncit_C74794 obo:ncit_C80208 obo:ncit_C80209 obo:ncit_C81928 obo:ncit_C81993 obo:ncit_C82036 obo:ncit_C82038 obo:ncit_C82039 obo:ncit_C82040 obo:ncit_C82041 obo:ncit_C82376 obo:ncit_C88225 obo:ncit_C88226 obo:ncit_C92238 obo:ncit_C92251 obo:ncit_C92283 obo:ncit_C92284 obo:ncit_C92285 obo:ncit_C92292 obo:ncit_C92302 obo:ncit_C92303 obo:ncit_C94473 obo:ncit_C94597 obo:ncit_C94996 obo:ncit_C96641 obo:ncit_C96645 obo:ncit_C98792 obo:ncit_C100423 obo:ncit_C102260 obo:ncit_C103364 obo:ncit_C103366 obo:ncit_C103367 obo:ncit_C103368 obo:ncit_C103369 obo:ncit_C103370 obo:ncit_C103808] 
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

:sample_diagnosticmarker1
    a sio:SIO_000614; # attribute
    sio:SIO_000332 obo:ncit_C15607; # is about
    sio:SIO_000300 obo:ncit_C68748. # has value ((HER2/Neu Positive))
```

