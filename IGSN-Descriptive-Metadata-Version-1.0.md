# IGSN Descriptive Metadata Elements #
Version 1.0 of 2015-01-18

The descriptive metadata schema captures basic characteristics of physical samples and collections.

ID  | Element  | A/C  | Occ  | Definition  | Description and instructions
--- | -------- | ---- | ---- | ----------- | ----------------------------
  | resource| Root element | 1  |  
1 | identifier|C |
1.1 | identifierType|A |
2 | name| |
3 | alternateIdentifiers| |
3.1 | alternateIdentifiers|C|
3.1.1 | identifierType|A|
4 | parentIdentifier| |
4.1 | identifierType| A|
5 | CollectionIdentifier| |
5.1 | identifierType| A|
6 | relatedIdentifiers| |
6.1 | relatedIdentifier|C |
6.1.1 | identifierType| A|
6.1.2 | relationType| A|
7 | description| |
8 | registrant| |
8.1 | identifier| C|
8.1.1 | identifierType| A|
8.2 | name| C|
8.3 | affiliation|C|
8.3.1 | identifier| C|
8.3.1.1 | identifierType| A|
8.3.2 | name| C|
9 | collector| |
9.1 | identifier| C|
9.1.1 | identifierType| A|
9.2 | name| C|
9.3 | affiliation|C|
9.3.1 | identifier| C|
9.3.1.1 | identifierType| A|
9.3.2 | name| C|
10 |contributors | |
10.1 |contributor | C|
10.1.1 | contributorType|A |
10.1.1 | identifier| C|
10.1.1.1 | identifierType| A|
10.1.1.2 | name| C|
11 | geoLocations| |
11.1 |geoLocation | |
11.1.1 | geometry| |
11.1.1.1 | geometryType|A |
11.1.1.2 | sridType| A|
11.1.2 | toponym| |
11.1.2.1 | identifier| C|
11.1.2.1.1 | identifierType| A|
11.1.2.2 | name| c|
12 | resourceTypes| |
12.1 | resourceType|C |
12.2 | alternateResourceTypes| C|
12.2.1 | alternateResourceType|C |
13 | materials| |
13.1 | material|C |
13.2 | alternateMaterials| C|
13.2.1 | alternateMaterial| C|
14 | collectionMethods| |
14.1 | collectionMethod|C |
14.2 | alternatecollectionMethods| C|
14.2.1 | alternatecollectionMethod|C |
15 | collectionTime| |
16 | sampleAccess| |
17 | supplementalMetadata| |
17.1 | record|C |

A = Attribute, C = Child