# How to use Magpie

This page explains how Magpie works and everything it can do. To set it up,
start with the [README](../README.md#set-up-in-3-steps).

## What makes Magpie different

- **It finds what a quick AI summary misses.** Ask an AI for themes and
  you often get what you could have guessed: "users want it faster."
  Magpie reads every line, notes why people feel the way they do, and
  keeps the people who disagree and the strongest quotes in view.
  [How analysis works](../core/stages/07-analyze.md)
- **It asks for your view before it gives its own.** An AI's first
  answer can steer your thinking. At seven key steps, such as picking
  the method or naming the patterns you saw in your sessions, you go
  first. When your version has a problem, Magpie points to it and gives
  you a hint, and you redo it before it offers its own. You also decide
  whether to keep, change or drop each theme before any findings are
  written. [Where you go first](#your-turn-where-you-go-first)
- **It shows where every finding came from.** Each finding names the
  participants and quotes behind it, so you can check it in seconds.
  A second, separate AI reviews the findings before you share them.
  [Can I trust it?](TRUST-AND-PRIVACY.md#can-i-trust-it)
- **It stays with you for the whole study.** You don't need a different
  prompt for each task. Magpie keeps a running record of your study, so
  your analysis still ties back to the decision the study was for. Start
  at any stage, even with finished transcripts.
  [The stages](#the-stages)
- **It tells you how sure it is.** Each finding says how strong the
  evidence is, how much it matters, and whether it's enough for the
  decision your team is making. [What you get](#what-you-get)
- **It helps you show what your research changed.** At the end of a
  study, it drafts a row for your impact log. Later, it helps you
  gather the evidence. [What you get](#what-you-get)
- **It's free and works in the AI tool you already use.** Claude,
  ChatGPT, Gemini or Copilot. Magpie itself sends nothing anywhere.
  [Privacy and security](TRUST-AND-PRIVACY.md#privacy-security-and-personal-details)

**An example.** This one is made up, to show the difference. Ten people

## Your first study, step by step

Once Magpie is set up:

1. **Make a folder for the study** (agent tool only). Put in what you
   already have: a brief, notes, past research, transcripts. Open that
   folder in your agent tool, so Magpie can read it and save its work
   there.
2. **Say what you're working on, in your own words.** One or two
   sentences is enough, for example: *"A PM wants to know if we should
   build an onboarding checklist. Deadline is two weeks."* or *"Here are
   eight interview transcripts. Help me find what matters."* In a chat,
   upload or paste what you have in the same message. If Magpie doesn't
   start, say "magpie".
3. **Answer its questions.** Magpie says which [stage](#the-stages) it thinks you're at
   (tell it if that's wrong), then asks up to six short questions under
   "Questions for you to answer". The list starts by saying how many
   there are and which are required. A line each is enough, and you can
   skip the ones marked optional. The more you share at the start, such as a
   brief or past research, the fewer questions it asks.
4. **Read the draft, then say "yes".** Nothing counts as done until you
   do. Start with the points marked "read hardest": where the decision
   leans most and the evidence is thinnest. If you'd do something
   differently, say what and why, and Magpie reworks it.
5. **Take your turn.** At seven points you go first, such as framing
   the problem, picking the method, spotting patterns in the data, and
   deciding what each team should do. Use your own words. That thinking is what makes the work
   yours. Say "you do it" to hand a step back.
6. **Keep going, one stage at a time.** A study takes many messages.
   The status line at the end of each reply shows Magpie is still on and which stage you're at. Say "stop Magpie" when you're
   done.
7. **Save your place.** Magpie keeps a study record: a running summary
   of your decisions, questions and findings. Bring it to a new
   conversation to carry on. See
   [Pick up where you left off](#pick-up-where-you-left-off).

**Tip:** a small study you've already finished makes a good first try.
You'll know the answers, so you can see how well Magpie does.

## How Magpie works

Magpie works with you on a whole study, over many messages. It asks you
questions, drafts the work, and waits for you to check it before moving
on.

### Your turn: where you go first

At seven steps, Magpie asks for your view before it shows its own,
because its first answer could steer yours:

1. **Framing the study:** the decision, the main research question, the
   questions your team already has, and the assumptions it's making.
2. **Testing your team's beliefs:** for the three hypotheses that matter
   most, what you'd expect to see if each one were wrong.
3. **Choosing the method:** which method you'd pick, and why.
4. **Before analysis:** the patterns you saw in your sessions.
5. **When you review the themes:** what would prove the key ones wrong,
   and what else could explain them.
6. **In the readout:** what each team should do about the top findings.
7. **In an impact check:** what you think your research changed.

If your answer has a problem that would change the result, such as a
research question that can be answered yes or no, Magpie doesn't
rewrite it for you. It names the problem, gives you a hint, and asks you
to try again once. After that, it shows its own version and why. If
you'd rather Magpie went first, say "you do it".

### What Magpie is: one skill that brings in agents

A **prompt** is one message you send an AI tool, and it applies only to
that request. Magpie isn't a prompt. It's a **skill**: a saved set of
instructions and reference files that you add to your AI tool once.
After that, the tool follows Magpie's process whenever you ask for help
with a study, so you never have to explain how you work. It's one skill
with many parts: a guide for each stage and method, checklists, and a
few small programs that check quotes and counts. In an agent tool,
Magpie also brings in **independent checker agents** to check its
drafts. More on that below.

Magpie is one skill on purpose. The steps share one set of rules and
one study record, so your guide still ties back to your research
questions and your findings still tie back to the decision. The files
you see inside the skill folder are its parts, not separate skills.

### Why one skill, with independent checker agents

Magpie is a single skill on purpose, and it brings in independent
checker agents where independence matters most. A study is one line of
thinking: the decision shapes the method, the method shapes the
questions, and the questions shape what you find. Keeping it all in one
place means nothing gets lost between steps, and you work with one
research partner.

But whoever drafts something can't check it with fresh eyes. So at three
required points, Magpie brings in an **independent checker agent**: a
separate AI that sees only your raw material and the draft, never the
conversation behind it.

- **Before you talk to participants:** the questions in your guide or
  survey.
- **After analysis:** the findings.
- **Before you share:** the report and the readout deck.

The checker doesn't know what anyone hoped to find, so it can only go by
the evidence. It checks that each finding matches the evidence, lists the
participants whose answers went against it, recounts the numbers, and
flags questions that push people toward an answer. Magpie then checks
each point the checker raises against your material before acting on it, because a checker
can be wrong too. Then you read the result before you say yes. The
checkers make Magpie's work easier to trust, not automatically right
(see [Can I trust it?](TRUST-AND-PRIVACY.md#can-i-trust-it)).

In an agent tool, Magpie starts the checker agent on its own, and small
programs also match every quote to its transcript and recount every
number. A chat can't start a separate agent, so you play that part:
Magpie gives you the text to paste into a new chat, and you paste the
result back.

### Which kind of AI tool to use

Where you add Magpie changes how much of the checking it can do for you.
There are two kinds of AI tool:

- **A chat**, such as Claude.ai, ChatGPT, Gemini or Copilot, in a web
  browser or app. It works with what you paste or upload into the
  conversation.
- **An agent tool**, such as Claude Code, OpenAI Codex, Gemini CLI or
  OpenCode. It's the same kind of AI, but it can take steps on its own.
  It can open and save files in a folder you choose, run small programs,
  and start a checker agent. You talk to it in plain words,
  and it asks before it changes anything.

**Magpie works best in an agent tool**, because there it can use all of
its files and run its own checks:

| | Agent tool | Chat |
| --- | --- | --- |
| Quote and count checks | Done by a small program | Done by reading, which is less reliable |
| Independent checker agent | Starts on its own | You paste the draft into a new chat and paste the result back |
| Word and Excel files | Saved to your folder | Made by the chat if it can, or you copy into Word |
| Study record (a running summary of your study's decisions and findings) | Saved and kept up to date for you | You copy it into a document |
| Setup | A few more steps, which it can do for you | Upload a file and go |

A chat is a good way to try Magpie out, and it works well for planning
a study and drafting a guide. The extra checks matter most when you
analyze data and write the report, because that's where a wrong quote or
count is most likely to slip through. You can start in a chat and move
later without losing your work.

Each AI company uses these words a little differently. ChatGPT calls a
saved set of instructions a GPT. In Copilot, "agent" can also mean a
saved set of instructions, like a skill. If a word in your tool doesn't
match this page, ask the tool what it means.

## How Magpie helps your product team

Research is worth doing when it helps the team make a better decision.
A good report isn't enough on its own. The team also needs to know what's
already been learned, what nobody has asked yet, and who else should be
involved. Magpie builds that thinking into every study.

- **It looks beyond this one study.** Before you start something new,
  Magpie checks what your team already knows. When nobody has asked for
  research yet, it helps you find questions worth asking: where a user
  need, a company goal and a market signal line up.
- **It brings in the right people early.** When the team doesn't agree
  on the problem, Magpie suggests short stakeholder interviews or a
  workshop. It also drafts messages to other teams, such as analytics,
  support and sales, asking for data a study can't give you, like how
  common a problem is.
- **It turns findings into action.** Recommendations name the teams they
  affect, and next steps say how the team will know a change worked.
  Who does what is left for the team to agree together.
- **It helps research leads keep studies consistent.** A
  [team profile](../core/team/team-profile.md) tells Magpie your team's
  goals, rules and report template once, so every study starts from
  them.
- **It helps researchers at every level.** If you're newer to research,
  Magpie explains the reason behind each suggestion in plain words. If
  you're experienced, it questions each draft to make it stronger.
  Either way, you can push back.
- **It gives the team findings it can check.** Every finding shows where
  it came from, and an independent checker agent reviews the work before
  it's shared.

For everything Magpie makes, see [What you get](#what-you-get).

## What you get

- **The right method for the question.** Magpie checks whether you need
  to hear what people say or see what they do, and tells you up front
  what you'll have at the end.
- **Coaching as you go.** After each draft it asks the one question most
  likely to improve it, and says why. It asks what vague words like
  "confused" or "most" really mean, and asks follow-up questions when an
  answer is unclear or clashes with another. Every draft comes with "How
  I built this": the main choices Magpie made and why. You can push back
  on any of it.
- **Honest about how sure it is.** Each finding is labeled strong,
  moderate or weak, and ranked by how much it matters. With small
  samples, it gives a range rather than one number and says what a
  handful of people can and can't tell you.
- **A second look before anything goes out.** An independent checker
  agent reviews guides, surveys, findings and reports for leading
  questions, findings the data doesn't support, and unclear language.
  Before a readout or report is shared, Magpie also checks that nobody
  can be identified.
- **Files your team can edit.** Word files for guides, surveys, plans and
  reports, and Excel sheets for notes and findings.
- **Readouts people will read.** Up to five top findings first,
  recommendations that name the teams they affect, and next steps that
  say how the team will know a change worked.
- **Help showing your impact.** At the end of a study, Magpie can draft a
  row for your own impact log. Later, say "impact check" and it helps you
  look back at what your research changed, gather the evidence, and draft
  questions to ask your team. It can also help you write an impact story
  for a review or promotion. It uses Carl J. Pearson's three levels of
  impact: what you did, what changed because of it, and the business
  results. It pushes back when a claim goes further than the evidence,
  and it never adds a number nobody gave you.

## The stages

Magpie works in eight stages. It tells you which one you're in, and you
can start at any of them or go back (say "back to stage 4"). Knowing them
helps you tell Magpie where you are.

1. Find the opportunities, when nobody has asked for research yet
2. Check existing evidence
3. Frame the problem
4. Choose the approach
5. Plan the study
6. Draft the guide or survey
7. Analyze
8. Read out and report

## Methods it covers

Tell Magpie what you're trying to learn and it will suggest a method, or
name one yourself. Each method guide includes a worked example, so you
can see what good looks like.

| Method | Use it to learn | What you get |
| --- | --- | --- |
| [Interviews](../core/methods/interviews.md) | How people do something, why, and what gets in the way | Plan, interview guide, themes with counts |
| [Usability testing](../core/methods/usability-testing.md) | Where and why people struggle with a design | Test script with tasks, problems ranked by severity |
| [Surveys](../core/methods/surveys.md) | How common an attitude, behavior, or need is | Survey draft, analysis plan, small-sample warnings |
| [Contextual inquiry](../core/methods/contextual-inquiry.md) | How real work happens in its real setting | Plan, observation sheet, workflow map |
| [Concept and value testing](../core/methods/concept-testing.md) | Whether an idea solves a real problem, before it's built | Session guide, patterns in reactions |
| [Diary studies](../core/methods/diary-studies.md) | Behavior over days or weeks, as it happens | Entry prompts, exit interview guide, themes over time |
| [Field studies](../core/methods/field-studies.md) | How people work in their own setting | Observation guide, rules for observers |
| [Focus groups](../core/methods/focus-groups.md) | What a group of people want, in their own words | Fit check, discussion guide, analysis |
| [Participatory design](../core/methods/participatory-design.md) | What matters to people, from what they make | Session plan with a making kit, themes |
| [Expert review](../core/methods/expert-review.md) | Likely usability problems, before users see the design | Review plan, issue list labeled as predictions |
| [Benchmarking](../core/methods/benchmarking.md) | Whether the experience is getting better, against a set point | Measures, comparison point, a plan you can repeat |
| [Analytics and A/B tests](../core/methods/analytics-and-ab-tests.md) | What people do in a live product, and which version does better | Data request, test plan with guardrails, what it can't say |
| [Preference and desirability testing](../core/methods/preference-and-desirability.md) | How a design looks and feels to people | Versions or word list, questions, counts with reasons |
| [Card sorting, tree testing and first-click testing](../core/methods/card-sorting-and-tree-testing.md) | How people group and name things, whether they can find them, and where they go first | Card and task lists, findings |
| [Evidence review](../core/methods/evidence-review.md) | What the organization already knows | Evidence log, gaps, one-page brief |
| [Coding customer feedback](../core/methods/customer-feedback-coding.md) | What people write in about, and how that's changing | Code frame, counted themes with their limits |
| [Stakeholder interviews](../core/methods/stakeholder-interviews.md) | What the project is for and what stakeholders believe, before research is planned | Interview guide, success measures, beliefs logged as hypotheses |
| [Journey maps and personas](../core/methods/journey-maps-and-personas.md) | The shape of a journey, or the kinds of user, built from findings | Map and personas with participant codes in every cell |
| [Competitive analysis](../core/methods/competitive-analysis.md) | How other tools solve the same job | Comparison built around the user's job |
| [Stakeholder workshops](../core/workshops/stakeholder-workshops.md) | Agreement on the problem, or actions from findings | Agenda, actions with the teams involved, summary |
| [Finding opportunities](../core/stages/01-find-opportunities.md) | Where company goals and user signals overlap | Opportunity briefs with a decision and the team that would make it |

To see what a finished report and readout look like, open the examples in
[`docs/examples/`](examples/).

## Shortcuts you can type

You never need these: plain words always work. They're shortcuts. The
five you'll use most are first.

| Say | Magpie does |
| --- | --- |
| yes | Marks what's waiting as reviewed |
| just draft it | Skips the optional questions and marks the gaps as assumptions |
| you do it | Takes over a step where you were asked to go first |
| fresh start | Gets your study record ready to take to a new conversation (unlike "start over", it keeps your study) |
| stop Magpie | Ends the session and offers the record to save |
| skip | Moves on from the current question and notes it as a risk |
| handled | Closes a challenge you've already dealt with, without noting a risk |
| go on | Moves to the next stage without waiting for the team's reply to a summary |
| final | Changes a reviewed draft's label from Draft to Final |
| counter: ... | Reconsiders a method, a question order or any choice under "How I built this" with your reasoning |
| push me | Challenges you more, up to five questions per stage |
| ease off | Only raises serious problems, like consent or leading questions |
| standard | Goes back to up to three questions per stage |
| just the work | Drops the personality for the session |
| show the record | Shows the full study record |
| show the revision log | Shows what Magpie suggested for your guide, survey or screener and what you decided, so you can store it with your study files |
| make the sheet | Builds the analysis spreadsheet (Excel) |
| review this | Brings in an independent checker for your guide, survey, findings or report |
| impact check | Helps you look back at what your research changed and show it honestly |
| back to stage 4 | Returns to that stage and says what depends on it |

## Pick up where you left off

Magpie keeps a **study record**: the decision, questions, method,
participants, findings and risks in one document. In an agent tool it
saves the record to a file for you. In a chat, say "show the record" and
paste it into a document; Magpie reminds you at the end of each stage.
Next time, give it back to Magpie, in any AI tool, and it carries on
without asking what you've already answered.

### When to start a new conversation

Every AI tool can hold only so much of one conversation. When a
conversation gets very long, the tool starts to lose or shorten the
earlier parts, and the work gets less careful, often before you'd notice.
Magpie can't see how full the conversation is, so it suggests a new one
at natural break points: before analysis and before the report. It also
offers one if a lot of material arrives at once.

Starting a new conversation is a good idea if you notice any of these:

- The status line at the end of each reply has stopped appearing.
- Magpie asks again about something you already settled.
- It forgets a decision, a participant or your house style.
- A quote doesn't match the transcript, or participants get mixed up.
- Its answers get vaguer than they were earlier.

To move: say **"fresh start"**. Magpie updates the study record and gives
you a line to paste. Start a new conversation, start Magpie, and paste
the record and that line. Nothing is lost, and Magpie won't ask again
what you've already answered.

Some tools show how much of the conversation they can still hold. Ask
yours: *"Does this tool show how full this conversation is?"*
