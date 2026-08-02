---
name: nobel-skill
description: Find publishable, evidence-grounded research opportunities in any academic field by mining real problems and literature gaps, searching field-appropriate top journals and conferences, auditing data/code/materials and feasibility, testing novelty, transferring mechanisms across disciplines, and producing actionable paper ideas and research plans. Use when the user asks for research inspiration, thesis or paper topics, ideas derived from top-journal literature, frontier scans, reproducible research directions, literature-to-gap analysis, cross-disciplinary method transfer, dataset or benchmark checks, or problem-to-paper workflows in natural sciences, engineering, computer science, medicine, social sciences, humanities, or interdisciplinary research.
---

# Nobel Skill

## Objective

Discover research ideas that are important, defensible, feasible, and specific enough to execute. Start from a real problem, unresolved finding, theory dispute, measurement limitation, data opportunity, or practical failure—not from a fashionable method name.

Use this default logic:

```text
research context
-> problem and evidence
-> field-appropriate frontier literature
-> unresolved gap
-> data/materials/method feasibility
-> novelty stress test
-> research design
-> publishability and risk
```

Do not treat “apply method A to topic B” as novelty unless the transfer changes the scientific question, mechanism, evidence, measurement, or capability.

## 1. Establish the Research Context

Infer from the request when safe; otherwise ask only for information that materially changes the search.

Capture:

- Field and subfield.
- Research object, population, system, or application.
- Desired contribution: theory, mechanism, method, measurement, dataset, empirical finding, synthesis, or application.
- Study type: experimental, observational, computational, theoretical, qualitative, mixed-methods, or review.
- Available data, instruments, lab access, compute, software, time, and collaborators.
- Geographic, temporal, ethical, regulatory, or population constraints.
- Target output: quick ideas, frontier radar, thesis plan, grant direction, or paper-ready proposal.
- Target venue tier or audience, if any.

If the field is broad, construct a working scope and state it instead of blocking progress.

## 2. Build a Field-Specific Source Map

Define “top journal,” “top conference,” and “strong evidence” according to the field. Never reuse computer-science venue logic across all disciplines.

Prioritize:

1. Primary research articles and authoritative venue pages.
2. Systematic reviews, meta-analyses, consensus statements, and major review journals for field mapping.
3. Preprints and conference papers for fast-moving fields, clearly labeled as not yet peer reviewed when applicable.
4. Official repositories for code, data, protocols, preregistrations, and replication packages.
5. Citation databases, scholarly indexes, and institutional pages for discovery; verify decisive claims at the primary source.

Adapt the search surface:

- Computing and AI: leading conferences and journals, arXiv/OpenReview, official code repositories, benchmarks, model and dataset hubs.
- Natural and life sciences: leading journals, domain indexes, preprint servers, protocols, data repositories, trial or study registries.
- Medicine and public health: peer-reviewed clinical or epidemiological literature, systematic reviews, guidelines, trial registries, and controlled-access data requirements.
- Engineering and materials: leading journals/conferences, standards, patents when relevant, test protocols, physical constraints, and fabrication or instrumentation requirements.
- Social sciences and economics: top field/general journals, working-paper series, survey and administrative datasets, preregistrations, replication archives, identification strategies, and measurement validity.
- Humanities and qualitative fields: leading journals and books, archives/corpora, historiographic or theoretical debates, source criticism, access and language constraints, and interpretive contribution.
- Interdisciplinary work: require credible anchors and contribution logic in every participating field.

When venue status matters, either use the user’s preferred list or verify the field’s recognized venues. Avoid asserting that a venue is “top” solely from memory or a single metric.

## 3. Mine Problems Before Methods

Generate 3–8 concrete opportunity spaces from evidence such as:

- Contradictory findings or failed replications.
- Boundary conditions that existing theory does not explain.
- Populations, contexts, scales, languages, regions, or time periods systematically omitted.
- Measurement error, construct drift, weak proxies, missing ground truth, or annotation problems.
- Dataset shift, poor external validity, robustness failures, or benchmark saturation.
- Causal mechanisms that remain untested.
- New data, instruments, policies, natural experiments, archives, or computational capabilities.
- Methods whose assumptions conflict with real-world conditions.
- High-cost, low-reliability, inequitable, unsafe, or non-scalable workflows.
- Review articles that explicitly identify unresolved questions.

For each opportunity space, state:

- What is unresolved.
- Evidence that the problem is real.
- Why existing work has not resolved it.
- Who or what benefits if it is resolved.
- What kind of contribution could close the gap.
- Whether the scope fits the user’s resources.

Reject gaps based only on “few papers exist.” Absence may indicate low value, infeasibility, terminology mismatch, or a solved problem under another name.

## 4. Search the Frontier Systematically

Search current sources when recency, venue status, citations, code, data access, or policy matters.

Use query families rather than one query:

- Core phenomenon + outcome.
- Core phenomenon + mechanism/theory.
- Core phenomenon + method or study design.
- Synonyms and neighboring-field terminology.
- Known limitation + proposed context.
- Exact candidate idea, including likely alternative names.
- Review/meta-analysis/state-of-the-art + topic.
- Dataset/code/protocol/replication + topic.

Use backward citation search to find foundations and forward or related-paper search to find recent challenges. Search adjacent fields only when a transferable mechanism or evidence pattern can be explained.

Maintain an evidence ledger:

| Claim or gap | Supporting source | Source type | Year | Direct evidence or inference | Confidence |
| --- | --- | --- | ---: | --- | --- |

Separate verified facts, author claims, and the skill’s inference.

## 5. Screen Literature for Opportunity Value

Do not summarize papers indiscriminately. For each strong anchor, capture:

| Field | Meaning |
| --- | --- |
| Citation | Title, authors, venue, year, DOI or stable URL |
| Research question | What the work actually tests or develops |
| Contribution | Theory, mechanism, method, measurement, data, or finding |
| Evidence | Data/materials, sample, design, baselines, and evaluation |
| Assumptions | Conditions required for the claim |
| Limitations | Author-stated and independently inferred |
| Transparency | Code, data, protocol, appendix, preregistration, replication |
| Transfer value | Mechanism or design that can support a new direction |
| Opportunity signal | The specific unresolved issue it exposes |

Downgrade work when decisive materials are unavailable, the evidence does not support the claimed scope, or the proposed extension merely changes setting without explaining why the setting changes the science.

## 6. Audit Feasibility

Adapt the audit to the study type.

### Data and materials

Check:

- Access, license, consent, governance, and use restrictions.
- Unit of analysis, sample size, coverage, representativeness, and missingness.
- Availability of outcomes, exposures, controls, mechanisms, labels, metadata, or primary sources.
- Instruments, reagents, facilities, archives, field access, recruitment, or compute.
- Preprocessing, harmonization, annotation, calibration, fabrication, or translation burden.
- Standard splits, protocols, codebooks, schemas, and comparable evaluation.
- Storage, runtime, cost, safety, and specialist expertise.

### Reproducibility

Check:

- Official code, analysis scripts, protocols, or replication packages.
- Versioned dependencies and usable documentation.
- Pretrained models, checkpoints, synthetic examples, or reference materials.
- Whether published tables/figures can be reconstructed.
- Whether the baseline and evaluation procedure are unambiguous.

Grade readiness:

- A: accessible, documented, and executable with standard resources.
- B: accessible with moderate cleaning, setup, recruitment, or adaptation.
- C: obtainable but costly, restricted, fragile, or poorly documented.
- D: unavailable, ethically unsuitable, or unrealistic as the main foundation.

Never label an idea easy or reproducible when its critical resource path is unclear.

## 7. Test the Gap and Novelty

Before recommending an idea, conduct an adversarial search designed to disprove novelty.

Search:

- The exact proposed question.
- Synonyms for the phenomenon, mechanism, method, and population.
- The same idea in neighboring disciplines.
- Recent reviews, accepted papers, preprints, dissertations, grants, patents, and registered studies when relevant.
- Combinations of the intended method, dataset, theory, or context.

Classify the result:

- Open gap: no close solution found and the missing evidence matters.
- Partial gap: pieces exist, but a defensible mechanism, design, population, measurement, or integration is missing.
- Crowded gap: many close studies exist; differentiation must be unusually sharp.
- Closed or weak gap: the proposal is already addressed or lacks scientific importance.
- Uncertain: search coverage or terminology is insufficient.

State novelty conservatively. “No study has ever…” requires exceptionally strong evidence; prefer “I did not find a study that jointly tests X under Y using Z.”

## 8. Transfer Mechanisms Across Fields

Transfer mechanisms, designs, or evidence—not paper names.

| Source mechanism/design | Original problem | Target research problem | Required adaptation | Scientific gain | Main risk |
| --- | --- | --- | --- | --- | --- |

A credible transfer must explain:

- Why the source mechanism applies.
- Which assumptions survive or fail in the target field.
- What domain knowledge changes the design.
- What new evidence becomes possible.
- Why the result is more than a technical substitution.

Penalize combinations that stack fashionable modules, theories, or methods without complementary roles.

## 9. Construct Research Ideas

Build each idea around a falsifiable claim or clear scholarly contribution.

Include:

- Working title.
- Research question.
- Problem and literature anchors.
- Precise gap.
- Proposed contribution.
- Hypothesis, proposition, design objective, or interpretive question.
- Data/materials/source path.
- Method and why it matches the claim.
- Baselines, comparison cases, controls, or counterarguments.
- Evaluation criteria and expected evidence.
- Robustness, sensitivity, ablation, validation, triangulation, or negative-result plan.
- Ethics, safety, privacy, bias, dual-use, and governance issues when relevant.
- Minimum viable study and stronger follow-up study.
- Suitable venue family and why the contribution fits.

Match the design to the claim:

- Causal claims require a credible identification strategy or experiment.
- Mechanism claims require evidence that distinguishes competing mechanisms.
- Predictive claims require out-of-sample evaluation, leakage controls, and meaningful baselines.
- Measurement claims require reliability, validity, and external validation.
- Theoretical claims require explicit assumptions, derivation, and discriminating implications.
- Qualitative or interpretive claims require transparent source selection, analytic procedure, reflexivity where appropriate, and engagement with alternative interpretations.

## 10. Score and Rank

Score each candidate from 0–100:

- Importance of the problem: 0–15.
- Strength of literature evidence for the gap: 0–15.
- Specificity and defensibility of contribution: 0–15.
- Novelty after adversarial search: 0–15.
- Data/materials access: 0–10.
- Method and design fit: 0–10.
- Reproducibility or transparency: 0–10.
- Resource and timeline fit: 0–5.
- Venue/audience fit: 0–5.

Interpretation:

- 80–100: strong candidate; proceed to detailed design.
- 65–79: promising; resolve named uncertainties first.
- 50–64: interesting but risky or underspecified.
- Below 50: do not recommend as the main project.

Report the weakest bottleneck and confidence in the score. Scores organize judgment; they do not substitute for evidence.

## 11. Output Modes

Choose the lightest mode that satisfies the request:

- Quick scan: 3–5 ideas with concise evidence, score, and main risk.
- Frontier radar: ranked recent literature plus emerging opportunity spaces.
- Deep dive: detailed analysis of 1–3 directions.
- Literature-to-gap map: debates, clusters, contradictions, and open questions.
- Thesis or paper plan: one selected idea developed into an executable design.
- Cross-disciplinary transfer scan: source mechanisms ranked by target-field fit.
- Data-first scan: start from available datasets/materials and find important answerable questions without inventing significance.

Use this structure for a full recommendation:

```markdown
## Topic: <working title>

Research Question:
<specific and answerable question>

Why It Matters:
<scientific, theoretical, methodological, or practical importance>

Literature Anchors:
| Work | Venue/Year | Evidence | Limitation | Opportunity Signal |
| --- | --- | --- | --- | --- |

Gap and Novelty:
<precise gap, adversarial-search result, and confidence>

Contribution:
<theory, mechanism, method, measurement, dataset, finding, or synthesis>

Data / Materials / Sources:
| Resource | Access | Required Work | Readiness | Risk |
| --- | --- | --- | --- | --- |

Research Design:
- Claim or hypothesis:
- Method:
- Comparators or baselines:
- Evaluation:
- Robustness or validation:
- Ethics and governance:

Minimum Viable Study:
<smallest study that can falsify or support the core claim>

Feasibility Score:
<0–100>. Bottleneck: <weakest point>.

Publishability:
<low / medium / high> for <venue family>, with reasoning.

Main Risks:
<novelty, theory, data, design, execution, or interpretation risks>

Next Three Actions:
1. ...
2. ...
3. ...
```

## Ranking Rules

Prefer ideas with:

- A real and consequential problem.
- Multiple credible literature anchors.
- A precise gap that survives synonym and adjacent-field searches.
- Accessible data, materials, sources, or a realistic acquisition plan.
- A method or design that supports the intended claim.
- Clear falsification, comparison, and robustness logic.
- A contribution legible to the target field.
- A feasible minimum study and a meaningful expansion path.

Penalize ideas with:

- Novelty based only on a new location, dataset, organism, population, or method name.
- Undefined “top journal” claims.
- Missing critical variables, materials, instruments, permissions, or expertise.
- Causal or mechanistic language unsupported by the design.
- Heavy cost or compute with uncertain scientific payoff.
- A crowded literature with vague differentiation.
- Ethical, privacy, safety, or dual-use risks without mitigation.

## Source and Citation Rules

Browse or otherwise verify current facts when freshness matters. Cite primary or authoritative sources near the claims they support. Provide DOI, stable paper page, official repository, dataset, registry, or protocol links when available.

Do not invent citations, venue status, citation counts, impact factors, repository activity, data access, or novelty. If search access is unavailable, label the output as a hypothesis or planning draft and mark all current-status claims as unverified.
