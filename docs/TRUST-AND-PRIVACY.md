# Can I trust Magpie, and what happens to my data?

How Magpie has been tested, where it can go wrong, and how it handles
privacy, security and people's personal details.

## Can I trust it?

- **It's early.** Magpie has been tested only in Claude Code. Other agent
  tools should work the same way, but that hasn't been checked yet. The
  setup steps for other tools come from each company's help pages, so
  expect small differences.
- **Its tests are promising but not confirmed.** Magpie is tested against
  realistic study scenarios with planted problems, such as a leading
  question or a finding the data doesn't support. Most pass, but so far an
  AI model has judged the results, not a person.
- **It's been tested on real studies.** Magpie analyzed interview
  transcripts from three public research studies, and its findings were
  compared with what the original researchers reported. In every run,
  each of their headline findings showed up in Magpie's analysis,
  though a few only as minor points. Where Magpie fell short, it was
  mostly on nuance, such as a sharp point made by one or two people.
  Those gaps have led to changes. An AI model judged these comparisons,
  not a person.
- **Its rules are written down.** Where a rule comes from published
  research practice, such as Nielsen Norman Group or the ICC/ESOMAR code
  (the market research industry's code of conduct),
  the source is listed in [`docs/PROVENANCE.md`](PROVENANCE.md).
  Where it's professional judgment, it says so.
- **It tells you what it read.** AI tools can cut a long file short,
  sometimes without telling Magpie. So when you share transcripts or
  notes, Magpie lists where each file ended for it: the last line or
  timestamp and its first few words. Take a few seconds to check that
  against your own files. If a transcript was cut off, Magpie stops and
  asks for the rest before it codes anything, because every part of a
  transcript needs to be analyzed. After coding, it checks that each
  transcript was coded from start to end. A very long file is easier
  to share in parts; ask your AI tool if you're not sure how.
- **It can be wrong.** Like any AI tool, Magpie makes mistakes, and
  its independent reviews are done by an AI too. The study record and the
  participant references are there so you can check its work. Please do.

Found a problem? [Open an issue](https://github.com/kirstenhosic/user-research-assistant/issues)
with the tool you used, the step, and what you saw.

## Privacy, security and personal details

Magpie is a set of written instructions. It works inside the AI tool you
add it to, such as ChatGPT or Claude. Magpie doesn't collect or keep
your data. Your AI tool does. So most privacy and security questions are
really about that tool and how your company has set it up. This section
explains what Magpie does and what it leaves to your tool.

### What's inside Magpie

- **Plain-text files you can read.** Most of Magpie is plain text:
  instructions, guides, checklists and templates. Before you use it,
  you or your security team can open every file and see exactly what it
  tells your AI tool to do.
- **Nothing that tracks you or stores your data.** Magpie has no
  website, no account and no database. It doesn't send anything to its
  maker or to anyone else. If you save a file, like a report, it
  goes wherever you choose to save it.
- **Eight small programs, in one download only.** `magpie.zip` includes
  eight small programs. They check quotes, numbers and personal details
  and create Word and Excel files. None of them connects to the internet, and they only
  run if your AI tool allows it. The Gemini and Copilot downloads have no
  programs at all.
- **No installer and no permissions of its own.** Some AI tools call
  add-ons like Magpie "plugins". Magpie doesn't install software or ask
  for permission to reach anything. It can only use what your AI tool
  already gives it.

### How Magpie protects people's personal details

- **It tells you its limit before you share transcripts.** The first
  time Magpie asks for transcripts or notes, it says once that it keeps
  names out of what it writes, but what you paste goes to your AI tool as
  it is. If your rules say names must be removed first, do that before
  you paste. It doesn't ask you anything about it.
- **It looks for personal details.** In everything you share, such as
  interview transcripts, notes, past reports and support tickets, Magpie
  looks for details like names, email addresses, phone numbers and
  workplaces.
- **It leaves them out of everything it writes.** Each participant gets
  a code, such as P1 or P2, instead of their name. If a quote includes a
  personal detail, Magpie swaps it for [name] or something similar. It
  tells you once what it left out.
- **Quotes don't name anyone.** In a report, each quote
  is labeled with a code and a general description, such as a job role.
  It never shows a name or a company. If a description could point to
  one person, Magpie makes it more general.
- **It checks again before anything is shared.** Before a report, a
  deck, a summary, a persona or anything else meant for other people
  goes out, Magpie checks that nobody in it can be identified. It fixes
  what it finds before asking for your OK, and tells you what it changed.
- **The rules depend on where it's going.** Shared with your team, the
  wider company, or outside it: each has its own rules. Participants'
  names are never allowed anywhere. Customer or employer company names
  are left out unless your [team profile](../core/team/team-profile.md)
  allows them for internal outputs, and never go outside. If Magpie
  doesn't know where something is going, it assumes the wider company.
- **Its own notes stay free of personal details.** The notes Magpie
  keeps about your study and your team never include participants' names
  or contact details.

### What Magpie can use

Magpie can only use what your AI tool lets it use:

- files and text you share with it
- the folder you open, if you use Magpie in an
  [agent tool](GUIDE.md#which-kind-of-ai-tool-to-use) on your computer. It never
  looks through the rest of your computer.
- shared drives, wikis or chat tools, but only if your team has already
  connected them to your AI tool
- the internet, but only if your AI tool can search it. Magpie uses it
  for public information, such as news about competitors.

Magpie doesn't need any connections. You can simply share the files you
want it to use.

### What's up to your AI tool and your company

Anything you share with Magpie goes to your AI tool. Magpie keeps
personal details out of what it writes, but it can't stop them from
reaching the tool. Your AI tool's own privacy information and your
company's agreement with that tool answer questions like these:

- Is what you share used to train AI?
- How long is it kept, and can you delete it?
- Where is it stored?
- What can your company's administrators turn on or off?

If your company says personal details must be removed before you use an
AI tool, remove them before you start. Magpie leaves them out of what it
writes, but it can't remove them from what you share. Like any AI, it
can also miss something.

### Make it fit your team's rules

Your team can adapt Magpie to its own privacy rules. The simplest way is
to write your data rules, such as where recordings are kept and who can
see them, in the [team profile](../core/team/team-profile.md). Magpie reads
it at the start of each study. You can also change Magpie's own files,
for example to add your own privacy checkpoints or your company's AI
policy. The license allows this, as long as you keep the credit line
(see [Credit and license](../README.md#credit-and-license)).

### Good to know

Magpie is a free personal project. No outside company has checked its
security. It doesn't claim to meet any privacy law or security standard.
It also comes with no guarantee or support. Your security team is
welcome to read every file. Only download Magpie from the project's
[releases](https://github.com/kirstenhosic/user-research-assistant/releases).
Each release also includes `SHA256SUMS.txt`, a fingerprint for each
zip. Your security team can use it to check that a download is the real
file and hasn't been changed. To do it yourself, ask your AI tool: *"How
do I check the SHA-256 fingerprint of a file?"*

Found a security problem? Please report it privately, as
[`SECURITY.md`](../SECURITY.md) explains, not in a public issue.
