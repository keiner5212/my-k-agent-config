---
name: literature-review
description: >-
  Plan, search, screen, extract, and synthesize scholarly or technical literature, with
  PRISMA counts, risk of bias appraisal, and verified citations. Use for surveying a field,
  writing a literature review, mapping evidence, or identifying research gaps.
source: >-
  Refreshed with the systematic-review method from K-Dense-AI/scientific-agent-skills
  literature-review (MIT) and the Cochrane handbook. Changes: house structure, portable
  method without the upstream tooling.
---

# Literature Review

## When to use

- Survey prior work for a defined question or technical topic.
- Produce a reproducible review, evidence map, or state-of-the-art summary.
- Identify consensus, disagreement, evidence quality, and open gaps.
- Prepare the literature section of a paper, thesis, or technical decision.

## Hard rules

- Define scope, eligibility criteria, and search method before screening.
- Record databases, queries, date range, and screening decisions.
- Prefer primary studies for findings; use reviews to locate and contextualize work.
- Judge evidence by design and relevance, not citation count or venue alone.
- Cite original work for its findings and quote neither abstract nor secondary summary as proof.
- Separate documented gaps from ideas for future work.
- A review that cannot reproduce its own search is not systematic.

## Workflow

1. Write the question, scope, population or system, outcomes, and time range.
2. Define inclusion and exclusion criteria and the required evidence types.
3. Search multiple relevant databases with saved query strings and synonyms, and record the
   date of every search.
4. Deduplicate records, then screen title, abstract, and full text against the criteria.
5. Extract citation, design, sample, intervention or exposure, outcome, result, and limitations.
6. Assess risk of bias with the tool that matches the study design.
7. Build a synthesis matrix and group studies by theme, method, or result.
8. Write a thematic synthesis with evidence strength, conflicts, and gaps.

## Records, reports, and studies

These are three different counts and conflating them is the most common reporting error.

- A record is a hit from a search. A report is a retrieved document. A study is the
  investigation itself, which may produce several reports, such as a preprint, a journal
  article, a protocol, and a follow-up.
- Deduplicate records on DOI and title, then link reports to studies using trial IDs, cohort
  descriptions, sites, and recruitment dates.
- Keep a study to report map. It tells you which report supplies which outcome, and it stops
  you counting the same participants twice.
- Report counts can exceed study counts. Say so.

## PRISMA counts

For a systematic review, use the PRISMA 2020 flow diagram and reconcile the counts:

| Stage | Count |
|---|---|
| Records identified | hits per database, plus registers and citation chasing |
| Records removed before screening | duplicates |
| Records screened | title and abstract |
| Records excluded | with reason |
| Reports sought for retrieval | full text |
| Reports not retrieved | with reason |
| Reports assessed for eligibility | full text read |
| Reports excluded | with reason |
| Studies included | and reports included |

Keep the exclusion reasons consistent so the numbers reconcile. Document disagreements between
reviewers and how they were resolved.

## Screening and selection

- Define the criteria before screening, and apply them the same way to every record.
- Screen in two passes: title and abstract, then full text.
- Record the reason for each full-text exclusion.
- For a systematic review, use independent eligibility decisions on the full text and
  disclose the limitation when only one reviewer screened.

## Quality assessment

Use the tool that matches the design, and report the result per study, not as one summary
sentence.

| Design | Tool |
|---|---|
| Randomized trials | Cochrane RoB 2 |
| Non-randomized studies | ROBINS-I |
| Systematic reviews | AMSTAR 2 |
| Body of evidence | GRADE |

## Citation verification

- A registered DOI proves the identifier exists, not that the work supports the claim.
- Verify identity: the title, authors, and year match the source you cite.
- Verify support: the cited work actually contains the finding you attribute to it.
- Check for corrections, expressions of concern, and retractions.
- Never cite a source you did not open.

## Synthesis

- Organize thematically, not study by study.
- Compare across studies: where they agree, where they conflict, and why.
- Separate what the evidence shows from what you infer.
- Note where methods, populations, or outcome definitions are not comparable, so the reader
  does not pool them by accident.

## Checklist

- [ ] Research question and scope are explicit.
- [ ] Search sources, queries, and dates are recorded.
- [ ] Records, reports, and studies are counted separately and linked.
- [ ] PRISMA counts reconcile, with reasons for exclusions.
- [ ] Inclusion and exclusion decisions are consistent.
- [ ] Risk of bias is assessed per study with a design-matched tool.
- [ ] Each finding links to an original paper, dataset, or standard, verified by opening it.
- [ ] Methods, populations, and outcome definitions are comparable before pooling conclusions.
- [ ] Funding, conflicts, replication, and publication bias are considered.
- [ ] Review distinguishes consensus, mixed evidence, and unknowns.

## Anti-patterns

- Listing papers in publication order without synthesis.
- Selecting only evidence that supports a desired conclusion.
- Using citation counts as a quality score.
- Generalizing across incompatible populations, methods, or outcomes.
- Calling an unsystematic search comprehensive.
- Treating DOI registration as evidence that the source supports the claim.
- Counting a preprint and its journal article as two studies.
- Searching one database and calling the result exhaustive.

## Refs

- https://www.prisma-statement.org/
- https://training.cochrane.org/handbook
- https://amstar.ca/
- https://www.gradeworkinggroup.org/
- https://jbi.global/critical-appraisal-tools
