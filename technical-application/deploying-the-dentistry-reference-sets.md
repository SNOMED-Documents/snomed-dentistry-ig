# Deploying the Dentistry Reference Sets

Effective use of the dentistry reference sets requires access to the content through a terminology service that leverages the features of SNOMED CT. A terminology service is a software function that interfaces with one or more representations of a terminology and exposes operations such as concept lookup, hierarchy traversal, and reference set membership validation.

Different technical options are available, including relational database deployments and terminology servers accessible via a FHIR API (for example, SNOMED International's open-source Snowstorm server). The choice will depend on factors such as organisational infrastructure, integration complexity, and the level of dynamic terminology functionality required.

Regardless of the platform chosen, deployment always involves importing a SNOMED CT Edition and the Derivatives Edition release package into the terminology repository.

## Required Release Packages

To load the dentistry reference sets, the following RF2 packages are required:

* The latest version of the national release applicable to your country, or the SNOMED CT International Edition if no national release is available.
* For national extension packages, the corresponding International Edition version on which the national extension depends must also be loaded.
* The latest version of the SNOMED CT Derivatives Edition release package containing the dentistry reference sets, where the International Edition dependency is not newer than the version in use.

{% hint style="info" %}
**Note**

The release notes accompanying the Derivatives Edition package include a section detailing the International Edition version on which the current release depends. Review this before deployment to confirm compatibility with your existing SNOMED CT installation.
{% endhint %}

## Understanding Releases and Dependencies

Each annual release of the dentistry reference sets is published in July and is aligned with the July release of the SNOMED CT International Edition of the same year. National Editions follow independent release cycles that vary by country, with some released monthly, others quarterly or biannually.

Where a national implementation uses an edition released after the International Edition version that the dentistry reference sets depend on, certain concepts referenced in the reference sets may have been inactivated in the intervening period. SNOMED CT provides mechanisms to manage this through historical associations, which link inactivated concepts to their proposed replacements.

## Implementation Considerations

Implementers have two options for handling the reference sets in relation to potentially inactive concepts:

**Option 1: Use the reference sets as distributed**

Implement the reference sets directly from the published release package, accepting the possibility that a small number of concepts may be inactive in the current national edition. SNOMED CT provides tools and workarounds, including historical associations, to manage the impact of inactive content.

* Benefit: Quicker deployment with no pre-processing required.
* Challenge: Risk of coding with concepts that are inactive in the current national edition.

This option is the most commonly adopted approach, and is generally acceptable provided implementations consistently apply the latest published annual release of the dentistry reference sets.

**Option 2: Pre-processing to resolve inactive concept references**

Before deployment, conduct a processing step to identify and resolve any references to inactive concepts, applying proposed replacement concepts from SNOMED CT historical associations.

* Benefit: The deployed reference sets will be fully aligned with the version of SNOMED CT in use.
* Challenge: Requires SNOMED CT expertise, access to replacement identification services, and infrastructure to publish the updated reference set content.

{% hint style="info" %}
**Managing References to Inactive Concepts**

To identify concepts within the dentistry reference sets that are inactive in the current edition, the following ECL can be used (example using the Odontogram Reference Set):

```
^ 721145008 |Odontogram reference set| {{ C active=0 }}
```

To retrieve only active concepts from the General Dentistry Diagnostic Reference Set:

```
^ 721144007 |General dentistry diagnostic reference set| {{ C active=1 }}
```
{% endhint %}
