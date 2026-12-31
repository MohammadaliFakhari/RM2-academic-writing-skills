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
