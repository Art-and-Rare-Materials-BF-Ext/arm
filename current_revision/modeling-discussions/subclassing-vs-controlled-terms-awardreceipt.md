# Subclassing vs. controlled terms: AwardReceipt

*Discussion document preserved from a former Google Doc, including contributed comments. No final decision is recorded in this document.*

## Example that shows the current subclassing approach - taken from implementation guidelines pages 7-8, with some additions

```turtle
@prefix :     <http://example.org/> .
@prefix arm:  <https://w3id.org/arm/ontology/1.0/> .
@prefix bf:   <http://id.loc.gov/ontologies/bibframe/> .
@prefix wd:   <https://www.wikidata.org/entity/> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

:chatterton a bf:Work ;
arm:receives :awardReceipt1 ;
bf:title [ a bf:Title ;
            bf:mainTitle "Chatterton" ] .

:awardReceipt1 a arm:AwardReceipt, arm:AwardShortlist ;
arm:hasAward <http://www.wikidata.org/entity/Q160082> ; #Wikidata item for "Man Booker Prize"
arm:receivedBy :chatterton ;
bf:date "1987" ;
bf:contribution [ a bf:Contribution ;
            bf:agent <http://id.loc.gov/authorities/names/nb2005015742> ; #Wikidata item for "Booker Prize Foundation"
            bf:role [ a bf:Role ;
            rdfs:label "presenting body"] ] .
```

### Pros

- Querying for specific award types is much simpler
- Different subclasses can have different constraints or implications, e.g. taking different properties; this also aids in reasoning and validation
- Easier to understand what is encompassed by AwardReceipt, this is viewable and understandable just by browsing its subclasses
- Don't have to depend on external vocabularies with different levels of stability

### Cons

- If we want to change a definition or add a class, we have to update the ontology and be aware of any resulting downstream changes while keeping track of existing definitions - more difficult to maintain and less flexible
- Related - could be difficult to scale if we want to define more subclasses of AwardReceipt
- More complexity if an AwardReceipt has multiple types

## Example that shows the controlled term approach

```turtle
@prefix :     <http://example.org/> .
@prefix arm:  <https://w3id.org/arm/ontology/1.0/> .
@prefix bf:   <http://id.loc.gov/ontologies/bibframe/> .
@prefix wd:   <https://www.wikidata.org/entity/> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

:chatterton a bf:Work ;
arm:receives :awardReceipt1 ;
bf:title [ a bf:Title ;
            bf:mainTitle "Chatterton" ] .

:awardReceipt1 a arm:AwardReceipt ;
arm:hasType <http://www.wikidata.org/entity/Q2280006> ; #Wikidata item for "short list"
arm:hasAward <http://www.wikidata.org/entity/Q160082> ; #Wikidata item for "Man Booker Prize"
arm:receivedBy :chatterton ;
bf:date "1987" ;
bf:contribution [ a bf:Contribution ;
            bf:agent <http://id.loc.gov/authorities/names/nb2005015742> ; #Wikidata item for "Booker Prize Foundation"
            bf:role [ a bf:Role ;
            rdfs:label "presenting body"] ] .
```

### Pros

- More flexible and easier to grow over time by either adding new terms to a home-grown vocab or using external vocab, doesn't require changing the ontology's class structure
- Using external vocab is less work for us - we don't have to define anything, just reuse, and this would promote alignment across systems
- Better multilingual support - controlled vocabs can have labels in multiple languages
- Supports AwardReceipts with multiple types

### Cons

- Less support for class-based reasoning or constraints
- Querying might be more difficult/verbose, depending on how many different vocabs are used
- External vocabs have varying levels of stability and accuracy
- Without an appropriate external vocab, we would have to create our own
- Not obvious from looking at ontology what is considered an AwardReceipt

## Technical Considerations

### Comment by Timothy Thompson

*Reflecting my own ([timothy.thompson@yale.edu](mailto:timothy.thompson@yale.edu)) analysis, not necessarily the opinion of the Technical Subteam.*

From an ontology engineering perspective, there is no inherent contradiction between the two approaches. Taking the controlled term approach does not preclude class-based reasoning (indeed, it might help rationalize class-based reasoning and keep it at the right level of abstraction). Example:

Using axioms that are valid in OWL 2.0 RL (the most commonly supported set of axioms), we can define a class that is defined by a property restriction. Here's an example of how a Book class might be specified:

```turtle
###  https://bibfra.mx/yalelibrary/Book
yl:Book rdf:type owl:Class ;
        owl:equivalentClass [ owl:intersectionOf ( bf:Instance
                                                   [ rdf:type owl:Restriction ;
                                                     owl:onProperty bf:carrier ;
                                                     owl:hasValue <http://id.loc.gov/vocabulary/carriers/nc>
                                                   ]
                                                   [ rdf:type owl:Restriction ;
                                                     owl:onProperty bf:issuance ;
                                                     owl:hasValue <http://id.loc.gov/vocabulary/issuance/mono>
                                                   ]
                                                 ) ;
                              rdf:type owl:Class
                            ] .
```

In the AwardShortlist scenario, the property restriction would be on arm:hasType, with the appropriate IRI as value.

```turtle
arm:AwardShortlist rdf:type owl:Class ;
        owl:subClassOf arm:AwardReceipt ;
        owl:equivalentClass [
                rdf:type owl:Restriction ;
                owl:onProperty arm:hasType ;
                owl:hasValue <http://www.wikidata.org/entity/Q2280006>
        ] .
```

A larger issue is that arm:hasType is an abstract property that doesn't really fit within a domain-specific ontology like ARM. It might be better to consider reusing a property like gist:isCategorizedBy from an upper-level ontology like Gist ([https://github.com/semanticarts/gist/tree/develop](https://github.com/semanticarts/gist/tree/develop)).

And then, the decision about which vocabulary/ies to use still needs to be addressed. Maintaining a set of small controlled vocabularies within ARM doesn't seem like a huge maintenance burden, and we already have a few.

## Comment by Kate Bowers

Email from Kate Bowers sent to BIBFRAME-ARM Task Force list on 10/23/2025:

> I don't know enough to comment on the best way to model this, but my repository has two kinds of award resources to think about:
>
> 1. Monographic student works (often manuscripts) that win awards
> 2. Records of the award-giving bodies
>
> I don't know if it will help, but, if you think about "award" not just as a thing won, but a thing that a body of people deliberate about and keep records of their deliberation that also needs to be linked to the award, does that clarify it for you?
>
> [https://hollis.harvard.edu/primo-explore/search?query=sub,exact,Bowdoin%20Prize%20(Harvard%20University),AND&pfilter=pfilter,exact,archives_manuscripts,AND&tab=books&search_scope=HVD_HUA&vid=HVD2&mode=advanced&offset=0](https://urldefense.com/v3/__https://hollis.harvard.edu/primo-explore/search?query=sub,exact,Bowdoin*20Prize*20\(Harvard*20University\),AND&pfilter=pfilter,exact,archives_manuscripts,AND&tab=books&search_scope=HVD_HUA&vid=HVD2&mode=advanced&offset=0__;JSUl!!Dq0X2DkFhyF93HkjWTBQKhk!WH4TRNriVaA62GgGSq_cEa2QEw9r36-S30nxelRwp6sj43CnpgPrU61CDRPiyef8HsmUN8ZsuBgX0Yo199MSy1SsCQqj2u5Bv4_ysC44KvnEFrc$)
>
> Kate

## Please post questions, comments, responses, etc. on [this issue](https://github.com/Art-and-Rare-Materials-BF-Ext/arm/issues/88)
