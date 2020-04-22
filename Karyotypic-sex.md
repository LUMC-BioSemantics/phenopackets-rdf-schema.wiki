### Semantic model figure

<p align="center">
    <a href="https://github.com/LUMC-BioSemantics/phenopackets-rdf-schema/blob/master/images/individual_karyotype.png" target="_blank">
        <img src="https://github.com/LUMC-BioSemantics/phenopackets-rdf-schema/blob/master/images/individual_karyotype.png">
    </a>
</p>

***

### ShEx

``` ShEx

PREFIX : <http://purl.org/ejp-rd/phenopackets-rdf-schema/v010/shex/>
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>


:individualShape IRI {
  a [obo:NCBITaxon_9606]
  sio:SIO_000008 :karotypesexShape
}

:karotypesexShape IRI {
  a [sio:SIO_000614];
  sio:SIO_000332 obo:NCIT_C25215;
  sio:SIO_000300 [UNKNOWN_KARYOTYPE XX XY XO XXY XXX XXYY XXXY XXXX XYY OTHER_KARYOTYPE];
}


```

***

### Example turtle

```ttl
@prefix : <http://purl.org/ejp-rd/phenopackets-rdf-schema/v010/example-rdf/> .
@prefix obo: <http://purl.obolibrary.org/obo/> .
@prefix dct: <http://purl.org/dc/terms/> .
@prefix sio: <http://semanticscience.org/resource/> .

:individual1 a obo:NCBITaxon_9606;
  sio:SIO_000008 :karotypesex1 .

:karotypesex1 a sio:SIO_000614; # attribute
  sio:SIO_000332  <http://purl.bioontology.org/ontology/SNOMEDCT/734840008> ; # is about
  sio:SIO_000332 obo:NCIT_C25215 ; # is about
  sio:SIO_000300 <http://purl.bioontology.org/ontology/SNOMEDCT/734875008>.  # has value
```

