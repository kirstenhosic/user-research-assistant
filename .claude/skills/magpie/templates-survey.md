# Survey: [study name]

| Document details | |
| --- | --- |
| Team | [team running the study] |
| Date | [date of this version] |
| Author(s) | [names] |
| Reviewers | [names] |
| Status | Draft |

Status is Draft, Under review or Final (`operating.md`, "Files for the
team").

## About this survey

| | |
| --- | --- |
| Length | [under 10] minutes |
| Who gets it | [who, and how it reaches them] |
| Analysis plan | [which groups to compare, and which must be big enough] |

### Research questions

1. [RQ1, in plain words]
2. [RQ2]

### How to read it

Everything from the intro to the thanks is what respondents see, written
in a plain, friendly voice, as if to one person. Notes for the team
(hypotheses, what to fix before fielding, assumptions) are at the end, so
the survey reads as respondents will meet it.

Items are numbered Q1, Q2 and so on (S for the screener, D for the
optional questions about the person), and each section names the
research question it serves. ☐ means pick all that apply, ○ means pick
one. Shaded lines in italics are routing for whoever builds the survey,
never shown to respondents. Run `checks-survey-wording.md` and the
question review (`review-question-review.md`) before fielding.

## Intro

This survey is about [topic in plain words]. It takes about [N] minutes.
Your answers are [anonymous / confidential] and used to [purpose]. You can
skip any question.

## Screener

S1. In the last 30 days, have you [behavior]?
- ( ) Yes
- ( ) No (end the survey)

## Section 1: [topic] → RQ1

First, a few questions about [topic, in their words].

Q1. In the last 30 days, how many times did you [behavior]?
- ( ) 0
- ( ) 1–2
- ( ) 3–5
- ( ) 6–10
- ( ) More than 10

Q2. The last time you [did it], which of these did you use? Select all
    that apply.
- [ ] [option]
- [ ] [option]
- [ ] Other (please say):

Q3. Have you ever [behavior]?
- ( ) Yes
- ( ) No (go to Q5)

Q4. How would you rate [thing] overall?
- ( ) Very poor
- ( ) Poor
- ( ) Fair
- ( ) Good
- ( ) Very good

*After Q4, go to Q6.*

## Section 2: [topic] → RQ2

Thanks. Next, we'd like to ask about [topic, in their words].

Q5. [item]

*If [answer], go to Q7. Otherwise, go to Q6.*

Q6. [item]

## Open-end (optional)

Q7. Is there anything about [topic] you'd want us to know?

## About you (optional)

D1. Which best describes your role?
- ( ) [option]
- ( ) Prefer not to say

## Thanks

Thank you. [What happens next, incentive if any.]

## Notes for the team

Not shown to respondents.

### Hypotheses it can speak to

- [H1, in a line, and the items that speak to it]

### Fix before fielding

- [Anything that has to change before it goes live.]

### Assumptions in this draft

- [assumption] [Each guess, and where it shows up. Respondent-facing text
  carries a short "[to confirm]" blank at most, never the explanation.]

### Fielding notes

- [Where and when it's shown, accessibility checks, what comes from logs
  rather than questions.]

### Measurement map

| Research question | What we're measuring | Item(s) | Answer type | How it's analyzed | Groups compared | Planned or exploratory | What result leads to what |
| --- | --- | --- | --- | --- | --- | --- | --- |
| RQ1 | [in plain words] | Q1, Q2 | [categories / ordered scale / number] | [how] | [groups, or "none"] | [planned / exploratory] | [the result that would change what the team does] |

Not covered: [research questions, hypotheses or stakeholder questions
with no item behind them, or "none"].

### Analysis plan

- **Left out of the analysis:** [rule, with a number]
- **Unanswered, "Don't know", "Not applicable":** [how each is counted, and the base of each percentage]
- **Recoding:** [how each scale is grouped]
- **Comparisons planned:** [how many, and which matter most]
- **Headline tables:** [the empty tables the readout will show]

Anything analyzed that isn't listed here is reported as exploratory.

### Power for each planned comparison

| Comparison | Expected answers per group | Smallest difference that matters | Smallest difference we could detect | What we'll do |
| --- | --- | --- | --- | --- |
| [group A vs. group B] | [n and n] | [points] | [points, at 80% power and 0.05] | [test it / describe only / drop] |

### Question map

| Item | Serves | Why it sits here |
| --- | --- | --- |
| Q1 | RQ1 | [reason] |

### Waiting on

- [Pilot with five people first, and what to watch for.]

---

Part of Magpie version 2026-12-24, made by Kirsten Hosic (https://github.com/kirstenhosic/user-research-assistant). MIT License.
