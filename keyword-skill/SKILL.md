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
