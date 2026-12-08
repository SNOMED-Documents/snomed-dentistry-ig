# Information Model and Terminology Binding for Dentistry

## Logical Model for Dentistry Diagnostic Recording and Odontogram

Structured dental documentation operates across two distinct but linked levels, each with its own data requirements and clinical purpose. Understanding how these levels relate, and how they are bound to SNOMED CT terminology, is foundational to implementing a coherent and interoperable dental record.

Patient-level diagnostic recording captures the clinician's interpretation of clinical findings as recognized conditions. A diagnosis of irreversible pulpitis, moderate periodontitis, or early childhood caries is a patient-level statement: it characterizes the individual's oral health status, supports communication with other providers, and provides the basis for treatment planning and informed consent. The data elements required at this level include the condition concept itself, the subject of care, and contextual information such as clinical status, verification status, and the date of recording.

Tooth-level odontogram recording captures findings associated with specific teeth and oral structures. A carious lesion on the mesial surface of tooth 36, a periapical lesion at tooth 21, or a restoration on the occlusal surface of tooth 46 are tooth-level statements: they build a structured map of the dentition that accumulates and evolves across visits. The data elements required at this level include the finding concept, the specific tooth or oral structure, the surface or site where applicable, and the same contextual information that applies to any clinical observation.

These two levels are distinct in their data structure but tightly coupled in clinical use. A patient-level diagnosis of dental caries is typically accompanied by one or more tooth-level entries recording the specific affected teeth and surfaces. A diagnosis of periodontitis at the patient level is supported by tooth-level entries recording probing depths, bone loss, and furcation involvement at individual sites. Systems that implement only one level or that treat the two as unrelated will produce records that are incomplete and difficult to use for clinical decision support or outcomes analysis.

At a high level, the information model for this use case includes the following core elements:

* **Subject of care:** the individual patient to whom all clinical statements relate.
* **Clinical statement:** a record of a finding, condition, or observation, carrying a SNOMED CT concept as its coded representation of clinical meaning.
* **Anatomical location:** for tooth-level statements, the specific tooth or oral structure, represented using SNOMED CT body structure concepts. For patient-level statements, location may be absent or expressed at a broader level.
* **Context:** information that qualifies the clinical statement, including clinical status (active, resolved), verification status (confirmed, provisional), timing (onset, recorded date), and the clinician responsible for the record.

This model is intentionally representation-agnostic: it describes what data needs to be captured and how it relates, without prescribing a specific exchange standard. The [FHIR Representation](../fhir-representation/fhir-representation.md) chapter that follows provides one concrete implementation of this model.

## Terminology Bindings

SNOMED CT is used to provide coded values for the clinical meaning elements within the dental record. The binding of data elements to SNOMED CT concepts is what makes a dental record structured and interoperable rather than free text.

The following data elements carry SNOMED CT bindings in this model:

**Condition or finding concepts** represent the clinical diagnosis or observation being recorded. For patient-level diagnostic recording, concepts are bound to the General Dentistry Diagnostic Reference Set (721144007). This constrains the available concept space to those appropriate for general dental practice, significantly reducing cognitive load at the point of care and improving consistency across systems and clinicians.

**Tooth-level finding concepts** represent the observations recorded against specific teeth and oral structures in the odontogram. These are bound to the Odontogram Reference Set (721145008), which defines the subset of SNOMED CT concepts appropriate for structured tooth-level documentation.

**Anatomical location concepts** represent the tooth or oral structure to which a finding is attributed. These are drawn from the SNOMED CT body structure hierarchy, which includes a comprehensive set of tooth and surface identifiers. The ISO/ANSI/ADA standard for tooth designation (ISO 3950) provides the system for identifying individual teeth; SNOMED CT body structure concepts provide the coded representation of these anatomical references within structured records.

The strength of binding depends on local implementation decisions. A required binding means that a SNOMED CT concept from the specified reference set must be present for a data element to be considered valid. An extensible binding means that concepts from the reference set are preferred but that local extensions are permitted where the reference set does not provide adequate coverage. Implementers should document their binding decisions explicitly, as these choices directly affect interoperability with other systems.

Where post-coordination is used to express clinical detail beyond what a single pre-coordinated concept can provide, the base concept must still be drawn from the relevant reference set. Qualifier values used in post-coordinated expressions are drawn from the SNOMED CT qualifier value hierarchy.

## Examples

The following examples illustrate how the information model and terminology bindings apply in practice. They are intentionally kept at the level of the logical model rather than a specific exchange format; the [FHIR Representation](../fhir-representation/fhir-representation.md) chapter provides format-specific examples.

### Example 1: Patient-level diagnostic recording

A dentist examines a patient and identifies caries extending into the dentine on multiple teeth. At the patient level, a clinical statement is recorded with:

* **Condition concept**: 442551007 |Dental caries extending into dentin| (from the General Dentistry Diagnostic Reference Set)
* **Subject**: the patient
* **Clinical status**: active
* **Verification status**: confirmed

This patient-level record establishes the diagnosis and supports treatment planning, insurance claims, and risk stratification.

### Example 2: Tooth-level odontogram recording

For the same patient, the odontogram captures the specific affected teeth and surfaces:

* **Finding concept**: 80967001 |Dental caries| or a more specific descendant (from the Odontogram Reference Set)
* **Anatomical location**: Mesial surface of lower left first molar (body structure concept)
* **Clinical status**: active

Multiple tooth-level entries may be recorded against the same patient-level diagnosis, one for each affected tooth and surface. Together they provide the structured detail needed for appointment preparation, materials planning, and longitudinal tracking.

### Example 3: Combined diagnostic and odontogram record

A patient presents with symptomatic irreversible pulpitis.

The patient-level record captures:

* **Condition concept**: 711638008 |Symptomatic irreversible pulpitis| (from the General Dentistry Diagnostic Reference Set)
* **Subject**: the patient
* **Clinical status**: active

The odontogram entry captures:

* **Finding concept**: 109600005 |Irreversible pulpitis| (from the Odontogram Reference Set)
* **Anatomical location**: Pulp of upper right first premolar (body structure concept)

The patient-level diagnosis drives treatment planning and urgency classification. The tooth-level entry enables appointment preparation and supports longitudinal tracking of the tooth's clinical status over time.

These examples reflect the principle that the two documentation levels are complementary: the patient-level record characterizes oral health status and supports care coordination, while the tooth-level record provides the structured detail needed for clinical action and outcomes tracking.
