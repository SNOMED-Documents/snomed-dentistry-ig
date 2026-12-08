# Implementation Approaches and Considerations

Implementing the SNOMED CT dentistry reference sets within a clinical system can significantly improve the quality, consistency, and interoperability of dental documentation. This section outlines general approaches and considerations for integrating the reference sets into dental clinical workflows. These approaches are intended to support dental clinicians, technical implementers, and informatics teams in aligning documentation with standardized dental terminology.

## Key Approaches for Implementing the Dentistry Reference Sets

### Mapping

Mapping the dentistry reference sets to existing local terminology is a common and practical starting point for implementation. By aligning SNOMED CT concepts within the reference sets to equivalent or related terms used in the existing clinical system, mapping allows for an accurate representation of dental-specific concepts without requiring extensive changes to existing infrastructure.

{% hint style="success" %}
**Recommendation**

Collaborate with dental clinical experts to ensure mappings accurately reflect the intended meanings within the dentistry domain. SNOMED International offers a free online mapping service, Snap2SNOMED, which can be used to efficiently map local codes to SNOMED CT concepts from the dentistry reference sets.
{% endhint %}

### Extracting a Plain List of Reference Set Members

In many dental contexts, particularly for populating pick lists or driving structured data entry for diagnosis or odontogram recording, it may be sufficient to extract a flat list of relevant concepts from one of the dentistry reference sets. This approach enables straightforward access to the specific concepts needed without requiring a full terminology server infrastructure.

{% hint style="success" %}
**Recommendation**

For each concept, extract its unique identifier and preferred term to create a streamlined list aligned to your specific implementation context. The SNOMED Term Extractor is a useful tool for this task, allowing efficient extraction of relevant SNOMED CT concepts from a reference set.

For diagnostic recording interfaces, use the General Dentistry Diagnostic Reference Set (721144007). For odontogram recording interfaces, use the Odontogram Reference Set (721145008).

It is important to use the latest version of the reference sets in all implementations.
{% endhint %}

### Utilising Hierarchies

SNOMED CT is organised hierarchically, allowing for flexible navigation from broad categories (such as disorder or clinical finding) down to specific detail (such as a particular type of carious lesion or pulpal condition). Implementers can leverage these hierarchies to provide contextually appropriate pick lists, enhance search functionality, and ensure data can be aggregated at the appropriate level of granularity for reporting and analysis.

For example, a system can use the fact that Symptomatic irreversible pulpitis (711638008) is a subtype of Irreversible pulpitis (109600005), which is a subtype of Pulpitis (32620007), to support queries at any level of this hierarchy without manual curation of each query.

{% hint style="success" %}
**Recommendation**

Utilise the SNOMED CT IS-A hierarchy to support aggregation and reporting. Ensure all implementations use the latest published version of the dentistry reference sets. See [Accessing the Dentistry Reference Sets](accessing-the-dentistry-reference-sets.md) for details on obtaining the current release packages.
{% endhint %}

### Implementing a Terminology Server

Using a terminology server is a robust approach to managing, updating, and integrating SNOMED CT content, including the dentistry reference sets, within a clinical system. Terminology servers provide programmatic access to SNOMED CT and support dynamic updates as new versions of the content become available, enhancing both usability and long-term system maintenance. They facilitate seamless interoperability, particularly when sharing structured dental data across systems or organisations.

{% hint style="success" %}
**Recommendation**

Engage with a technical team experienced in terminology servers and FHIR Terminology Services (FHIR TS) to ensure proper configuration, integration, and maintenance. Their expertise will help optimise server performance, enable updates to align with the annual July release cycle of the dentistry reference sets (see [Release Cycle and Content Updates](release-cycle-and-content-updates.md)), and support interoperability across clinical applications.
{% endhint %}

## Getting Started: Steps and Considerations

The following steps are recommended to support a successful implementation of the dentistry reference sets.

**Engage Relevant Stakeholders**

Begin by engaging your SNOMED CT National Release Center (NRC) or SNOMED International representative. They can offer guidance on accessing and implementing the dentistry reference sets and ensure alignment with regional and international standards. Engaging dental clinical experts early is equally important to ensure that terminology selections accurately reflect clinical intent.

**Review Existing System Capabilities**

Evaluate your current clinical information system's capabilities, focusing on SNOMED CT compatibility, terminology mapping tools, and integration potential with a terminology server or flat reference set distribution. Understanding system readiness will identify technical adjustments needed before implementation.

**Set Clear Goals for Implementation**

Define specific use cases and desired outcomes for the dentistry reference sets, such as standardised diagnostic recording, structured odontogram documentation, improved interoperability with other providers, or support for clinical audit and outcomes analysis. Clear goals will help guide the project scope and implementation strategy.

**Develop a Pilot Project**

Initiate a focused pilot, for example implementing structured diagnostic recording for caries diagnosis or odontogram recording for a specific tooth category. Starting in a constrained scope allows testing and refinement of workflows and user interactions before scaling to full deployment.

**Training and Education**

Provide training for clinical users, particularly dental clinicians and practice staff, to ensure they understand the purpose and benefits of SNOMED CT-coded diagnostic and odontogram records. Demonstrating how structured data supports clinical decision support, audit, and continuity of care will build engagement and confidence.

## Support and Resources

For additional guidance, technical resources, or support with implementing the dentistry reference sets, consider reaching out to:

* **National Release Center (NRC):** [snomed.org/members](https://www.snomed.org/members)
* **Dentistry Clinical Reference Group (CRG):** Participate in discussions or obtain clinical updates related to the dentistry reference sets by engaging with the Dentistry CRG on the [Dentistry CRG Forums page](https://forums.snomed.org/c/clinical-groups/dentistry/28). The CRG is also the appropriate first point of contact for proposing new content or changes to the reference sets (see [Release Cycle and Content Updates](release-cycle-and-content-updates.md)).
* **SNOMED International Implementation Support Team:** [implementation@snomed.org](mailto:implementation@snomed.org)
