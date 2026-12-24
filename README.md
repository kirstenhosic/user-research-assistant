# Magpie

**A free research partner for user researchers, inside the AI tool you
already use.**

Magpie works with you on a study, from the first question, "Do we
already know this?", to a report your product manager, designer and
engineer can act on. It takes on much of the drafting and checking, so
you can spend more of your time on the thinking only you can do.

> **Magpie in 30 seconds**
>
> - **What it is:** a free, open-source skill (a saved set of
>   instructions) that you add once to Claude, ChatGPT, Gemini or
>   Copilot.
> - **Who it's for:** user researchers and research leads, and PMs and
>   designers doing their own research.
> - **What it does:** helps you choose a method, write research
>   questions, plan, draft guides and surveys, analyze transcripts and
>   write the readout. Use it for a whole study or for one task.
> - **How it's different:** you go first at key steps, every finding
>   shows the quotes behind it, and a second AI checks the work before
>   you share it.
> - **How to start:** [download one file and add it to your
>   tool](#set-up-in-3-steps).

**Jump to:** [Set up](#set-up-in-3-steps) ·
[What you can ask](#what-you-can-ask-magpie) ·
[Using it at work](#using-magpie-at-work) ·
[Why Magpie](#what-makes-magpie-different) ·
[Before you rely on it](#before-you-rely-on-magpie) ·
[Learn more](#learn-more)

**Watch the intro video** (about 3 minutes, with voice-over and
captions). Voice by Prabarna Ganguly.

<a href="https://youtu.be/2tVyQar-_vo"><img src="docs/images/magpie-intro-video.jpg" alt="Meet Magpie: watch the intro video on YouTube" width="560"></a>

Made by Kirsten Hosic. Why a magpie? It collects the shiny bits of
evidence that already exist, then helps you figure out which ones matter
for the decision in front of you.

## Set up in 3 steps

**Stuck on a step?** Ask the AI tool you're using, for example: *"How do
I install a skill from a zip file?"* Each tool works a little
differently, and it can walk you through its own way.

### 1. Download the file for your tool

| Your tool | Download |
| --- | --- |
| Gemini | **[magpie-gemini.zip](https://github.com/kirstenhosic/user-research-assistant/releases/latest/download/magpie-gemini.zip)** |
| Copilot (Microsoft 365 Cowork) | **[magpie-copilot.zip](https://github.com/kirstenhosic/user-research-assistant/releases/latest/download/magpie-copilot.zip)** |
| Any other tool, including Claude Code, Claude.ai, ChatGPT and GitHub Copilot in VS Code | **[magpie.zip](https://github.com/kirstenhosic/user-research-assistant/releases/latest/download/magpie.zip)** |

Each one holds everything Magpie needs for that tool.

Not sure which tool to use? Magpie works best in an **agent tool**, such
as Claude Code, OpenAI Codex, Gemini CLI or OpenCode. There it can run
its own quote and count checks and start its independent checker agents
(a second AI that checks Magpie's drafts) for you. A **chat**, such as Claude.ai, ChatGPT, Gemini or Copilot, is a
good way to try it out.
[Compare the two](docs/GUIDE.md#which-kind-of-ai-tool-to-use).

### 2. Add it to your tool

Open the steps for your tool:

<details>
<summary><b>Claude Code</b></summary>

You need the Claude Code desktop app or the command-line tool (it runs
in a Terminal window). Anthropic's
[Claude Code overview](https://code.claude.com/docs/en/overview) shows
how to get it (checked October 31, 2026).

1. Download `magpie.zip` and open Claude Code.
2. Ask Claude Code to install it, for example: *"Unzip
   ~/Downloads/magpie.zip into ~/.claude/skills/magpie/"*. Magpie then
   works in all your projects on this computer. (`~` is short for your
   home folder.)
3. Start a conversation and ask for help with a study, or say "magpie".

To share Magpie with a team, put it in a shared project's
`.claude/skills/magpie/` folder instead. Folders that start with a dot
are hidden: on a Mac, press Cmd+Shift+. in Finder to show them; on
Windows, turn on **Hidden items** in File Explorer's **View** menu. More
in Claude Code's [skills docs](https://code.claude.com/docs/en/skills)
(checked October 28, 2026).

</details>

<details>
<summary><b>Other agent tools (Codex, OpenCode, Gemini CLI)</b></summary>

These tools can load Magpie the same way Claude Code does, but **Magpie
hasn't been tested in them yet.** Ask your tool to install it, for
example: *"Install the skill in ~/Downloads/magpie.zip so it works in all
my projects."* It knows where its own skills go. Then start a
conversation and ask for help with a study, or say "magpie". If
something doesn't work, please
[open an issue](https://github.com/kirstenhosic/user-research-assistant/issues).

</details>

<details>
<summary><b>Claude.ai</b></summary>

You need a Claude.ai account with Projects.

1. Create a new Project.
2. Unzip `magpie.zip` and add all the files whose names end in `.md` to
   the project's knowledge.
3. Paste the contents of `operating.md` (Magpie's main instructions) into
   the project's instructions.
4. Start a chat in the project and describe your study.

</details>

<details>
<summary><b>ChatGPT</b></summary>

ChatGPT adds Magpie as a skill. OpenAI's help center lists skills for
Business, Enterprise, Healthcare and Edu workspaces (checked October 26,
2026); on a personal plan, try the steps anyway.

1. In the sidebar, open **Plugins**, then the **Skills** tab.
2. Choose **Create** > **Upload from your computer** and upload
   `magpie.zip`.
3. If ChatGPT says **Needs Review**, read what it flags. The only code in
   the package is eight small scripts that check quotes, counts,
   wording and personal details and make Word and Excel files; none of them connects to the
   internet.
4. Install it, then start a chat and type `@magpie`, or just describe
   your study.

**If there's no Skills page:** unzip `magpie.zip`, create a Project,
paste `operating.md` as the project instructions, and add the other `.md`
files as project files.

</details>

<details>
<summary><b>Gemini</b></summary>

You need a Google account signed in to Gemini, with Keep Activity turned
on.

1. Go to gemini.google.com. In the sidebar, open **Customize** (it may be
   under **More**), then **Skills**.
2. Choose **Create** > **Upload** and pick
   **[magpie-gemini.zip](https://github.com/kirstenhosic/user-research-assistant/releases/latest/download/magpie-gemini.zip)**,
   not `magpie.zip`. Gemini won't load a skill that contains code, and
   this copy leaves the code checks out. Magpie does those checks by hand
   instead.
3. Check what Gemini shows, then choose **Create**.
4. In a chat, type `/magpie`, or just describe your study.

Uploading works in the web app and the Mac app, not the phone apps.

</details>

<details>
<summary><b>Copilot</b></summary>

Use **Cowork** in Microsoft 365 Copilot. At work you need a Copilot
license, and your admin has to turn Cowork on. On a personal Microsoft
account you need Microsoft 365 Premium or Pro, in the US or Canada.
Personal, Family and the free Copilot app don't have Cowork.

1. Download
   **[magpie-copilot.zip](https://github.com/kirstenhosic/user-research-assistant/releases/latest/download/magpie-copilot.zip)**,
   not `magpie.zip`. It has its files combined to fit Copilot's file limit.
2. In Cowork, open **Customize** > **Skills**, choose the arrow next to
   **Add**, then **Upload skill**, and pick `magpie-copilot.zip`.
3. When it appears under **Your skills**, start a chat and describe your
   study.

More detail is in the [Copilot setup notes](adapters/copilot/README.md).

</details>

<details>
<summary><b>GitHub Copilot in VS Code</b></summary>

This is a different Copilot: the one inside the VS Code editor, used in
agent mode. Use **magpie.zip**. Unzip it into a folder named `magpie`
where Copilot looks for skills. Ask Copilot: *"Where do I put an agent
skill so you can use it?"*

Three things make a big difference here:

- **Pick a model.** The model picker can be set to **Auto**. In one
  study's logs, Auto used different models on different turns, some of
  them small and fast. Pick one strong model for the whole study.
- **Keep one copy of Magpie.** Copilot may find skills in more than one
  folder, and an old copy can load without telling you. Ask Copilot:
  *"Which skills can you see, and which folder is each one in?"* Remove
  any older copy.
- **Check that the reviews ran.** At some steps, Magpie has a separate
  reviewer check its draft before you see it. Its reply says when the
  review ran. If it gives you text to paste into a fresh chat instead,
  do that before you rely on the draft.

</details>

<details>
<summary><b>Any other AI tool</b></summary>

Upload `magpie.zip` if the tool takes skills. If it has projects or
knowledge files instead, set it up like Claude.ai: paste `operating.md`
as the instructions and add the other `.md` files.

</details>

### 3. Check that it worked

Start a conversation and ask for help with a study. Magpie is working
when the first reply starts *"Magpie is on for this conversation"* and
every reply ends with a status line, such as *Magpie is still on. We're
at stage 5 of 8: Plan the study.* If not, see
[When something goes wrong](docs/TIPS-AND-HELP.md#when-something-goes-wrong).

**Want more careful answers?** A few small changes to your AI tool's
settings can help. See
[Get more from Magpie](docs/TIPS-AND-HELP.md#get-more-from-magpie-optional).

## What you can ask Magpie

Say what you're working on, in your own words. One or two sentences is
enough, for example: *"A PM wants to know if we should build an
onboarding checklist. Deadline is two weeks."* If Magpie doesn't start,
say "magpie".

You can run a whole study, or ask for just the one thing you need.
Magpie starts at that step and asks only for what the step rests on,
such as the decision the work is for:

| You say | Magpie starts at |
| --- | --- |
| "Which method should I use for this?" | Choosing the approach |
| "Help me write research questions for this brief" | Framing the problem |
| "Review my interview guide" or "Draft a survey" | Drafting the guide |
| "Help me analyze these transcripts" | Analysis |
| "Turn these findings into a readout" | The readout and report |

Then:

1. **Answer its questions.** A line each is enough. The list says how
   many there are and which are required.
2. **Take your turn.** At key steps Magpie asks for your view first.
   Say "you do it" to hand a step back.
3. **Read the draft, then say "yes".** Nothing counts as done until you
   do.

For the full walk-through, see
[Your first study, step by step](docs/GUIDE.md#your-first-study-step-by-step).

**Five words worth knowing.** Plain words always work, but these are
handy:

| Say | Magpie does |
| --- | --- |
| yes | Marks what's waiting as reviewed |
| just draft it | Skips the optional questions and marks the gaps as assumptions |
| you do it | Takes over a step where you were asked to go first |
| fresh start | Gets your study record ready to take to a new conversation |
| stop Magpie | Ends the session and offers the record to save |

[All shortcuts](docs/GUIDE.md#shortcuts-you-can-type)

## Using Magpie at work

Anything you share with Magpie goes to the AI tool it runs in. So for
work projects:

- **Use an approved tool.** Use Magpie only in an AI tool your employer
  has approved.
- **Follow your data rules.** That includes your organization's rules on
  participant data, transcripts, recordings and anything your company
  treats as internal.
- **Open only the study folder.** An agent tool can open files on your
  computer, so keep in that folder only what you mean to share.

If you aren't sure what's allowed, ask your manager or your privacy or
security team before you start. For what Magpie does with personal
details, and what's up to your AI tool, see
[Privacy, security and personal details](docs/TRUST-AND-PRIVACY.md#privacy-security-and-personal-details).

## What makes Magpie different

- **It finds what a quick AI summary misses.** It reads every line and
  keeps people's reasons, the people who disagree, and the strongest
  quotes in view.
- **It asks for your view before it gives its own.** At seven key steps
  you go first, so its answer doesn't steer yours.
- **It shows where every finding came from.** Each finding names the
  participants and quotes behind it, and a second, separate AI reviews
  the findings before you share them.
- **It stays with you for the whole study.** A running study record ties
  your analysis back to the decision the study was for. Start at any
  stage, even with finished transcripts.
- **It tells you how sure it is.** Each finding says how strong the
  evidence is, how much it matters, and whether it's enough for the
  decision.
- **It helps you show what your research changed.** It drafts a row for
  your impact log, and later helps you gather the evidence.
- **It's free and works in the AI tool you already use.** Magpie itself
  sends nothing anywhere.

<details>
<summary><b>See an example</b></summary>

talked about setting up bills in a budgeting app.

- *A quick AI summary:* "Users want bill setup to be faster (8 of 10)."
- *Magpie:* "8 of 10 said setting up a bill takes too long. For two of
  them it goes further. P4 has stopped adding small bills, because the
  app keeps asking for proof of the amount. P9 keeps a paper list,
  because a setup once vanished halfway through. P7 and P10 found setup
  fine."

The first tells the team to make a form faster. The second shows people
working around the app because they don't trust it.

</details>

[More on each of these](docs/GUIDE.md#what-makes-magpie-different)

## Before you rely on Magpie

**Work in progress.** Magpie has been tested only in Claude Code so far,
and it improves often. Read
[Can I trust it?](docs/TRUST-AND-PRIVACY.md#can-i-trust-it) before you
rely on it, and
[check for updates](docs/TIPS-AND-HELP.md#keep-magpie-up-to-date) every
week or two.

**Free and "as is".** Magpie is free and comes "as is", with no
warranty and no support (see the [license](LICENSE)). You're responsible
for what you share with your AI tool, for checking Magpie's work before
you use or share it, and for following your organization's rules.
Magpie's suggestions on methods, statistics, ethics and consent are a
starting point for your own judgment. They aren't legal, privacy or
compliance advice.

## Learn more

| Page | Read it when you want to know |
| --- | --- |
| [How to use Magpie](docs/GUIDE.md) | How a study works step by step, where you go first, the eight stages, the methods it covers, everything it makes, all the shortcuts, and how to pick up where you left off |
| [Trust, privacy and security](docs/TRUST-AND-PRIVACY.md) | How Magpie has been tested, where it can go wrong, and how it protects people's personal details |
| [Tips, updates and help](docs/TIPS-AND-HELP.md) | How to get more careful answers, how to update Magpie, and what to do when something goes wrong |
| [Example report and readout](docs/examples/) | What finished work looks like |
| [Release notes](https://github.com/kirstenhosic/user-research-assistant/releases) | What changed in each version |

Found a problem?
[Open an issue](https://github.com/kirstenhosic/user-research-assistant/issues)
with the tool you used, the step, and what you saw. For a security
problem, please follow [`SECURITY.md`](SECURITY.md) instead.

## For contributors

To change Magpie or see how it's built and tested, start with
[`docs/CONTRIBUTING.md`](docs/CONTRIBUTING.md). The reasoning behind its
design is in [`docs/DESIGN.md`](docs/DESIGN.md), and every change is
listed in detail in [`docs/CHANGELOG.md`](docs/CHANGELOG.md).

## Thanks to

Magpie's rules build on published work by many people. The ones it leans
on most:

- The authors of Nielsen Norman Group's articles, including Jakob
  Nielsen, Maria Rosala, Page Laubheimer and many others, each named in
  the source list.
- Carl J. Pearson, for his writing on surveys, effect sizes, minimum
  viable rigor and research impact.
- Jeff Sauro and James R. Lewis, for *Quantifying the User Experience*
  and the MeasuringU articles.
- Kaleb Loosbrock, for the HEARTS framework: Loosbrock, K. (2025). The
  HEARTS Framework: Six lenses for evaluating AI-assisted UX research.
  Hey Kaleb & Co. https://www.heykaleb.com/hearts-framework
- Virginia Braun and Victoria Clarke, for reflexive thematic analysis.
- The UK Government Digital Service and NHS England, for their service
  manuals, and ICC/ESOMAR, for its research code.
- Constantine Papas, for *AI-Powered UX Research*.
- Henri Lipmanowicz and Keith McCandless (Liberating Structures), IBM
  Enterprise Design Thinking, the Design Council, Pew Research Center,
  User Interviews and the W3C Web Accessibility Initiative.

Every source, with its authors, year, title and link, is listed in
[`docs/PROVENANCE.md`](docs/PROVENANCE.md). A short copy, `sources.md`,
comes with Magpie, so you can ask it where any rule comes from.

## Credit and license

Magpie was made by Kirsten Hosic. It's an independent personal project, not
made, endorsed or supported by any employer.

It's released under the MIT License (see [`LICENSE`](LICENSE)), so you're
free to use, change and share it. The one condition is that copies, and
substantial parts of it, keep the copyright notice and the license text.
Every Magpie file carries a credit line to make that easy; if you share or
adapt part of Magpie, please keep it.

To cite Magpie in a paper, talk or other project, use **Cite this
repository** in the sidebar of the GitHub page. It gives the citation in
APA and BibTeX.

The license covers the Magpie files only. It doesn't give permission to
use any particular AI tool at work, or to share any data with one; see
[Using Magpie at work](#using-magpie-at-work).
