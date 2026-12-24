# Method: interviews

One-to-one conversations to understand how people do something, why, and
what gets in the way.

## Use it when

- The question is about *why* or *how*: motivations, workflows, workarounds,
  decisions.
- You need to understand a problem before designing anything.
- You have access to the right people and time to talk to them.

## Don't use it when

- The question is *how many* or *how often*. Interviews can't tell you that.
- You already know the problem and need to know whether a design works.
  Test it instead.
- You can't reach the people the decision is about.

## What it can and can't tell you

Put the "can't tell you" lines in the plan's Approach section as written,
so the team reads the limits before the findings.

It can tell you how people describe their own work and what they treat
as normal; what they were trying to do in a specific past episode and
what they did about it; their words for things (rarely the product's);
where their picture of how something works differs from how it works;
and what they see as a problem worth solving.

It can't tell you:

- **What people do.** It's self-report, filtered through memory. A
  specific past episode is better self-report than a prediction, but it
  isn't observation.
- **How many or how often.** Eight interviews show that a pattern exists
  among eight people, not how common it is. If a number matters, measure
  it.
- **What someone will do with something that doesn't exist.** Reactions
  to a concept are stated preference; that's a concept test.
- **What the participant isn't placed to know.** An admin can say what
  they configured; they're guessing about what their end users felt.

## Sample

- Start at five or six for a single, fairly uniform group, and analyze as
  you go. Add people while sessions still bring new codes; stop when they
  add little. Five is often not enough for interviews, and a broad question
  across varied people can need twenty or more.
- Where groups differ, recruit across the differences that could change the
  answers. A fixed number per persona ("five each") can mean far more
  interviews than the question needs.
- Recruit on recent behavior ("did X in the last month"), not on
  self-description ("considers themselves a power user").

## Recruiting reality

Whether the method fits and whether the team can run it are separate
questions. Before committing to a sample or a date, find out how the team
reaches these people and how long it took last time.

- **Through gatekeepers** (account managers, PMs, a customer council):
  expect weeks, not days, and a sample shaped by who the gatekeeper picks.
  Put recruiting time in the timeline and name the bias under trade-offs.
- **Hard-to-reach specialists** (senior engineers, clinicians, executives):
  keep sessions to 30 to 45 minutes and offer times that suit them.
- **When the main route is slow,** name a second one: an invitation shown
  in the product to people who just did the behavior, a support or
  community list, or a panel.
- **People who do the same job elsewhere** (not customers) are a fair
  stand-in for questions about the work and how people think about it,
  not for reactions to this product. Label them in the plan and in the
  findings.

## Session shape (45 to 60 minutes)

1. Opening: who you are, what it's for, what's recorded, they can stop. Two
   minutes.
2. Warm-up: about them and their work. Easy. Five minutes.
3. Main questions: past, specific, concrete. "Tell me about the last time…"
   Thirty minutes.
4. Deep dive on one thing they raised. Ten minutes.
5. Close: anything we didn't ask, thanks, what happens next.

## How many questions fit

| Session | Main questions | Time per topic |
| --- | --- | --- |
| 30 minutes | 4 to 6 | 6 to 8 minutes |
| 45 minutes | 6 to 8 | 8 to 10 minutes |
| 60 minutes | 8 to 12 | 10 to 15 minutes |

A rule of thumb for open questions with probes, where the participant
talks most of the time. Follow-ups under a main question don't count; a
rating or warm-up question does. A guide with too many questions doesn't
run long, it runs shallow: the moderator cuts the probes, and the probes
were where the data was. Cut questions, not conversation, and move the
rest to "Nice to have".

## Writing the guide

- **Open main questions with "Tell me about", "Explain", "Describe" or
  "Walk me through".** A question that opens this way is hard to make
  leading or yes-or-no.
- **Enter each topic through one recent episode, with a time bound.**
  "Think about the last time a deploy failed. When was that? Walk me
  through what happened." An unbounded "tell me about a time" invites a
  tidied-up story.
- **Tag each main question** in the question map as behavior (a past
  episode), context (their setting) or prediction (a guess or a
  preference), and keep most of the main block behavior. A prediction is
  fine as a probe on a real event ("and if that had failed?") or with
  something in front of them; label what it gives as stated preference.
- **Ask unprompted first, show things last.** Ask about their work,
  needs and expectations before showing any design or naming any feature.
  Once shown, the unprompted answer is gone for that session. A section
  with a prototype or concept goes after the main block and is labeled as
  reactions (stated preference), not behavior.
- **Two kinds of why.** "Why did you decide that?" asks people to explain
  their own decision process and gets a plausible theory; leave it out.
  "What was behind that?" as a probe on a story they're telling is fine.
- **Don't ask the participant to design.** "What would you change?" or
  "What's missing?" hands the job to someone who can't see the
  constraints. Ask what got in the way and what they did instead.
- **Probe every judgment word:** easy, hard, simple, confusing,
  intuitive, seamless, clunky, fine, frustrating. "What do you mean by
  easy?" or "What did that look like?"
- **Ask each thing once.** Group questions by what they draw out, not by
  their wording. A deliberate second angle is fine if the guide says why.
- **Silence.** Count to five before filling it.
- **Notes** capture what they did and said, separately from what you
  think it means.
- **End with a moderator reminders block** the moderator takes into the
  room: the judgment words to probe, the four openers for going off the
  guide, mirroring (repeat their last few words, then stop), waiting
  after they finish, and following them when they take you somewhere
  better for the research questions.

## What each partner can act on

Before the guide is final, write for each research question what each
partner will be able to act on, and check that a question gets at it:

- **Product:** which problem matters most, to whom, how often it comes up
  (as told), and what people do instead today.
- **Design:** the steps people take, in order, their words for things,
  where their picture of the product breaks, and the moment they give up
  or work around it.
- **Engineering:** the setup and limits (tools, scale, permissions,
  integrations, failure cases) and the edge cases people hit.

If a partner would get nothing to act on, add a question or say why not.

## Ratings with a "why"

A rating question followed by "why that number?" is a quick way into a
conversation, and it lets you compare how people felt about the same
moment. In an interview the reason is the data; the number is a prompt.

- **Ask about a specific moment.** "Thinking about the last time you
  [did the thing], how easy or hard was it, from 1, very hard, to 7, very
  easy?" Not "how easy is it in general".
- **Follow every rating with "Why that number?"** Then probe the reason
  as you would any answer: "What happened that made it a 3?" If it isn't
  already clear, ask what would have moved it up or down.
- **Keep it to one to three ratings per session.** Closed questions stop
  the conversation; too many turn an interview into a spoken survey.
- **Use the same scale every time,** with words on both ends, so answers
  can be compared across people.
- **Expect ratings to run kind.** People rate higher to the researcher's
  face than they feel. A 6 with a story of a workaround is a problem,
  whatever the number says.

In analysis, report each person's rating next to their reason ("P3: 2 of
7, because the export failed twice"). Don't average interview ratings or
turn them into percentages; with eight people a mean looks precise and
isn't. The reasons, coded like any other answer, are the finding.

## Analysis

Thematic analysis: read everything, code what's there, group codes into
themes, check each theme against the participants who don't fit it. Keep
quotes tied to participant codes and timestamps. Stage 7 covers this.

## Worked example

> **Decision.** Whether Harbor (a team task board) should build a guided
> setup for new admins, or leave setup as it is. Product leads decide in
> five weeks.
>
> **Research question.** How do new admins set up a workspace in their
> first week, and where does it stall?
>
> **Sample.** Six admins who created a workspace in the last 30 days, then
> two more when the sixth session still brought a new code (eight in all).
>
> **Guide, main block.** "Tell me about the first day you set up Harbor.
> What did you do first? When did you invite someone, and what made that
> the moment?" Probes ready: "What did you do instead?", "Can you show
> me?"
>
> **Finding, as reported.** 6 of 8 admins built one full board before
> inviting anyone (P1 06, P2 09, P3 04, P5 11, P6 07, P8 05); P4 and P7
> invited on day one. The reason given by five of the six: "something to
> show" (P1 10, P2 12, P3 08, P6 09, P8 07). Confidence: moderate; past
> behavior, told not seen; one study.

## Pitfalls

- Asking people to predict their future behavior.
- A good guide and a poor session: the moderator filled a silence with a
  guess. The reminders block, a pilot, and checking one recording against
  the guide before the rest run catch it.
- Twelve main questions in 45 minutes, so every answer stays at the
  surface.
- Letting a talkative participant set the agenda for the whole study.
- Hearing what you hoped to hear. Write down the disconfirming cases.
- Treating eight interviews as "most users think…". They tell you what
  exists, not how common it is.

## If an AI moderates

Some tools run interviews from a guide. They're blunter-friendly but shape
answers through phrasing and follow-ups, and the data comes out tidier than
the people were. Treat the moderator's instructions as a guide (wording
check, boundaries, fallback for unclear answers) and read the first three
transcripts in full before the rest run. `checks-ai-assisted-research.md`.

## Template

`templates-interview-guide.md`

## Basis

Sample: S42 (no fixed number; start with five or six and add while new
codes appear; five is often not enough; broad, varied studies can need 20
to 30 or more; a fixed number per persona can mean too many). Session and
questions: S41 (easy questions first to put people at ease; ask about
specific events, because memory is flawed; follow-up questions prepared,
probes used as they arise; leading questions compromise the data); S5
(past experience over hypotheticals); S8 (self-reported intentions are
unreliable). Recruiting on behavior: S9. Analysis: S1b. Ratings with a
"why": S38 (pair a rating with "why did you give it that score?" for
qualitative insight, and don't make much of the average from a few users);
S39 (closed questions used sparingly in qualitative research, because they
stop the conversation); S40 (word-labeled scales are easier to understand;
rating scales are prone to acquiescence and social-desirability bias); S12
(numbers from small qualitative studies carry large error). What it can't
tell you, recruiting reality, the question counts, the openers, the time
bound, unprompted before shown, the two kinds of why, no design asks,
judgment words, the reminders block and what each partner can act on:
practitioner judgment, informed by the 2026-12-23 comparison with Dr.
Morgan's interview guidance. Session timings,
counting to five in silences, one to three ratings, and the AI-moderator
section's reading rule: practitioner judgment (the AI-moderator risks
themselves: S10).

---

Part of Magpie version 2026-12-24, made by Kirsten Hosic (https://github.com/kirstenhosic/user-research-assistant). MIT License.
