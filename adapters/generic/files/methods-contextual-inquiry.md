# Method: contextual inquiry

Watch people do their real work in their real setting, and ask about it as
it happens.

This is one kind of field study. `methods-field-studies.md` covers the
others (direct observation, site visits, ethnography, remote sessions) and
how to choose between them.

## Use it when

- The question is about how work actually gets done, including the
  workarounds nobody mentions in an interview.
- The work is complex, physical, or spread across tools and people.
- Users can't easily describe what they do because it's habit.

## Don't use it when

- Access to the setting is impossible or intrusive (hospitals, secure
  sites) and a remote screen-share won't do.
- The question is about attitudes or future needs rather than current
  practice.
- The decision is due in days. This takes time to arrange and to digest.

## What it can't tell you

Put these lines in the plan's Approach section as written.

- **How common what you saw is.** A handful of visits shows what happens
  in those places.
- **What people do when nobody is watching.** Being observed changes
  behavior, most at the start of a visit.
- **What people want next.** It shows current practice, not future needs.

## Sample

- Four to eight sessions for one role. Each session is rich; fewer is often
  enough.
- Pick people across the variation that matters: experience, site, team
  size.

## Session shape (60 to 120 minutes)

1. **Primer.** Arrive, build rapport, explain the goal, and confirm
   consent, including for photos or screen recordings and for anyone else
   who may appear.
2. **Transition.** Say out loud that you're switching from talking to
   watching: "From now on, please work as you normally would. I'll stop
   you now and then to ask about something." Don't skip this; without it,
   people keep explaining instead of working.
3. **Watch and ask.** Let them work. Take notes on what they do, what they
   touch, who they talk to, what they wait for. Stop to ask when something
   is unclear: "What just happened?", "Why that way?" Keep your
   interpretations mostly for the end, since checking them mid-task can
   change what they do next.
4. **Wrap-up.** Walk back through what you saw, say your reading of it, and
   let them correct you. Their corrections are often the best data of the
   session.

## Remote contextual inquiry

When you can't be there, the participant shares their screen and, where
the work leaves the screen, points a phone camera at it. The session shape
holds. Ask for what the camera misses: "What's on the desk?", "Who else is
in the room?", "What did you just look at?" Expect to see the happy path
more than you would on site, because the participant chooses what to
show; say so in the findings. `methods-field-studies.md` covers remote
sessions and their limits.

## After each session: the team interpretation

Within a day, the people who were in the session (and one or two who
weren't) go through the notes together, in order, and build three
things:

- **The sequence.** The steps as they actually ran, with the triggers,
  the waits and the handoffs between people and tools.
- **The artifacts.** Everything the person used or made: the sticky
  note, the spreadsheet on the side, the printed list. What each one is
  for, and what in the product it stands in for.
- **The breakdowns.** Each moment where the work stalled or the person
  improvised, with what caused it as far as you saw.

Keep what you saw apart from what you think it means. Questions that
come up go on a list for the next session. After the last session, lay
the sequences side by side and look for the steps everyone has, the
steps only some have, and the breakdowns that repeat (stage 7).

## What makes it good

- You're an apprentice, not an interviewer. They're the expert, and either
  of you can steer the session.
- You know what you're there to learn, so you know what to watch.
- Note what's in the environment: sticky notes, spreadsheets on the side,
  printed cheat sheets. Those are findings.
- Capture breakdowns: the moments where the work stalled or the person
  improvised.

## What each partner can act on

- **Product:** the job as it's done today, the workarounds, and what they
  cost people in time or risk.
- **Design:** the steps in order, the tools and paper beside the product,
  the interruptions, and where people switch between them.
- **Engineering:** the setup seen (devices, network, permissions, other
  systems, data sizes) and the failures people work around.

## Analysis

Map the workflow as it actually runs, with the tools and people involved
and the breakdowns marked. Then themes across sessions. Stage 7 covers this.

## Worked example

> **Decision.** Whether Dockside (warehouse returns) replaces the paper
> returns log with in-app steps. Operations decides this quarter.
>
> **Research question.** How do returns clerks process a return today,
> and where does the work leave the system?
>
> **Sample.** Five clerks at five sites, 90 minutes each, on a normal
> shift.
>
> **Session.** Primer and consent for screen photos; the transition said
> aloud; watched ten returns; asked "what's the notepad for?" when it
> appeared; wrap-up where the researcher's reading ("you don't trust the
> screen") was corrected by the participant ("only the refund bit, it
> resets").
>
> **Interpretation, same day.** Sequence: scan, search, refund, confirm.
> Artifacts: a sticky-note SKU list on the drawer (3 of 5 sites), a
> notepad for refund amounts (P3). Breakdowns: search times out on
> unlabelled items (P1, P3, P5); refund screen resets (P3, P5). Finding,
> as reported: the paper exists because of two system failures, not a
> preference for paper; removing it without fixing them removes the
> workaround.

## Pitfalls

- Turning it into an interview at a desk, or letting the participant
  summarize their work instead of doing it.
- A session that becomes a list of complaints about the current system.
  Bring it back to the work.
- Reacting to what they do, so they start doing what you seem to want.
- Observing only the "happy path" because the participant tidied up for
  you.
- Recording people who didn't consent (colleagues in the background).

## Template

Use `templates-interview-guide.md` for the question prompts and a blank
observation sheet with columns for time, what happened, tools, people,
breakdown.

## Basis

S43 (the apprentice model; context, partnership, interpretation and focus;
the primer, transition, contextual interview and wrap-up; holding most
interpretations for the end and letting the participant correct them;
pitfalls of interview mode, complaint sessions and researcher reactions;
a small sample of people qualified in the work); S52 (definition); S33
(contextual inquiry as one kind of field study). The sample range, the
session length, the remote section, the team interpretation and the
observation-sheet columns: practitioner judgment.
What it can't tell you and what each partner can act on: practitioner
judgment, informed by the 2026-12-23 comparison with Dr. Morgan's method
guidance.

---

Part of Magpie version 2026-12-23, made by Kirsten Hosic (https://github.com/kirstenhosic/user-research-assistant). MIT License.
