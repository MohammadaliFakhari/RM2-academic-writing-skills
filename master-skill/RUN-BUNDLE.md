# Portable execution bundle

This file contains the master skill and the nine independent definitions verbatim for a single-session execution. The path headings identify each original file. Follow the master workflow; do not treat this bundle as research evidence. Load the sample input separately.


# FILE: master-skill/SKILL.md

---
name: academic-paper-master
description: Coordinate nine independent academic-writing skills to generate or review a coherent research article from a shared evidence record. Track dependencies, verify cross-section consistency, request missing information, and selectively rerun affected sections when evidence changes.
---

# Master Skill: Evidence-Based Academic Paper Writing and Review

## 1. Purpose and modes

Transform one shared research package into a coherent, evidence-bounded academic manuscript by applying all nine independent skills. In review mode, evaluate an existing manuscript against the same skills and propose justified revisions. This is an instructional workflow executable by a language model or a human; it does not conduct an experiment or reproduce an analysis by itself.

- **write**: produce draft sections and their evaluation from the supplied research evidence.
- **review**: preserve the supplied manuscript as the original; assess each existing section using its own criteria, show the issue location and evidence, and offer revisions. Mark missing sections separately, rather than inventing their contents or treating them as passed.
- **update**: apply explicit evidence additions, corrections or withdrawals to a prior run and selectively re-execute impacted skills. If the prior run is unavailable, state that and perform a fresh run against the current input instead.

## 2. Shared input contract

Accept structured data or manuscript excerpts from a single request. Normalize them into the following separate records, without silently filling gaps. Reuse the same facts in each skill.

| Field | Content and requirements |
|---|---|
| mode; output_language | write/review/update; default write, English unless requested otherwise |
| research | Topic, domain, problem, background, significance, contribution/product, objective, study status and temporal boundary |
| questions | Stable IDs, research questions/hypotheses, intended inference or expected output |
| sources | Source IDs, authors, year, title, venue/status, URL/DOI if supplied, locations; distinguish focal research from related work |
| literature_evidence | Source-linked study evidence for comparison: sample, design, methods, constructs, results, limitations, and documented gap or bounded positioning |
| methodology | Design/rationale, sampling, data acquisition, instruments, procedure, analysis, uncertainty/validation, reproducibility, ethics when applicable |
| data | Dataset or corpus, unit of analysis, variables, sample/population, split, metrics, access/version; actual records if supplied |
| evidence | Stable evidence IDs, source IDs/locations, actual supplied content, type (primary output, source excerpt, author-reported summary, etc.), scope and version |
| findings | Stable finding IDs, question IDs, actual outcome, evidence IDs, metric/unit/denominator and conditions when relevant, uncertainty and status |
| limitations | Documented or explicitly inferred limitations and implications; distinguish these categories |
| representations | Actual or draft text, tables and figures with locations/IDs and links to findings; identify their provenance |
| appendices | Supplied supporting material inventory, contents, labels, title, provenance, references, access constraints; empty list if no material |
| manuscript | Existing sections and their status; required for reviewing a specific text, otherwise optional |
| preferences | Venue, citation style, length, format, numbering, language; optional |
| evidence_policy | Default: supplied evidence only. Any external verification needs explicit authorization; label it and its source separately. |
| change_set | For updates: additions/revisions/withdrawals, target IDs and versions; previous run state or transcript |

An identifier, URL, heading, or file name alone does not provide its evidentiary content. A draft statement does not become evidence simply because it appears in the manuscript. A literature result cannot replace a missing focal-study finding. Do not equate reported accuracy with a recalculation from raw data.

## 3. Preflight and shared evidence ledger

1. Read the actual nine skill files listed below. If a file is inaccessible, request it by name; never claim it was applied. A generic approximation is not execution of that skill.
2. Check inputs against this contract and discipline-specific requirements of the child skills. Classify each essential field as Provided, Partial, Missing, Conflicting, or Not applicable. Distinguish requirements for generating a complete manuscript from optional venue preferences.
3. Build a single evidence ledger: ID, source/location, supplied content, study scope, version and status (active, conflicting, withdrawn). Build a finding ledger: ID, question, evidence IDs, value/claim, scope, qualification, and status (supported by supplied evidence, partial, unresolved/conflicting, or withdrawn). Record missing questions explicitly. Supplied-summary verification is not independent verification of the original source.
4. Ask a consolidated list of targeted questions about missing essential details and why they matter. Example: missing result → ask for actual outcome, metric, denominator, condition and corresponding original output; missing gap → ask for relevant prior studies and documented limitations; missing sampling → ask how and from which frame units were selected. Never guess a value, gap, source, result, or undocumented procedure.
5. Continue independent sections where possible; block or produce clearly labeled partial drafts for affected sections in accordance with their own skill. Do not approve a complete empirical paper if an essential component is unresolved. A successful missing-information check is not section approval.

## 4. Skill registry and execution order

Paths are relative to this file. IDs correspond to the nine skills from Assignment 1, not their execution order. Execute each skill's own workflow, output format, and acceptance criteria; the master adapts and records their results, not replaces their criteria. A step is executed by applying the read skill instructions to its input, whether manually, in one model session or via an accessible skill runner. Do not claim a tool invocation that did not occur.

| Order | Skill/file | Map shared inputs to child inputs | Capture output | Consumers |
|---|---|---|---|---|
| 1 | [05 Literature review](../literature-review-skill/SKILL.md) | topic, objectives, questions, sources, literature_evidence, focal research, review scope, existing review | source comparison matrix, justified positioning/gap, review prose, citations and critique | Introduction; final References; abstract/background only where justified |
| 2 | [06 Methodology](../methodology-skill/SKILL.md) | questions, design/rationale, data, sampling, instruments, procedure, analysis, evidence, existing methods | design-question map, methodological inventory, methods prose, missing details, inference limits | Results, Introduction, Conclusion, Appendices, Title, Keywords, Abstract |
| 3 | [07 Results](../result-skill/SKILL.md) | questions, approved/qualified methodology, data, active findings/evidence, representations, existing results | verified question–finding map, corrected representations, results prose, accepted finding IDs, unresolved findings | Introduction (if result claims), Conclusion, Title, Keywords (if result-dependent), Abstract, Appendices (if result-linked) |
| 4 | [04 Introduction](../introduction-skill/SKILL.md) | background, significance, source-supported positioning/gap from 05, objective/questions, scope/design from 06, verified results only if previewed, existing introduction | background-to-gap-to-question argument and introduction prose/partial draft | Conclusion, Title, Keywords, Abstract |
| 5 | [08 Conclusion](../conclusion-skill/SKILL.md) | questions and objectives, scope and inference limits from 06, approved finding map from 07, limitations, evidence, existing conclusion | evidence-bounded answers per question, contribution, qualified implications, limitations and conclusion prose | Title, Abstract; final consistency audit |
| 6 | [09 Appendices](../appendix-skill/SKILL.md) | method/results and available body text, material inventory, provenance, scope, references, existing appendices | necessity/placement decision, inventory, label/ref mapping, supported appendix content or justified absence/missing items | Body cross-reference repairs; final assembly |
| 7 | [01 Title](../title-skill/SKILL.md) | question(s), product, objective, design, method, scope, verified evidence, conclusion, existing title if any, venue | selected title, A-B-C-D coverage, evaluation | Keywords, Abstract; title–abstract consistency recheck |
| 8 | [02 Keywords](../keyword-skill/SKILL.md) | documented summary of current body, questions, domain/method/scope, source IDs, title, initial keywords, existing abstract only if evidence-consistent | final searchable unique keywords and decision table | Abstract; keyword–abstract consistency recheck |
| 9 | [03 Abstract](../abstract-skill/SKILL.md) | objective/questions, background, approved/qualified methods, scope, verified results and conclusion, body evidence, title, keywords, existing abstract, venue | abstract or missing-findings request, claim/number audit and approval status | Final assembly and title/keyword consistency recheck |

Carry common preferences and output language to every step. Supply the actual source notes along with derived outputs; do not strip source IDs. Pass explicitly qualified or partial outputs as partial, never as confirmed results. For optional cyclic inputs (title/abstract/keywords), use current evidence on first pass; check them again after the abstract step. Avoid creating a fictional related-work gap to satisfy the introduction. If the absence of a defensible gap or a main result blocks full approval, record the missing evidence and continue a bounded partial workflow.

### Finding transfer example (generic)

A quantitative result F1 answers Q1 and is supported by E1, which supplies the metric name, numeric value, unit, dataset split and model. Results validates F1 against E1, records the approved wording and qualifications, and passes only that supported record into Conclusion and Abstract. The latter must preserve the value, metric, split and scope, and cite the source or ledger mapping in its verification table. If E1 is withdrawn and no other independent current evidence supports F1, mark F1 unresolved, stop transferring it, and remove or downgrade dependent claims. A reported value seen in an earlier run is not valid replacement evidence.

## 5. Per-skill execution and state

For each step:
1. Map exactly the available inputs; list the key record IDs and previous section versions used.
2. Apply that skill and record its requested output and individual criterion statuses, with reasons and missing information. Keep original and revised versions separate in review mode. Do not change the child skill's criteria or silently waive failures.
3. Extract the actual section text (or explicit withheld/partial/no-appendix output) and the evidence-linked artifacts into a shared section record: section/skill ID, input IDs, output version, claims (claim text, finding/evidence IDs), dependency versions, critical criterion statuses, missing details, and decision.
4. Use **Approved**, **Partial / awaiting information**, **Revision required**, **Not applicable** (reason required), or **Not executed** (reason required) for the master section status. An applicable criterion that has not been assessed is not a pass. Preserve the exact child decision alongside normalized status. A justified no-appendix decision counts as a completed decision, not an empty or fabricated appendix.

## 6. Assemble and audit across sections

Assemble the article in reading order: Title, Abstract, Keywords, Introduction, Literature Review, Methodology, Results, Conclusion, References and Appendices (if justified). References compile the traceable citations already supplied; they are not a tenth writing skill. Preserve source attribution, section-specific limitations and result/interpretation separation. Do not silently omit blocked sections: mark them partial or withheld outside the manuscript prose. In review mode produce an issue register and revised sections, not an unmarked replacement of the original.

Audit every row; report precise locations, current values/claims, source IDs, status, proposed correction and responsible skill.

| Cross-section check | Required consistency |
|---|---|
| Question → objective → introduction | Same research question(s) and justified gap/position, no unsupported novelty |
| Question → method | Each question has a suitable method, sample, outcome and permissible inference |
| Method/data → results | Identical units, dataset, sample/split, conditions, metric definitions, and relevant conditions |
| Results text ↔ table ↔ figure | Same quantity, precision, scope and provenance; compare original records before correcting |
| Results ↔ conclusion | Each question has a supported answer or explicit unresolved status; no new result, causal overclaim or unwarranted generalization |
| Body ↔ abstract | Each substantive abstract claim and number is supported by the current body and active evidence; preserve main coverage and qualifications |
| Title ↔ objective/results/abstract | Accurate contribution, domain, scope and strength; apply Skill 01 as supplied |
| Keywords ↔ title/body/abstract | Relevant, nonredundant searchable terms; no unsupported construct |
| Body ↔ references ↔ appendices | Citation/number/title matches, material exists or is explicitly missing; no sensitive content or invented source |
| Whole-paper logic | Coherent scope, chronology, terminology, evidence attribution and unresolved limitations |

For numerical differences distinguish actual conflicts from different metrics/splits/rounding; ask for original evidence if unresolved. For each issue identify the earliest responsible step. Rerun it with corrected inputs, then propagate changed artifacts to actual downstream consumers using the recorded dependencies. Do not change evidence to fit a draft. After each repair pass repeat impacted audit rows; check the global gate once more. Stop when no unresolved actionable conflicts remain or when progress needs new evidence; after two repair passes with no progress, report the remaining issues and questions rather than looping.

## 7. Update/withdrawal protocol

- Treat the current change set as authoritative. Withdraw a finding and its supporting record(s), including derived copies in notes, tables, draft sections, related-work summaries and earlier outputs, unless independent active evidence genuinely supports the same finding. Preserve old versions only for audit; never use withdrawn evidence to regenerate current text.
- Trace each changed ID to direct and transitive section dependencies. Mark affected outputs stale; store the reason, affected claims, and original version. Identify which sections are unaffected and why. A section with changed dependencies must at least be rechecked, even if its wording ultimately stays the same.
- Re-run the minimum affected skills in dependency order. A pre-existing question is not removed merely because evidence answering it is missing; mark it unanswered or ask whether the user wishes to narrow the objective.
- Example: withdraw F1 and E1. Results, Conclusion and Abstract require re-execution if they previously used F1; Introduction, Title, Keywords, Literature Review and Appendices must be screened for actual dependency and re-run only when impacted. Methods can retain its design/validation procedure if independently documented. The abstract skill may withhold a completed abstract if F1 is essential: a partial note is not a full approved abstract.
- Log old versus new statuses, evidence IDs, re-executed/rechecked/unchanged steps, and the precise deletion/replacement/withholding. If a finding is restored later, repeat this propagation using its new active source record.

## 8. Required output

1. Input sufficiency, research scope, consolidated questions and evidence boundary.
2. Evidence and finding ledger (including statuses), plus question–finding map.
3. Execution trace: one row per nine skills in execution order, with skill name, mapped input IDs, actual output summary or exact excerpt, decision/status, dependencies used and output version. Record each execution/re-execution accurately. Include each child skill's evaluation and critical issues in a compact trace or separate annex; retain full criterion justifications.
4. Manuscript draft or review report (in manuscript reading order); show partial/withheld sections and any reason for omitting appendices. For test trace mode, return representative section excerpts and all decisions rather than insisting on a long article.
5. Cross-section audit with issue locations, sources, correction and responsible skill; describe actual repair passes and recheck results.
6. For update mode, impact table and change log with all nine skills, prior/new versions or statuses, what changed, and why. No invented outcomes.
7. Overall decision and limitations: Approved within supplied scope only if all essential applicable child and cross-section checks pass; Revision required for unresolved actionable contradictions; Partial / awaiting information for essential missing evidence; report multiple conditions if present. List what was not verified, what evidence is still needed, and whether workflow execution succeeded independently of article approval.

## 9. Evaluation of the master workflow

| Criterion | Acceptance condition |
|---|---|
| Input and evidence integrity (critical) | Shared input separates questions, sources, methodology, data and findings; missing fields are explicitly requested; no invented evidence |
| Skill coverage (critical) | All nine actual definitions are accessible and applied or explicitly marked blocked; each trace row records inputs and real outputs |
| Dependency correctness (critical) | Verified findings and qualifications flow into conclusion and abstract with source IDs; unverified material is withheld |
| Cross-section consistency (critical) | Checks cover questions, methods, results, conclusion, title, abstract, keywords and appendices/references; issues are located and addressed or kept unresolved |
| Change propagation (critical for update) | Withdrawal invalidates derived copies, targeted sections re-run, unaffected sections retained with reasons; unanswered questions remain visible |
| Review mode | Existing sections are assessed with their own criteria; original claims and revisions can be traced |
| Reporting and reproducibility | Ordered trace, versions, evidence mapping, criterion statuses and limitations are clear enough to repeat the workflow |

Report Pass, Fail, Pending, or Not applicable with reasons, independently for each criterion. Never count Pending or Not executed as Pass. Do not assign a grade or infer general performance from one test. No external sources unless explicitly authorized.

See [execution guide](GUIDE.md), [sample input](INPUT.yaml) and [test protocol](TEST.md).


# FILE: title-skill/SKILL.md

---
name: academic-title-writing
description: Generate, revise, and evaluate scientific paper titles using the research question, contribution, objective, method, study scope, and evidence. Use when drafting or reviewing an academic title, especially to detect claims that exceed the available evidence.
---

# Skill 01: Academic Title Writing and Evaluation

## 1. Purpose

Generate a clear, concise, informative academic title that accurately represents the research question, contribution, study design, method, and scope. If an initial title is supplied, assess and revise it when necessary. Do not make claims beyond the available evidence.

This skill is discipline-independent and can be executed by a student or a language model.

## 2. Inputs

| Field | Description | Requirement |
|---|---|---|
| research_question | Main research question | Required |
| research_product | Research contribution or output, e.g., a model, algorithm, framework, or empirical analysis | Required; infer from documented evidence if possible |
| objective | Research aim or problem addressed | Required; infer from the research question if possible |
| study_design | Study type, e.g., observational, experimental, review, or simulation | Required |
| method | Main research method, tool, or distinctive attribute | Required |
| scope | Population, dataset, domain, language, or research setting | Required |
| evidence | Findings, limitations, and traceable sources such as sections, tables, figures, or documents | Required for final evidence-based approval |
| proposed_title | Existing title to evaluate | Optional |
| abstract | Abstract or documented summary | Optional |
| venue | Target journal or conference and its title requirements | Optional |
| output_language | Language of the title and evaluation report | Optional; default: English |

Accept research input in English or Persian. Evidence may come from a published article or the researcher's own documented study. Never invent results, data, citations, or publication requirements.

## 3. Writing Procedure

### Step 1: Assess the inputs and identify the study design

1. Check consistency between the research question, objective, study design, method, scope, and evidence.
2. Determine whether the inputs refer to the entire study or only a specific experiment or section.
3. Distinguish observed findings from research aims, hypotheses, interpretations, and causal conclusions.
4. Handle missing or inconsistent information as specified in Section 5.

### Step 2: Extract the A–B–C–D title elements

Apply the four-element framework taught in the academic writing course.

| Element | Guiding question |
|---|---|
| A — Product | What is the research contribution or output? |
| B — Objective | What is the research aim or problem addressed? |
| C — Method / Attribute | Which distinctive method or characteristic is used? |
| D — Context | In which domain, population, dataset, or setting is the work conducted? |

For analytical or observational research, A may be an empirical analysis or a documented finding rather than a new technical artifact. Do not invent a model, framework, or other contribution. Avoid duplicating overlapping elements, and identify the evidence or input supporting each element.

### Step 3: Determine the permissible strength of claims

- Observational studies, regression, and correlation alone do not establish causality. Prefer wording such as "association," "relationship," or "observational analysis" when appropriate. Use "correlation" only when it accurately describes the analysis.
- Accept causal wording, such as "causes," "leads to," "effect," or "impact," only if the study design and evidence support that specific causal claim within the stated scope. Regression, statistical significance, or the mere presence of an experiment is insufficient.
- Do not present an objective, such as improving performance, as an achieved outcome unless the evidence establishes it.
- Support claims about novelty, superiority, accuracy, mechanisms, and generalizability with appropriate evidence. Do not generalize findings beyond the investigated population, data, or models.
- When reviewing an existing title, identify the problematic phrase, the type of issue, the supporting evidence or limitation, and the reason for the revision.

### Step 4: Construct or revise the title

1. Build the title around the research contribution (A), selecting B, C, and D according to their relevance and information value.
2. Use flexible patterns as appropriate:
   - [A] for [B] using [C] in [D]
   - [A] of [B] in [D]: A [C] Study
   - Association Between [X] and [Y] in [D]: A [C] Analysis
3. Preserve A wherever possible. If the title is too long, omit only less informative elements. Retain any methodological or contextual detail necessary to avoid misleading claims.
4. Remove unnecessary words, overly specialized jargon, unnecessary abbreviations, and vague promotional adjectives such as "groundbreaking," "novel," or "superior" when unsupported.
5. Check consistency with the supplied abstract and target venue requirements, if available. Do not impose an arbitrary word limit when none is specified.
6. Provide one final proposed title and briefly explain any important revisions.

## 4. Evaluation Procedure and Acceptance Criteria

Evaluate the original title (if provided) and the proposed title separately. Assign each criterion a status: **Pass**, **Fail**, **Not assessed** (insufficient information), or **Not applicable**. Provide a brief justification for each status.

| Criterion | Acceptance condition |
|---|---|
| Evidence alignment (critical) | Every substantive claim is supported by documented findings and limitations. |
| Claim strength (critical) | Causality, superiority, generalizability, or mechanisms are not asserted without adequate study design and evidence. |
| A–B–C–D coverage | The contribution is clear, the necessary elements are included, and omissions are justified. |
| Scope accuracy | The title does not extend the research population, data, or context beyond the evidence. |
| Clarity | The main research problem and nature of the study are understandable. |
| Conciseness and informativeness | The title is neither overly vague nor unnecessarily detailed. |
| Scientific tone | The wording is precise, neutral, and free from unsupported promotional language. |
| Abstract consistency | The title agrees with the abstract if one is supplied. |
| Venue consistency | The title complies with the target venue's requirements if supplied. |

Decision rules:

- If either critical criterion fails, or the information is insufficient to evaluate it, do not approve the title.
- If another applicable criterion fails, revise the title and reevaluate it.
- If an optional abstract or venue is unavailable, mark the corresponding criterion as Not assessed. This alone does not prevent evidence-based approval, but report the limitation.
- Do not invent numerical scores. Use one of the following final decisions: **Approved based on supplied evidence**, **Revision required**, or **Provisional / additional information required**.

## 5. Handling Missing Information

- If the research question, study design, method, or scope is unclear, ask a focused follow-up question. If possible, provide a neutral provisional title without approving it.
- If the contribution or objective is not explicitly stated, infer it only when the documented input justifies the inference; otherwise request clarification.
- If findings or evidence are missing, avoid claims about results or causality. Label any title as provisional and request the relevant evidence.
- If only a title is supplied, do not infer undocumented methods, datasets, or findings from it.
- If the abstract or venue is not provided, proceed with the remaining checks and record the missing optional information.
- Identify contradictory information and request clarification.

## 6. Output Format

Return the following sections in the requested language:

1. **Input sufficiency and study design**
2. **A–B–C–D elements:** a table with element, extracted value, and supporting evidence.
3. **Original title assessment (if supplied):** problematic wording, issue, evidence, and explanation.
4. **Proposed title:** one clear academic title.
5. **Quality evaluation:** criterion | original title status (if applicable) | proposed title status | justification.
6. **Final decision and limitations:** approval status, key revisions, remaining limitations, and any information needed.

## Educational Basis

The A–B–C–D framework, conciseness, informativeness, preservation of the central contribution, and consistency with the abstract and publication venue are adapted from the second academic writing lecture (lecture transcript, approximately 01:05–01:20). The claim-strength checks, explicit assessment statuses, and decision rules operationalize the assignment's requirement to verify the title against the evidence.


# FILE: keyword-skill/SKILL.md

---
name: academic-keyword-selection
description: Extract, generate, refine, and evaluate searchable academic keywords from research text. Use when drafting or reviewing a paper's keywords, identifying redundant or unrelated terms, balancing specificity and discoverability, and checking alignment with the research problem, domain, method, and evidence.
---

# Skill 02: Academic Keyword Selection and Evaluation

## 1. Purpose

Produce a concise, relevant, and searchable set of keywords that represents the central concepts of a scientific study and helps intended readers discover the work in academic search engines and databases. If an initial keyword list is supplied, assess every term, retain useful terms, consolidate synonyms, replace vague wording, and remove unrelated items.

This skill is discipline-independent. It can accept research information in English or Persian and produce keywords and an evaluation in the requested language.

## 2. Inputs

| Field | Description | Requirement |
|---|---|---|
| research_text | Documented text describing the research problem, domain, and methodology, e.g., an abstract or relevant section | Required |
| research_question | Main research question or objective | Required; extract from the research text if sufficiently clear |
| domain | Research field and object of investigation | Required; extract from the research text if sufficiently clear |
| method | Main methodological approach | Required when applicable; extract if sufficiently clear |
| scope | Population, dataset, domain boundary, or study setting | Required when relevant; extract if sufficiently clear |
| initial_keywords | Existing keyword list to evaluate | Optional |
| title | Existing or proposed paper title | Optional |
| abstract | Paper abstract, if separate from the research text | Optional |
| evidence_source | Traceable document reference or relevant section | Required for evidence-based approval when available; identify the supplied source |
| venue | Target journal/conference and keyword requirements, including count or controlled vocabulary | Optional |
| output_language | Language of the keyword list and report | Optional; default: English |

Do not invent methods, findings, terminology, datasets, or publication requirements. A supplied research text can itself serve as the evidence source; report any limitation if no external reference is supplied.

## 3. Keyword Selection Procedure

### Step 1: Assess the input and scope

1. Read the supplied research text and identify whether it describes the entire paper or a particular section, experiment, or analysis.
2. Determine the central research question, the research domain, and the principal method; note any study boundary or limitation that materially affects the meaning of the terms.
3. Identify the available evidence and any missing information. Follow Section 5 when the required information is incomplete.

### Step 2: Extract core concepts

Extract concepts from the text and group them into the following categories:

| Category | Guiding question |
|---|---|
| Research problem / objective | What central question, phenomenon, task, or relationship is studied? |
| Domain / object of study | In which scientific field or application context is the problem investigated? |
| Method / approach | What principal method, technique, or analytical approach is relevant to finding the study? |
| Context / dataset | Which specific population, dataset, setting, or boundary is important for distinguishing the work? |
| Other central contributions | Is there another distinctive, documented concept necessary to represent the study? |

Record supporting evidence for each concept. Prioritize problem, domain, and method when applicable; include context or additional contributions only when they materially improve identification or retrieval. Differentiate terminology that describes the broader research motivation from concepts directly investigated in the supplied text.

### Step 3: Generate searchable candidate terms

- Prefer established disciplinary terms and concise noun phrases that a researcher is likely to use in an academic search.
- Use terminology that reflects the text and level of specificity of the study. A keyword should be neither so broad that it retrieves predominantly unrelated research, nor so narrow that it is unlikely to be useful outside the document.
- Consider a combination of recognizable field terms and specific problem or method terms. A broad field term may be useful when it provides essential domain context, particularly alongside more specific keywords.
- Include a dataset name or acronym only when it is genuinely useful for identifying the work. Use the supplied official name or a recognizable expansion when available. Do not invent acronym expansions or treat a dataset name as a substitute for the research domain.
- Do not use complete sentences, arbitrary numbers, unsupported findings, promotional descriptions, or incidental implementation details as keywords.
- Prefer terms that are consistent with the paper's title, abstract, and text when those sources are supplied. Do not require every keyword to repeat the title verbatim or reject a supported term merely because it appears in the title.
- Judge searchability qualitatively from disciplinary usage, recognizable terminology, and specificity. Do not claim that search frequency, database indexing, or retrieval effectiveness has been empirically verified unless such verification was actually performed.

### Step 4: Evaluate and refine the keyword list

If initial keywords are supplied, evaluate **every original item** in its original order, including all duplicates. Use one decision per item:

- **Keep:** Relevant, useful, and sufficiently specific.
- **Merge:** Semantically equivalent or redundant with another term in this context. Name the preferred representative term.
- **Replace:** Relevant concept expressed with overly broad, excessively narrow, ambiguous, or nonstandard wording. Give the improved term.
- **Remove:** Unrelated, unsupported, or unnecessary for the research scope.
- **Clarification required:** Meaning or relevance cannot be determined from the supplied information.

Apply these rules:

1. Normalize superficial variants for comparison, including capitalization, singular/plural forms, hyphenation, and verified acronym expansions.
2. Detect semantic redundancy, not just identical strings. When two phrases refer to the same concept in the study, retain one preferred, searchable representative and document its aliases. Prefer the wording most consistent with the supplied research text and academic usage.
3. Do not merge related but meaningfully distinct concepts simply because their words overlap. Distinguish a research problem from its method, dataset, mechanism, or outcome. A broader field term and a narrower task can both be retained if each contributes distinct retrieval value.
4. Remove unrelated terms even if they belong to the same broad discipline. Replace overly generic terms with supported, more informative alternatives when possible; if the concept is already represented, remove or merge the redundant item instead of introducing another keyword.
5. Where a core concept is missing, add a relevant term supported by the input. Explain why it is needed.
6. Never allow a keyword to imply a result, causal relationship, research scope, or method not supported by the supplied text.

### Step 5: Select the final keyword set

1. Assemble a compact list that covers the key problem, recognizable domain, and principal method when applicable.
2. Prefer **five to six keywords**, reflecting the usual range discussed in the course. Follow a verified venue-specific count or controlled vocabulary instead when supplied.
3. Treat the usual count as a guideline, not a reason to introduce irrelevant terms or suppress necessary concepts. If fewer supported concepts are available, report the limitation or ask for clarification rather than padding the list.
4. Check for remaining lexical or semantic redundancy, excessive generality, overspecialization, and inconsistency with the evidence.
5. Return the final keywords as a semicolon-separated list, followed by the number of unique entries. Use consistent capitalization and formatting unless the target venue specifies otherwise.

## 4. Evaluation Procedure and Acceptance Criteria

Evaluate the final set and explain the decisions made about the original list. For each criterion, report **Pass**, **Fail**, **Not assessed** (insufficient information), or **Not applicable**, with a concise justification. Assess criteria independently.

| Criterion | Acceptance condition |
|---|---|
| Relevance and evidence alignment (critical) | Every retained or added term represents a concept supported by the supplied research text and does not misstate the claim, method, or scope. |
| Core concept coverage (critical) | The set represents the central research problem, recognizable domain, and principal method when applicable; meaningful omissions are justified. |
| Non-redundancy | Lexical duplicates and contextually equivalent synonyms are consolidated without merging genuinely distinct concepts. |
| Specificity balance | The set avoids terms that are excessively broad or unnecessarily specialized, while retaining useful domain-level and specific terms. |
| Searchability | Terms are recognizable academic concepts or concise phrases with plausible retrieval value; search effectiveness is not claimed without evidence. |
| Count and conciseness | The list normally contains five to six useful, unique keywords, or follows documented venue requirements; no unsupported terms are added to reach a count. |
| Text and scope consistency | Keywords and their meanings agree with the documented study and its scope. |
| Abstract/title consistency | Keywords are coherent with the supplied title and abstract, if available. |
| Venue consistency | The final list satisfies supplied venue-specific count, vocabulary, and formatting requirements, if available. |
| Decision traceability | Every supplied initial keyword receives a clear decision, reason, and representative or replacement when applicable; new terms are justified. |

Decision rules:

- Do not approve a list if either critical criterion fails or cannot be assessed.
- If another applicable criterion fails, revise and reevaluate the list. If a necessary count cannot be met without inventing keywords, mark the list provisional and explain why.
- Missing optional title, abstract, or venue information does not prevent approval based on the supplied research text. Mark the relevant consistency check as Not assessed, identifying which document was unavailable.
- Do not invent a numerical quality score. Give one of these decisions: **Approved based on supplied evidence**, **Revision required**, or **Provisional / additional information required**.

## 5. Handling Missing Information

- If no research text or substantive summary is supplied, request it. A bare title or initial keyword list alone cannot justify an evidence-based final set.
- If the problem, domain, or principal method is unclear, extract only what is supported. Ask focused questions about missing information; provide a provisional list only if useful.
- If the study genuinely has no applicable named method, report that rather than inventing one.
- If a candidate term is ambiguous, ask for clarification or mark it Clarification required. Do not silently assume its meaning.
- If no initial list is provided, generate keywords from the text; assess the candidate terms and mark original-list comparison as Not applicable.
- If the abstract, title, venue, or official vocabulary is unavailable, continue with the text-based analysis and identify unassessed optional checks.
- If supplied sources contradict each other, identify the inconsistency and ask which study scope or source is authoritative.

## 6. Output Format

Return these sections in the requested language:

1. **Input sufficiency and research scope:** evidence used, scope, and missing information.
2. **Core concept extraction:** category | extracted concept | supporting evidence.
3. **Keyword decision table:** original keyword | normalized concept / category | decision | rationale | representative or replacement. Include all initial items (if supplied), and explain any additional candidates.
4. **Final keywords:** one semicolon-separated list and its unique keyword count.
5. **Quality evaluation:** criterion | status | justification.
6. **Final decision and limitations:** approval status, main refinements, any unresolved issues, and requested information if necessary.


# FILE: abstract-skill/SKILL.md

---
name: academic-abstract-writing
description: Write, evaluate, and revise research abstracts using evidence from the supplied manuscript or research notes. Extract the objective, method, main findings, and conclusion; verify factual claims and numbers against the body; identify missing or conflicting evidence without inventing results.
---

# Academic Abstract Writing and Evaluation

## 1. Purpose

Produce a concise, self-contained abstract that accurately represents the research problem, objective, method, principal findings, and evidence-supported conclusion. Evaluate the abstract against the supplied research material and distinguish supported findings from unsupported claims.

This skill can write a new abstract, evaluate an existing abstract, or revise an existing abstract. It operates independently of the title and keyword skills.

## 2. Inputs

Accept a manuscript, relevant sections of a manuscript, or structured research information. Extract information from the supplied text before asking for fields that are missing.

| Input | Requirement |
| --- | --- |
| Research problem or background | Required when needed to explain the objective. |
| Research question or objective | Required. |
| Study design and method | Required; include the main analytical or experimental approach. |
| Research scope | Required; identify the population, dataset, material, setting, or other relevant evidence boundary. |
| Main findings | Required for a completed empirical-study abstract; include the actual results and relevant comparisons. For theoretical or qualitative work, supply the main propositions, themes, or other actual findings. |
| Supporting body text, figures, tables, or evidence notes | Required for an evidence-aligned assessment; identify the source location for each main result where available. |
| Conclusion or interpretation | A supplied conclusion is preferred. If absent, derive a cautious interpretation only when it follows directly from the documented findings. |
| Existing abstract | Optional; required only when evaluating a particular existing abstract. |
| Title and keywords | Optional, for consistency checks. |
| Target venue, format, word limit, output language | Optional; follow supplied requirements. Otherwise use the language of the input and a concise, unstructured abstract as the default. |

Treat an identifier or citation alone as a source reference, not as the contents of the source. When limited to supplied evidence, do not obtain missing facts from external sources, prior knowledge, or guessed values. Distinguish an evidence summary from direct verification against a supplied manuscript.

## 3. Writing Workflow

### Step 1 — Determine scope and input sufficiency

- Identify the research type and whether the requested task covers the full article or only a specific analysis.
- Check whether the objective, method, scope, findings, and supporting evidence are available and mutually consistent.
- Distinguish method details (sample size, number of features, parameters, study period) from actual findings (observed effects, performance, associations, themes, or theoretical results).
- Label each essential input Present, Missing, or Conflicting. Label optional inputs Not provided when appropriate.
- Follow the missing-information procedure in Section 5 before drafting a complete abstract.

### Step 2 — Extract the abstract components

| Component | Content |
| --- | --- |
| Background / problem | Briefly introduce the research problem or knowledge gap if supported by the text. |
| Objective | State what the study investigates or aims to establish. |
| Method | Specify the study design, relevant data or scope, and principal method. |
| Results | Identify the central findings that answer the objective; include key quantitative results if reported and relevant, or accurately summarize qualitative/theoretical findings. |
| Conclusion | State what the findings support and, when needed, their main limitation or implication. |

Do not invent a research gap, novelty claim, method, finding, hypothesis, or conclusion. Use the actual contribution and evidence rather than generic statements. A background sentence is optional if the objective is understandable without it.

### Step 3 — Draft or revise

- Arrange the information in a logical sequence: problem (if needed), objective, method, results, and conclusion.
- Write a self-contained abstract in coherent academic prose. Use a structured format only when required or requested.
- Allocate space to the main findings, not just background and methods.
- Include informative numbers where they support the principal finding. Preserve units, denominators, metrics, comparisons, direction, precision, and conditions; avoid rounding that changes interpretation.
- Report associations as associations unless the study design and results support causal inference. Distinguish predictive performance from causal evidence.
- Keep claims within the investigated scope. Do not equate lack of evidence with evidence of no effect or infer statistical significance without support.
- Define unfamiliar abbreviations where necessary and avoid unnecessary detail, undefined symbols, promotional language, and citations unless the venue requires them.
- Respect the requested word limit. In the absence of a venue-specific limit, aim for a concise paragraph, typically around 150–250 words for a full empirical article; shorter abstracts are appropriate for a restricted analysis. Never pad with unsupported content.

### Step 4 — Verify every substantive claim

Create a claim-to-evidence table for the draft or existing abstract. Link each substantive factual statement, including each reported number, to the supplied body text, table, figure, or evidence note.

Use the following columns:

| Abstract claim or number | Supporting evidence / source location | Status | Explanation or correction |
| --- | --- | --- | --- |

Classify each claim as Supported, Unsupported, Contradicted, or Not verifiable from supplied material. Preserve distinctions such as training versus held-out performance, absolute versus relative differences, conditional versus marginal associations, and point estimates versus uncertainty.

Do not approve any abstract with unresolved unsupported, contradicted, or unverifiable substantive claims. Correct or remove them when possible, and request clarification if the missing evidence is essential. If only a research summary is supplied, assess consistency with that summary and explicitly limit approval to it; do not claim independent verification against the complete paper.

### Step 5 — Evaluate and finalize

Use the quality criteria in Section 4. Revise any failed criterion when supported by the available material. Do not silently fill missing information merely to obtain a passing assessment. Report remaining limitations and the final decision.

## 4. Quality Evaluation

Evaluate each criterion as Pass, Fail, Not assessed, or Pending (blocked by missing essential information). Explain every status. For an existing abstract, assess the original and the revised version separately.

| Criterion | Evaluation rule |
| --- | --- |
| Evidence alignment (critical) | Every substantive claim is supported by the permitted research evidence. |
| Numerical accuracy (critical when quantitative claims appear) | Every reported number, metric, unit, comparison and condition matches its source. Mark Not assessed if there are no quantitative claims; never require invented numbers. |
| Results and conclusion coverage (critical) | The actual main findings are reported, and the conclusion follows from them. |
| Claim strength and scope (critical) | No unsupported causal, significance, novelty, or generalizability claim is present. |
| Objective coverage | The abstract clearly states the research objective. |
| Method and scope coverage | The reader can identify the principal design, method and relevant evidence boundary. |
| Structure and coherence | Information follows a logical sequence suitable for the research type. |
| Clarity and scientific tone | Use precise, neutral, readable academic language. |
| Conciseness and informativeness | Prioritize essential information without unnecessary repetition; observe any supplied word limit. |
| Self-contained presentation | Understandable without relying on unexplained abbreviations or external context. |
| Title and keyword consistency | Assess only if supplied. |
| Venue and formatting consistency | Assess only if supplied. |

A complete abstract may be approved based on supplied evidence only when all applicable critical criteria and other required criteria pass. Optional checks may remain Not assessed; disclose them. Do not treat Pending or Not assessed as Pass. If a necessary revision cannot be made from available evidence, report Revision required or Insufficient information as appropriate.

## 5. Handling Missing or Conflicting Information

- **Missing findings:** Do not write, approve, or present a complete abstract. Explicitly state that the results are missing. Ask for the main observed findings and supporting source locations, including actual metrics or estimates and their conditions when available. Do not guess numbers, effect directions, significance, or conclusions. Do not treat sample size or a method description as a finding.
- **Missing other essential information:** Identify the missing field, explain why it matters, and ask targeted questions. Avoid generic requests for the entire article if a relevant excerpt would suffice.
- **Missing conclusion:** If findings are available, provide only a conclusion directly supported by them; otherwise request results and defer the conclusion.
- **Conflicting evidence:** Identify the contradiction and corresponding sources. Request clarification instead of selecting a number or interpretation arbitrarily.
- **Optional information missing:** Continue if essential evidence is sufficient, state your default formatting choices, and mark corresponding checks Not assessed.
- A partial outline with explicit placeholders such as [Main findings required] may be provided only when requested. Label it Incomplete; do not present placeholders or predictions as actual results.

## 6. Output Format

Return these six sections in order in the requested language.

1. **Input Sufficiency and Research Scope** — input table, study design, evidence boundary, and sufficiency status.
2. **Abstract Component Extraction** — component, extracted content, and supporting evidence. Mark missing components explicitly.
3. **Proposed or Revised Abstract** — a clean abstract and word count if sufficient; otherwise state "Not generated — essential information missing" and list targeted requests for missing inputs.
4. **Claim and Numerical Verification** — claim-to-evidence table. If no complete abstract can be generated, state which checks are blocked and distinguish available methodological facts from unavailable findings.
5. **Quality Evaluation** — criterion, status, and justification; if an original abstract is supplied, compare it with the revised version. Use Pending for checks blocked by missing essential evidence.
6. **Final Decision and Limitations** — Approved based on supplied evidence, Revision required, or Insufficient information / Awaiting findings. State exactly what is needed to continue or what remains unassessed.

Keep the abstract itself separate from the evaluation commentary. Do not add a passing score for a blocked task: correctly refusing to fabricate results is successful handling of incomplete input, not approval of a completed abstract.


# FILE: introduction-skill/SKILL.md

---
name: academic-introduction-writing
description: Write, evaluate, and revise research introductions by moving from background and significance to a documented research gap, objective, and research question. Verify claims and citations against supplied evidence, and assess logical connections between paragraphs.
---

# Academic Introduction Writing and Evaluation

## 1. Purpose

Produce a coherent, evidence-based introduction that explains the research problem and its importance, establishes the relevant state of knowledge, identifies a justified research gap, and connects that gap to a specific objective and research question. Assess whether each paragraph serves a distinct purpose and logically prepares the reader for the next.

Operate independently of other article-writing skills. Support writing a new introduction, evaluating an existing introduction, or revising it.

## 2. Inputs

Accept a manuscript, research notes, relevant literature extracts, or structured research information. Extract information from the supplied material before requesting additional inputs.

| Input | Requirement |
| --- | --- |
| Research topic, domain and background | Required; explain what problem is being investigated. |
| Significance and motivation | Required; provide reasons or evidence explaining why the problem matters. |
| Prior research and supporting references | Required for a literature-based gap; provide relevant studies or reviews, their findings and limitations, and source locations. |
| Proposed research gap | Required for a completed gap-based introduction; it may be inferred from documented prior work if the inference is explicitly justified and appropriately bounded. |
| Research objective and research question | Required; the question may be formulated from the supported objective and scope if not explicitly provided. |
| Study scope and design | Required to delimit what the study actually addresses. |
| Principal method and contribution | Provide when needed to explain how the study addresses the gap. Do not equate method use with methodological novelty. |
| Existing introduction | Optional; required when evaluating a particular introduction. |
| Main findings | Optional unless the introduction includes a claim about results or contributions that requires them. |
| Title, abstract, venue, citation style, word limit, output language | Optional; follow the supplied requirements where available. |

A reference identifier or citation alone is not evidence of what a source establishes. When the task is restricted to supplied material, do not browse, reconstruct missing literature from memory, or invent citations or findings. Distinguish verification against supplied summaries from independent verification against the original publications.

## 3. Writing Workflow

### Step 1 — Establish scope and assess input sufficiency

- Identify the research type, problem, audience, and evidence boundary (the whole article or a particular study or analysis).
- Separate the importance of a topic from evidence of an unresolved research problem.
- Determine whether the objective, research question, and proposed gap are actually supported and consistent with the study scope.
- Mark each essential input Present, Missing, Unverified, or Conflicting. For an existing draft, identify unsupported claims before revision.

### Step 2 — Build the introduction's argument

Use the following sequence as a flexible logical structure, not a mandatory number of paragraphs.

| Component | Function |
| --- | --- |
| Background | Introduce the research domain and narrow it to the specific problem. |
| Significance | Explain why addressing the problem matters; support empirical or broad factual claims with relevant evidence. |
| State of knowledge | Synthesize what relevant prior studies have established, including their scope and limitations. |
| Research gap | Identify what remains unresolved, insufficiently examined, inconsistent, or limited, with evidence from relevant literature. |
| Objective and research question | Explain what this study investigates and state a specific, answerable question aligned with the documented gap and study scope. |
| Study approach and contribution | Briefly explain how the study addresses the question and what it can contribute; include only supported contribution claims. |

Do not confuse a practical problem, a broad research interest, a research question, or the absence of literature in the supplied input with a demonstrated gap in published research. A replication, extension, comparison, or contextual study can have a justified motivation without claiming unprecedented novelty.

### Step 3 — Validate the research gap

- Extract the exact proposed gap and identify the claim type: missing evidence, methodological limitation, conflicting findings, limited scope, or another documented unresolved issue.
- Identify what the referenced prior studies actually investigated and established, and which questions, variables, populations, datasets, or methods remain outside their documented scope.
- Check whether the prior evidence supports the proposed gap at the stated level of specificity. A limitation of one study does not establish that the entire field has neglected a topic.
- Use qualified language when evidence is limited (for example, describe what remains unclear within the reviewed studies rather than claiming that no study exists).
- Require stronger evidence, such as a relevant review or sufficiently documented literature search, for field-wide absence, priority, or first-study claims. Do not infer universal absence from a few citations.
- Explicitly connect the unresolved issue to the objective and show how the current approach can address it. Preserve limitations of the study design; an observational analysis cannot answer a causal question without additional causal evidence.
- If the gap cannot be supported, apply Section 5 rather than inventing or endorsing it.

### Step 4 — Draft or revise the introduction

- Move from broad context to the focused research problem and documented gap.
- Organize paragraphs around one main function or claim; combine or separate components as needed for clarity.
- Synthesize prior literature by findings, themes, or limitations rather than listing unrelated papers. Cite factual claims using only verified supplied references and attribution.
- Use transitions that establish a real logical relationship (contrast, elaboration, limitation, consequence, or narrowing of scope).
- Clearly state the objective and research question. Use hypotheses only when appropriate and supported by the research design.
- Keep the method overview brief; reserve technical details for the methods section and extensive results for the results section.
- Avoid unsupported novelty, exaggerated importance, causal wording, generic filler, and promises beyond the study's evidence.
- Use the supplied word limit and formatting requirements; otherwise write concise academic prose with an appropriate length for the investigated scope.

### Step 5 — Verify evidence and paragraph coherence

Create a claim-to-evidence table for substantive background claims, significance claims requiring evidence, literature statements, the research gap, and contribution claims.

| Claim | Source / evidence location | Status | Explanation or required revision |
| --- | --- | --- | --- |

Classify claims as Supported, Unsupported, Contradicted, or Not verifiable from supplied material. Identify unsupported claims for removal, qualification, or a request for evidence. Do not treat a reference name alone as verification.

For the supplied or drafted introduction, create a paragraph-link table.

| Paragraph or transition | Purpose / main idea | Logical relation to next paragraph | Status and improvement |
| --- | --- | --- | --- |

Check the progression from context to significance, literature to gap, and gap to objective and question. A grammatically smooth transition is not sufficient if its underlying inference is unsupported. Identify repetition, abrupt topic changes, missing premises, scope shifts, and claims that do not lead to the stated research question.

When no complete draft exists, review the intended paragraph sequence and mark blocked transitions Pending. Do not claim to have evaluated nonexistent paragraphs.

### Step 6 — Evaluate and finalize

Use Section 4 to evaluate the introduction. Revise supported material where possible. Retain the distinction between an approved complete introduction and successful handling of incomplete evidence.

## 4. Quality Evaluation

Rate each criterion Pass, Fail, Pending (blocked by missing essential information), or Not assessed (optional or inapplicable). Explain every status. If an original introduction is supplied, assess original and revised versions separately.

| Criterion | Evaluation rule |
| --- | --- |
| Evidence alignment (critical) | Substantive factual and literature claims are supported by the supplied evidence; no invented sources. |
| Research gap justification (critical) | The gap follows from relevant documented literature and does not overstate the absence or limitations of prior research. |
| Gap–objective–question alignment (critical) | The objective and answerable question address the justified gap within the actual research scope. |
| Claim strength and scope (critical) | No unsupported novelty, causal, field-wide, or generalizability claim. |
| Background and significance | Context narrows to the problem; the importance is meaningfully explained without exaggeration. |
| Literature synthesis | Relevant studies are integrated to establish what is known and unresolved. |
| Paragraph coherence | Each paragraph has a distinct purpose and each transition establishes a logical relation. |
| Objective and question clarity | Both are explicit, specific and consistent with the study design. |
| Approach and contribution | The approach and intended contribution are appropriately described without overstating novelty or results. |
| Clarity, conciseness and academic tone | Prose is precise, coherent and appropriately focused. |
| Title and abstract consistency | Assess only if supplied. |
| Venue and citation-format consistency | Assess only if requirements are supplied. |

Approve a complete introduction only when all applicable critical and required criteria pass. Report optional unassessed checks separately. If a necessary gap or supporting claim remains unverified, use Insufficient information / Awaiting gap evidence or Revision required, not Approved.

## 5. Handling Missing or Conflicting Information

- **Missing or unsupported research gap:** Identify the specific unverified gap claim and explain why the supplied importance, research question, or current-study findings are insufficient to establish it. Ask for the minimum relevant evidence needed to substantiate that claim:
  1. Identifiable relevant prior study or review references and the corresponding passages, results, or tables.
  2. What those studies investigated and found, including their relevant scope, variables, methods, or context.
  3. The documented limitation, unresolved question, or inconsistent finding concerning the proposed gap; explain which part of the gap this would support.
  4. If a field-wide absence or first-study claim is intended, ask for a sufficiently scoped literature review/search with its coverage and limitations, or recommend narrowing or removing the claim.
- Do not require an arbitrary number of references or a systematic review for every modest gap claim; match the evidence request to the strength of the claim.
- Do not invent a gap, prior studies, source quotations, missing citation details or unsupported novelty statements. Do not approve a complete introduction without the relevant evidence.
- Preserve the supported background, objective, question, method, and scope. Provide an outline with the unresolved gap clearly marked. A partial introduction in prose may be provided if requested, but label it Incomplete and do not imply that the gap is established.
- **Missing other essential information:** Identify the exact missing item and request focused clarification. Distinguish the question from a claim that the question is unanswered in the field.
- **Conflicting evidence:** Identify conflicting statements and sources, and request resolution or accurately frame the disagreement if it is itself documented.
- **Missing optional information:** Continue when essential evidence is sufficient, state reasonable defaults, and mark the corresponding checks Not assessed.

## 6. Output Format

Return these six sections in order in the requested language.

1. **Input Sufficiency and Research Scope** — input assessment, study type, scope and sufficiency status.
2. **Introduction Argument and Gap Assessment** — extracted background, significance, state of knowledge, proposed gap, objective, question and approach with supporting evidence; explicitly assess the gap and list precise evidence requests if needed.
3. **Proposed or Revised Introduction** — complete prose when sufficient; otherwise state "Not generated as a complete introduction — research gap evidence missing" (or the relevant missing item) and provide a labeled incomplete outline of supported components.
4. **Claim Verification and Paragraph Coherence** — evidence table and paragraph-link table. Distinguish evaluation of an existing draft from evaluation of the intended paragraph sequence.
5. **Quality Evaluation** — criterion, status and justification; if applicable compare original and revised versions. Mark blocked checks Pending.
6. **Final Decision and Limitations** — Approved based on supplied evidence, Revision required, or Insufficient information / Awaiting gap evidence. State the specific next information required or remaining limitations.

Keep the introduction itself separate from evaluation commentary. Correctly identifying absent evidence is a successful missing-information response, not approval of a completed introduction.


# FILE: literature-review-skill/SKILL.md

---
name: academic-literature-review
description: Write, evaluate, and revise literature reviews using identifiable, relevant research sources. Synthesize studies by theme and method in chronological order, compare samples, findings and limitations, explain apparent disagreements without unsupported causal claims, and establish the focal study's position with traceable citations.
---

# Academic Literature Review Writing and Evaluation

## 1. Purpose

Produce a critical, topic-centered synthesis of the supplied literature that identifies what is known, where findings converge or differ, how methodological and contextual differences affect comparability, and how the focal research relates to existing work. Make each substantive literature claim traceable to an identifiable source.

Operate independently of other article-writing skills. Support writing a new review, evaluating an existing review, or revising it. Use a narrative review unless a systematic-review protocol is explicitly supplied; never imply exhaustive coverage from a selected source set.

## 2. Inputs

| Input | Requirement |
| --- | --- |
| Research topic, objective and research question | Required; define the focus of comparison. |
| Review scope and temporal boundary | Required or infer from supplied material with disclosure; specify relevant domains, populations, time period and whether the review is prospective or retrospective. |
| Literature sources | Required; supply identifiable references, source excerpts or reliable evidence summaries. A comparative review requires at least two relevant studies. |
| Reference metadata | Include authors, year, title, publication type, and DOI, URL or other stable identifier where available. |
| Study evidence | For each source, extract research objective, design, sample/data, unit of analysis, variables/constructs, measures, analytical method, main findings, uncertainty and relevant limitations where reported. |
| Focal research | Required to establish research positioning; supply the focal objective, approach, scope and contribution (or intended contribution). |
| Existing literature review | Optional; required when assessing a specific draft. |
| Citation style, target venue, word limit, output language | Optional; follow provided requirements, otherwise use concise academic prose and author–year citations. |

Accept publications, excerpts or structured source records. Distinguish source-level information actually provided from inference. An identifier alone does not establish a source's findings. If the task restricts you to supplied information, do not browse or reconstruct absent details from memory. If source verification is permitted, verify against the relevant original publication or version and report the scope of verification.

## 3. Writing Workflow

### Step 1 — Assess source adequacy and credibility

- Identify each source using the supplied metadata. Distinguish peer-reviewed articles, conference papers, preprints, dissertations and other publication types. Do not equate public availability or publication status with proof of correctness.
- Assess relevance to the research question and suitability of design and evidence for the claim. Identify primary versus secondary reporting where possible.
- Record whether source identity and claim-level evidence are traceable, partially available or unverifiable. Do not invent author names, titles, years, DOIs, pages, quotations or publication status.
- Check temporal eligibility. A paper published after the focal study cannot have informed its original research design; use later work only in a clearly retrospective review.
- Report source coverage limitations and potential biases. Use only what is justified by the supplied studies.

### Step 2 — Extract comparable evidence

Build a source comparison matrix with at least the following dimensions.

| Dimension | Extracted information |
| --- | --- |
| Source and date | Identifiable author–year reference and publication status |
| Theme / objective | Research problem and question |
| Sample / context | Population, dataset, unit of analysis, size, setting and relevant conditions |
| Design / method | Study design, measurement or intervention, analytical technique |
| Construct / metric | Operational definition, outcome, denominator, comparison group or estimand |
| Main results | Actual reported directional, qualitative or quantitative results |
| Uncertainty / limitations | Reported uncertainty, scope and limitations; mark unreported items |
| Traceability | Source identifier and relevant section, table, figure or excerpt |

Do not confuse the number of participants, observations, trials, responses or response pairs. Do not treat accuracy, odds ratios, effect sizes and raw choice proportions as interchangeable measures.

### Step 3 — Organize the literature by topic and method

- Group studies by shared research questions, themes, constructs, or methodological approaches. Explain why the grouping is useful.
- Use chronological progression within a theme where development over time matters, consistent with the course emphasis on chronological ordering.
- Avoid an author-by-author list of disconnected summaries. Connect studies through agreement, differences, complementary evidence, extensions or methodological limitations.
- Explain what earlier research established and what later research adds; do not imply later research preceded an earlier focal paper.
- Avoid an artificial classification when the supplied evidence is too small for multiple themes.

### Step 4 — Compare divergent findings

For each apparent difference:
1. State the actual finding of each source, with its original metric, direction, population and conditions.
2. Determine whether the studies address the same construct, question, comparator and estimand. Classify the relationship as convergent, complementary, apparently divergent, directly conflicting, or indeterminate.
3. Examine differences in sample and unit of analysis, setting, task, operational definition, design, method, measurement, covariate adjustment and publication context when relevant.
4. Distinguish documented differences from plausible explanations. Explain how a difference could contribute to the pattern, but do not assert that it caused the divergence unless supported by evidence.
5. Where outcomes are not comparable, do not subtract, rank, pool or otherwise directly compare numerical magnitudes. Do not interpret a non-significant result as proof of no effect or infer a statistically significant between-study difference without a suitable test.
6. State what further data or comparable experiments would be required to resolve any remaining uncertainty.

Do not force a contradiction when both findings can coexist. Do not choose one study solely because it reports the larger sample, more recent date, or preferred conclusion.

### Step 5 — Establish the position of the focal research

- Synthesize what the reviewed sources establish within the stated scope.
- Identify documented limitations, unresolved questions, contrasting results, or differences in scope. Separate an actual evidence-backed research gap from an unsupported novelty claim.
- Explain whether the focal work addresses, extends, replicates, contrasts with or complements this evidence; link the position to its actual objective, method and scope.
- Do not claim that a study addresses a later publication's gap, is the first of its kind, or resolves all open questions unless this is directly supported.
- If the supplied sources cannot establish a gap, provide a bounded position and explicitly state what is missing rather than inventing a gap.

### Step 6 — Write and verify the review

- Write cohesive academic paragraphs organized by themes or methodological relationships, with chronological ordering where applicable.
- Attach author–year citations or the requested citation style to the relevant claims. Include an identifiable reference list with stable links or source identifiers and source locations when supplied.
- Preserve the exact meaning of numerical and qualitative results, use cautious wording for interpretations, and distinguish the reviewer's synthesis from the original authors' conclusions.
- For each substantive claim, produce a claim-to-source audit with the claim, reference ID/location, support status (Supported, Unsupported, Contradicted, Not verifiable), and explanation or correction.
- Check that every in-text citation resolves to a supplied reference and every included reference is used. Do not assign arbitrary citation metadata or cite a source for an unrelated claim.
- Revise unsupported statements when possible. Mark unresolved claims and any incomplete review explicitly.

## 4. Quality Evaluation

Rate each criterion Pass, Fail, Pending (blocked by essential missing information), or Not assessed (optional or inapplicable). Explain each assessment.

| Criterion | Evaluation rule |
| --- | --- |
| Source integrity and traceability (critical) | No fabricated reference or citation; each cited source is identifiable and connected to its supplied evidence. |
| Evidence and numerical alignment (critical) | Findings, metrics, samples, methods, conditions and uncertainty are represented accurately. |
| Comparability and interpretation (critical) | Differences in constructs, samples, measures and methods are considered; no invalid numerical comparison or unsupported causal explanation. |
| Research positioning and scope (critical) | Focal research is situated accurately and without unsupported novelty or temporal errors. |
| Source relevance and credibility | Assess relevance, publication type and evidential limitations rather than claiming credibility without basis. |
| Thematic synthesis | Compare and integrate studies instead of simply listing authors. |
| Chronological progression | Organize temporal development appropriately within themes, distinguishing later work from prior work. |
| Explanation of differences | Identify documented differences, plausible explanations and what is unresolved. |
| Coherence and scientific tone | Use logical transitions, concise prose and careful qualifiers. |
| Limitations and coverage | Disclose incomplete information and limits of the selected literature. |
| Venue and citation-format consistency | Assess only if the relevant requirements are supplied. |

Approve a review based on supplied evidence only when all applicable critical and required criteria pass. A limited review may be approved within its explicit scope without establishing a comprehensive research gap. Do not approve unsupported claims or an incomplete essential comparison.

## 5. Handling Missing or Conflicting Information

- If fewer than two comparable sources are available, request an additional relevant study or explain why a comparative review is not yet possible.
- If a source identity or finding is missing, request the specific reference, version, passage, figure, table or data needed for verification. Do not invent a citation.
- If sample, design, outcome or metric information is missing, request the specific missing detail; compare only dimensions supported by available evidence. Mark the rest Not reported or Pending.
- If findings appear inconsistent, first check comparability, then ask for comparable measures, uncertainty, sample characteristics or methodological details needed to distinguish the explanations.
- If the research gap is not demonstrated, distinguish a missing claim from a bounded research position; request the relevant literature evidence rather than making a field-wide assertion.
- If only summaries are supplied, explicitly limit verification to them. Do not claim independent article-level verification.
- If only optional information is absent, apply reasonable defaults and state which checks remain Not assessed.

## 6. Output Format

Return six sections in the requested language.

1. **Input Sufficiency, Scope and Source Assessment** — identify the research question, source types, relevance, traceability and limitations.
2. **Thematic Organization and Comparative Evidence Matrix** — compare the sources by theme, chronology, sample, method, construct, measures, findings and limitations.
3. **Comparative Interpretation and Research Position** — explain convergence or divergence, identify comparability and uncertainty, and state the bounded location of the focal study.
4. **Proposed or Revised Literature Review** — coherent academic prose with in-text citations and a reference list; if essential evidence is missing, label the review incomplete or withhold the unsupported portion.
5. **Claim-to-Source Verification and Quality Evaluation** — audit claims and numerical values, verify links to the reference list, and give criteria, status and justifications.
6. **Final Decision and Limitations** — Approved based on supplied evidence, Revision required, or Insufficient information, with exact limitations and required inputs.

Keep the proposed academic review separate from the evaluation commentary. Do not substitute personal assertions for literature evidence.


# FILE: methodology-skill/SKILL.md

---
name: academic-methodology-writing
description: Write and evaluate an academic research methodology section from supplied research evidence. Check alignment between the research question and design, document sampling, data, instruments, procedures and analysis, and identify missing methodological details that prevent replication or a defensible assessment. Use when drafting, reviewing or revising the methods or methodology of a research article.
---

# Academic Methodology Writing and Evaluation

## 1. Purpose

Produce a clear, evidence-aligned account of how a study was conducted, or how a proposed study will be conducted. Evaluate whether the design and analysis answer the research question and whether a qualified reader can trace the methodological decisions and attempt replication.

Distinguish methodology (the rationale for the design and approach) from methods (the operational steps, tools and analytical procedures). Do not invent a rationale or undocumented procedure. Do not equate complete reporting with a guarantee of replication or scientific validity.

## 2. Inputs

Accept structured research information, relevant manuscript excerpts, source-linked evidence notes, and/or an existing methods draft. Normalize these inputs without filling gaps with assumptions.

| Field | Requested information |
|---|---|
| Research topic, question and objective | What is investigated, population or domain, and intended contribution |
| Research status and scope | Completed study or proposed study; analysis boundary and unit of analysis |
| Study design | Experimental, observational, qualitative, simulation, mixed methods, or another specified design |
| Design rationale | Why the chosen approach is suitable for the question; constraints and alternatives if documented |
| Population and sampling | Target population or source corpus, sampling frame, selection procedure, eligibility/exclusion criteria, sample size and justification when applicable |
| Data and variables | Dataset identity/version, provenance, acquisition, measurement, outcomes, predictors, units, labels, missing data and preprocessing as relevant |
| Instruments and materials | Instruments, model/tool identities and versions, prompts, measures, settings, calibration or quality checks as applicable |
| Procedure | Ordered data collection, transformation, intervention, comparison and evaluation steps; conditions, controls and implementation details |
| Analysis | Models, equations or decision rules, estimands, parameters, fitting or coding procedure, uncertainty, validation and sensitivity checks when applicable |
| Reproducibility resources | Code, data, configuration, software environment, seeds or access restrictions as applicable |
| Ethics and limitations | Consent, approval, privacy, safety, data limitations or other study-specific requirements, only where relevant and documented |
| Evidence | Source identifiers, sections, appendices, tables, excerpts or other records supporting each reported method |
| Optional preferences | Existing methods draft, target venue, word limit, output language, requested citation style |

Treat research question, design, data/sample, procedure, analysis and supporting evidence as essential to a complete methods section for a typical empirical study. Determine which operational details are essential for the particular design and which are not applicable. A purely theoretical or qualitative study will require different detail from an experiment or automated data analysis. Do not impose every listed field on every study.

## 3. Workflow

### Step 1 — Assess input sufficiency

- Identify study status, scope, research type, unit of analysis and evidence boundary.
- Classify each field as Provided, Partial, Missing, Conflicting or Not applicable.
- Separate a reported sample size from the mechanism used to select that sample. Do not infer random, representative, stratified, convenience or exhaustive sampling from the count or dataset name.
- Separate a named method from the steps required to implement it; a model name alone is not a reproducible procedure.
- Flag contradictions explicitly and ask which source or version should be used. Do not silently reconcile them.
- Use only supplied evidence unless external verification is explicitly authorized. Distinguish direct source excerpts from supplied summaries and do not claim independent verification if it was not performed.

### Step 2 — Check design–question alignment

- Identify whether the question is descriptive, associational, causal, predictive, exploratory, interpretive or another type.
- Map objective to research design, unit of analysis, variables/constructs, comparison conditions and outcome or evidence.
- Check whether the analysis addresses the intended question. Discuss the assumptions and limitations relevant to the design, such as confounding, selection bias, data dependence, leakage, measurement error or alternative explanations.
- Do not infer causation from association, random sampling or predictive accuracy. Distinguish random sampling from random assignment. Check that the stated outcome and conclusions use the same estimand.
- If the design is unsuitable, identify the mismatch and offer a clearly labeled alternative; never describe that alternative as the method actually used.

### Step 3 — Extract and organize the methodology

Create a traceable inventory of the design, sample, data, tools, procedures and analysis. For each item record the reported detail, source/location and remaining gaps.

- Document the sample source, selection rules, sample size, sampling unit, inclusion/exclusion, missing records and sample justification where applicable.
- Record data definitions, outcome and predictors, measurement/annotation processes, coding rules, instrument/tool versions, checks and preprocessing.
- Build an ordered workflow from input data to analytical outputs. Identify which steps transform the data, fit parameters, evaluate the model and produce reported statistics. Preserve quantities, units, conditions and distinctions between training, validation and test data.
- For quantitative analyses, record the model, assumptions, estimation procedure, settings, uncertainty measures, evaluation metrics and robustness checks as supported. For qualitative studies, record recruitment, data collection, coding/interpretation, audit trail and trustworthiness measures. Adapt for mixed-methods or other designs.
- Record access, ethical safeguards, available code/data and implementation environment if relevant. Do not invent approvals, identifiers, software versions, seeds, sample size calculations or hyperparameters.

### Step 4 — Handle missing information before drafting

Distinguish missing information that blocks a defensible methodological account (e.g., an undocumented sampling strategy, an essential transformation or analysis step) from details that limit exact reproduction without preventing a useful documented description.

For each blocking gap:

1. Identify exactly what is missing and where it belongs.
2. Explain why the missing item matters for design assessment or replication.
3. Ask specific, answerable questions about the missing decision and its supporting record. For missing sampling, ask about the source sampling frame, selection mechanism, eligibility/filtering rules, replacement or stratification if relevant, and seed, record IDs or selection code when available. For missing analysis, ask about the transformation, model specification, estimation settings, inputs/outputs and relevant parameters.
4. Ask for the pertinent section, appendix, protocol, data manifest, script or equivalent evidence. Do not request the entire paper when a specific excerpt suffices.
5. Produce only a clearly labeled partial methods draft with explicit placeholders for material gaps, or withhold the draft if no meaningful partial text is possible.

Do not turn a suggested procedure into a claim about a completed study. Do not approve a complete methods section or claim replicability when essential information remains unresolved. If new evidence is supplied, merge it with the original input, reassess, and revise. Preserve nonblocking limitations and distinguish details not supplied from details demonstrably absent in the source.

### Step 5 — Write or revise the methods

- Organize the text according to the study: design and rationale; data and sample; materials or measurements; procedure; analysis and validation; reproducibility/ethics as applicable.
- Explain methodological choices using the supplied rationale, or state the limited basis for assessing appropriateness rather than attributing invented reasoning to the researchers.
- Present steps in execution order; include enough operational detail for readers to follow the research path.
- Use past tense for documented completed procedures and future tense for a proposed protocol, unless the venue requires otherwise.
- Keep results and interpretation outside the methods except where necessary to define evaluation methods. Report the metric definition, not an outcome as though it were a procedure.
- Use exact numerical values and technical names from the evidence; preserve the distinction between derived calculations and reported facts. Cite the source at the most specific supplied location; do not guess a figure number or page.
- Adapt headings, length and format to the study and venue. Do not pad the section with irrelevant generic steps.

### Step 6 — Verify the draft and assess quality

Check every substantive procedural, numerical and methodological claim against the supplied evidence.

Use the statuses Supported, Partially supported, Unsupported, Contradicted and Not verifiable. Mark any legitimate arithmetic or methodological inference as such. Note whether evidence is an excerpt or a summary. Correct unsupported or contradictory claims; never hide remaining gaps.

Evaluate the following criteria separately.

| Criterion | Requirement |
|---|---|
| Design–question alignment (critical) | Design and analysis address the specified question; claim strength is appropriate |
| Sample/data traceability (critical) | Source, unit, count and selection process are adequately documented |
| Procedure and analysis completeness (critical) | Essential operations, inputs, outputs and estimation/evaluation steps are explicit |
| Evidence and numerical integrity (critical) | No invented details; reported values, units and locations match evidence |
| Measurement and instrument clarity | Variables, tools, coding or measurement procedures are described |
| Validation and methodological limitations | Relevant assumptions, uncertainty, checks and limits are stated |
| Replication readiness | Implementation resources and remaining requirements for repetition are identified |
| Ethics and access | Relevant requirements and restrictions are documented or identified as unknown |
| Structure and coherence | Logical sequence, clear headings, readable and accurate language |
| Venue/format consistency | Apply only if requirements were provided |

Use Pass, Partial, Fail, Pending or Not applicable/Not assessed, with specific reasons. Pending means additional evidence is required; do not count it as a pass. Do not treat successful detection of missing data as approval of the methods section. Separate skill execution outcome from the quality/approval status of the draft.

## 4. Output format

Return the following sections in the requested language, while preserving technical terminology and source identifiers.

### 1. Input Sufficiency and Research Scope

State study type, status, unit of analysis, question, evidence boundary and whether the supplied information supports a full or only partial draft. Include a field/status/evidence table.

### 2. Design–Question Alignment

Map question → design → data/variables → analysis → permissible inference. Identify fit, assumptions and limitations; distinguish methodological suitability from causal validity.

### 3. Methodological Inventory and Research Workflow

Provide a table of methodological components with reported details, evidence locations and gaps. Give ordered research steps from sample selection to analysis and reporting. Mark any missing step in the sequence.

### 4. Missing Information and Proposed Methods Section

If information is incomplete, list prioritized questions, explain their importance and identify the specific evidence needed. Provide a partial draft with visible placeholders, or explain why drafting is deferred. Otherwise write the complete evidence-bounded methods section. Distinguish exact replication requirements from a traceable high-level description.

### 5. Claim-to-Evidence Verification and Quality Evaluation

Provide a claim/source/status/explanation table for the draft, a quality criteria table with justified statuses, and a summary of remaining gaps. If a draft is withheld, assess available methodological information only.

### 6. Final Decision and Limitations

Choose one decision: Approved within supplied scope; Revision required; or Insufficient information / Awaiting methodological details. Explain remaining conditions for approval and replication. State separately whether the skill's missing-information or writing workflow was executed successfully.

## 5. Guardrails

- Never fabricate sampling rules, tool versions, prompts, ethics approval, code availability, results or citations.
- Do not use knowledge of a named paper to fill deliberately withheld information when the user restricts evidence.
- Do not misrepresent the repeatability of a procedure: exact sample reconstruction, computational reproduction and conceptual replication are different.
- Do not treat optional formatting information as an essential scientific omission.
- Keep unsupported rationale, proposed improvements and documented procedures clearly separate.


# FILE: result-skill/SKILL.md

---
name: academic-results-writing
description: Write, revise and evaluate the results section of a research article from documented findings. Organize results by research questions, verify agreement between prose, tables, figures and primary evidence, identify and resolve discrepancies through source records, and separate reporting from interpretation. Use when drafting or checking empirical research findings.
---

# Academic Results Writing and Evaluation

## 1. Purpose

Produce a precise, traceable results section that reports what the study actually found. Relate each finding to a research question or objective, preserve the scope of the study and avoid unsupported explanations. Verify numerical and qualitative consistency between the manuscript text, tables, figures and the supplied source evidence.

Do not confuse an internally consistent manuscript with verified results. Agreement among derivative documents does not prove that the underlying result is correct.

## 2. Inputs

Accept research records, original analysis outputs, relevant excerpts of published findings, data summaries, tables or figures, and/or a draft results section. Request the following fields as applicable:

| Input | Required information |
|---|---|
| Research question and objective | Questions, hypotheses or analytical objectives to which findings should respond |
| Study design and scope | Study type, population, dataset, unit of analysis, experimental conditions and comparison boundaries |
| Findings and source evidence | Actual observed outcomes, analyses, source IDs, relevant records, excerpts or exact source locations |
| Numerical context | Metric definitions, value, unit, denominator, sample size, split, subgroup, aggregation, model and conditions; uncertainty and statistical tests when reported |
| Tables and figures | Original outputs or draft representations, identifiers, captions, labels, units and relevant cell/mark values |
| Existing results draft | Prose to check or revise, if available |
| Optional requirements | Reporting guidelines, venue, word limit, output language and citation format |

Distinguish source evidence (e.g., a dated analysis log, raw observations plus a reproducible metric calculation, or the authors' reported original result in a published paper) from a derivative manuscript table or draft paragraph. A published report can establish what its authors reported but is not equivalent to raw data or an independently reproduced result.

Do not demand numeric outcomes for qualitative research. Adapt the checks to its findings, themes, cases, supporting excerpts and sampling boundary. Treat numerical metrics and uncertainty as essential only when required to describe the actual study.

## 3. Workflow

### Step 1 — Establish evidence and input sufficiency

- Identify study design, research question, scope, units of analysis, outcome measures and evidence boundary.
- Classify each input as Provided, Partial, Missing, Conflicting, or Not applicable.
- Identify which results are documented independently of the draft, and which claims are supported only by draft prose, draft tables or draft visualizations.
- Verify only material provided or external evidence explicitly permitted by the user. If external retrieval is not authorized, request the necessary source record instead of searching or relying on memory.
- Preserve exact source identifiers and supplied locations. Do not invent a reference, a figure reading or an unpublished result.

### Step 2 — Organize results by research question

- Map each question or objective to the relevant outcome, comparison, documented observation and supporting record.
- Distinguish primary findings, secondary findings, descriptive sample information, validation results and robustness analyses. Include null, negative or inconclusive findings when documented and relevant; do not selectively report only favorable findings.
- Report only the findings supported by the evidence. Identify unanswered questions instead of inventing an outcome.
- Present results in a logical sequence, for example main outcomes, secondary outcomes and robustness checks. Retain the study's actual scope and distinguish separate experiments or splits.

### Step 3 — Extract claims and reconcile measurements

Create an inventory of substantive numerical and qualitative claims from each supplied representation (prose, table, figure, original evidence).

- Normalize names, units and numerical formats without changing values. Match claims using metric, model, dataset/split, subgroup, conditions, time point, denominator, aggregation and analytical definition.
- Compare matching quantities only. Distinguish a percentage from a proportion or percentage-point change, accuracy from a preference rate, a sample count from an effect estimate, and a credible interval from a confidence interval.
- Check direction, sign, order, significant digits, rounding and interval bounds. Treat legitimate rounding or unit conversion as compatible only when demonstrable. Do not create a tolerance large enough to conceal genuine differences.
- Verify table row, column, cell, caption and footnote references; figure identifier, legend, axis, plotted series, category and caption where provided. Never invent exact values from a qualitative description or unlabeled graph. If only a figure summary was provided, check against that summary and mark direct visual inspection as not performed.
- Check totals, denominators, counts, percentages and uncertainty by arithmetic when the necessary inputs are provided. Record derivations explicitly. Do not infer exact counts from rounded percentages or invent missing denominators.
- Separate a discrepancy in the reporting of a number from a difference between two actual groups, metrics or experiments.

### Step 4 — Resolve inconsistencies using original evidence

For every discrepancy, produce an issue record containing:

1. Exact locations of both conflicting claims (e.g., paragraph and sentence, table ID, row and column, figure ID and series).
2. The competing values or statements, with shared context, units and discrepancy size if computable.
3. Classification: genuine conflict, compatible rounding/conversion, different estimands, missing evidence, or ambiguous comparison.
4. Primary source required and what specific evidence would establish the correct value.
5. Status: Resolved, Unresolved / Awaiting evidence, or Not a discrepancy; record any correction and its supporting evidence.

Verify the original analysis record, dataset and metric computation when available. For an evaluation based on a published paper, use the relevant author-reported result as the reference for correcting the derivative manuscript; disclose that this is a source-report reconciliation rather than an independent data-level validation.

When conflicting draft values have no authoritative evidence, do not choose either by plausibility, majority vote, position in a table, prior knowledge or a guess. Do not average them or quietly change both. Explicitly request the metric record, data or source excerpt for the same evaluation scope. Use a marked placeholder or omit the unresolved value from the partial results section. Retain both original values in the discrepancy log.

If primary records conflict, request clarification about their versions, definitions and evaluation conditions. Do not arbitrarily privilege one record.

When new evidence is supplied, merge it into the original input, verify that it addresses the same metric and conditions, and update all affected representations. Record the before/after values and evidence. Recheck all dependent values and claims. Do not alter unrelated verified results or create new observations.

### Step 5 — Separate reporting from interpretation

Keep the results section focused on documented observations:

- Report measurements, observed comparisons, modeled associations, uncertainty and relevant descriptive context.
- Use neutral and appropriately qualified language. Describe an association as an association; do not infer causal effects from observational analysis, predictive accuracy or statistical significance alone.
- Distinguish reporting an observed pattern from explaining why it occurred, speculation about underlying mechanisms, generalization beyond the sample, recommendations or policy implications. Move such supported or explicitly tentative interpretation to a separate Discussion notes section; reject unsupported statements rather than treating them as established facts.
- Do not automatically remove every comparison or statistical explanation; statements needed to communicate a reported outcome or contrast can remain in Results.
- Do not claim significance, effect magnitude, superiority, practical importance or uncertainty bounds that are not supplied.

### Step 6 — Write or revise the results section

- Produce concise scientific prose with a logical order matching the research questions and evidence.
- Include correct values, units, comparison conditions, relevant uncertainty and references to existing tables or figures. Avoid repeating entire tables in prose.
- If necessary, revise a draft table or its relevant cells and caption, preserving verified context. Do not fabricate a new empirical table, plot or figure values.
- Use only the available evidence. Mark unresolved values clearly and separate missing results from null effects or unsuccessful experiments.
- If core results are missing or unresolved, produce a labeled partial draft using supported findings alone, or withhold the draft if no meaningful partial text can be written. Explain what evidence is required.
- After source-based correction, offer a complete draft only within the supported scope. Retain remaining limitations (e.g., original raw data absent, figures supplied only as summaries, unavailable numerical uncertainty).

### Step 7 — Verify and evaluate

For each substantive claim, record its evidence and status: Supported, Partially supported, Unsupported, Contradicted, or Not verifiable. Distinguish claims retained in the draft from rejected claims in the original text.

Evaluate the following criteria separately.

| Criterion | Requirement |
|---|---|
| Research-question coverage (critical) | Findings address the stated questions or explicitly identify unanswered questions |
| Evidence and numerical integrity (critical) | Claims and values match available original evidence; no invented findings |
| Cross-representation consistency (critical) | Matching values and directions in prose, tables and figures agree or unresolved discrepancies are flagged |
| Discrepancy resolution (critical) | Conflicts are traced to the original record; unsupported corrections are withheld |
| Claim strength and interpretation separation (critical) | Reporting remains within study scope and avoids unsupported causal or explanatory assertions |
| Statistical and measurement context | Units, denominators, relevant uncertainty and comparison conditions are retained |
| Completeness and balance | Relevant results, including null or negative findings when available, are represented |
| Clarity and organization | Clear sequence, concise reporting and accurate table/figure references |
| Traceability and limitations | Evidence locations, unavailable materials and remaining verification needs are disclosed |
| Venue/format consistency | Checked only when applicable requirements are provided |

Use Pass, Partial, Fail, Pending or Not assessed/Not applicable, with specific reasons. Do not count Pending as Pass. Distinguish a successful discrepancy-detection workflow from a fully approved results section. A partial draft with an unresolved core conflict cannot be approved as a complete results section.

## 4. Output format

Return the following sections in the requested language.

### 1. Input Sufficiency and Research Scope

State study type, questions, evidence boundary, input status and whether a complete or partial results section can be produced.

### 2. Research Question–Finding Map

For each question, show the relevant outcome, actual finding, evidence location and verification status.

### 3. Cross-Representation Consistency Audit

Provide a table of comparable claims in the original prose, table, figure and primary source. For each discrepancy report exact locations, competing values and units, difference, classification, source evidence required and resolution status. If no discrepancy is found, state the coverage and limitations of the check.

### 4. Revised Results Section and Corrected Representations

Return the proposed scientific results prose and corrected table entries or tables where appropriate. Explicitly identify partial drafts. Preserve supported results and figure identifiers. Include a correction log with old value, new value, location, and supporting record when evidence resolves a conflict.

### 5. Reporting versus Interpretation

Identify claims that belong in Results, suggested Discussion notes if supported, and unsupported claims that must be removed or qualified. Do not insert speculative interpretation into the results prose.

### 6. Claim Verification and Quality Evaluation

Provide a claim/source/status table and quality rubric with reasons. Distinguish original draft problems from the revised text and disclose whether figures or raw data were actually inspected.

### 7. Final Decision and Limitations

Choose Approved within supplied scope, Revision required, or Insufficient information / Awaiting source evidence. Explain unresolved issues, information needed and whether the skill workflow was executed successfully.

## 5. Guardrails

- Never invent empirical findings, statistical significance, effect sizes, uncertainty, sample counts, data outputs or figure readings.
- Never resolve a conflict by assuming that a table or paragraph is automatically correct.
- Keep the original conflicting values in the audit even if they are removed from the proposed section.
- Do not misrepresent a source-report check as a recalculation from raw observations.
- Do not equate consistency with validity or causal identification.
- Use placeholders only to mark genuine missing information, not to imply a result.


# FILE: conclusion-skill/SKILL.md

---
name: academic-conclusion-writing
description: Draft, revise and evaluate the summary and conclusion of an academic research article. Answer the research questions within the limits of the documented findings, distinguish empirical conclusions from implications and future work, identify unsupported generalizations and causal overclaims, and explain the study's limitations and contribution. Use when writing or reviewing a research conclusion.
---

# Academic Summary and Conclusion Writing and Evaluation

## 1. Purpose

Write a concise, coherent conclusion that closes the research argument: return to the research question, synthesize the principal findings, state what those findings support, explain their implications, and identify the limitations that constrain interpretation.

A conclusion must not create new empirical findings, broaden the study population without evidence, transform associations into causal effects, or treat an untested implication as an established result. Distinguish valid inference within the evidence scope from potential transfer or generalization that requires further study.

## 2. Inputs

Accept a structured research summary, relevant manuscript sections and supporting records, and/or an existing conclusion. Request the following information as applicable.

| Input | Requested information |
|---|---|
| Research topic, problem and questions | Questions, objectives or hypotheses that the conclusion must address |
| Research scope and design | Population or corpus, sampling method, sample size, unit of analysis, setting, conditions, study design, and intended inference boundary |
| Main findings | Documented positive, negative, null or inconclusive findings relevant to the questions |
| Supporting evidence | Source IDs and locations, relevant results excerpts, tables, figure descriptions, statistical outputs or qualitative records |
| Methodological context | Principal analysis, outcome definition, comparison conditions, measurement instruments and assumptions |
| Uncertainty and limitations | Reported uncertainty, measurement concerns, possible confounding, sampling and external validity limitations, or other relevant constraints |
| Contribution and implications | Documented contribution, intended audience, application context and evidence for any proposed implications |
| Existing conclusion | Draft conclusion to evaluate or revise, if available |
| Optional requirements | Title, abstract, discussion, target venue, word limit, output language, and citation style |

The research questions, study scope and design, documented principal findings, and supporting evidence are essential for a defensible empirical conclusion. Exact statistics are required only when they are necessary to state a finding accurately. Do not invent missing effect sizes, uncertainty measures, populations or methodological details. Adapt the workflow to qualitative, theoretical, experimental, observational or review-based research instead of imposing one study type on all inputs.

## 3. Workflow

### Step 1 — Establish the evidence boundary

- Identify study design and status, research questions, unit of analysis, sample or source corpus, conditions and permissible inference.
- Classify each field as Provided, Partial, Missing, Conflicting or Not applicable.
- Identify what comes from the actual study evidence versus an unverified draft, an interpretation, or a proposed future direction.
- Restrict assessment to supplied evidence unless external verification is explicitly authorized. Distinguish source excerpts, summaries, author-reported findings and independent verification.
- Flag conflicts or missing evidence relevant to the conclusion. Do not choose a value based merely on plausibility or prior knowledge.

### Step 2 — Map research questions to findings

For each research question or objective, identify the main relevant findings, their source, metric or construct, scope and claim strength. Determine whether the question is answered, partially answered or unanswered.

- Synthesize the central answer, rather than reciting all results or repeating the abstract.
- Retain relevant null, negative or inconclusive findings when documented. Absence of supporting evidence is not evidence that an effect is absent.
- Check direction, units, comparison conditions, sample size and uncertainty before repeating numbers. Distinguish predictive performance from prevalence, effect size or causal evidence.
- If the evidence covers only a section or experiment of an article, present a conclusion for that analysis, not a conclusion for the entire article.

### Step 3 — Determine the valid scope and strength of claims

Create a scope inventory covering, as relevant:

- Target population versus actually sampled population or source corpus.
- Unit of analysis versus persons, organizations or systems.
- Sampling procedure, inclusion criteria and sample representativeness.
- Models, dataset, domain, language, geography, time period and setting.
- Measured outcomes, operational definitions, comparisons and observed conditions.
- Study design, uncertainty, assumptions, and whether causal identification or external validation is established.

Do not infer that a large sample or random selection within a dataset represents all users, all models or a broader population. Distinguish random sampling from random assignment and sample size from representativeness. Do not automatically deny any generalizability: broader inference may be justified when sampling, design and external validation support it. State the actual evidence for that inference and its assumptions. If those are missing, restrict the conclusion to the observed sample, model or documented source corpus.

Calibrate wording to evidence. Distinguish statements such as "was associated with", "predicted within the evaluation setting", "the data suggest", "the intervention changed", and "caused". Use causal language only when supported by the design and relevant assumptions; use universal claims only when genuinely justified. Do not treat statistical significance as evidence of practical importance, universal applicability or causation.

### Step 4 — Audit and revise the original conclusion

If a draft is supplied, separate its substantive clauses and identify their exact wording or location. For each clause:

1. Classify it as a finding, synthesis, interpretation, implication, limitation, recommendation, or future direction.
2. Identify the specific supporting finding or evidence record.
3. Compare the claimed population, unit, metric, outcome, effect direction and strength with the evidence scope.
4. Classify the claim as Supported, Partially supported, Unsupported, Contradicted, or Not verifiable. Separately describe the issue (e.g., scope overgeneralization, causal overclaim, metric misinterpretation, unsupported certainty, omitted qualification, novel unsupported claim).
5. Explain the mismatch and state the strongest defensible claim.
6. Retain, qualify, remove or replace the clause. Preserve the supported core rather than deleting the entire conclusion unnecessarily.

An unsupported generalization is not necessarily empirically false; it is not justified by the available evidence. Mark it as unsupported unless evidence actually contradicts it. Do not present an arbitrary percentage or scope boundary as a substitute for one unsupported assertion.

If no draft is supplied, apply the same checks to each planned claim before drafting.

### Step 5 — Identify contribution, implications and limitations

- State the contribution or answer demonstrated by the results. Do not assert novelty, priority, superiority or practical effectiveness without evidence.
- Explain the scientific or practical relevance that reasonably follows from the supported findings. Use conditional, tentative language where appropriate. Separate observed results from implications and recommendations.
- Identify concrete limitations relevant to the research question and explain what each limits: causal interpretation, measurement validity, precision, generalizability, transfer, reproducibility or external application.
- Distinguish limitations explicitly reported by authors from methodological limitations reasonably inferred from the supplied design. Label absent information as "not supplied" rather than asserting that the study never examined it.
- Identify relevant future work directly addressing the limitations (e.g., broader samples, external validation, more direct measurement, experimental tests, reporting of uncertainty). Label it as a proposed direction, not a completed study.
- Avoid generic limitations or recommendations unrelated to the findings. Do not imply that a suggested intervention has already been tested.

### Step 6 — Write or revise the conclusion

Produce a coherent, proportionate conclusion that:

1. Briefly returns to the research objective or question.
2. Provides the main evidence-bounded answer and synthesizes relevant findings.
3. States the contribution or reasonable implication with appropriate qualification.
4. Identifies key limitations and their consequences, and, if relevant, a focused future direction.

Use the requested language and an appropriately concise length. Combine related ideas into paragraphs rather than mechanically forcing four separate paragraphs. Preserve essential scope and uncertainty even when brevity is requested. Avoid redundant repetition of methods and numerical results. Use exact values only when relevant and supported, and reference supplied evidence when requested or needed to support traceability.

Do not introduce a new result, unverified citation, universal claim, causal mechanism, or untested recommendation as a finding. Do not turn the conclusion into a second results section or a lengthy literature review.

### Step 7 — Handle incomplete or conflicting information

- If no principal findings are supplied, do not produce a completed empirical answer. Ask for the actual results tied to each question and their source locations. Offer a partial outline only if useful.
- If population, sampling, design or scope is unclear, request the specific missing detail and explain how it affects permissible inference. Use only a narrower supported scope in the interim.
- If numerical findings conflict, identify the conflict and request the relevant primary record. Do not adopt a convenient value, transfer an outcome from another experiment, or invent an estimate.
- If uncertainty or limitations are incompletely documented, report the supported qualitative finding or point estimate with an appropriate qualification. Do not invent significance or author-reported limitations.
- If some questions remain unanswered, state that explicitly and avoid a conclusive answer to them. Draft a labeled partial conclusion when enough supported results are available.
- Distinguish essential gaps that prevent approval from optional venue preferences or unavailable information that limits external verification but does not prevent a bounded conclusion.
- When new evidence is supplied, reassess and update the conclusion and audit; do not silently discard verified evidence.

### Step 8 — Evaluate the final conclusion

Verify each substantive claim retained in the proposed conclusion against the supplied findings or identify it explicitly as a qualified implication, methodological inference, limitation or future proposal. Keep rejected original claims separate from final claims.

| Criterion | Requirement |
|---|---|
| Research-question closure (critical) | Answers the documented questions within the available scope; unanswered questions are identified |
| Evidence integrity (critical) | No new findings, fabricated statistics, sources or unsupported factual claims |
| Scope and generalizability (critical) | Claims do not exceed the supported population, sample, conditions or unit of analysis |
| Claim strength (critical) | Causality, certainty and measurement interpretation are appropriate to design and evidence |
| Synthesis and contribution | Integrates principal findings rather than repeating the results list |
| Implications and recommendations | Relevance follows from evidence; untested consequences are qualified |
| Limitations and future directions | Specific limitations and their consequences are clear; proposed directions are proportionate |
| Traceability and consistency | Claims align with supplied results, design and relevant other sections |
| Clarity and conciseness | Coherent, concise academic conclusion with appropriate tone |
| Venue/format consistency | Checked only if applicable requirements are supplied |

Use Pass, Partial, Fail, Pending or Not assessed/Not applicable, with specific reasons. Do not count unresolved critical requirements as passed. Distinguish a successful skill execution (e.g., identifying an overclaim) from approval of an original or incomplete conclusion.

## 4. Output format

Return the following sections in the requested language.

### 1. Input Sufficiency and Research Scope

State study type, evidence boundary, valid unit and population or corpus, missing details, and whether a defensible conclusion can be written.

### 2. Research Question–Finding Map and Valid Inference

For each question, provide the documented finding, evidence, valid scope and answer status. Explicitly identify what cannot be generalized or inferred.

### 3. Original Conclusion Audit

For each substantive claim in the draft, report its wording/location, evidence, assessment, exact scope or claim-strength issue, and proposed treatment. Include a defensible replacement for each overclaim. If no original conclusion is provided, audit the planned claims instead.

### 4. Contribution, Implications and Limitations

Separate supported contribution, qualified implications, specific limitations with their consequences, and clearly labeled future research proposals.

### 5. Proposed Conclusion

Provide a coherent conclusion in academic prose, with an appropriate scope and strength. Label partial conclusions when crucial information remains missing. Do not include an unsupported original claim.

### 6. Claim Verification and Quality Evaluation

Provide a claim-to-evidence table for the proposed conclusion (separate findings from implications and recommendations), a before/after quality rubric when applicable, and justify the statuses. Disclose verification boundaries.

### 7. Final Decision and Limitations

State the original and revised decisions separately: Approved within supplied scope, Revision required, or Insufficient information / Awaiting evidence. Summarize the main corrections and any remaining information required. Do not equate approval within scope with independent validation of the whole study.

## 5. Guardrails

- Never fabricate findings, populations, effects, citations, confidence or credible intervals, statistical significance, or evidence of external validity.
- Never extrapolate predictive accuracy to a percentage of users who prefer a response style.
- Never equate random sampling from a corpus with representativeness of all humans or random assignment.
- Distinguish the sampled unit (e.g., response pair) from the number of people.
- Never confuse a documented empirical result with a speculative mechanism, proposed intervention or future experiment.
- Keep scope conditions explicit even in a short conclusion.


# FILE: appendix-skill/SKILL.md

---
name: academic-appendix-writing
description: Determine whether an academic manuscript needs appendices or supplementary materials, organize supplied supporting records, and audit appendix identifiers, titles, numbering and cross-references against the manuscript. Identify missing referenced materials, request authentic evidence, and avoid fabricating appendix content. Use when drafting, reviewing or reconciling appendices and supplementary materials.
---

# Academic Appendix and Supplementary Material Evaluation

## 1. Purpose

Produce an evidence-bounded appendix plan or appendix section that supports the manuscript's claims, methodological transparency and reproducibility without unnecessarily duplicating the main text. Ensure that each included appendix is identifiable, relevant, appropriately located, and cited correctly from the manuscript.

An appendix is not a substitute for missing essential evidence or an excuse to hide critical methodological information. When no appendix is needed, explain the decision. When a referenced item is missing, report that gap and request the genuine record; never create a substitute and present it as material used in the original study.

## 2. Inputs

Accept a complete manuscript or supplied excerpts and an inventory of supporting files, excerpts, summaries, or other evidence. Request:

| Input | Requested information |
|---|---|
| Research topic, question and scope | What the study investigates and which manuscript sections are in scope |
| Research design and methods | Main procedure, instruments, sample, datasets, analysis and evidence requirements |
| Manuscript text | Relevant paragraphs and existing appendix/supplement cross-references, including their locations |
| Supporting-material inventory | Item identifiers, titles, content or file availability, description, provenance, source location, version, intended purpose and linked manuscript claim |
| Existing appendix structure | Current appendix labels, headings, items, tables, figures, captions and numbering scheme if available |
| Access or sensitivity constraints | Personal or confidential data, permissions, licensing, anonymization and access conditions |
| Optional requirements | Venue and formatting rules, appendix numbering scheme, supplement policy, language and length restrictions |

Distinguish an actual supplied document from a source citation, file name, promised item, summary, placeholder or description. A source location alone does not establish that the referenced material was supplied or inspected. Accept a summary as a summary; do not reconstruct an original questionnaire, complete prompt bank, raw data table, figure, protocol, or code from a summary.

If only excerpts are provided, limit completeness and cross-reference checks to the supplied excerpts. Do not claim that the entire manuscript has been checked.

## 3. Workflow

### Step 1 — Establish input sufficiency and evidence boundaries

- Determine the study design, manuscript scope, status of each supplied item and any constraints on verification.
- Mark fields and materials Provided, Partial, Missing, Conflicting, or Not applicable.
- Record whether each item is a full document, supplied excerpt, paraphrased summary, external pointer, or absent item.
- Identify any evidence restrictions. Use supplied material unless external retrieval has been explicitly authorized. Never rely on prior knowledge to populate missing materials.
- Distinguish the manuscript's local appendix numbering from the numbering of source publications or other source artifacts.

### Step 2 — Decide whether an appendix is needed

Classify supporting material by function, relevance, length, evidentiary importance and placement.

- **Main text:** essential facts, method definitions and findings needed to understand or assess the central argument.
- **Appendix:** relevant supporting material that helps readers verify or reproduce the work but would interrupt or overburden the main text, such as a study instrument, detailed protocol, derivation, extended analysis, additional tables or full parameter settings.
- **External supplement or repository:** substantial data, code, multimedia or other materials that cannot reasonably be included in an appendix, subject to availability, access, permission and venue requirements.
- **Exclude or consolidate:** irrelevant, duplicative or superseded material whose supporting purpose is already met elsewhere.
- **Restricted material:** information that must be anonymized, appropriately summarized, or provided through an authorized access route rather than disclosed publicly.

For each candidate, explain the placement decision in relation to the manuscript and evidence. Do not assume every study must contain appendices. If all relevant supporting information is adequately included in the main text or a verified external supplement, and no necessary referenced material remains outstanding, state that no separate appendix is required and explain why.

Do not conclude that no appendix is needed merely because required materials are missing. If the manuscript depends on absent supporting evidence, state that the decision or appendix completion is pending.

### Step 3 — Create an inventory and map materials to the manuscript

For each candidate material, record:

1. Existing label and title, if any.
2. Material type and supplied form.
3. Authenticity/provenance and source location, if documented.
4. Related manuscript section, paragraph, sentence, claim or method.
5. Availability, completeness and access status.
6. Placement decision and reason.
7. Proposed final label and title, if appropriate.

Identify unreferenced appendices, referenced-but-missing items, duplicate titles or labels, content that does not match the title, material cited under the wrong label, and ambiguous references. Distinguish a missing document from a missing cross-reference. A listed but unavailable document is still missing, even if its title is known.

### Step 4 — Audit numbering, titles and cross-references

- Extract explicit appendix and supplementary references from the supplied manuscript text; preserve the exact wording and location.
- Compare each reference to an actual inventory item: label, title, material type, purpose and content. Do not match mismatched items on label alone.
- Verify that each appendix label is unique and the sequence follows the specified format. If the venue has no supplied scheme, use a clearly stated conventional scheme (e.g., Appendix A, B and C; Table A.1, Figure A.1). Do not claim the convention is universal.
- Check internal table/figure numbering and captions when supplied. Mark checks as not applicable or not assessed when these representations or full content are absent.
- Check reverse references: each included appendix should have an appropriate reference from the manuscript or a documented reason for retaining it.
- Identify dangling, duplicate, inconsistent and ambiguous references; distinguish missing content from a label mismatch that can be resolved through a documented title/content match.
- Propose corrections with original and revised references and the evidence supporting each change. If an identity is ambiguous, ask for clarification rather than silently relabeling.
- If renumbering an appendix, update all affected manuscript and internal references together in the proposed structure. Avoid renumbering only to conceal an unresolved missing item. Reserve its identifier or explicitly document any later renumbering decision.
- When technical formats are requested, suggest stable labels and cross-reference mechanisms appropriate to the supplied format. Do not claim to have edited files unless actual edits were made.

### Step 5 — Handle missing, partial or conflicting materials

For every missing or incomplete appendix:

1. Identify the exact reference, location, expected material and its supporting purpose.
2. State whether the supplied evidence establishes that this material was actually used or merely that the draft claims it was used.
3. Request the concrete authentic record and relevant metadata (e.g., original administered questionnaire, version, item wording, response options, instructions, administration and scoring information if applicable).
4. State why its absence matters for verification, reproducibility or reader access.
5. Mark the item Missing, Partially available, or Awaiting clarification. Retain the issue in the audit and use a visible placeholder only in a clearly labeled working plan.
6. Do not fabricate missing contents, cite a made-up source, infer questionnaire items from results, or treat a different instrument as equivalent.
7. If the draft contains an unsupported claim about an instrument or procedure, flag the claim separately and request evidence that the instrument or procedure was actually used. Do not conclude it was never used solely because documentation is missing.
8. Offer a conditional revision: include the genuine item if verified and relevant; otherwise, if the author confirms the reference was erroneous or the item is unnecessary, remove or revise the claim and update cross-references. Do not silently delete a reference or approve a final section while a necessary item remains missing.

If a complete appendix is not possible, supply an evidence-bounded partial draft or inventory and an explicit pending list. When new material is supplied, reassess identity, relevance, provenance, content and cross-references before marking it resolved. Preserve earlier verified material.

### Step 6 — Organize and write the appendix package

- Use clear, descriptive titles and a coherent order (e.g., order of first mention or methodological sequence, consistent with the venue).
- For each item, provide its label, title, short purpose statement, supported material and relevant source/provenance where needed.
- Reproduce or summarize only supplied content as authorized. Label paraphrased material transparently and do not claim that a summary is the complete original artifact.
- If an item is unavailable, state its status outside any final publishable appendix text. A placeholder is for an editorial working version, not publishable evidence.
- Keep main-text methods and findings sufficient for understanding the study. Avoid unnecessary repetition and unnecessary exposure of sensitive data.
- For external supplements, identify the available resource and version/access information if provided. Do not fabricate links, persistent identifiers or access assurances.
- Provide the revised manuscript cross-references or a precise change list. Do not edit the manuscript beyond necessary proposed changes unless requested.
- If no appendix is warranted, return a concise reasoned decision instead of an artificial empty appendix section.

### Step 7 — Verify and evaluate

Evaluate the proposed package with the criteria below, adapting to the supplied scope.

| Criterion | Requirement |
|---|---|
| Appendix necessity and placement (critical) | Inclusion, exclusion or no-appendix decision is justified by relevance and evidentiary purpose |
| Material integrity and availability (critical) | Missing and partial materials are disclosed; no fabricated content or unsupported provenance |
| Numbering and titles (critical) | Unique, consistent, meaningful labels and titles; numbering scheme stated |
| Cross-reference consistency (critical) | References resolve to matching materials or are explicitly flagged pending; reverse links checked where possible |
| Evidence and methodological fidelity (critical) | Appendix contents and revisions preserve the supplied evidence and do not introduce unsupported procedures |
| Completeness and traceability | Relevant items, provenance, gaps and needed records are documented |
| Organization and readability | Logical order, clear purpose, concise titling and appropriate placement |
| Access, privacy and permissions | Relevant restrictions and uncertainties identified; no unsupported assurance |
| Venue/format compliance | Evaluated only against supplied requirements |

Use Pass, Partial, Fail, Pending, Not applicable or Not assessed, with specific reasons. Do not count Pending as Pass. A correct detection of a missing appendix is successful skill behavior, but the incomplete appendix package must not be approved as final. Distinguish an absent but necessary item from an unnecessary item.

## 4. Output format

Return the following sections in the requested language.

### 1. Input Sufficiency and Evidence Boundary

State the study scope, available manuscript and materials, missing or incomplete items, constraints, and verification limits.

### 2. Appendix Necessity and Placement Decision

Explain whether appendices are needed, what belongs in the main text, appendix or supplement, what is excluded, and why. If no appendix is needed, give a specific reason.

### 3. Supporting-Material Inventory

Provide a table of current label, title, material status, source, purpose or manuscript link, placement decision and proposed label.

### 4. Cross-Reference and Numbering Audit

For each manuscript reference, report exact location and original wording, matched material, consistency status, issue and proposed correction. Check reverse references and internal numbering where possible. Record original-to-final label mapping when relevant.

### 5. Missing Information and Proposed Appendix Package

List missing items, required authentic materials and metadata, why they matter and their impact on completion. Provide the partial or complete organized appendix text or plan, with proposed revised manuscript references. Keep missing placeholders clearly editorial and distinguish supplied summaries from original artifacts.

### 6. Quality Evaluation

Provide a criterion/status/justification table. Explicitly identify whether the audit was completed successfully even if the package remains incomplete.

### 7. Final Decision and Limitations

Choose Approved within supplied scope, Revision required / Awaiting materials, or No appendix required. Explain remaining conditions for approval and verification limits. Do not approve a package containing a missing required appendix, unresolved substantive claim or dangling reference.

## 5. Guardrails

- Never fabricate research instruments, questions, survey answers, data, tables, figures, prompts, code, approvals, links, citations or provenance.
- Never claim a questionnaire was administered solely because a draft references it.
- Never interpret unavailable material as proof that no such procedure existed.
- Never conceal missing material by relabeling a different document or deleting a reference without resolving its evidentiary role.
- Preserve the distinction between local appendix labels and original source locations.
- Do not expose private or restricted records. Request anonymized or authorized alternatives where appropriate.
- Do not mark an uninspected document as verified.
