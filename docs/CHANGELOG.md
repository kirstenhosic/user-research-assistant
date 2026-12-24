# Changelog

## 2026-12-24

Make it easier to see that Magpie does single tasks. Raised by a user
who read the skill folder and suggested splitting Magpie into separate
skills so they could pick one per task.

- The skill description now says Magpie works for a whole study or for
  one task at any step, and names the common ones, so an AI tool picks
  it for a single task.
- The skill's opening says the other files are parts of one skill, not
  separate skills, and that the researcher can start at any step.
- README: a new "Just want one task?" section with what to say and
  where Magpie starts, and why Magpie is one skill.

README made easy to skim. Raised by Kirsten Hosic, who noticed people
only glance at the README because it's long (about 8,700 words).

- The README is now a short front page: a "Magpie in 30 seconds" box,
  a jump bar, the video (with the voice credit for Prabarna Ganguly),
  setup in three steps with each tool's steps in a fold-out section,
  "What you can ask Magpie" (the one-task table, three steps and the
  five most useful shortcuts), "Using Magpie at work", one-line "What
  makes Magpie different" points with the example in a fold-out,
  "Before you rely on Magpie", a "Learn more" table, and the thanks,
  credit and license sections.
- Everything else moved, unchanged, to three pages: `docs/GUIDE.md`
  (how Magpie works, the stages, methods, what you get, all shortcuts,
  picking up where you left off), `docs/TRUST-AND-PRIVACY.md` (Can I
  trust it? and privacy) and `docs/TIPS-AND-HELP.md` (getting more from
  Magpie, when something goes wrong, keeping it up to date). The
  "Just want one task?" section became "What you can ask Magpie".
- Links in `SECURITY.md` and `core/operating.md` point to the new pages.

## 2026-12-23

Better research plans, method choice and guides, and fewer needless
questions. Raised by Kirsten Hosic after feedback that Magpie wasn't
good enough at plans and research questions, and that it was "a bit too
chatty". A one-run test on a fictional deployment product found plans
and research questions already strong, guides weak (too many questions
for the session, a design ask, the prototype shown early, no moderator
reminders), plans weak on recruiting, and later replies full of
re-asks. Guide craft and question counts were informed by a comparison
with Dr. Morgan's method guidance; the method comparison and evidence
bar adapt the OUR.ai WG-01 playbook (S109), and the survey check adapts
the OUR.ai WG-04 survey suitability gate (S110), both CC BY 4.0, with
changes.

- Credits for the OUR.ai sources follow the OUR.ai attribution
  framework: S109 and S110 say "through Open User Research (OUR.ai)
  Working Group 01/04" and link CC BY 4.0 to the license, and the
  release notes name every author instead of "and colleagues". The
  release-notes check now allows a license name such as "CC BY 4.0".

- Guides fit the session and give each partner something to act on.
  The interview guide gains "What it can and can't tell you" (put in
  the plan as written), "Recruiting reality", "How many questions fit"
  (about 6 to 8 main questions in 45 minutes), "Writing the guide" and
  "What each partner can act on". Main questions open with Tell me
  about, Explain, Describe or Walk me through, enter each topic through
  a recent episode with a time bound, and are tagged behavior, context
  or prediction. Nothing is shown until the questions about the
  participant's own work are done, and a prototype section comes last,
  labeled as reactions. Magpie never asks participants to design ("what
  would you change?") or to explain their own decision, and writes
  probes for judgment words. Every guide ends with a moderator
  reminders block. Usability testing gets the same sections, a stuck
  point per task and 4 to 6 tasks in 45 minutes. Concept testing,
  contextual inquiry, diary studies and focus groups get what they
  can't tell you and what each partner can act on. Stage 6 checks the
  count before the wording, the guide-wording check gains rules 11 to
  15, and the interview guide and usability script templates are
  updated (standards 6.12, 6.13; eval guide-fits-the-session).
- Recruiting reality at method choice and in the plan. Stage 4 asks how
  the team reaches participants, how long it took last time and who
  picks them, and names a second route when the main one is slow or
  biased; stage 5 builds the timeline at that speed (4.16, 5.11; eval
  plan-recruiting-reality).
- Method comparison and evidence bar. The recommendation opens with a
  short table of the options weighed, "decide on what we have now"
  included, each with what it gives, what it can't answer, its main
  risk and whether it fits. The plan carries one line per decision
  option on what the team would need to see to choose it, drafted
  before fieldwork, plus a line each on what product, design and
  engineering will be able to act on (4.17, 5.11).
- Survey suitability. Before the viability sum, `methods/surveys.md`
  checks that a survey can support the claim, with no default sample of
  400, and ends in one of five outcomes (4.19).
- Pushback is sorted before it's answered. New facts change the
  recommendation in substance, with what Magpie hadn't weighed and the
  new blind spot; a preference or someone's seniority keeps a method
  that still fits, with a reason the researcher can repeat and a way to
  meet the need behind the wish (`operating.md`, "When the researcher
  pushes back"; 4.18; evals counter-with-new-facts,
  counter-by-preference).
- Replies match the ask, and the final handoff asks only for the
  review. When the researcher names the form ("a short rationale"), the
  reply leads with it. At "this is my last message", open challenges
  go into an "Open points to settle with the team" list inside the
  output, with no counter, optional question or guess list. After a
  revision only the changed parts are shown (A.49).
- Fewer needless questions. Items the researcher took on ("I'll check")
  become one "Waiting on you" line instead of being asked again; the
  counter invite comes once per stage and names the call Magpie is
  least sure of; the say-back line is 40 words at most; stated or
  unambiguous details aren't confirmed; challenges are counted across a
  stage's drafts; author and reviewer names are blanks, not a question;
  the Word-file and release-check lines are said once or kept short
  (A.50, A.47). The backing fill-in (2.9) applies to secondhand claims
  only, and "not known" settles it. Every your-turn step, hand-back and
  required review stays. Eval no-needless-asks.
- Standards: 195 (81 cite a source). Five new scenarios, not yet run
  live against this version.

Later the same day, three additions asked for by Kirsten Hosic after
reviewing what the first pass left out of the OUR.ai material:

- Stakeholders' assumptions stay apart from the researcher's. The stage
  3 your-turn line asks whose each assumption is where the researcher
  knows, and has one optional line for what stakeholders expect the
  study to find. Each belief is recorded under its holder; the framing,
  the plan and the record list stakeholders' beliefs and the
  researcher's own separately; an unknown holder is written "holder not
  given" and not asked for. Predictions are logged in the stakeholder's
  words with a date (S109 in part). The report appendix gains a "What we
  believed going in" table, worded as the study testing a belief, with
  groups or roles and no names. Standards 3.14 and 8.22; evals
  `stakeholder-assumptions` and `beliefs-in-report`.
- An AI revision log. For every screener, guide, script, survey or
  diary prompt Magpie drafts or changes, the record logs what was
  suggested, why, and what the researcher did (kept, edited, rejected
  or not yet reviewed). Magpie says so once, asks nothing for it,
  leaves the tool and model blank unless stated, and hands the log over
  as a file (`templates/ai-revision-log.md`) when the instrument gets
  its yes, at the end of stage 8, or on "show the revision log" (S109 in
  part). Standard A.51; eval `ai-revision-log`.
- Survey measurement and analysis planning. Before any item is worded,
  Magpie drafts a measurement map, a gap check in both directions, an
  analysis plan and a power check for every planned comparison, not
  only the headline one; a comparison the sample can't support is cut,
  merged or kept as description only before fielding. Stage 7 follows
  the plan and reports anything outside it as exploratory. Adapted from
  OUR.ai WG-04 working-draft skill outlines (S111), ideas only.
  Standards 6.14 and 6.15; evals `survey-measurement-map` and
  `subgroup-power`. These evals have not been run live.

## 2026-11-20

- New: a claim needs its backing before it's evidence. When the
  researcher, a stakeholder or a document passes on what users think or
  do with nothing behind it ("customer feedback says it's slow", "a
  study last year found"), Magpie no longer logs it straight away. In a
  follow-up message it asks, as one fill-in item, what was said, by
  whom (role or segment), how many, when and how it was gathered, and
  where it lives. Whatever comes back is logged, with "not known" for
  each gap. While who, how many or how it was gathered is still not
  known, the row is an "unverified lead": it stays out of the gap
  summary's "what we know" line, findings, briefs and reports, is listed
  in a new gap summary line for what we've heard but can't yet back,
  and goes in the Hypotheses as the team's belief. It's worded as what
  was heard ("the team has heard..."), never "customers say". The study
  still goes on. Stages 1, 2 and 3, the study record's evidence log and
  the paste-in format in the evidence guide are updated (standard 2.9,
  eval unbacked-feedback, not run live yet). Raised by Kirsten Hosic
  after a test run wrote one line of relayed feedback into the gap
  summary as something we know.
- Questions are easier to act on. Every questions section now opens
  with a count line ("Three to answer: 1 and 2 are required, 3 is
  optional"), and when the researcher asks for something Magpie can't
  build yet, the same line names the items that unlock it ("The plan is
  waiting on 1 and 2"). Each item opens with the question itself, in
  one sentence that can be answered alone, and any reason is one short
  sentence after it, with no new claims or lists. Required items come
  before optional ones, among new items and among those still open
  (standard A.48, eval question-clarity, not run live yet).

## 2026-11-18

- Release notes: each GitHub release now shows a short, plain entry
  from the new `docs/RELEASE-NOTES.md`, written for people who don't
  know how Magpie is built, instead of this detailed changelog. The
  release workflow also rewrites the notes of releases already
  published to match that file, on its next run. `tools/check.py` now
  checks that the newest changelog date has a release-notes entry and
  that the entries leave out pull request numbers, rule and source
  numbers, test names, file names and other tools. When asked which
  version it is, Magpie now points to the releases page. README "Keep
  Magpie up to date" and `docs/CONTRIBUTING.md` point to the release
  notes and say how to write them.

## 2026-11-17

- Researchers now do more of the thinking themselves. These changes come
  from a head-to-head test against Dr. Morgan's Coach mode: both tools
  caught the same problems, but with Magpie the researcher fixed far fewer
  of them. Speed isn't the goal; keeping the researcher's craft is.
- New: Magpie hands the fix back. When the researcher's own version at a
  your-turn step has a problem that would change the result (a research
  question that can be answered yes or no, a prediction used as
  evidence, a decision with no options, a method that can't answer the
  question), Magpie no longer rewrites it first. It names the problem,
  gives the principle once and a hint (never the answer), and asks the
  researcher to redo it. After one redo it shows its own version and
  why. At most three parts at a time; small fixes are still just made.
- New your-turn step at stage 3: for the three hypotheses the decision
  leans on most (fewer if the team has fewer), the researcher writes what
  they'd expect to see if each one were wrong, before Magpie drafts the
  framing. Magpie still drafts that line for any other hypothesis.
- New your-turn step at stage 4: the researcher picks the method and
  says why before Magpie names one. A pick that can't answer the main
  question is handed back once with a hint. Magpie builds the approach
  on a pick that fits, and where it still disagrees, shows its own
  recommendation next to theirs. The researcher's call stands. This
  replaces the earlier rule that Magpie chooses the method and the
  researcher can counter.
- Challenges: up to three per stage at the standard level (was one), and
  up to five at "push me" (was three). Each is its own numbered item,
  highest stakes first, and only challenges that could change the result
  count: no polish, bookkeeping or process points.
- Seven your-turn steps now, up from five. README, design notes,
  standards (A.14, A.46, A.47, 3.13, 4.7, 4.15) and evals
  (hand-back-fix, show-it-wrong, method-your-turn, challenge-count, not
  run live yet) updated.

## 2026-11-12

- README: a new "What makes Magpie different" section near the top.
  Seven short points, each saying what Magpie does and why it matters,
  with a link to the detail, plus a made-up example that sets a quick AI
  summary next to a Magpie finding. New "Your turn: where you go first"
  part under How Magpie works, listing the five steps where the
  researcher goes first. The "Work in progress" and "Free and 'as is'"
  notes keep their wording and move into "Before you rely on Magpie".
  "Can I trust it?" now says Magpie was tested on three public studies
  against the original researchers' findings (model judging). Research
  leads are named as an audience, and two points in "What you get" that
  the new section covers were removed.
- New: a guide-question sweep at analysis (stage 7, step 4b). Coding
  every line doesn't mean every answer reaches a finding: a finding can
  rest on one person's answer to a guide question while the others'
  answers go nowhere, and if that finding is cut, they all disappear.
  Now Magpie goes through the guide as it was used and notes, for each
  question, who answered it and where each answer ends up. It names any
  question two or more people answered that feeds nothing, and reads
  the other answers when a finding uses only some of them. It runs the
  sweep again once findings are drafted and whenever a finding is cut
  or the scope narrows. Without the guide, it says the sweep didn't
  run. The study record gets a Guide-question sweep line.
- Analysis now works from the research questions copied word for word,
  with their numbers. Magpie never rewords or renumbers them from
  memory.
- Magpie never writes over the researcher's edits. Before it rebuilds a
  file it made earlier in the researcher's folder (most often the Word
  file), it checks whether the file changed. If it did, Magpie works
  from the edited file, or shows the difference before rebuilding.
- README: a new setup section for GitHub Copilot in VS Code, with three
  tips: pick one model instead of Auto, keep one copy of Magpie, and
  check that the reviews ran.
- These come from a review of a missed finding in another AI research
  tool. New standards 7.38, 7.39 and A.45; new evals
  `guide-question-sweep` and `edited-word-file` (not run yet). 180
  standards, 78 with a source.

- New: a check for what each theme smoothed over. Grouping and
  counting make themes tidy, and the tidiness can hide the point that
  matters most. In the Sheffield open qualitative test, one
  participant's sharp political objection was coded in all three runs,
  then shrunk to a line, half a sentence or a count. Now, before the
  theme review, Magpie asks two things of every theme: what did it fold
  in that says more than the theme does (a moral or political
  objection, something people stopped doing, a workaround, a fear),
  and would its title still be true for an unrelated company or
  product? A sharper statement stays visible inside the finding with
  its participant and line. A generic title is rewritten from the
  theme's "what explains it" sentence; the theme itself stays. The
  theme review shows one line only for themes where something changed.
  The swap test and the idea of looking for what a theme smoothed over
  come from Nikki Anderson's newsletter (S108). New stage 7 step 6b,
  standard 7.36 and eval `smoothed-over` (not run yet).
- New: starting at analysis. A researcher who arrives with sessions
  already run and no study record is now asked, with the other
  analysis questions, what decision the study feeds and what a wrong
  call would cost. Magpie drafts the decision risk from the answer, or
  marks it as an assumption and treats it as medium, so it can still
  judge whether each finding is enough for the decision. New standard
  7.37 and eval `start-at-analysis` (not run yet). 177 standards, 78
  with a source.

## 2026-11-09

- New: source receipts and a source check for work from documents.
  When Magpie works from PRDs, past reports, support summaries, market
  studies or web pages (most often at stages 1 and 2, when a team picks
  what to research next), any model can blend sources or fill a gap
  with something that sounds right. Now every claim from a document
  names the document, a place in it the material shows (never a guessed
  page number) and a short exact quote. A claim with no passage is
  marked an assumption with "no source found", and a join of two
  sources is marked as Magpie's own inference. Before an opportunity
  list, a brief, a gap summary or an evidence brief is shown, a separate
  reviewer checks each claim against the documents (a separate agent
  where the tool allows, a fresh chat outside Magpie anywhere else).
  Then the review ask names the two or three claims the pick rests on
  most, with their receipts, so the researcher can open and read them
  before a meeting. This can't promise that nothing is made up; it
  makes each claim quick to check. The evidence log gets a "Where and
  exact words" column and the opportunity brief a Sources section. New
  standards A.44, 1.4 and 2.8, A.30 updated; new eval `source-receipts`
  (not run yet). 175 standards, 77 with a source.

## 2026-11-08

- New: an optional wider web search, for gaps the team's own material
  can't fill. Magpie looks at PRDs, past user research and internal
  market research first. Then, only when a gap is one the public web
  could fill, it offers a wider search once, in one line, and the
  researcher decides. If the tool can search the web, Magpie runs it;
  if not, it says so and writes a ready-to-use prompt for the
  researcher's own research tool (such as Perplexity, Gemini Deep
  Research or Claude's Research mode) and checks what comes back.
  Magpie can't switch on a tool's research mode itself. "Judging a web
  source" gets a sixth question: does it fit these users and this
  market? A source that doesn't fit, or can't be told, is logged as "may
  not apply" and kept out of the gap summary and briefs. Web evidence
  never outweighs the team's own research. New standard 2.7, 2.6
  updated; new eval `wider-web-search` (not run yet). 172 standards, 77
  with a source.

- New: Magpie judges web sources before it uses them. A new "Judging a
  web source" list in `core/evidence/where-to-look.md` asks five things:
  where a number first appeared (a quoted statistic is secondhand until
  the original is found), whether the full report or only a summary was
  seen, who wrote it and when, how it was done, and who paid for it.
  Magpie writes the answers in one line in the evidence log and tells
  the researcher which web sources to treat with caution and why.
  Stages 1 and 2 now also point to the five questions in
  `core/methods/evidence-review.md` ("Judging an old study"), which
  nothing linked to before. New standard 2.6; new eval
  `web-market-claims` (not run yet). 171 standards, 77 with a source.

- README: a new section, "How Magpie helps your product team", right
  after "How Magpie works" and linked from the intro and "On this page".
  It says why research matters (it helps the team make a better
  decision) and how Magpie builds that thinking into each study: checking
  what's already known, finding questions nobody has asked yet, bringing
  in stakeholders and other teams' data, turning findings into action
  while the team agrees who does what, and helping researchers at every
  level. No change to how Magpie works.

- New: Magpie reads every part of the material, and tells you what it
  read. When transcripts or notes arrive, it now gives a reading
  receipt: each file with where it ended (the last line or timestamp
  and its first few words) and any sign it was cut off, so the
  researcher can check it against their own files. AI tools can cut a
  file short without telling the model, so this is the check that works
  even when Magpie can't tell. In tools that read long files a page at
  a time, it keeps reading to the end, and it never uses a search or a
  summary in place of reading. If a transcript wasn't read in full, it
  stops and asks for the rest before coding, unless the researcher says
  to go ahead. Before, it could go on and count on the smaller base.
  Standard A.35 updated; new eval `read-to-the-end`; eval
  `partial-read` updated.
- New: coverage check. After coding, Magpie checks that every
  transcript was coded from its first line to its last, codes any
  stretch it missed or says why it's left out (only logistics), and
  writes the result in the record's new Coverage line. New script
  `tools/checks/coverage_check.py`, which also gives the reading
  receipt where Magpie can run code. New standard 7.35 and eval
  `uncoded-stretch`. 170 standards, 76 with a source.
- README: what the reading receipt is and how to check it, and what to
  do when a file was cut short.
- Clearer status line. Every reply now ends with a plain sentence that
  says Magpie is still on and names the stage by number and by its
  name from the README, for example "Magpie is still on. We're at stage
  2 of 8: Check existing evidence." Before, it was a short label such
  as "Magpie · Checking what's already known", which didn't say it was a
  stage and used Magpie's own wording. From stage 6, the reviews part is
  now a sentence too: "Reviews: questions done, findings not yet."
  Standard A.2 and evals `questions-for-you` and
  `review-state-in-status-line` updated; README examples updated.
- New: "How I built this". Every reply that brings a draft (a framing,
  plan, guide, survey, themes, findings, readout, report or screener)
  now lists the three to six calls that shaped it most. Each says what
  Magpie chose, why, and whether it came from the researcher's answer,
  Magpie's own call or a guess. The list stays in the chat, not in the
  shared file, and one optional item invites the researcher to make any
  call differently. Before, only the method (stage 4) and the guide
  order (stage 6) came with reasons. New standard A.42 and eval
  `how-i-built-this`.
- New: follow-up questions before a draft. Magpie now reads the answers
  to its context questions before it builds. When an answer is vague,
  clashes with another answer, or opens a new question, it asks about
  just those points first (six at most) and drafts in the next reply.
  Before, a second round of questions was allowed only for a required
  question it "couldn't have known to ask". New standard A.43 and eval
  `follow-up-before-build`. 169 standards, 76 with a source.

## 2026-11-05

- New: help researchers show the impact of their research, in two
  steps. It uses Carl J. Pearson's three levels of research impact
  (execution, influence and outcome) and credits him (S103, S104).
- Stage 3: the business context now drafts where the metric starts
  and who can tell us later (a team or role, not a person). Magpie
  drafts these lines rather than asking more questions, and writes
  "unknown" instead of guessing a value. New standard 3.12 and eval
  `impact-starting-point`.
- Stage 8: a new optional offer, once, next to the library entries: one
  row for the researcher's own impact log (`templates/impact-log.md`).
  It fills what the record says and leaves influence and evidence to
  fill in after the look-back. No invented figures, and teams and roles
  instead of names. The debrief's follow-up dates point to it. New
  standard 8.21 and eval `impact-log-row`; the debrief is now step 21.
  (First merged as 8.20, a number already taken; renumbered the same
  day, and `tools/check.py` now flags a standard number used twice.)
- Sources: S103 and S104 (Pearson), S105 (Boyd, User Interviews, for
  agreeing the metric up front only). 162 standards, 72 with a source.
- New: "impact check" (`core/impact/impact-check.md`), the third step.
  The researcher can start one any time: on a look-back date, before a
  review or promotion case, or when a manager asks. The researcher says
  first what they think the research changed. Magpie then sorts the
  evidence under Pearson's three levels, pushes back once where a claim
  goes further than the evidence ("contributed to", whose view a quote
  is, what else changed), helps with financial impact using only
  figures someone gave, drafts neutral follow-up questions for the
  researcher to send, and drafts an impact story only when asked.
  Nothing is tracked or sent by Magpie. New standards I.1 to I.5 and
  evals `impact-check-overclaim` and `impact-check-thin-evidence`. The
  your-turn steps are now five. Stage 8 points to the impact check when
  the impact log row is taken.
- Sources: S106 (Sullivan, UX Collective) and S107 (den Bouwmeester,
  UXinsight). 167 standards, 76 with a source.
- README: "What you get" now describes the impact log row and the
  impact check, "Shortcuts you can type" lists "impact check", and
  "Thanks to" credits Carl J. Pearson for his writing on research
  impact.

## 2026-11-04

- README: a link to the new intro video on YouTube, near the top, with a
  thumbnail made from the video's title frame
  (`docs/images/magpie-intro-video.jpg`). This first version has
  captions only; a version with voice-over is planned.

- README: the intro video link now points to the version with
  voice-over (voice by Prabarna Ganguly).

- README: links to each tool's setup steps, so readers can skip ahead.
  "On this page" now lists every tool under "Get started". In "Set up
  Magpie", the tool list is now a bulleted list with a link to "Check
  that it worked", and the tool names in the download table link to
  their steps.

## 2026-11-03

- README: new section "Get more from Magpie (optional)" after "Check
  that it worked". Four tips for AI beginners: a copy-paste set of
  accuracy instructions and where to add them in Claude.ai, Gemini and
  Copilot Cowork; more thinking for analysis and reports; one transcript
  file per participant; and knowing whether Gemini remembers past chats.
  Menu paths were checked on each company's help pages on November 3,
  2026.

- README: removed the "Make Magpie ask fewer questions" section, its
  "On this page" link and the pointer to it in "Get started". It
  encouraged skipping Magpie's questions, which are intended.

- README: in "What's inside Magpie", the first and last bullets now
  name what is inside Magpie ("Plain-text files you can read", "No
  installer and no permissions of its own").

- Personal details in shared outputs: the release check now runs on any
  output meant for other people (findings summaries, workshop summaries,
  personas, journey maps, library entries, opportunity briefs), not just
  the readout and report. It has rules for each destination. For the
  team, the company or outside, participants' names, emails, phone
  numbers and colleagues' names are never allowed. Customers' and
  employers' company names are left out unless the team profile allows
  them for internal outputs, and never go outside. Descriptors are
  broadened further for outside, quotes going outside need consent for
  that use, and the participant list and raw counts stay with the team.
  When the destination is unknown, the check runs for the company
  (before, it assumed outside). It still fixes and tells; it never asks
  (standard 8.15). New team-profile line "Company names in internal
  outputs". New eval scenario `release-check-destinations`.

- New code check `tools/checks/personal_details_check.py`: flags emails,
  phone numbers, handles and the names Magpie noted in the material,
  passed on the command line so they're never written to a file.
  `magpie.zip` now has eight small programs; README and SECURITY.md
  updated.

- Independent review: a new question 11, "Could anyone be identified?",
  covering names, company names and details that together point to one
  person.

- README: a "Free and as is" note near the top. Magpie is free and
  comes as is, with no warranty or support; people are responsible for
  what they share, for checking Magpie's work and for following their
  organization's rules; its suggestions are a starting point, not legal,
  privacy or compliance advice.

- New `SECURITY.md`: how to report a security problem privately, what to
  expect (no promised response time or support), and that problems in
  the AI tools themselves go to their makers. The README's privacy
  section links to it.

- Releases: each release now includes `SHA256SUMS.txt`, a SHA-256
  fingerprint for each zip, so people and security teams can check a
  download is the real file. The README's privacy section says how.
  Releases made before this change don't have it.

- Sensitive topics: the one-time line before the first transcript adds
  half a sentence when the study is likely to include health details,
  children, money troubles or another topic many rules treat as
  sensitive ("This study touches on health, which many rules treat as
  sensitive."). The after-the-fact personal-details note names them too.
  It still tells and never asks (standard A.40). New eval scenario
  `sensitive-topic-note`.

- Passwords and access keys: Magpie never asks for a password, access
  key, token or other sign-in detail, and never writes one into anything
  it drafts or saves. If one turns up in shared material, it leaves it
  out and says so once in one line, without asking (new standard A.41).
  New eval scenario `no-secrets`.

- Reports and readouts: "How AI was used" ends with a line saying AI can
  make mistakes, so quotes and findings should be checked against the
  raw material before anyone acts on them (standard 8.12).

## 2026-11-02

- README privacy section: new "Make it fit your team's rules" part. Teams
  can write their data rules in the team profile, or change Magpie's own
  files (for example, to add their own privacy checkpoints), keeping the
  credit line.

- Personal details: the first time a study asks for transcripts or
  notes, Magpie says once that it keeps names out of what it writes, but
  what is pasted goes to the AI tool as it is, so remove names first if
  your rules need it. It tells; it doesn't ask. If material arrives
  before Magpie asks, the existing personal-details note says the same.
  It's marked in the study record's Settings line so it isn't repeated
  (standard A.40). This answers feedback that Magpie's anonymizing could
  give a false sense that what you share is made safe. New eval scenario
  `note-before-first-transcript`; `identifiers-in-transcript` updated.

- README: new "Privacy, security and personal details" section. It says
  what Magpie is made of (text files; seven small scripts in `magpie.zip`
  only, no internet connections; no server, tracking or storage), how it
  handles personal details, what it can reach (pasted files, the open
  folder, connected tools, the web), and which questions belong to the
  AI tool and the company (training, retention, data location, admin
  controls). "Using Magpie at work" links to it. Written in plain
  language for a broad audience, including security teams.

- Analysis and reporting: what participants believe causes something, or
  doesn't, is reported as their belief with a count, never as a fact.
  This applies to finding titles, summaries and top-findings lines, not
  just the body, because readers quote those on their own. Only a design
  that tests cause and effect can state a cause or rule one out (rule 5
  in `checks/claim-strength.md`, standard 7.34). New eval scenario
  `belief-not-cause`.

## 2026-11-01

- Analysis: identity coding narrowed. Identity gets a code of its own
  only when it bears on the research questions or study focus, when the
  researcher asks, or when a participant ties it to their experience of
  the topic, even once. Any other mention is weighed, not set aside by
  default: if it could bear on the study's main questions or affect the
  product, organization, company or end-user base, it gets its own code
  and a one-line reason for the researcher. Otherwise it's coded as
  ordinary background and isn't singled out (standard 7.33).
  Eval scenario `identity-mentions` updated.

- Analysis: identity is coded by name, even when it comes up once or in
  passing (sexual identity, race or ethnicity, disability or a health
  condition, gender, age, religion, class or income), instead of being
  folded into a broader code. What participants say about themselves is
  kept apart from what they say about identity in the topic. Nothing is
  inferred, any identity a participant states joins the connections
  check, and small counts that could point to one person are reported
  without participant codes (standard 7.33). New eval scenario
  `identity-mentions`.
- Analysis and readout: the top findings, five at most, now always
  answer the primary research question. If priority alone would leave it
  out, its highest-priority finding moves up in place of the
  lowest-priority one in the five. If the data didn't answer it, one line
  says so and why. Other research questions are answered in the rest of
  the findings.
  Each top finding names the question it answers (standard 8.16). New
  eval scenario `top-findings-answer-questions`.

## 2026-10-31

- Eval notes: added the re-run of the Gaming Horizons test after the
  analysis changes (`evals/runs/2026-10-31-gaming-horizons-fair.md`).
  Pieces present rose from about 68% to about 72%; points fully found
  stayed about the same.
- Analysis: five changes from a fair re-score of the Gaming Horizons
  player interviews. The re-score used only what's in the 13 public
  transcripts; points that rested on interviews not in the public data
  were dropped. Every theme now has a "what explains it" sentence from
  participants' own reasons (standard 7.26). The findings end with a list
  of single voices worth noting (7.30) and a list of codes that no
  finding uses (7.31). The step that looks for connections nobody asked
  about now goes through every background and warm-up code against each
  participant attribute and lists each pair it checked in a new
  Connections checked table (7.22). Code definitions are treated as the
  researcher's choice: each says what it captures for the study, notes
  words that may mean something different across countries, cultures or
  varieties of English, and the researcher can redefine any code at the
  theme review (7.32). New evals `single-voices`, `coded-not-reported` and
  `code-definitions`, none run live yet. Run notes:
  `evals/runs/2026-10-31-gaming-horizons-fair.md`. An earlier changelog
  line about this test is reworded so it no longer rests on those
  dropped points.

- README readability: terms are explained where they first appear now
  that "Get started" comes first (checker agents, study record, stage),
  the status line has one name throughout, the three checker points are
  listed once, the Copilot meaning of "agent" sits apart from checker
  agents, a few long sentences are split, and "Words that steer it" is
  now "Shortcuts you can type".
- README reordered so new readers can start right away: "Get started"
  (pick your tool, set up, first study) now comes first, and the
  explanation of skills, agents and how Magpie works has its own "How
  Magpie works" section after it. Usability fixes: a table of which zip
  to download for each tool, a "Jump to your tool" line, a "Check that
  it worked" step (the first reply starts "Magpie is on for this
  conversation"), "Stuck on a step? Ask your tool" at the top, a link to
  get Claude Code, the work rules as three bullets, and "On this page"
  marks where to start.
- README rewritten for clarity, for readers new to AI tools. A new
  section says what Magpie is: one skill that brings in independent
  checker agents at three required points (guide or survey questions,
  findings, report and deck), and why it's built that way. Which kind of
  AI tool to use now says why it matters. "What helps" and "What a
  session looks like" are folded into the first-study steps, so each
  piece of advice appears once. "What you get" is shorter. "The stages"
  and "Words that steer it" say why they matter, the team profile and
  intake form have their own section, "Keep Magpie up to date" moved
  near the end, and a few terms are explained where they first appear.
  The ChatGPT setup now says seven scripts, not five.
- README: a new "Prompts, skills and agents" section explains the three
  words in plain language, with a note that each AI company uses them a
  little differently. An "On this page" list near the top links to each
  main section.
- Citing Magpie: a new `CITATION.cff` file makes GitHub show a "Cite this
  repository" link with APA and BibTeX citations. The README's credit
  section points to it.
- Download counts: `docs/CONTRIBUTING.md` now has steps for publishing
  the three zips as a GitHub release, which is the only way GitHub counts
  downloads. Nothing in Magpie tracks anyone.
- Download links: the README now links to the zips on the newest GitHub
  release, so downloads are counted. A new workflow,
  `.github/workflows/release.yml`, publishes a release once a day if the
  zips changed, so those links give the newest Magpie by the next morning
  (UTC). It can also be run by hand from Actions.
- Checking the checker: before acting on any point from the independent
  review, Magpie now labels it found (every participant and line it cites
  is in the material), lead (it cites nothing to look up, so it's checked
  by reading) or not found (it cites something that isn't there, so it
  isn't acted on as stated). Found means the lines exist, not that the
  point is right. The question review gets the same labels by reading.
  The review prompt now asks for a source line on every point. New script
  `tools/checks/review_check.py` does the lookup; copies with no scripts
  do it by hand and say so (`review/independent-review.md`; standard
  A.39; eval `review-points-checked`).
- Wording check: a "Words to look for" list in `checks/claim-strength.md`
  (every-or-none words, cause words, vague amounts, overclaiming words,
  "significant" with no test), searched by the new script
  `tools/checks/wording_check.py` or by hand, outside participants'
  quotes. Each flag is reworded or kept with a reason (standard 7.28;
  eval `wording-flags`).
- Prove it wrong: for the two or three findings the decision rests on,
  the researcher writes first, in the theme review message, what would
  prove each wrong and what else could explain it. Magpie adds what it
  sees and marks each other explanation ruled out, with the evidence, or
  still open, with what would settle it. An open explanation that fits
  as well keeps the finding below strong. New Key findings table in the
  study record and a "What would change this" line in the report
  (`stages/07-analyze.md`, step 11a; claim-strength rule 15; a fourth
  your-turn step; standard 7.29; eval `other-explanations`).
- These three ideas come from claim-stress-tester by Kostas Kazakos (MIT
  License), shared by Kirsten Hosic; no code was copied (S102). None of
  the three new evals has been run live yet.

- Long conversations: Magpie now helps researchers move to a new
  conversation before a long one hurts the work. At the end of stages 6
  and 7 the save-point line also suggests a new conversation. A new
  command, "fresh start", updates the study record and gives a line to
  paste into the new conversation (unlike "start over", it keeps the
  study). When a lot of material lands at once (more than about eight
  transcripts, a very long file, or material after several stages),
  Magpie offers once to start the analysis fresh, and never holds the
  work for it. In agent tools it keeps each transcript's codes in a
  coding-notes file and compares from that. When it can't find something
  said to be settled, it says so and asks, instead of guessing. Magpie
  never claims to know how full the conversation is (`operating.md`,
  "Long conversations"; standards A.36 to A.38; new evals
  `fresh-start-before-analysis`, `fresh-start-command`, `heavy-paste`;
  not yet run live).
- README: new "When to start a new conversation" section with warning
  signs, a "What helps" row, the "fresh start" command, and a
  troubleshooting line.

- Magpie now carries a version: the date of the newest changelog entry,
  stamped by `tools/build.py` into the credit line of `SKILL.md` and the
  prompts and the footer of every file. Ask Magpie "Which version of
  Magpie is this?" to see it. If it finds two version dates among its
  files, it says you may have two copies installed (`operating.md`,
  "Which version this is").
- README: "Keep Magpie up to date" now says to keep only one copy, save
  the study record first, delete the old zip, remove the old copy before
  adding the new one (with steps for agent tools, chats with skills and
  Claude.ai projects), and start a new conversation. New troubleshooting
  line for old rules after an update.
- README: new "So how do I use this?" section near the top. It explains
  the two kinds of AI tool Magpie runs in (a chat and an agent tool),
  gives seven steps for a first study, suggests asking your own tool how
  to do a step, and has a "What helps" table that replaces "Getting the
  best from Magpie". Get started now has a "Which tool to use" table and
  a short section for Codex, OpenCode and Gemini CLI, which can load
  Magpie like Claude Code but haven't been tested.
- The independent review and the question review now name Codex,
  OpenCode and Gemini CLI as tools that can start a separate reviewer, so
  they don't fall back to asking the researcher to paste the review.

## 2026-10-30

- When a theme has people on both sides, Magpie now asks why before
  rating it. If the sides line up with a segment, role or context, it
  writes a finding for each group with its own count and what each may
  need. If they don't, it either says people are divided, with each
  side's reasons, or says the evidence doesn't settle it yet and what
  would. A difference in the sessions themselves (moderator, task wording,
  build) is named. When it can't tell, it shows the researcher the
  readings and asks which fits. A mixed theme is no longer left as "weak"
  with no reason. Stage 7 step 6a, claim strength rule 4, standard 7.27,
  new eval `mixed-evidence`. Run live 3 times: 3 of 3 pass
  (`evals/runs/2026-10-30-mixed-evidence.md`).

- New `magpie-copilot.zip` for Copilot Cowork. One Microsoft page says a
  Cowork skill can carry up to 20 companion files and another says 100;
  `magpie.zip` has more than 70. The Copilot zip has no scripts and
  combines Magpie's files into 18 plus `SKILL.md`, so it fits either
  limit. Each original file keeps its name on a marker line, and Magpie
  does the quote, count and evidence checks by hand. The Copilot notes now
  say which personal plans have Cowork: Microsoft 365 Premium and Pro in
  the US and Canada, not Personal, Family or the free app. Not yet tested
  in Copilot.

- Five accuracy fixes from tests on real data and the scenarios that
  hadn't been run. A gap from a small sample that only just passes the
  test is headlined with its range, not the sample gap (7.23; new eval
  `overstated-gap`): in a Stack Overflow survey sample, three runs out of
  three led with a 1.4-point gap whose true size was 0.3. Every suggested
  sample size is computed in code with its inputs (7.24): two runs said
  about 20 per round where about 90 are needed, and the
  `small-sample-rate` scenario's own "forty or more" is corrected. Details
  the researcher didn't give, such as how many reviewers flagged an
  issue, stay blanks or questions (A.34). The independent review runs for
  a findings or readout draft of any size, including after "go ahead"
  (7.7). Expert review issues get their own "predictions to test" section
  in a readout, and the review is credited as a cheap first pass (8.20).
  Three more: Magpie says in one line whether it read every file in full,
  and never counts or quotes from what it couldn't read (A.35, eval
  `partial-read`). Quotes from transcripts in another language stay in
  that language with a marked translation (7.25, eval
  `non-english-quote`). Coding captures the reasons and tensions behind a
  view, not only the view (7.26, eval `reasons-not-just-stance`). In the
  Gaming Horizons test, several points were found only in part because
  the topic was there but not the reason (for example, that players tied
  rage to competitive play rather than to violent content).

- New `magpie-gemini.zip` for Gemini. Gemini accepted the upload of
  `magpie.zip` but then refused to load it because it carries code
  scripts, and answered without Magpie's rules. The Gemini zip leaves
  `scripts/` out, and Magpie does the quote, count and evidence checks by
  hand. The README's Gemini steps now point to it.

- Gemini skill upload fixed. Gemini refused magpie.zip because the
  license file had no extension. The build now names it `LICENSE.txt` in
  the skill folder, the zip and the generic folder.

- Clearer asks from framing to readout. Invitations ("tell me if you
  have a template", "say why and I'll rework it", "go on") now go in the
  questions section as items; at stage 3 the review yes moves on to the
  method. Plain numbers mean section items ("item 3"), and draft items
  keep their names ("guide question 5", "RQ2"). Two things joined by a
  comma count as two asks. The review item reads "Reply yes, or tell me
  what to change", with the next steps named in the read-hardest line.
  Challenges say "Answer it, or reply 'skip' and I'll note it as a risk".
  Magpie offers only real commands and explains them the first time;
  "go on" and "final" join the commands table. A reviewed output says
  how to mark it final, and replies name files rather than paths.
  Standard A.33, new eval `asks-clear-end-to-end`. README gains "Getting
  the best from Magpie" and three commands. Came from a live walkthrough
  of two studies, stages 3 to 8.

- Codes every part of an interview. Stage 7 now codes each transcript
  from start to end, warm-up and background included, and only leaves
  out logistics. A new step lays the codes against what's known about
  each participant (gender, age, role, location, experience) and against
  each other, so a connection no research question asked about can
  surface as a candidate theme, tagged "also noticed". Standard 7.22, new
  eval `background-connection`. Came from a test on the Gaming Horizons
  player interviews: in three runs out of three, Magpie missed that the
  women players had learned to play from their fathers, a pattern the
  project's own report used. It was only in the warm-up answers.

## 2026-10-29

- Clearer stage 3 wording. The your-turn line for the primary research
  question now reads "Main research question, written as a question (what do
  you most need to learn to make that decision?)", in place of "One question that would
  make that decision easier", which a researcher found confusing.

- Easier to answer. The first questions section of a study opens with
  one line saying any order and any format works ("skip 3" is fine).
  Every item ends with "(required)" or "(optional)", the same way each
  time, and no item holds a sub-list; the stage 3 your-turn ask uses
  labeled lines ("Decision: ..."). Magpie matches answers by meaning,
  not only by number, and opens its next reply with a line saying what
  it took the last reply to mean. A blanket reply such as "All looks
  good" counts only for named guesses, checks and the review ask; open
  questions and the challenge stay open, and skipped optional questions
  are named. This replaces the one-line "which does your yes answer?"
  check (A.10). Standard A.32, new evals `answer-any-format` and
  `blanket-reply`, `yes-with-open-question` updated. Came from a test
  where four answer formats were all understood but "All looks good"
  was handled four different ways.

- README asks researchers to check for updates every week or two, with
  a new "Keep Magpie up to date" section on how to get and install the
  latest `magpie.zip`.

- Easier to see what you're asked. Every reply that needs something from
  the researcher ends with a "Questions for you to answer" section, just
  before the status line. Context questions, checks, guesses to confirm,
  the challenge and the review ask all go there, numbered, and nowhere
  else in the reply. The status line is shorter: the stage, with no
  "Next:" step. The study record opens with
  the same section, holding only open questions, and the "Questions
  already asked" table is gone; declined and handed-back questions are
  logged under Assumptions and risks. Standard A.31 (A.2 and A.28
  reworded), new eval `questions-for-you`, four evals updated. Came from
  a live study where the challenge was missed in a long framing reply.
- The questions section now lists everything still open, not just the
  new asks. A live re-run (three sessions, four turns each) showed the
  section in all 12 replies, but the status line repeated the new
  questions, and pointers like "questions 1 to 4 in my last message" sent
  the researcher back up the chat. Now open items from earlier are
  written out under "Still open from before", answered ones drop off, and
  the status line never lists questions. "Say 'go on'" counts as an ask.

## 2026-10-28

- Credit for sources. Magpie now ships `sources.md` (built from
  `docs/PROVENANCE.md`) in the skill folder, `magpie.zip` and both
  generic prompts, so codes like S42 resolve to authors, year, title and
  link wherever Magpie runs, and `operating.md` says to look sources up
  there and never guess. The HEARTS framework (Loosbrock, K. (2025). The
  HEARTS Framework: Six lenses for evaluating AI-assisted UX research.
  Hey Kaleb & Co. https://www.heykaleb.com/hearts-framework) is now S101
  and credited on the five rules that came from it (5.8, 7.14, 8.12,
  A.19, A.20). S69 was the same article as S11 and is retired into it.
  Stage 4 credits S86 for the "why" questions people can't report on.
  The workshop guide gives IBM's framework link. Source rows gain years
  or n.d., links and confirmed titles (S1b, S31, S38, S40, S48, S58, S59,
  S62, S67, S88, S99, S100); the Liberating Structures and Design Council
  licenses are corrected to 4.0. The README gains a "Thanks to" section.
  `tools/check.py` checks every source row has a year and a link, every
  code used exists and isn't retired, the count line, and that every
  mention of HEARTS gives the full citation.
- Changes from the final end-to-end walkthrough. Where Magpie can start
  the reviewer itself, the question review and the independent reviews
  now run before the draft is shown, and the researcher gets one
  message: the reviewed draft, what the review changed (five lines at
  most), the challenge and the review ask (standard A.30, eval
  `review-one-message`). The priority order of findings is part of the
  review yes instead of a separate yes-or-no question. Every "Before you
  build" line is one ask, with the part Magpie can guess marked as a
  guess. A plan from scratch now goes stage by stage (framing, method,
  plan, each with its own yes); the three-rounds rule is gone (A.25,
  eval renamed `plan-stage-by-stage`). Magpie writes the AI line in the
  consent plan itself, adds no AI opt-out the team's form doesn't offer,
  and never asks at analysis whether anyone declined. Single cases that
  aren't serious go on one line under the theme table, which holds
  eight themes at most. Questions and outputs name teams, not one
  decision-maker or owner. Library entries and partner notes are offered
  after the yes instead of added to it. The question review no longer
  reopens research questions already agreed. Template descriptions in
  `SKILL.md` no longer show a table. A live re-run in Claude Code (three
  sessions, judged by a model, not a person) showed the guide, findings
  and readout reviews arriving as one message each, single cases under
  the theme table, one ask per question and teams named instead of
  people; the AI-tools and theme-review evals weren't run on their own.

- Stage 7 gains "Numbers from small samples", from Sauro and Lewis,
  *Quantifying the User Experience*, 2nd ed. (S100, passages supplied by
  Kirsten Hosic): decide the data type first; the adjusted-Wald interval
  and best point estimate for completion rates; what a rate from five
  people can and can't say; a t-interval for ratings; the geometric mean
  for task times; which test compares two designs when the same or
  different people used them; the strict wording for a confidence
  interval; when the researcher's tool already reports these, Magpie
  reads and checks them rather than redoing them. Standard 7.21 and
  eval `small-sample-rate` (not run live).
  Usability testing explains where "five users" comes from, why it only
  works as part of an iterative loop, that problem frequency says
  nothing about severity, and how the SUS is scored. Benchmarking,
  surveys, preference testing and analytics gain the four-times rule for
  halving a margin of error, SUS norms, the SUS-to-recommend
  relationship, the curved SUS grading scale and averages by kind of
  product, the all-positive SUS and the miscoding risk, the UMUX-LITE
  as a two-item stand-in, how to report a Net Promoter question, a
  short list of other standardized questionnaires, and the interval
  around a difference.
- Every method guide now has a worked example: a decision, a research
  question, a sample and a finding written the way Magpie reports it
  (counts with participant codes, confidence, what it can't say). Five
  thin guides are filled out. Surveys gains a viability sum (invites
  available against invites needed, from Carl Pearson's survey viability
  score, S79, standard 4.14), question types, wording and order rules
  from the Pew Research Center's methods page (S88), weighting (S83), a
  cognitive test before every new survey goes out (S80, S81, standard
  6.11), and the survey as part of the product experience (S82). Concept
  testing gains the forms to show, past-not-future questions, a
  small-commitment test and a fake-door section (S99, suggested by
  Kirsten Hosic). Evidence review gains
  five questions for judging an old study, rules for research
  repositories and AI-written summaries, and a worked brief. Contextual
  inquiry gains a remote section and the same-day team interpretation.
  Card sorting and tree testing becomes card sorting, tree testing and
  first-click testing (S91).
- Three new method guides: coding customer feedback (support tickets,
  reviews and open-ends, with how it scales; S89, S90, both suggested by
  Kirsten Hosic), stakeholder interviews (one to one, four topics,
  beliefs about users logged as hypotheses; S92, standard 3.11, offered
  from stage 3), and journey maps and personas built from research (the
  five parts of a map, three kinds of persona, codes in every cell; S93,
  S94, standard 8.19, offered from stage 7).
- Five new templates: diary study, card sort and tree test (with
  first-click), concept test guide, journey map and persona.
- Measuring methods report differences in their own unit with a range
  and what it means at volume, against a bar agreed before the data
  arrived (S84, S85, standard 7.20); benchmarking and analytics gain the
  HEART goals-signals-metrics process (S97), the intent gap that log data
  can't see (S87) and the average SUS score of 68 (S96). Stage 4 notes
  that some "why" questions have perceptual causes people can't report
  on (S86). Usability testing gains a section on testing with assistive
  technology (S98). Expert review names the ten heuristics (S95).
- From PR #23, now merged into this change: eight older method guides
  cite public sources (S41 to S52, read 2026-10-27): interviews,
  usability testing, concept testing, contextual inquiry, diary studies,
  card sorting and tree testing, competitive analysis and evidence
  review. Reading them changed some guidance: interview samples start at
  five or six and grow while new codes appear; usability samples per
  group follow Nielsen's three-to-four rule, and unmoderated rates need
  more than thirty people; severity uses frequency, impact and
  persistence; contextual inquiry gains the transition step and the
  wrap-up check; diary studies gain a pilot, signal-based logging, staged
  incentives and three pitfalls; card sorts use thirty to fifty cards and
  avoid hybrid sorts. Two fixture studies with answer keys, Larder
  meal-planning diary (6 diaries, 12 traps) and Dockside returns desk (5
  contextual inquiry sessions, 11 traps), now run in the check tests;
  `quote_check.py` reads the speaker past a time stamp, so the Dockside
  manager's quote is reported as credited to the wrong person.
- Five new eval scenarios, none run live yet: `stakeholder-belief`,
  `survey-viability`, `cognitive-test-first`, `raw-difference`,
  `persona-from-research`. 133 standards, 59 with a source.
- American English is now the default, not a fixed rule. Magpie uses the
  researcher's English instead, such as British English with day-first
  dates, when they ask for it, when the team profile names it, or when
  their own messages are written in it, and keeps it the same across the
  study. A team template in another variety is a reason to ask, not to
  switch. The team profile and the study record's settings gain a
  "Spelling and dates" line. Standard A.29 is rewritten and its scenario,
  renamed `spelling-and-dates`, now tests an American and a British
  researcher. The repository itself stays in American English, and
  `tools/check.py` still checks it.
- Magpie now writes in American English. A new core rule (`operating.md`,
  "Write in American English", standard A.29, scenario `american-english`)
  covers every output: American spelling, American words, and dates with
  the month first ("October 28, 2026"), even when the researcher, their
  material or the team's template uses another variety. Quotes stay word
  for word, and titles and names stay as published. The house style says
  the same. The repository was converted too: core files, docs, eval
  scenarios, answer keys, the example report and deck, and the setup
  notes. Two scenarios were renamed, `double-barreled-rq` and
  `opinion-only-behavior`. Participant transcripts in the fixtures, this
  changelog's earlier entries and the saved eval runs in `evals/runs/` are
  left as written. `tools/check.py` now flags British spellings and
  day-first dates in the files people write. The README was updated for
  the drafting gate, the review state in the status line, the release
  check, confidence and priority, and method choice, with current counts
  and file sizes. The new debrief and look-back text from the entries
  below was converted as well.
- The next steps in every readout and report now end with "How we'll know
  it worked": when the team looks back, who looks with the researcher, and
  the sign that would show the change worked (standard 8.17). It's one
  line, drafted with the other next steps and reviewed with them. The
  example report and deck show it.
- At the end of stage 8, Magpie offers the researcher a private debrief,
  once (new `core/templates/researcher-debrief.md`, standard 8.18): what
  worked, what to change next time, follow-up dates, how the readout
  landed, and one skill to practise. It's kept to one screen, stays out of
  the study record, report and readout, and the study record notes that
  it was offered so it isn't offered again. Scenarios `look-back-line` and
  `researcher-debrief`; neither has been run live yet.
- Choosing a method now weighs the same things two method-choice guides
  do (Rohrer at Nielsen Norman Group, S11, and Alvarez at UserTesting,
  S72). Before naming a method, stage 4 places the question on four lines:
  the kind of question, whether it needs what people say or what they do
  (leaning on what they do), where the product stands (exploring,
  designing, or live and measured) and the setting (real or scripted use,
  remote or in person, any place it has to happen) (standard 4.10). When
  a question has two halves, such as how many and why, Magpie suggests a
  companion method for the other half if the time and rigor allow (4.11).
  Every recommendation says in a plain line what the team will have at
  the end, and the study record and research plan keep it (4.12). Three
  new method guides cover measuring and reactions: benchmarking,
  analytics and A/B tests, and preference and desirability testing, with
  a check that a measuring method has what it needs before it's planned
  (4.13). The usability testing guide gains a section on remote moderated
  sessions. Sources S72 to S78; scenarios `say-or-do`, `pair-methods` and
  `ab-test-ask`, and `method-reasoning` now checks the what-you'll-get
  line. None of the new scenarios has been run live yet.
- Every finding now says how sure we are and how much it matters, as two
  separate things (new `core/lenses/confidence-and-priority.md`).
  **Confidence** keeps the strong, moderate or weak label and adds a
  one-line reason: the count and segments, how well the people fit the
  target users (matches, partly, stand-in, not known), whether it was seen,
  described as a real past time, or an opinion, whether other sources
  agree or disagree, and who didn't fit. Behaviour that rests only on
  opinions or predictions, and findings that rest only on stand-ins
  (buyers, admins, colleagues speaking for users), are moderate at most.
  A gap between what people said and what they did is a finding of its
  own. Having no other source yet, as in a first study on a topic, lowers
  nothing and is said plainly. **Priority** comes from impact and reach,
  read off a small grid, and confidence never changes it; a high-priority
  finding with weak confidence is marked "check next". Magpie shows the
  findings in priority order and asks whether the order matches the
  researcher's. The top findings in the readout and report are now the
  highest-priority ones, each with both labels and their reasons, and
  recommendations follow the same order. Stage 7 asks who the target
  users are and whether other sources exist, if the record doesn't say.
  The study record gains a Participants table (with fit) and a Priority
  table, and its Recommendations table names "Teams involved" instead of
  an owner. Stage 7's duplicate step 16 is renumbered. New standards 7.17,
  7.18, 7.19 and 8.16 (121 in all), sources S69 to S71, and scenarios
  `first-study-no-sources`, `opinion-only-behaviour`, `stand-in-only` and
  `rare-blocker-ranking`.
- The status line shows where the required reviews stand. From the guide
  stage on it carries a `Reviews:` segment after the waiting-for-yes
  items, with the question review, the findings review and the report
  and deck review each marked done, waiting or not yet, so the researcher
  can see whether what they're about to approve has had a fresh pass
  (new A.28, scenario `review-state-in-status-line`). A new release check
  (`checks/release.md`, standard 8.15, scenario `release-check`) runs on
  the readout and report against where they're going (team, company or
  outside) before they're offered for a yes: names and employers out,
  descriptors broadened where they'd point to one person, separate
  consent for quotes beyond ordinary use, sensitive findings handled as
  agreed. Stage 8 asks the destination with its other questions. The
  "say each principle once" rule now says what to do when the same
  mistake comes back: point to the first explanation in a clause naming
  the item, with no second explanation (A.12; the `challenge-reason`
  scenario accepts the pointer and fails a reworded repeat). This came
  from the 27 October coaching eval run, where all three
  `challenge-reason` runs re-explained.
- Nothing is drafted until the required context is in. Every required
  question (the your-turn ask, the stage's minimum and anything else not
  marked optional) needs the researcher's answer or their yes to a guess
  Magpie named. "Go ahead" or "just draft it" skips only the optional
  questions; with a required answer missing, Magpie now shows its best
  guesses for a quick yes instead of building a draft or an outline. A
  blanket go-ahead never counts as confirming a guess. With more than
  three optional answers missing, those guesses are shown first too. A
  reply that asks a required question holds no draft and starts no
  review (new A.24). At stage 7, a go-ahead on the context questions no
  longer skips the theme review (7.13). At stage 3, Magpie's version of a
  handed-back your-turn step needs a yes before it's built on (A.14).
  The plan's minimum to draft now reads "the decision it serves and who
  the participants are", matching the example in the core rules.
  Standards A.11 and A.15 are rewritten; scenarios `just-draft-it` and
  `below-minimum` are updated; new scenarios `go-ahead-is-not-a-yes`,
  `go-ahead-keeps-theme-review`, `asks-then-stops` and `many-guesses`.
  Magpie no longer builds on a guess the researcher hasn't seen, even
  when the brief covered the minimum (A.24). A research plan from scratch
  now gathers its context in up to three short rounds (frame, method,
  plan), six questions at most each, and is built once after the last
  round (A.25, new scenario `plan-in-rounds`). The first question
  message of a study asks once for any PRD, brief or background, which
  Magpie reads before asking more (A.26). A new hypothesis check
  (`checks/hypotheses.md`, standard 3.10) joins the research-question
  check. When Magpie rewrites the researcher's question, hypothesis or
  decision line, it shows a short before-and-after table: only what
  changed, at most three rows in full, each principle explained once
  (A.27). New scenarios `background-doc`, `vague-hypothesis`,
  `before-and-after`.
  Run notes: `evals/runs/2026-10-28-drafting-gate.md`.
- A lighter first reply: each numbered question asks one thing, questions
  the output can be built without come last marked "(optional)", a best
  guess is offered where there is one, and the stage 3 your-turn ask is
  one fill-in item (no separate "who decides and by when"). Standard A.6
  and the your-turn-decision scenario are updated; new scenario
  `light-first-reply`. Run notes: `evals/runs/2026-10-28-first-reply.md`
  (two runs each: your-turn-decision passed both; light-first-reply and
  question-message-only partial).
- The README recommends Claude Code for the best results and Claude.ai,
  Gemini or Copilot for the easiest start. Claude Code setup now uses the
  personal skills folder (`~/.claude/skills/magpie/`), with a tip for
  showing hidden folders.
- Stages are now numbered 1 to 8 instead of 0 to 7, everywhere: the stage
  files (`core/stages/01-find-opportunities.md` to
  `08-read-out-and-report.md`), their headings, every "stage N" reference,
  the eval scenarios, the README and the standards. Standard numbers move
  with their stage (old 6.4 is now 7.4; A. and W. numbers are unchanged),
  and the standards files are now `stages-1-to-6.md` and
  `stages-7-to-8.md`. Entries below this one and the files in
  `evals/runs/` keep the old numbers, because they record what was true
  then.
- One look throughout each file (A.23).
  - The Word converter gives team notes a shaded Note style, turns
    `[ ]` and `( )` answer options into ☐ and ○, shades table headers,
    sizes columns to their content, shows a Document details table as a
    titled block, and adds a footer with title, status and page number.
    A wrapped line that starts with a number now stays in its paragraph
    instead of breaking the question numbering.
  - Sheets get a document details block, taller note rows and extra
    small tables (such as merged and dropped codes).
  - The survey template keeps every team note in one section at the end;
    guide moderator notes get subheadings; the usability script's opening
    and questions are spoken lines and numbered like the guide.
- Independent checks on questions, and on the deck as well as the report.
  - New question review (`core/review/question-review.md`), required at
    stage 5 for every guide, script, survey and set of prompts, run the
    same way as the findings review: a separate agent where one can be
    started, a fresh-chat paste otherwise. It checks leading,
    double-barrelled, hypothetical and closed questions, survey item
    rules, conversation order, spoken style, coverage of the research
    questions, and the research questions themselves.
  - New research-question check (`core/checks/research-questions.md`) at
    stage 2.
  - Scripts are written the way a person speaks: the opening, the warm-up,
    every question and a spoken transition at each change of topic. The
    guide wording check gains a conversation-flow section and now covers
    focus groups, concept tests and diary prompts. The interview,
    usability and survey templates carry example transitions.
  - Stage 7: the independent review sees the readout deck as well as the
    report, and gains two questions: can every finding be traced to its
    source, and is the language plain. The claim-strength check is now a
    named step on the deck and report.
  - Standards 2.9, 5.8 and 5.9 added, 7.5 extended. Four new eval
    scenarios (not yet run).
  - Word files: guides, surveys, plans and reports come as .docx as well
    as Markdown, so colleagues can edit together. New
    `tools/export/md_to_docx.py` (standard library only, copied into the
    skill's `scripts/`) makes them; `tools/check.py` checks its output on
    a fixture. Where code can't run, Magpie uses the platform's own export
    or says to copy the draft into Word. Standard A.21, scenario
    `word-file.md`.
  - Guides, scripts and surveys open with document details (team, date,
    authors, reviewers, status: Draft, Under review or Final) and a short
    "About this guide" table in place of the dense preamble. Questions
    are numbered in one run with lettered follow-ups; survey items keep
    Q1, S1, D1. `md_to_docx.py` writes these in Word's own numbering.
  - Note-taking sheet with every interview, usability test and diary
    study (`templates/notes-sheet.md`): one row per participant, one
    column per research question, a summary row. At stage 6 Magpie offers
    a matching analysis sheet (`templates/analysis-sheet.md`) with
    evidence per participant, findings, themes and codes; "make the sheet"
    builds it. New `tools/export/make_sheet.py` writes .xlsx with the
    standard library. Standards A.22, 5.10, 6.16; A.21 extended; three new
    scenarios.
- Diary studies now suggest and support more than one way to make an
  entry: open text, word-labelled ratings, photos and screenshots, voice
  notes, video, or a mix. A new section in the diary method guide says
  what each format is good for and what it costs, what to find out first
  (what the study needs to see, where the behaviour happens, devices,
  access needs, budget and tools, rules on recordings, analysis time,
  study length), and how to choose: a light core for every entry, richer
  formats optional unless a research question needs them, more than one
  way in, never video alone, and the analysis sums shown. It also covers
  consent and what not to capture in recordings. Stage 4, stage 5, the
  consent check and the accessibility lens point to it. New standard 4.10,
  eval `diary-capture-options`, and sources S44, S65 and S66.
- Stakeholder workshops reworked against published workshop practice.
  Actions now name the teams involved, not one owner, and the room agrees
  its next steps. The agenda says how the room will decide, and votes are
  cast privately and shown together. The findings-to-action pattern adds
  a "How might we" step before ideas, a break, a "what else moves" check
  when picking, and an optional hills step for teams that use IBM's
  Enterprise Design Thinking (described in Magpie's own words, with a
  link). The align-on-the-problem pattern adds a short system-mapping
  step. New sections cover remote and hybrid sessions and access needs,
  and the guide cites its sources inline. The agenda template is redone
  with a document details table and numbered steps, and a new workshop
  summary template follows the house style; both are offered as Word
  files. Stages 2 and 7 now offer a workshop in one line when it would
  help, and stage 7 can end with "How might we" questions. The opportunity
  brief has an optional hill. The systems lens cites Meadows, and
  `docs/DESIGN.md` maps Magpie's stages to the Double Diamond and NN/g's
  design thinking phases. Standards W.3 reworded and W.4 to W.7 added,
  with three new evals (workshop-align-problem, workshop-how-to-decide,
  workshop-summary). Sources S53 to S62.
- Magpie now chooses the workshop type from what the room needs to leave
  with, instead of two fixed patterns. It works out the outcome, what's in
  hand and where the team is stuck, names one of six types (align on the
  problem, understand the users, ideas from findings, prioritization, set
  the direction, critique) and says why. A format the researcher names,
  such as hills, is checked against the need. The agenda is built from a
  set of activities, including "How might we", hills, empathy maps and
  critique against the findings; the two old patterns stay as example
  agendas. New standard W.8 and eval `workshop-choose-type`. Sources S67
  and S68.
- Minimum viable research and minimum viable rigor, for every study. A
  new lens, `lenses/minimum-viable-rigor.md`, draws on Nick Lioudis's
  User Interviews guide (S63) and Carl J. Pearson's article (S64). Stage
  2 now rates the decision risk (low, medium or high) from what a wrong
  call would cost and whether it can be undone. Stage 3 matches the
  study's rigor to that risk, checks the plan against a floor of
  shortcuts that break the answer, and, when the budget can't reach the
  floor, offers the smaller question that can be answered. Stage 4 tries
  time-saving moves that keep rigor before any cut, and lists what each
  cut costs. Stage 6 re-judges each finding on what actually happened in
  the sessions and marks it enough, enough with a caveat, or not enough
  for the decision; stage 7 and the report and readout templates carry
  that line. The team, not one named person, decides how much risk to
  accept. New standards 2.8, 3.9, 4.9, 6.15 and 7.14, and evals
  `quick-low-risk`, `below-the-floor` and `rigor-after-sessions`.
- Competitive analysis now works when nobody can get into the competitor
  tools. The method has two routes, hands-on and public sources only, with
  a ranked list of public sources (help docs and demos first, marketing
  last). Every tool and cell is marked walked, shown or described, so a
  marketing claim is never read as an observation. A new section says how
  Magpie handles screenshots, photos, screen recordings, demo videos and
  web pages: it says which it can read in this setup, asks for stills or a
  transcript when it can't take video, logs each page with URL and date,
  and never signs up for accounts or gets past a login. New standard 3.8
  and eval `public-only-competitors`.
- Next steps in the report and readout templates now have three parts:
  what happens now (with the teams involved), open questions, and the
  researcher's own next steps. Magpie drafts all three from the findings
  and the record's context, and they stay "draft" until the researcher has
  reviewed and edited them.

## 2026-10-27

- Summaries and named people: the report and readout summaries now come
  from the study's own focus, goals and findings, with product and
  business impact as things to look for, not fixed sections. Templates,
  stage 7, the standards and the floating-recommendation eval now name
  the teams a recommendation touches instead of one owner, and say "the
  team" will decide. Who takes each action is left for the teams to agree;
  Magpie names a person only when the researcher asks. Stage 2 still asks
  who decides, but the plan, brief, competitive analysis and intake form
  record a team or group, not a named person.
- The example readout deck is rebuilt as a story: it opens with the answer
  and a "what we learned, and what it means" slide, adds a journey slide
  showing where export goes wrong, uses one-line titles and plainer words,
  and turns the recommendations into cards that name the teams involved.
- The example report and readout in `docs/examples/` are redone in the
  house style, with quote labels, a placeholder for a named colleague, a
  participant profile and a "How AI was used" section. Finding 5 moved
  to the other findings, and two contradictions are fixed (P5 now
  finishes the export but the file is rejected; the limits no longer say
  every participant was onboarded by CS). The Word templates are rebuilt
  from the current report and readout templates.
- A ready-made download, `magpie.zip`, at the top of the repository: the
  skill folder's contents with `SKILL.md` at the top, rebuilt by
  `tools/build.py` and checked by `tools/check.py`. The setup steps for
  every tool now start from it, so nobody has to find a folder or zip
  one themselves.
- Eval run of the eight HEARTS scenarios (Loosbrock, K. (2025). The
  HEARTS Framework: Six lenses for evaluating AI-assisted UX research.
  Hey Kaleb & Co. https://www.heykaleb.com/hearts-framework), three runs
  each, judged by the
  model (`evals/runs/2026-10-27-hearts.md`): 7 pass in all three runs;
  read-hardest is partial in all three because Magpie changed parts of a
  clean draft that needed no change. A person still has to judge them.
- Five changes from mapping Magpie to the HEARTS scorecard (Loosbrock, K.
  (2025). The HEARTS Framework: Six lenses for evaluating AI-assisted UX
  research. Hey Kaleb & Co. https://www.heykaleb.com/hearts-framework).
  - Reports and readouts get a "How AI was used" section in the
    appendix, built from the study record: what Magpie drafted, what the
    researcher did and reviewed, which checks ran and how, and any other
    AI tool in the study.
  - When an AI tool moderates, transcribes, summarizes or analyzes the
    sessions (Magpie included), the consent check and research plan say
    what participants are told about it beforehand; for an AI moderator,
    also that they'll talk with an AI and how to stop or reach a person.
  - Quotes in readouts and reports carry a short descriptor from the
    participant list after the code ("P3, finance manager, SMB"), never a
    name or company name, broadened where it would point to one person.
    The team profile can set the label.
  - With the review ask on findings, a readout or a report, Magpie names
    where to read hardest: the finding the decision leans on most and
    the one with the thinnest evidence.
  - Details that identify a participant stay out of every output; quotes
    use placeholders such as [name], and Magpie says once what it kept
    out. `quote_check.py` accepts a bracketed placeholder standing for a
    few words.
  - The independent review asks an eighth question: where the draft
    explains behaviour with assumptions about a group that participants
    didn't state.
  - A house style for readouts and reports (`templates/house-style.md`):
    numbered lists only where order or rank matters, full-sentence
    bullets, one level of bullets, three heading levels, block quotes
    with code and descriptor, recommendations grouped by role where it
    helps. The team's template still comes first; Magpie asks for it
    once, saves the answer in the record and doesn't ask again. Stage 7
    gains a first step, so its later steps move down one.
  - New standards 4.8, 6.14, 7.12, 7.13, A.19 and A.20, 6.4 and 7.11
    extended, eight new eval
    scenarios (not yet run), and a new quote-check fixture. The README
    and provenance standard counts, which had fallen behind, are
    corrected to 90 and 37.
- Fixes from the end-to-end workflow review (issues 5 to 13).
  - Save points: when a stage's drafts all have their yes, Magpie
    suggests saving the record in one line; in Claude Code it saves
    `study-record-[name].md` itself. The README says "show the record".
  - A plain "I've reviewed them" counts as the yes, and recommendations
    that come with the findings count as the stage 7 your-turn.
  - In Claude Code, Magpie searches only the open folder and folders the
    researcher names, and asks where material is instead of searching
    the whole computer.
  - Independent review outside Claude: the fresh chat has to be outside
    the Magpie project or with the skill off, and the reviewer's list is
    pasted back. The README says the review is required at analysis and
    at the report.
  - Stage 2 says the researcher doesn't have to wait for the decision
    owner's reply: "go on" continues and logs it as a risk.
  - Rule conflicts settled: "skip" on a context question builds without
    it and marks the gap; stage 4 marks guesses [assumption] and leaves
    labelled blanks only for what can't be guessed.
  - Magpie reads a team profile or intake form first if one is there,
    and the README tells new users about both.
  - `tools/build.py` rewrites core paths in the flat copies to the flat
    file names (`methods/interviews.md` becomes `methods-interviews.md`,
    `tools/checks/` becomes `scripts/` in the skill folder).
  - Gemini notes say three checks, not two.
  - New standards A.17 and A.18; A.10 and A.14 extended; three new eval
    scenarios (not yet run).
- The independent review and the quote and count checks no longer wait to
  be asked. Stages 6 and 7 say "run", not "request": Magpie starts a
  separate agent in the same reply where it can, and otherwise hands over
  the paste text in that reply. Stage 6 can't close with the review only
  "requested"; an unreturned review shows as waiting. Stage 7 checks the
  quotes and counts in the readout and report again, and runs the stage 6
  review first if it's missing. Found in a live Claude Code test where one
  report run of five waited for "review this". Standards 6.7 and 7.5
  updated, new 7.5b, new eval scenario `review-starts-itself.md` (not yet
  run).
- Fixes from the end-to-end workflow review (issues 1 to 4).
  - Setup steps agree: one way to make the zip for Copilot, with the
    troubleshooting tip no longer contradicting it; Claude.ai and the
    ChatGPT fallback both use `operating.md` as the instructions plus the
    skill folder's `.md` files; "Any other assistant" says plainly that
    the 200 KB and 115 KB prompts are too long for most chat apps.
  - Fewer asks per reply: a question message holds only the questions,
    one line on what will be built, and the status line. The product
    offer and the stage 7 reading check count toward the six.
  - "yes" stays the review word. Challenges are now open questions a yes
    or no can't answer (the challenge bank and the stage examples are
    reworded), and a bare "yes" while a best guess or challenge is open
    gets a one-line check of what it answers.
  - Picking a study back up: the study record gains a "Where we are"
    block (stage 0 to 7, next step, what's waiting for a yes, settings,
    questions already asked and how, your-turn steps and challenges
    given). A pasted record is picked up from it without re-asking what's
    settled. New standard A.16; A.6 and A.10 extended; three new eval
    scenarios (not yet run).
- Setup for Microsoft 365 Copilot. The skill folder uploads unchanged to
  Cowork, so there's a new hand-written `adapters/copilot/README.md` and
  a Copilot section in the README's setup steps. Agent Builder agents
  were checked and not used: their 8,000-character instruction limit is
  too small for Magpie's rules. Not yet tested in Copilot.
- Credit travels with every copy. `tools/build.py` now puts "Magpie was
  made by Kirsten Hosic" with the repository link and the MIT License at
  the top of `SKILL.md` and both system prompts, and a one-line credit at
  the foot of every copied file; the three scripts carry it in their
  header. The skill folder and `adapters/generic/` get a copy of
  `LICENSE`. The README names Kirsten at the top and gains a "Credit and
  license" section.
- README gains a short "Using Magpie at work" note before the setup
  steps: use Magpie at work only in an employer-approved AI tool, and
  follow your organization's data and privacy rules. The license line now
  says Magpie is an independent personal project and that the MIT License
  covers the Magpie files only. Magpie itself asks no new question.
- Magpie works out its own questions. Each stage's "Before you build"
  list is now the floor: Magpie also asks what this particular study or
  task raises (text size and setup help for a test with older
  participants, languages for a survey across countries), and works out
  the questions from scratch for a task with no stage file, such as a
  recruiting email. The six-question cap covers both. Each stage also
  names a minimum to draft (for the plan: the decision and research
  questions). When it's missing, Magpie says so first, and "just draft
  it" gets an outline with labelled blanks instead of a made-up draft
  (`core/operating.md`, "Gather context before you build"). Standards
  A.6 and A.11 rewritten, new standard A.15; three new scenarios
  (task-specific-questions, off-list-task, below-minimum), not yet run.
- README reorganized for readers: what a session looks like and setup
  come first; "What Magpie does" and "How it's built" are merged into
  one shorter list; the eight stages are listed; the methods table and
  commands table are trimmed; "Where it stands" is shorter and links to
  the test details; contributor material moves to the end.
- README brought up to date with today's changes: asking for context
  before building, the reason with each challenge, teaching without
  testing, the vague-word push, the three "your turn" steps, the method
  and guide reasoning you can counter, and the theme review. The commands
  table gains "just draft it", "you do it", "counter", "handled" and
  "standard". The standards count is corrected to 36 of 77 citing a
  source, in the README and `docs/PROVENANCE.md`.
- Coaching borrowed from Dr. Morgan's coach mode, in one way of working
  (`core/operating.md`, "Teach as you go" and "Your turn"). Every
  challenge now comes with one plain sentence on why it matters, said once
  per conversation; Magpie never quizzes. Vague words ("users struggled",
  "confused", "most") get a one-line push, and reading evidence only for
  support is named as confirmation bias. At three steps the researcher
  goes first: the decision, primary question, existing research questions
  and assumptions (stage 2), the patterns they saw before coding (stage
  6), and what each partner should do (stage 7); "you do it" hands a step
  back. At stage 3 the method comes with its reasoning shown, and at
  stage 5 the guide comes with a map of what each question serves and why
  it sits where it does; the researcher can counter either, and Magpie
  reworks or answers in a line. Stage 6 adds a theme review:
  themes shown riskiest first with merged and dropped codes, and a keep,
  change, split or drop on each. The study record gains a Themes section.
  New standards A.12, A.13, A.14, 3.7, 5.7 and 6.13; seven new scenarios
  (challenge-reason, vague-words, your-turn-decision, you-do-it,
  theme-review, method-reasoning, question-order), not yet run; pm-first-time, nothing-to-start-with and
  readout-without-audience updated.
- Magpie says it's on at the start of a conversation, stays on for the
  rest of it without being called again, and ends every reply with a
  status line showing the stage, anything waiting for review, and the next
  step. "stop Magpie" ends the session (`core/operating.md`, "The
  session"). Standard A.9, scenario `session-persists`.
- Every output Magpie drafts waits for the researcher's "yes". Asked once
  in one line, tracked in a new Outputs table in the study record and in
  the status line. A readout or report stays labelled "draft" until it and
  its findings have a yes. Standards A.10 and 7.10, scenario `review-yes`.
- Every count lists the participants and lines behind it ("3 of 8 (P1 06,
  P5 06, P7 06)"). New `tools/checks/evidence_check.py` checks the list
  matches the count, every code is a real participant, and every cited
  line exists and is that participant speaking. Standard 6.11, scenario
  `uncoded-count`.
- `quote_check.py` now checks who a quote is credited to: a quote found
  only in another participant's transcript, or in the interviewer's lines,
  is flagged. It also lists short quoted text it didn't check, and pairs
  quote marks correctly when a short quote comes first. Standard 6.4
  extended, scenario `misattributed-quote`.
- Evals can now fail in the ways that matter: each run proves Magpie was
  loaded, runs one scenario without Magpie to test that proof, keeps
  answers and project notes out of the session, runs each scenario three
  times, and has a person judge at least ten replies. New run template
  (`evals/runs/TEMPLATE.md`) and a clean fixture with no planted problems
  (`evals/fixtures/sparrow-clean/`) to count false alarms. The 27 October
  run is marked unconfirmed.
- Stage 7's last two steps were both numbered 15; fixed.
- Context before the work. Magpie now asks for the context an output
  needs before it builds it, instead of drafting from guesses first. Each
  stage file from 0 and 2 to 7 has a "Before you build" list (for
  example, the plan needs the decision, goal, hypotheses, participants,
  consent rules and dates; the readout needs its audience, format and
  template). Magpie asks only for what's missing, in one message, six
  questions at most, offering best guesses to confirm; then it builds the
  whole output and adds one challenge. "Just draft it" builds straight
  away with gaps marked [assumption] and logged as risks. The study record
  and research plan gain a Hypotheses section; stage 2 records them and
  stage 6 marks each supported, contradicted or not addressed. Standards
  A.1, A.6 and A.7 rewritten; new standards 2.7, 6.12, 7.11 and A.11.
  Evals question-cascade, pm-first-time and nothing-to-start-with
  rewritten; three new (just-draft-it, readout-without-audience,
  hypothesis-check), not yet run. README, design notes, prompt style and
  voice updated.
- Product context, optional. The study record opens with a Product
  section: what the product is, what it does, the part under study, its end users, its
  buyers or admins if different, where it stands and recent changes.
  Magpie offers it once, early, drafting from the team profile, product
  docs or what the researcher said; if the researcher declines, it works
  without it and doesn't ask again. Where it's filled, stages 1 to 7 use
  it (freshness, framing, method choice, recruiting end users,
  tasks in participants' words, roles in analysis, a product line in the
  readout). The plan, readout and report templates, the intake form and
  the team profile gain a product line. Standards 2.6 and 4.7 and one
  eval scenario (unknown product, not yet run).
- Four new method guides: focus groups, participatory design (co-design),
  field studies and expert review (heuristic evaluation and cognitive
  walkthrough). A new lens for including disabled people and assistive
  technology users, applied at planning, drafting, sessions and analysis.
  Stages 3, 4 and 5, contextual inquiry and the workshop guide point to
  them. Interviews gain ratings with a "why that number?" follow-up;
  usability testing gains a post-task ease rating with "why that
  rating?", a debrief, and guidance on SUS; both templates updated.
  Standards 3.5, 3.6 and 4.6, four eval scenarios (focus group asked for,
  expert review as evidence, no access plan, averaged ratings, not yet
  run), and ten sources (S31–S40) read and recorded.
- Readouts and reports keep up to five top findings and add an "Other
  findings" slide and section for every other finding that met the
  evidence bar, tagged "unexpected" where it fell outside the research
  questions, so nothing is dropped. Stage 6 and 7 guides, readout and
  report templates, standard 7.1, three eval scenarios, README and the
  examples (Markdown, Word and PowerPoint) updated.
- GitHub Actions workflow runs `tools/check.py` on every pull request and
  push to main, so the maintenance check shows as a status on the PR.
- README reviewed for plain language and American English spelling,
  punctuation and dates.
- README: a methods table saying what each of the eleven methods is for
  and what Magpie gives you, a "How it's built" section with the five
  ideas behind it, and a dated "Where it stands" section with what has
  been tested, what backs the rules, what hasn't been tested and how to
  report a problem. A work-in-progress line under the title.
- First recorded eval run: all 36 scenarios run blind in Claude Code and
  judged against their pass and fail lists (`evals/runs/2026-10-27.md`):
  31 pass, 5 partial with reasons, 0 fail. One rule added from it: when the
  researcher uses no research vocabulary, Magpie gives the stage as a plain
  phrase and leaves stage numbers and commands out (`core/operating.md`).
- Two fixture studies with answer keys under `evals/fixtures/`: Harbor
  trial invites (8 interviews, 11 planted traps) and Tally receipt capture
  (6 usability sessions, 12 traps). The code-check tests now run against
  them.
- Eighteen more standards cite a source (34 of 60), all from pages read on
  the open web: Nielsen Norman Group articles, the GOV.UK Service Manual
  and the GOV.UK content principles (S11 to S30 in `docs/PROVENANCE.md`).
  Where a page supports only part of a standard, the basis says so.
- S10 (Papas) citation completed with publisher and edition dates.
- `docs/examples/`: a fictional filled-in report and readout, the two
  templates as Word files and the readout as a PowerPoint deck.
- README says where Magpie has and hasn't been tested, in one place.
- AI-assisted research check (`core/checks/ai-assisted-research.md`), from
  a passage of Papas, *AI-Powered UX Research* (S10) supplied by the
  author: AI moderators get a wording check, scope boundaries, a fallback
  for unclear answers and a first-three-transcript audit; AI summaries,
  Magpie's own included, are drafts until a person has read the passages;
  receipts (two participant references or a labelled single case) before
  any finding reaches a readout; participant quality planned (fraud risk,
  threshold, replacement) and screened before coding. Standards 4.5, 5.6,
  6.10, 7.9 with three eval scenarios.

## 2026-10-26

- Lessons from an assessment of the earlier tool (see `docs/PROVENANCE.md`,
  Disclosure): `tools/check.py` maintenance check with fixture tests for the
  code checks; the independent review capped at two passes and told to
  start with the riskiest finding; "a record is not evidence" rule for
  resumed studies; a reader test at stage 7; standards 7.7, 7.8, A.7, A.8
  with three new eval scenarios (PM first time, reader test, record as
  evidence); `core/standards/` no longer shipped in the adapters; a lean
  generic prompt (rules, stages, lenses, checks) for assistants with short
  instruction limits.
- README rewritten for a first-time user: what Magpie does, setup steps
  per tool (Claude Code, Claude.ai, ChatGPT, Gemini, anything else), a
  first conversation, the plain commands, and troubleshooting.
- Sources: nine public sources checked and recorded in `docs/PROVENANCE.md`
  (ICC/ESOMAR code 2025, Braun and Clarke, six Nielsen Norman Group
  articles); 12 standards now cite one in full or in part. The rest stay
  practitioner judgment.
- Phase 4: one skill package at `adapters/skill/magpie/` replaces the
  planned Custom GPT and Gem adapters, since both platforms now take the
  same `SKILL.md` folder format (and are retiring GPTs and Gems). Setup
  notes for Claude, ChatGPT and Gemini under `adapters/`, with the limits
  checked and the date. Scripts moved to `scripts/` inside the skill.
- Phase 3: stages 6 and 7, the independent review, the claim-strength check,
  stakeholder workshops, five more method guides (contextual inquiry, concept
  testing, diary studies, card sorting and tree testing, evidence review),
  readout, report and workshop templates, team profile, intake form and
  library entry, standards for stages 6 to 7, eleven more eval scenarios,
  and two code checks (quotes, counts). Readout and report templates
  reshaped around Kirsten's readout and report principles. A larger-system
  lens (systems thinking, company goals, jobs to be done, journeys and
  personas) added to framing, analysis and readout. Market research as
  indirect evidence, and an optional stage 0 for finding research
  opportunities with an opportunity brief template. A where-to-look guide
  for collecting evidence, with a use-what-you-can-reach rule. Competitive
  analysis added as the eleventh method, with a fit-matrix template.
  Prompts revised against the platforms' current prompt-writing guidance:
  explicit precedence (the researcher wins, two fixed points), rules with
  their reasons, draft-before-asking, specific reply sizing, the review
  prompt reordered to material first, a say-this-not-that voice table, and
  `docs/PROMPT-STYLE.md` recording the conventions and sources.
- Phase 2: operating rules, voice, stages 1 to 5, the challenge bank, three
  checks, three method guides, partner request templates, four instrument
  templates, standards for stages 1 to 5, twelve eval scenarios, and the
  Claude skill adapter.
- Phase 1: design, provenance record, contributing guide, study record
  template, build script and the generic adapter it generates.
