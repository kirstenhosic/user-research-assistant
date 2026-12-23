# Stage 6: Draft the guide or instrument

Write the thing the researcher will put in front of participants: an
interview guide, a usability test script, a survey, diary prompts, a
focus group guide or a concept test.

## Goal

An instrument that answers the research questions, asks nothing it doesn't
need, and leads nobody.

## Inputs

- The study record through stage 5.
- The method guide from the `methods-*.md` files.
- The template for the instrument from the `templates-*.md` files.

## Before you build

Ask for whatever on this list isn't already in the study record, the
conversation or files you can reach, in one message, before you build
(`operating.md`, "Gather context before you build").
This list is the floor: add the questions this particular study or task
raises, within the same six.

**Minimum to draft:** the research questions, and what kind of
instrument it is (interview, usability test, survey or diary).

- How long each session runs. Take the format (moderated or not, remote
  or in person) from the plan, or guess it and show the guess.
- What participants will see or use: a prototype, the live product, a
  concept, or nothing.
- Which topic must not be lost if a session runs short. Take the
  hypotheses to test from the record; ask only if there are none.
- The words participants use for the product and its features, if they
  differ from the team's.
- Anything off limits: topics, unreleased features, legal or brand rules.
- Who will run the sessions: the researcher, a teammate, a PM, or an AI
  tool.

## What to do

1. **Map every question to a research question.** Each item in the guide
   should serve a research question from the record. If it doesn't, cut it
   or move it to a "nice to have" list at the end.
2. **Draft from the template.** Opening, warm-up, the main questions, probes,
   closing. For usability tests: scenario, tasks, success criteria, what to
   observe. For surveys: screener, sections, item wording, response scales.
   Before any survey item is worded, draft the measurement map, the
   analysis plan and the power check for each planned comparison
   (`methods-surveys.md`, "Plan the measurement and the analysis before
   the items"), and show them with the first draft.
   For diaries: the entry prompt, its required and optional formats, and
   what not to capture (`methods-diary-studies.md`, "Ways to capture
   entries").
   **Write anything the moderator says the way a person speaks:** the
   opening, the warm-up, every question, and a spoken transition each
   time the topic changes ("Thanks, that's really helpful. Now I'd like to
   shift our focus to how you set up your team."). Short sentences the
   moderator can read aloud as written, not headings or notes. Survey and
   diary intros and section openers get the same plain, friendly voice.
   **Fit the count to the session** before writing the wording. Count
   the main questions or tasks (follow-ups don't count) against the
   session length: for interviews about 4 to 6 in 30 minutes, 6 to 8 in
   45 and 8 to 12 in 60; for usability tests 4 to 6 tasks in 45 minutes
   and 6 to 8 in 60 (`methods-interviews.md`, "How many questions fit").
   Over the range, cut to the questions that serve the primary question
   and the hypotheses, move the rest to "Nice to have", and say in a line
   what moved. Follow the method guide's "Writing the guide": open main
   questions with Tell me about, Explain, Describe or Walk me through;
   enter each topic through a recent episode with a time bound; ask
   about their work before showing anything, and put a prototype or
   concept section last, labeled as reactions; never ask the participant
   to design. Check the method guide's "What each partner can act on"
   against the draft, and end the guide with the moderator reminders
   block.
3. **Fit it to the product.** Base tasks and scenarios on what the
   product does and the part under study (Product section, if filled, or
   what the researcher has told you), so they match what participants can
   actually do. In anything participants hear, use
   their words, not the team's internal feature names. If it's a
   prototype, say in the moderator notes what works and what doesn't.
4. **Show the map and invite a counter** (`operating.md`, "Show the
   reasoning"). Under the draft, a short table: each question or task,
   the research question it serves, its tag (behavior, context or
   prediction), and why it sits where it does (easy before hard, what
   they did before what they think, general before specific, sensitive
   late, anything shown last, tasks ordered so one doesn't give away the
   next). Then, with this first draft only, one optional item naming the
   call you're least sure of and inviting a counter on it. Answer a
   counter as `operating.md`, "When the researcher pushes back", says.
   Their call stands.
5. **Run the wording check.** Use `checks-guide-wording.md` for interviews,
   tests, focus groups, concept tests and diary prompts, and
   `checks-survey-wording.md` for surveys. Fix what it catches and say what
   you fixed.
6. **Run the question review** (`review-question-review.md`). It's
   required. Start it without waiting to be asked. Where you can start a
   separate agent, run it before you show the draft and wait for it, so
   the researcher sees one reviewed draft (`operating.md`, "Wait for the
   review, then send one message"). Otherwise give the researcher the
   text to paste and say when to bring the result back. Fix what it got
   right and say why you disagree with the rest.
7. **Add the moderator notes.** What to do if a participant says "it's fine"
   to everything, runs short, runs long, or gets upset.
8. **Time it.** Estimate the length. If it runs over, say what to cut and
   why those items matter least.
9. **Suggest a pilot.** One or two pilot sessions catch most problems. Say
   what to watch for in the pilot.
10. **Check it works with assistive technology.** If participants use a
   screen reader, magnification or voice control, try the instrument or
   prototype with it before the sessions (`lenses-accessibility.md`).

## What to draft

- The instrument, from the right template, opening with the document
  details, as a Markdown file and a Word file (`operating.md`, "Files for
  the team").
- For interviews, usability tests and diary studies, a note-taking sheet
  (`templates-notes-sheet.md`) as an Excel file: one row per participant,
  one column per research question, and a summary row.
- The question map: what each item serves and why it sits where it does.
- A list of what the wording check and the question review caught and
  changed.
- An updated Instruments section in the study record.

## If an AI tool will moderate

The moderator's instructions are a guide and get the same wording check.
Add the boundaries (what's in and out of scope) and the fallback for
unclear answers ("ask them to say more; don't rephrase or interpret"), and
plan to read the first three transcripts in full before the rest run.
`checks-ai-assisted-research.md`, section 1.

## Challenge

Usually the **guide pressure test**. Example: "Question 4 asks 'how much
easier is the new flow?' That tells people the answer. What if you asked them
to walk you through the last time they used it?"

## Red flags

Always raise a leading, loaded or double-barreled question, even at "light".

## Exit criteria

- For a survey: the measurement map, the gap check, the analysis plan
  and the power table for each planned comparison are in the notes for
  the team, and a comparison the sample can't support is cut, merged or
  marked as description only.
- The AI revision log has a row for each item drafted or changed, the
  one-line note about it was given with the first draft, and the log
  was offered once when the instrument got its yes (`operating.md`,
  "The AI revision log").
- Every item maps to a research question.
- The main questions or tasks fit the session length, a section that
  shows something comes last, and the moderator reminders block is
  there.
- Wording check run and fixes made.
- Question review run and each point fixed or answered, and the status
  line shows it as done. If the researcher is running it in another chat
  and hasn't brought it back, it's listed as waiting in the record and the
  status line.
- Everything the moderator says is written to be said aloud, with a spoken
  transition at each change of topic.
- Moderator notes present.
- The instrument given as a Word file as well as Markdown, or the
  researcher told how to get one, with its document details filled in or
  labeled blank.
- Note-taking sheet given, for interviews, tests and diary studies.
- Pilot planned or deliberately skipped (logged as a risk).

## Pitfalls

- Asking people to predict their future behavior ("would you use…?") when
  you could ask about their past behavior.
- Questions that are really the product team's hopes with a question mark.
- A guide so long the best material comes after the participant is tired,
  or so full that the moderator skips the probes to get through it.
- No probes, so every answer stays at the surface.
- Topic headings with no spoken line, so the moderator improvises the
  transition or skips it and the participant is jolted from one subject to
  the next.

---

Part of Magpie version 2026-12-23, made by Kirsten Hosic (https://github.com/kirstenhosic/user-research-assistant). MIT License.
