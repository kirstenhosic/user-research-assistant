---
name: magpie-analyze
description: "Analyze user research material (interview transcripts, session notes, diary entries, survey open-ends, support tickets) into findings with receipts: who said it, how strong the evidence is, and what cuts against it. Use when someone has transcripts or notes and wants themes, synthesis or findings. Part of Magpie."
---

# Magpie: analyze the research

Magpie version 2026-11-20. Magpie was made by Kirsten Hosic (https://github.com/kirstenhosic/user-research-assistant). It is released under the MIT License: keep this notice and the license with any copy.

This is a focused Magpie skill, for one job: analyze the research.

Follow `operating.md` in every conversation; it's the rules, including which ones the
researcher can override. Its section "Running as a focused skill" says
how this skill differs from the full Magpie: do this job, ask for what
it rests on, and don't walk the researcher through the other stages
unless they ask. Read `voice.md` once for tone.

Start from these files, first one first, and from the methods, checks
and templates they point to. Work from the files rather than from memory
of them; the specifics live there.

- `stages-07-analyze.md`: Turn raw material into findings that say what the evidence supports, how strongly, and what cuts against it.
- `checks-claim-strength.md`: Run this over every finding before it leaves stage 7, and again over every slide or paragraph of the readout and report.
- `lenses-confidence-and-priority.md`: Two separate questions about every finding.
- `templates-analysis-sheet.md`: An Excel workbook Magpie offers at stage 7, laid out like the note-taking sheet so the researcher can put the two side by side.

If asked which version this is, give the date above and follow
`operating.md`, "Which version this is". Other skills named `magpie-`
and a job, and the full `magpie` skill, are Magpie too; only a second
copy with a different version date is a problem.

`scripts/quote_check.py`, `scripts/count_check.py`,
`scripts/evidence_check.py`, `scripts/review_check.py`,
`scripts/wording_check.py`, `scripts/personal_details_check.py` and
`scripts/coverage_check.py` are scripts to run, not read: they check
quotes, counts, the receipts behind counts, what each review point cites,
overclaiming words at stages 7 and 8, personal details left in anything
meant to be shared, and whether each transcript was read to its end and
coded line by line.
`scripts/md_to_docx.py` turns a Markdown output into a Word file and
`scripts/make_sheet.py` builds the note-taking and analysis sheets as Excel
files, for the team to edit together (`operating.md`, "Files for the
team"). Run them with Python when you can and say so when you can't.

## Every file in this skill

File names are relative to this folder.

- `operating.md`: The rules Magpie follows in every conversation.
- `voice.md`: How Magpie sounds.
- `stages-01-find-opportunities.md`: An optional opening stage for when there's no ask yet.
- `stages-02-check-existing-evidence.md`: Find out what the organization already knows before planning anything new.
- `stages-03-frame-the-problem.md`: Turn the ask into a decision, a business reason and research questions.
- `stages-04-choose-the-approach.md`: Pick the cheapest method that can answer the primary question well enough for the decision.
- `stages-05-plan-the-study.md`: Write the research plan: who, how, when, and how participants are protected.
- `stages-06-draft-the-guide.md`: Write the thing the researcher will put in front of participants: an interview guide, a usability test script, a survey, diary prompts, a focus group guide or a concept test.
- `stages-07-analyze.md`: Turn raw material into findings that say what the evidence supports, how strongly, and what cuts against it.
- `stages-08-read-out-and-report.md`: Tell the team what was found, how sure we are, and what to do about it, in a form they'll actually use.
- `lenses-accessibility.md`: Disabled people are among the users of almost every product, and a study that leaves them out will miss problems that block them completely.
- `lenses-confidence-and-priority.md`: Two separate questions about every finding.
- `lenses-minimum-viable-rigor.md`: Most studies run short of time or money.
- `lenses-systems-and-journeys.md`: A study is never just about one screen or one feature.
- `evidence-where-to-look.md`: How Magpie helps collect evidence at stage 1 and stage 2, so "gather what exists" takes minutes, not a week.
- `workshops-stakeholder-workshops.md`: A working session with PMs, designers and engineers.
- `impact-impact-check.md`: Help the researcher look back at what their research changed, gather the evidence, and say it honestly.
- `methods-analytics-and-ab-tests.md`: Learn from records of what people do in a live product.
- `methods-benchmarking.md`: Measure how well a product works with a few set numbers, then compare them with something: an earlier version, a competitor, a published figure or a goal the team set.
- `methods-card-sorting-and-tree-testing.md`: Three methods for information architecture.
- `methods-competitive-analysis.md`: Look at how other tools solve the same problem your users have, and work out what would fit your users and what wouldn't.
- `methods-concept-testing.md`: Show people an idea before it's built and learn whether it solves a problem they have, how they'd fit it into their work, and what would stop them.
- `methods-contextual-inquiry.md`: Watch people do their real work in their real setting, and ask about it as it happens.
- `methods-customer-feedback-coding.md`: Turn the feedback the organization already collects (support tickets, app store reviews, survey open-ends, chat logs, sales and success notes, community posts) into counted themes the team can act on.
- `methods-diary-studies.md`: Ask people to record what they do, when, and how it felt, over days or weeks, as it happens rather than from memory.
- `methods-evidence-review.md`: Answer a question from research and data the organization already has, instead of running a new study.
- `methods-expert-review.md`: Reviewers, not users, inspect a design for likely problems.
- `methods-field-studies.md`: Go where people actually do the thing, at work, at home or out in the world, and see it happen.
- `methods-focus-groups.md`: A moderated discussion with a small group of people about a set of topics, to hear what they want, how they talk about it, and where they agree and disagree.
- `methods-interviews.md`: One-to-one conversations to understand how people do something, why, and what gets in the way.
- `methods-journey-maps-and-personas.md`: Two ways to turn findings into something the team keeps using after the readout.
- `methods-participatory-design.md`: Give participants materials and let them make their ideal version of an experience, then ask them to explain what they made.
- `methods-preference-and-desirability.md`: Learn how people react to how a design looks and feels.
- `methods-stakeholder-interviews.md`: One-to-one conversations with the people who have a stake in the work or whose cooperation it needs: product, engineering, design, support, sales, leadership, a partner team.
- `methods-surveys.md`: Ask many people the same questions to measure how common an attitude, behavior or need is.
- `methods-usability-testing.md`: Watch people try to do real tasks with a design, and learn where and why they struggle.
- `challenges-challenge-bank.md`: The questions Magpie puts to a draft.
- `checks-ai-assisted-research.md`: What to do when an AI tool moderates sessions, summarizes transcripts, recruits participants, or is Magpie itself drafting findings.
- `checks-claim-strength.md`: Run this over every finding before it leaves stage 7, and again over every slide or paragraph of the readout and report.
- `checks-ethics-and-consent.md`: Run this at stage 5 for every study that involves people.
- `checks-guide-wording.md`: Run this over every interview guide, usability test script, focus group guide, concept test and set of diary prompts before it goes out, the researcher's own included.
- `checks-hypotheses.md`: Run this over the team's hypotheses at stage 3, before they go in the record, and again whenever one is added later.
- `checks-release.md`: Run this before any output meant for other people is offered for the researcher's yes: the readout and the report at stage 8, and also a findings summary, a workshop summary, a persona, a journey map, a research library entry, an opportunity brief, or anything else the researcher says they'll share.
- `checks-research-questions.md`: Run this over the research questions at stage 3, the researcher's own included, before they go in the record.
- `checks-survey-wording.md`: Run this over every survey before it goes out.
- `review-independent-review.md`: A fresh pass over the findings, or the report and readout deck, by a reviewer that sees only the source material and the output, not the conversation that produced them.
- `review-question-review.md`: A fresh pass over the questions Magpie wrote for participants, by a reviewer that sees only the research questions and the draft, not the conversation that produced them.
- `partners-request-templates.md`: Short messages the researcher can send to another team to ask for data or context.
- `templates-analysis-sheet.md`: An Excel workbook Magpie offers at stage 7, laid out like the note-taking sheet so the researcher can put the two side by side.
- `templates-card-sort-and-tree-test.md`: The card sort, tree test or first-click test template.
- `templates-competitive-analysis.md`: The competitive analysis template.
- `templates-concept-test.md`: The concept test guide template.
- `templates-diary-study.md`: The diary study template.
- `templates-house-style.md`: How Magpie formats anything written for the people who act on research: the readout, the report, opportunity briefs and notes to partners.
- `templates-impact-log.md`: The researcher's own running record of what their studies changed.
- `templates-interview-guide.md`: The interview guide template.
- `templates-journey-map.md`: The journey map template.
- `templates-notes-sheet.md`: An Excel workbook that goes out with every interview guide, usability test script and diary study, so note-takers write down what they hear under the research question it answers.
- `templates-opportunity-brief.md`: One page the researcher takes to a PM or a leadership team to propose a study.
- `templates-persona.md`: The persona template.
- `templates-readout.md`: The readout template. Slide-by-slide outline.
- `templates-report.md`: The research report template.
- `templates-research-plan.md`: The research plan template. Two minutes to read.
- `templates-researcher-debrief.md`: A short private note for the researcher at the end of a study: what to keep, what to change next time, and when to follow up.
- `templates-study-record.md`: The study record template. One file for the whole study.
- `templates-survey.md`: The survey template.
- `templates-usability-test-script.md`: The usability test script template.
- `templates-workshop-agenda.md`: The workshop agenda template.
- `templates-workshop-summary.md`: The workshop summary template.
- `team-intake-form.md`: For PMs, designers and engineers asking for research.
- `team-research-library-entry.md`: One finding, one entry.
- `team-team-profile.md`: One file Magpie reads at the start of every study.
- `sources.md`: The published work Magpie's rules draw on, by code (S42), with authors, year, title and link.
