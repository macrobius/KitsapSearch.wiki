1509/OID-(object-identifiers)

two digit, decimal, dotted to whatever depth - very bushy compared to ontologies (3 levels, 10 per level) - 00 and 99 reserved

scheme / namespace [metaclass] / class [genus] / subclass [species] / object

linnaeus / organism taxonomy for X / genus / species / subtaxonomy for X [ race, variety ]
permid / entity-or-relation-and-class / numerical-id (00.02.00.12345 is POI 1-12345)

00 reserved for 'natural ontology' (persons, thesauri, ontology classes, description
logics and frame languages)

01 .. 30 or so - 'departments' (L1)
next level is probably schemes, including a 'namespace' scheme
two levels of refinement
leaves at L5

Older work

-----

OIDS Registry

A 'catalog of cataloging schemes'

classification notes: 
- no more information should be revealed about the OID registry
- OID numbers may sometimes be used in opaque contexts without interpretation, along with their near equivalents in diceware namespaces and containers
- relations to certain purl domains might be classified depending on how much leaked
- some digraphs (cryptonyms) are cleared for public/open
- metadata (down to namespace level) is presumed *open* except for secret cryptonym management and some breadcrumbs; should be carefully reviewed for exceptions
- data is default [C] with some automatic rules for [S] (HIPAA, PII, export controls)

General relation to diceware (binomial: namespace/container-compartment)

Domains (and subdomains...) ... Resources (pURLs, URLs etc) starting with 'collections'

URIs IRIs Cool URLs etc - encodings

metadata vs data - first nine schema spaces should reserved and well-considered
so 'truncated toplevel' is feasible (100 x 10 = 1000)

scope: a single (franchise) organisation

domains = department - scheme - namespace - (domain path elements)

Below should be related to YAGO, CYC, etc and use skos, rdf/rdfs-ttl etc

most important direction is *TO* OID not *FROM* OID

POID tables are not exposed below the v1, v2 etc inferred level ('0241' is technically an OID concept)  tag:purl.org,2022: = /taguri:/poid/v1
https://web.archive.org/web/20130707025654/http://blog.telemapics.com/?p=92

NOTE: documentation should be: metadata (domain, namespace) - resources - data

00 Metadata schemas
01-50 reserved for departments
51-97 reserved for federated organisations
98 alt hierachy (reserved)
99 reserved for future expansion

00 domain /kitsap-metadata - common metadata
00.01 JDN and library taxonomies (DDC, etc)
00.02 International and National Standards space, e.g. ASN.1 (which would be in '022' - OIDs(https://en.wikipedia.org/wiki/Object_identifier '1361'='the internet'
00.02.01 CIS schemes - '021'
00.02.02 International Schemes
00.02.03 individual national schemes (00.02.03.01 = Union) - '0231'
00.02.04 POID table schemes '024s' 00.02.04 is a v1 table. '0241'
00.03 Information Science in General - Knowledge bases and graphs, description logics,
semantic web schemes, ontologies in general, YAGO/Freebase/CYC/SUMO-MILO etc - Dublin Core - subject and topic classifications (taxonomies)
00.04 permid and similar schemes - entities, relations, persons, organisations - business related classifications (reuters, industrial SIC, occupation codes)
00.05 Event Analysis schemes - includes organisation mappings to various schemes - alerts and alert classification, including FIS if not standard
00.06 Directorates and TAGS/routing - COFOG - NEWSINT and routing - PROP -qcodes and newscodes - classification - note, individual directorates own their own classification systems - FIS directorates and classifications mapped here, via organisation taxonomy from Event Analysis
00.07 Intelligence Schemes (OSINT, Data Collection...) - Classification schedules - TLP - Data Collection and Collection management (see O6)
00.08 Classification specific to sciences - linnaeus, porphyry, periodic -table, table of the nuclides, SI(MKAS, CGS) and similar standards schemes,
IUPAC, classification of celesital bodies and the like
00.09 external library mapping schemes (tracked domains, sites and URLs)
00.10 mappings to almanacs, encyclopedias, and other standard reference material incl. comenius orbis, wikiographics, and bibliographic catalogs (STC, etc.)
00.11 schemes related to search indexing and indexes - intention and interest hierarchies - advertising
00.12 schemes for linguistic and textual analysis including langauge schemes (SIL) - probably somewhat related to GEOINT (28)
00.13 simulations, models, software, and data science schemes, including computer science and programming languages/libraries

01 A
02 AR Archives and Libraries (see 00.01)
02.01 ABT scheme (X,Y,Z)-roots, T-locations, collections and containers, breadcrumbs
and metadata classifications, lists of websites and purl mappings, taguri management and mapping to pURLs, OIDs,/kitsap and /pseudo domains
02.02 schemes related to indexing sites of interest (wikiography, CofC, 
02.02.01 reference desk
02.02.02 wikiography and folksonomy
02.02.03 sites of interest to archivists - site.forum / thread.post format
02.02.03.01 permaforums (POIDs for subforums)
02.02.03.02 unification mappings of subforums and sites
02.02.04 CofC sites and their public POIDs (archive.org tracked snapshot) CofC is the '224'
02.02.04.01 archive.org tracked snapshots
02.02.04.02 ad hoc official releases
02.02.04.03 fanfic collections - thread compilations
02.02.04.04 leaks and surreptitious copies - phoraleaks (archive dot org; locked case)
02.02.04.05 'locked case' collections
02.02.04.06 individual member collections and publications (official or otherwise)
02.02.04.07 POI in the crust
02.02.04.08 History of the Crust
02.02.04.09 Notable threads, posts, and cabals of the Crust
03 B
04 BI - #PINS goes here
05 C
06 CM - infodots, E, E*, COLL guidance, H - OSINT collection management (non-covert)
- eg osint start pages, the INTs, capabilities, threat modelling

07 D
08 E
09 F
10 G
11 H
12 J
13 K
14 L Education - Learning #SEDU
15 M
16 N
17 P
18 Q
19 R
20 S
21 T Technical #TINT #TPHY #TECH
22 U
23 V
24 W
25 X
26 Y
27 Z
28 GEOINT schemes incl EarthDataViz - UTM, maidenhead, etc - cartographic
projections - geographical ares (unified hierarchy) - what three words
29 Time / calendar schemes
29.01 international standards standards
30 Celestial schemes

Should add bibliographic references to cover Knowledge Engineering topics, lists of standards organizations etc

- diceware standard
- EFF long wordlist and Beale Wordlist

-----

11/Map

Mapping the map (basically typecodes for classification systems)

00 ontology
01 TOPIC
02 Entity (person, organisation)
03 Relation
04 LINK ITEM
05 resid
06 INFO item
07 VAULT item
08 RESID (start 1001)
09 LINK Channel
10 WEBSITE
11 PURL domain
12 XROOT
13 MANTIS
14 ARCHIVE ABT
15 CASE NO
16 DICTIONARY
17 LANGUAGE
18 COUNTRY
19 GEOLOC
20 Industry Code
21 SIC
22 CHEMICAL
23 BIOLOGICAL
24 EPIC CODE (Self-describing data)