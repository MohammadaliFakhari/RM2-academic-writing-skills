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
