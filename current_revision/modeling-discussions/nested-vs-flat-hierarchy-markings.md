# Nested vs. Flat Hierarchy: Markings

Should ARM keep marking classes in a flat hierarchy or organize them into broader and narrower classes? Bookplates and labels are used as examples that suggest how that choice might affect search and display.

**Example item:**

This copy of *Poems, 1894* bears an ownership bookplate and an institutional presentation label.

```turtle
@prefix :        <http://example.org/> .
@prefix arm:     <https://w3id.org/arm/ontology/1.0/> .
@prefix bf:      <http://id.loc.gov/ontologies/bibframe/> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix rdf:     <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .

:item1 a bf:Item ;
    bf:title [ a bf:Title ;
        bf:mainTitle "Poems, 1894"
    ] .

:bookplate1 a arm:Bookplate ;
    rdf:value "Ex Libris Eleanor Woodford" ;
    dcterms:description "Armorial bookplate of Eleanor Woodford on front pastedown" ;
    arm:marks :item1 .

:label1 a arm:Label ;
    rdf:value "Gift of the Friends of the Library" ;
    dcterms:description "Presentation label added by the institution" ;
    arm:marks :item1 .
```

If Bookplate were subclassed under Label (the nested model), a Bookplate entity would implicitly also be a Label. I.e., arm:Bookplate rdfs:subClassOf arm:Label. So users/reasoners could infer: :bookplate1 a arm:Label . However, this assumes that whatever system is being used has good reasoning support.

**Query example 1:** "show me all labels on this item" .  
**Flat model:** returns only :label1 unless query also names arm:Bookplate.  
**Nested model:** returns :label1 and :bookplate1.

**Query example 2:** "show me all items with 'Woodford' on their label" .  
**Flat model:** does not return :item1 unless query explicitly searches on arm:Bookplate, because :bookplate1 is not a subclass of Label.  
**Nested model:** returns :item1 because :bookplate1 is a subclass of Label and contains "Woodford" in its value.

**UI application/use case:** "I want all labels to display in the same area of the item page, regardless of type" .  
**Flat model:** A user interface would need to be pre-programmed by someone who knows that arm:Bookplate and arm:Label are both different types of the same thing in order to display both bookplate1 and label1 together in the same area of the item page. If a new type of label were added to the data, the UI would need to be updated to know about it in order to display it appropriately.  
**Nested model:** A user interface could use a single query to group all types of label on the item, including both bookplate1 and label1, in a single "Label" display area on the page. The ontology creates the semantic link between the two types of label, so the UI does not need to be pre-programmed with the specific types of label that exist in the data.  

## Please post questions, comments, responses, etc. on [this issue](https://github.com/Art-and-Rare-Materials-BF-Ext/arm/issues/90)
