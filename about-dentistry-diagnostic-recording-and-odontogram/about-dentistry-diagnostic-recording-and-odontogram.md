# About Dentistry Diagnostic Recording and Odontogram

## The Clinical Need for Structured Diagnostic Documentation

Dentistry presents a distinctive documentation challenge. Clinical information must be captured simultaneously at two levels: the patient level, encompassing systemic context, oral health status, risk factors, and diagnoses; and the tooth and site level, including the precise location, nature, and severity of findings on individual teeth and oral structures. The interaction between these two levels shapes every aspect of patient management, from treatment planning and prioritization through to long-term monitoring of disease and outcomes.

For much of the profession's history, this information has been recorded in free text or practice-specific shorthand. While adequate for individual episode care, this approach fundamentally limits the value of the clinical record. Free-text findings cannot be reliably aggregated, queried, or exchanged. They cannot support population-level analysis, clinical decision support, or outcomes research. And as dental practice transitions to fully electronic environments, the gap between the richness of clinical knowledge and the poverty of its structured representation has become a core informatics problem.

The clinical case for standardized diagnostic terminology rests on a straightforward argument: a diagnosis is not merely a label, it is actionable clinical information. The difference between caries confined to the outer third of dentine and caries extending into the inner third is not a nuance of description; it implies different clinical pathways, different materials, different urgency, and potentially different risk classification. When that distinction is captured in coded, structured form, it can drive decision support, inform appointment preparation, stratify patient risk, and contribute to evidence about treatment effectiveness. When it exists only as text, it cannot do any of these things.

Effective clinical quality improvement in dentistry therefore requires standardized terminology in both the procedural and diagnostic dimensions of the record. In some parts of the world, procedural coding is well established through dedicated dental procedure code sets. A prominent example is the Code on Dental Procedures and Nomenclature (CDT), maintained by the American Dental Association and used mainly in the United States to record and report dental procedures consistently, for example on claims and in patient records. The structured capture of diagnostic findings and conditions at the point of care, in a form that is consistent, computable, and interoperable, is the necessary complement.

## The Two Levels of Dental Documentation

Understanding how diagnostic recording and odontogram documentation relate, and differ, is essential context for implementation.

**Diagnostic recording** operates at the patient and condition level. It captures the clinician's interpretation of clinical findings as recognized disease or condition concepts: a diagnosis of irreversible pulpitis, moderate chronic periodontitis, or enamel erosion. These are patient-level clinical statements that characterize the oral health status of the individual, support communication with other providers, and provide the basis for treatment planning and informed consent.

**Odontogram documentation** operates at the tooth and site level. It associates specific findings (a restoration, a fracture, a carious lesion, a periapical lesion) with individual teeth and surfaces, building a structured map of the dentition that accumulates across visits. The odontogram is both a clinical instrument and a longitudinal data asset: when tooth-level findings are recorded in structured, coded form, the record becomes queryable in ways that support tracking of disease progression, evaluation of treatment durability, and population-level analysis of tooth-specific conditions.

These two levels are complementary rather than redundant. A patient-level diagnosis of periodontal disease and an odontogram recording of specific sites with bone loss or furcation involvement together constitute a more complete and actionable clinical picture than either provides alone.

## Why Standardized Terminology Changes What Is Possible

The transition from unstructured to structured diagnostic documentation is not simply a documentation efficiency gain, it changes what the clinical record can do.

**Within a single practice**, structured diagnostic data can populate clinical decision support tools, drive risk stratification algorithms, and support outcomes monitoring over time. Aggregated across a practice's patient population, it enables self-audit: which conditions are being diagnosed, which interventions are being applied, and what outcomes are being achieved.

**Across healthcare settings**, standardized terminology enables interoperability. When diagnostic findings are coded consistently, records can be exchanged meaningfully between primary dental care, specialist settings, hospital-based oral health services, and medical providers managing patients with oral-systemic comorbidities. This is particularly significant given the growing evidence base for relationships between oral and systemic health.

**At the population level**, large datasets of structured diagnostic findings support epidemiological surveillance, identification of disease trends, and evaluation of the effectiveness of care interventions. The VA's integrated medical-dental EHR, which has captured structured diagnostic findings since 2004, exemplifies what becomes possible when this data exists at scale: population oral health profiling, risk assessment, and targeted care intervention.

The absence of standardized diagnostic terminology makes all of these applications impossible or impractical. The presence of it is a prerequisite, not a refinement.

## SNOMED CT as the Terminology Foundation

SNOMED CT provides the terminology infrastructure for structured dental diagnostic recording and odontogram documentation. As a comprehensive, concept-based clinical terminology maintained by SNOMED International, it offers:

* A stable, **unique identifier** for each clinical concept, enabling consistent representation across systems and over time
* A **hierarchical structure** that supports both precise coding and aggregation at broader levels: Periapical abscess with sinus tract is a kind of periapical abscess, which is a kind of periapical pathology, enabling queries at any level of granularity
* **Relationship modeling** that captures the clinical meaning of concepts, not just their labels
* **Interoperability** with other clinical terminologies and exchange standards, including ICD-10 mappings and integration with HL7 FHIR

For dental implementation specifically, SNOMED CT includes content developed and maintained in collaboration with the dental profession, accessible through defined reference sets that constrain the full terminology to the concepts most relevant for dental practice.

Two reference sets are central to this implementation guide:

The **General Dentistry Diagnostic Reference Set** (721144007) defines the subset of SNOMED CT concepts appropriate for recording dental diagnoses in general dentistry settings. This constrained set reflects the evidence that a relatively small number of concepts covers the large majority of diagnostic encounters in general dental practice. The reference set has grown over time through annual updates reviewed by the Dentistry CRG, with 122 new concepts added in the July 2025 release. Limiting the available concept space at the point of care significantly improves usability and data consistency.

The **Odontogram Reference Set** (721145008) defines the subset of concepts appropriate for tooth-level documentation of the findings, conditions, and observations that can be associated with specific teeth and oral structures in a structured chart. It provides the terminology layer for odontogram implementations that aim to produce structured, interoperable data rather than graphical-only records.

The reference set draws primarily from four SNOMED CT hierarchies: Procedures (the most common), Body Structures, Findings, and Disorders. In practice, tooth-level documentation follows a three-element structure: the anatomical region (tooth), the region on the tooth where applicable (surface), and the finding or procedure. Where a single pre-coordinated concept cannot fully represent a clinical entry, the reference set supports the use of expressions, combining two concepts to reduce the total concept count while preserving clinical precision. This applies particularly to caries findings, reasons for tooth loss, and procedures.

## Implications for System Design

For health informaticians and system vendors, the clinical context above has direct implications for how dental diagnostic recording and odontogram functionality should be designed and implemented.

The two documentation levels, **patient-level diagnosis** and **tooth-level odontogram**, require distinct but linked data structures, both bound to SNOMED CT through the relevant reference sets. Data entry interfaces must make concept selection efficient: pick lists constrained to the relevant reference set, ideally with further filtering by clinical context, are more practical than free-text search across the full terminology. The diagnostic record and the odontogram should be capable of bidirectional data flow in well-designed implementations, with findings charted on the odontogram generating candidate diagnostic codes, and diagnostic conditions reflected in the odontogram view.

Retrieval and reporting are as important as entry. The value of structured diagnostic data is realized through the ability to query it, to identify patient cohorts, track conditions over time, support audit, and feed clinical decision support. System design should treat the diagnostic record not as a documentation endpoint but as a clinical data asset.

The sections that follow address these implementation considerations in detail.
