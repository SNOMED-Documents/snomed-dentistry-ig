# FHIR Representation

The [logical model](../information-model-and-terminology-binding/information-model-and-terminology-binding.md) described above can be implemented using **HL7 FHIR resources** to represent structured dental information.

FHIR provides a flexible framework for representing clinical data, where SNOMED CT concepts are used as coded values within resources.

## General Approach

Dental data can be represented using a combination of FHIR resources, with SNOMED CT used to encode clinical meaning. A common approach is:

* **Patient**: represents the subject of care
* **Condition** (for diagnoses): used to represent dental diagnoses or clinical conditions affecting the patient
* **Observation** (for findings and odontogram entries): used to represent observations, including tooth-level findings
* **BodyStructure** (optional, where supported): may be used to represent anatomical structures such as teeth

This aligns with general FHIR design patterns for representing clinical statements.

## Diagnostic Recording

Dental diagnoses can be represented using the **Condition** resource:

* `Condition.code` → SNOMED CT concept representing the diagnosis
* `Condition.subject` → Reference to the patient
* `Condition.clinicalStatus` and `verificationStatus` → Provide context about the condition

This allows structured recording of patient-level dental conditions.

## Odontogram (Tooth-Level Recording)

Tooth-level findings can be represented using the **Observation** resource:

* `Observation.code` → SNOMED CT concept representing the finding or observation
* `Observation.subject` → Reference to the patient
* `Observation.bodySite` → SNOMED CT concept representing the tooth or oral structure
* `Observation.value[x]` (optional) → Used when the finding includes a measurable or coded result

This approach supports recording findings associated with specific teeth.

## Use of Reference Sets

Reference sets can be used to constrain the values used in:

* `Condition.code` (diagnostic recording)
* `Observation.code` (odontogram entries)

This ensures that only relevant SNOMED CT concepts are used within the implementation.

## Notes on Implementation

* FHIR does not define a specific odontogram model; implementations may vary
* SNOMED CT provides the terminology, while FHIR provides the structure
* Local or national implementation guides may further constrain resource usage
