# SNOMED CT Content for Dentistry

## How Dental Content is Represented in SNOMED CT

SNOMED CT is a concept-based terminology: every clinical idea (a disease, a finding, an anatomical structure) is represented by a concept with a unique, stable numeric identifier. This identifier is the persistent anchor for that clinical meaning across systems, versions, and languages. Concepts are organized into hierarchies through IS-A relationships, which establish that one concept is a kind of another. This hierarchical structure supports both precise coding at the point of care and aggregation at broader levels for reporting and analysis.

Dental content in SNOMED CT spans several top-level hierarchies:

**Clinical finding:** Concepts in this hierarchy represent states that can be observed, assessed, or diagnosed: disease conditions, abnormal findings, and normal findings that are clinically relevant. The vast majority of concepts used in dental diagnostic recording sit within this hierarchy.

**Body structure:** Concepts in this hierarchy represent anatomical structures (teeth, surfaces, periodontal tissues, supporting bone, the oral mucosa) that are used to specify the location of findings. These body structure concepts are central to odontogram implementation, where a clinical finding must be associated with a specific tooth or site.

**Procedure:** Concepts in this hierarchy represent clinical interventions and dental treatments. While procedural documentation falls outside the primary scope of this guide, procedure concepts are relevant where diagnostic and procedural records are linked, for example in treatment planning and outcomes tracking.

**Record artifact:** Concepts in this hierarchy represent document and record types used in clinical practice, such as dental charts and clinical reports. These concepts support structured documentation workflows and the representation of clinical records as data objects.

**Qualifier value:** Concepts in this hierarchy represent the values used in concept modeling and post-coordination. In dental implementation, qualifier values enable the precise specification of clinical statements beyond what a single pre-coordinated concept can express, for example specifying laterality, severity, or clinical stage as part of a structured clinical entry.

**Substance:** Concepts in this hierarchy represent materials and chemical entities relevant to dental practice, including restorative materials, medicaments, and substances associated with adverse reactions or risk factors.

**Physical object:** Concepts in this hierarchy represent dental instruments, devices, prostheses, and implants. These concepts support documentation of materials used in treatment and are relevant where device or material tracking is part of the clinical record.

This breadth of hierarchy coverage means SNOMED CT can represent not only diagnostic findings but the full context surrounding a clinical encounter in dentistry. The primary focus of this implementation guide, however, remains the clinical finding and body structure hierarchies as they apply to diagnostic recording and odontogram use.

## Key Clinical Finding Subhierarchies Relevant to Dentistry

Within the Clinical finding hierarchy, dental content is distributed across several subhierarchies that correspond to the major domains of dental diagnosis. Implementers should be aware of the principal groupings, as these shape how content is organized in reference sets and how queries across diagnostic data can be structured.

**Dental caries** is one of the most granular areas of dental content in SNOMED CT. The concept 80967001 |Dental caries (disorder)| has 27 direct child concepts, covering distinctions including depth of lesion, tooth region, activity status, and surface type. Clinically significant examples include:

* Dental caries extending into dentin (442551007)
* Active dental caries (733968004)
* Enamel caries (80353004)
* Cervical caries (716364007)
* Caries of smooth surface of tooth (711175004)
* Carious exposure of pulp (700046006)

This granularity directly supports a key clinical distinction: caries into the outer versus inner third of dentine implies materially different clinical pathways in materials, technique, and urgency. SNOMED CT provides the concept space to capture and act on that distinction in a structured, computable form.

**Pulpal conditions** are grouped under 57203004 |Disorder of pulp of tooth|, with 17 direct children covering the full range of pulpal diagnosis, including:

* Pulpitis (32620007)
* Irreversible pulpitis (109600005)
* Symptomatic irreversible pulpitis (711638008)
* Asymptomatic irreversible pulpitis (711639000)
* Necrosis of the pulp (42711005)
* Pulpal abscess (387665005)
* Exposure of tooth pulp (370484007)

The distinction between symptomatic and asymptomatic irreversible pulpitis is not merely descriptive. It carries direct implications for urgency, patient communication, and treatment sequencing.

**Periodontal conditions** are represented under 2556008 |Periodontal disease|, including chronic periodontitis and necrotizing periodontal disease. A recommended value set for periodontal diagnoses is described below.

## The Dentistry Reference Set Family

The concept Dentistry Reference Set (721143001) serves as the parent grouping for specific dentistry reference sets. Each constrains the full SNOMED CT terminology to the concepts most appropriate for a specific clinical purpose.

**General Dentistry Diagnostic Reference Set (721144007)**

This reference set defines the subset of SNOMED CT concepts appropriate for recording dental diagnoses in general dentistry settings. It reflects the empirical finding that a relatively small number of concepts covers the large majority of diagnostic encounters in general practice, with the set expanding over time through annual updates reviewed by the Dentistry CRG. For implementers, this constrained set is the recommended binding for diagnostic recording interfaces: it limits the concept space at the point of care to what is clinically relevant, significantly improving both usability and data consistency.

**Odontogram Reference Set (721145008)**

This reference set defines the subset of concepts appropriate for tooth-level documentation: the conditions, findings, and observations that can be associated with specific teeth and oral structures in a structured chart. It provides the terminology layer for odontogram implementations that aim to produce structured, interoperable data rather than graphical-only records.

**Periodontal Reference Set (787444003)**

There is a concept for Periodontal Reference Set (787444003) but there are currently no members. The development of this reference set is under discussion and consideration by the Dentistry CRG. If you have a use case for a periodontal reference set, please contact the Dentistry CRG or [info@snomed.org](mailto:info@snomed.org).

### Recommended Periodontal Value Set

In the absence of a released periodontal reference set, implementers who need to support patient-level periodontal diagnoses can use the following recommended value set. It is defined intensionally, using Expression Constraint Language (ECL), so that it automatically includes new subtypes as they are added to SNOMED CT.

```
<< 41565005 |Periodontitis| OR
<< 18718003 |Gingival disease| OR
<< 699422003 |Dental peri-implantitis| OR
<< 109706009 |Alveolar bone loss| OR
<< 235006007 |Periodontal and endodontic lesion|
```

Each of these concepts is a direct subtype of 2556008 |Periodontal disease|. The value set deliberately does not use `<< 2556008 |Periodontal disease|` on its own, because that subhierarchy also includes content that is not appropriate for periodontal diagnosis in general dental practice, such as fractures and malignant neoplasms of the alveolar process and developmental anomalies of the jaw.

{% hint style="info" %}
**Note**

This value set supports the recording of periodontal _diagnoses_ at the patient level. Periodontal charting (for example, probing depths, bleeding on probing, and furcation involvement recorded per site) remains out of scope for the current version of this guide. The recommended value set is subject to review by the Dentistry CRG and may be refined or replaced if a periodontal reference set is released.
{% endhint %}

## Concept Modeling: How Meaning is Structured

For implementers designing systems that use SNOMED CT dental content, understanding how concepts are modeled matters beyond simply knowing their identifiers. SNOMED CT concepts carry defining relationships: not just IS-A hierarchical links, but attribute relationships that express the clinical meaning of a concept in a computable form.

For a disorder concept such as dental caries, the defining attributes specify the finding site (pulp of tooth) and the associated morphology, and the pathological process. This formal modeling supports:

* Query precision: systems can retrieve all disorders affecting a particular anatomical site without relying on text matching
* Inference: a system can determine that symptomatic irreversible pulpitis is a kind of irreversible pulpitis, which is a kind of pulpitis, which is a kind of disorder of pulp of tooth, enabling queries at any level of granularity
* Interoperability: when two systems use the same SNOMED CT concept identifier, they are referring to the same formally defined clinical meaning, regardless of the display language or local terminology used

Concepts in SNOMED CT can have one of two definition statuses: Fully Defined (where the combination of defining relationships is sufficient to distinguish the concept from all others) or Primitive (where the formal definition is incomplete and the concept relies partly on its position in the hierarchy). Both types are valid for use in clinical systems; the distinction is relevant to terminology editors and inference engines rather than to point-of-care data entry.

Post-coordination and qualifier values extend what is expressible beyond pre-coordinated concepts. Where a single concept does not capture the full clinical detail required, qualifier value concepts can be combined with a base concept to form a post-coordinated expression. For example, a finding concept can be qualified with a severity value or a staging qualifier to produce a more precise clinical statement. This is particularly relevant in dental contexts where gradations of condition severity or activity status need to be recorded and where pre-coordinated concepts at that level of specificity may not yet exist in the terminology.

Demonstrator: [https://ihtsdo.github.io/iid-postcoordination/](https://ihtsdo.github.io/iid-postcoordination/)

## Exploring the Content

The dental reference sets can be explored using the SNOMED CT Derivatives Browser, which provides access to the International Derivatives edition containing the dentistry reference sets. The browser is available at: [SNOMED CT Derivatives Browser](https://snomedbrowser.org/?perspective=full&conceptId1=404684003&edition=MAIN/SNOMEDCT-DERIVATIVES/2025-07-01&release=&languages=en)

### Exploring All Members of a Dental Reference Set

The following steps show how to view all members of one of the dental reference sets, for example the General Dentistry Diagnostic Reference Set.

1. **Open the SNOMED CT Derivatives Browser.** Navigate to the browser. Confirm that the edition shown is SNOMEDCT-DERIVATIVES.
2. **Click "Refset".** Select the "Refset" tab in the left-hand panel. This displays the list of all reference sets available in the Derivatives edition.
3. **Locate the dental reference sets.** Scroll down the list to find the dentistry reference sets. The three sets relevant to this implementation guide are: General Dentistry Diagnostic Reference Set (721144007), Odontogram Reference Set (721145008), and Periodontal Reference Set (787444003) (note: there are no current members of this reference set). Click the row for the reference set you wish to explore.
4. **Click "Members".** Select the "Members" tab in the concept detail panel. All member concepts of that reference set are listed with their concept IDs and preferred terms. This view gives implementers a complete picture of the concepts available for binding in diagnostic recording or odontogram interfaces constrained to that reference set.

### Checking Whether a Concept is a Member of a Dental Reference Set

When implementing pick lists or validating coded input, it is often necessary to confirm whether a specific concept is included in one of the dental reference sets. The following steps describe how to do this.

1. **Open the SNOMED CT Derivatives Browser.** Navigate to the browser.
2. **Search for the concept of interest.** Use the search box to find the concept by term or concept ID. For example, search for "irreversible pulpitis" or enter the concept ID 109600005 directly.
3. **Select the concept.** Click the concept in the search results to open its detail view in the Summary panel.
4. **Click "Refsets".** Select the "Refsets" tab in the concept detail panel. This displays all reference sets of which the selected concept is a member.
5. **Interpret the result.** If the concept is a member of a dental reference set, that reference set will appear in the list of Members. For example, selecting 109600005 |Irreversible pulpitis| and viewing its Refsets tab will show membership in the General Dentistry Diagnostic Reference Set if the concept is included. If the dental reference set does not appear in the list, the concept is not a member of that reference set. This does not mean the concept is invalid in SNOMED CT; it means it falls outside the constrained subset defined for that particular dental use case.

For implementations requiring programmatic access to reference set content (for example, to populate pick lists or validate coded input) content is available through the SNOMED CT API and National Release Center distributions. Licensing is described in the [Technical Application](../technical-application/accessing-the-dentistry-reference-sets.md) chapter of this guide.
