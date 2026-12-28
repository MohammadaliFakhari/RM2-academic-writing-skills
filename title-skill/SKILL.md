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

