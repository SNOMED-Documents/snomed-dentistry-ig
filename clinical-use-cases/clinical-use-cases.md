# Clinical Use Cases

## Overview

This section uses everyday clinical scenarios to show what becomes possible when dental records are documented in a consistent, structured way. Each scenario is something that happens routinely in dental practice. The difference is in what the record can do afterwards: whether it can be searched, shared, analysed, or acted on automatically, or whether it simply sits as text that only a human reading it carefully can interpret.

The common thread across all of these scenarios is the use of a shared clinical vocabulary. Rather than every clinician and every software system using their own words to describe the same conditions, SNOMED CT provides a single, agreed-upon set of terms that computers and people across different settings can all understand in the same way. Think of it as a universal dictionary for clinical dentistry, where every entry has a permanent identifier that means the same thing regardless of language, system, or country.

For dental practice specifically, this dictionary has been curated into focused shortlists called reference sets, which contain only the terms most relevant for general diagnosis and tooth-level charting. These shortlists keep data entry manageable while ensuring that what gets recorded is consistent and computable.

The scenarios below show what that consistency makes possible in practice.

## Use Case 1: Recording a Diagnosis at the Chair

### The scenario

A patient comes in for a check-up. During the examination, the dentist finds early caries on the lower left first molar, confined to the enamel. This is a routine finding, but it carries clinical significance: at this stage, the tooth may be manageable without a restoration. If the same patient returns in a year and the caries has progressed into dentine, that distinction matters for treatment planning.

The dentist records the diagnosis in the patient's electronic record. Instead of typing "early decay, lower left 6" in a notes field, the system presents a pick list of common dental diagnoses. The dentist selects the appropriate entry and moves on. The whole interaction takes a few seconds.

### Why it matters

When a diagnosis is recorded as free text, it exists only as words. The next clinician who sees this patient can read it, but a computer cannot reliably search for it, compare it to previous visits, or flag it as part of a pattern. When it is recorded as a structured entry from a shared vocabulary, it becomes something that software can work with.

The same finding, recorded consistently using agreed terms, can now be retrieved in a search, included in an audit, used to trigger a recall reminder, or compared with findings from previous appointments to show whether a lesion is stable or progressing. None of that is possible if every clinician writes it differently.

For the patient, the immediate experience is unchanged. For the quality of care they receive over time, particularly if they move between practices or see a specialist, the difference is significant.

## Use Case 2: Building a Tooth Chart for a New Patient

### The scenario

A new patient registers at a practice. Before any treatment can be planned, the dentist needs to understand the current state of the whole mouth: which teeth are present, which have existing restorations, where there is decay, and whether anything needs immediate attention.

The dentist systematically evaluates the oral cavity, documenting observations tooth by tooth. Within a structured framework, each entry captures a consistent set of details: the affected tooth, the specific surface if applicable, and the clinical finding or intended intervention. An old amalgam restoration on the biting surface of the upper right first molar. A missing lower left wisdom tooth. Early erosion on the upper front teeth.

### Why it matters

A tooth chart recorded this way is not just a snapshot. It becomes the baseline against which every future visit is compared. When the same patient returns in two years, the clinician can see immediately what has changed: which restorations are still intact, whether new lesions have appeared, whether existing ones have progressed.

A structured tooth chart also forms the basis for calculating the DMFT index (the number of decayed, missing and filled teeth), a worldwide recognized metric for oral health. When each tooth is recorded as decayed, missing or filled using consistent, coded entries, the DMFT score can be derived automatically for an individual patient and compared over time, rather than being counted by hand from the chart. Aggregated across patients, the same data supports oral health reporting and comparison at practice, regional and national level.

Across a whole patient population, charts recorded this way allow a practice to ask questions it otherwise could not: _How long do restorations placed here typically last?_ _Are certain materials performing better than others?_ _Which patients have the highest rate of disease progression?_ These questions cannot be answered from written notes. They can only be answered from structured data.

## Use Case 3: Updating the Chart After Treatment

### The scenario

A patient attends to have a cavity filled. The dentist places a composite restoration on the biting surface of the lower right first premolar. At the end of the appointment, the chart needs to reflect what was done: the removal of the carious lesion and the restoration that now replaces it.

In a structured system, the record captures not just what the procedure was, but its status: planned, completed at this practice, or noted as existing work done elsewhere. This distinction matters. A restoration placed today by this dentist is a different piece of clinical information from one that was already there when the patient arrived.

### Why it matters

Over time, a patient's tooth chart accumulates a clinical history. The clinician can see at a glance what was done, when, and by whom. If something fails, there is a structured record of what was placed and when. If the patient transfers to another practice, that history transfers in a form the receiving practice's system can interpret, not just in notes that someone has to read and manually re-enter.

For research and quality improvement, this kind of longitudinal structured data is what makes it possible to evaluate how treatments perform over time, across different patient groups and clinical settings.

## Use Case 4: Referring a Patient to a Specialist

### The scenario

A patient presents with severe toothache. The dentist examines the tooth and diagnoses irreversible pulpitis, a condition where the nerve inside the tooth is inflamed beyond recovery and root canal treatment is needed. The patient is referred to an endodontist.

In a traditional referral, the dentist writes a letter describing the clinical picture. The specialist reads it, interprets it, and enters their own assessment into their system. The diagnosis exists in two places, described in two different ways, with no reliable connection between them.

In a structured system, the referring dentist records the diagnosis using a shared term. That term travels with the referral. The specialist's system can receive it, display it, and record the outcome of treatment against the same underlying diagnosis.

### Why it matters

Structured referrals reduce the risk of misunderstanding. The specialist receives the same clinical information the referring dentist recorded, not a paraphrase of it. Where systems are connected, this can happen automatically, without the patient needing to remember or relay what they were told.

Over time, linked referring and receiving records make it possible to study outcomes: which diagnoses lead to which treatments, and what the results are. This kind of evidence is the foundation of better clinical guidelines, but it can only be built from data that is consistent and connected across settings.

## Use Case 5: Identifying Patients Due for Review

### The scenario

A practice wants to identify all patients who have an active caries diagnosis recorded in the last 18 months but have not attended a review appointment. Rather than manually reading through records, the practice manager runs a search. Because diagnoses have been recorded consistently, the search returns a reliable list. Recall reminders are sent automatically.

The same approach works for more clinically specific questions. Which patients have a diagnosis of early caries that has not yet been treated? Which have a history of erosion that might need monitoring? Which have periodontal findings that warrant a specialist referral?

### Why it matters

A practice that records diagnoses in free text cannot reliably answer these questions. The same condition might be written as "decay", "caries", "cavity", or a dozen other variations. No search can capture all of them consistently.

When diagnoses are recorded using a shared vocabulary, a single search can retrieve every matching patient regardless of which clinician saw them or how long ago. This is the foundation of proactive care: identifying patients who need follow-up before they come back in pain, rather than waiting for them to present with an emergency.

At a larger scale, the same principle applies to public health surveillance, research, and quality improvement. Structured data from many practices, recorded consistently, can reveal patterns in disease prevalence, treatment outcomes, and care quality that would be invisible in a world of free-text notes.
