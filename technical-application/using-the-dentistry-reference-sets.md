# Using the Dentistry Reference Sets

Clinical applications will access the dentistry reference set content from the selected terminology repository. The principal functional requirements are: listing all concepts in a given reference set, filtering by text search string for pick-list interfaces, and validating whether a specific concept is a member of the reference set for data entry validation.

This section provides examples of how to interact with the reference sets using a FHIR Terminology Server or a relational database.

## Accessing the Reference Sets from a FHIR Terminology Server

A FHIR Terminology Server provides mechanisms to work with the dentistry reference sets as FHIR ValueSets. The two primary operations are `$expand` (retrieve all members) and `$validate-code` (test membership for a given concept).

### $expand: Get all members of a reference set

Example: retrieve all members of the General Dentistry Diagnostic Reference Set (721144007):

```http
GET [fhir]/ValueSet/$expand?
  url=http%3A%2F%2Fsnomed.info%2Fsct%3Ffhir_vs%3Drefset%2F721144007&count=50
```

The response returns a JSON representation of the reference set members. Each concept entry includes:

* `code`: the SNOMED CT conceptId of the reference set member
* `display`: the preferred term for that concept in the applicable language

Paging parameters `count` and `offset` can be used to manage large result sets.

### $validate-code: Test membership for a given concept

Example: test whether concept 109600005 (Irreversible pulpitis) is a member of the General Dentistry Diagnostic Reference Set:

```http
GET [fhir]/ValueSet/$validate-code?
  system=http://snomed.info/sct
  &code=109600005
  &url=http://snomed.info/sct/900000000000207008/version/[effectiveTime]
      ?fhir_vs=refset/721144007
```

The response includes a boolean `result` field indicating whether the concept is a current member of the reference set.

## Accessing the Reference Sets in a Relational Database

Where the SNOMED CT content has been loaded into a relational database using the RF2 specification table structure, the reference sets can be queried directly using SQL.

### Get all members of a reference set

Example: retrieve all active members of the Odontogram Reference Set (721145008):

```sql
SELECT referencedComponentId
FROM snap_refset_simple
WHERE active = 1
  AND refsetId = 721145008;
```

### Test whether a concept is a member of a reference set

Example: test whether concept 80967001 (Dental caries) is a member of the Odontogram Reference Set:

```sql
SELECT COUNT(referencedComponentId)
FROM snap_refset_simple
WHERE active = 1
  AND refsetId = 721145008
  AND referencedComponentId = 80967001;
```

A result of 0 indicates the concept is not a member. A result of 1 (or greater than zero) indicates it is. Some reference sets may include the same component more than once; any value greater than zero confirms membership.
