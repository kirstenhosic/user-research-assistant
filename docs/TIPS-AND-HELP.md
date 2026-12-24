# Tips, updates and help

Small settings that make Magpie more careful, how to update it, and what to do
when something goes wrong. To set Magpie up, start with the
[README](../README.md#set-up-in-3-steps).

## Get more from Magpie (optional)

Magpie works fine without any of this. These are small changes to your
AI tool's settings that can make its answers more careful. Try one, or
none. You can undo each of them any time.

Menus in AI tools move often. The steps below were checked on each
company's help pages on November 3, 2026. If you can't find a setting,
ask your AI tool where it is. It can usually tell you.

### 1. Ask your AI to say when it isn't sure

AI tools can sound just as confident when they're wrong as when they're
right. You can give your tool standing instructions, which are notes it
reads before every chat. Magpie already follows rules like these. Adding
them to your tool helps in your other chats too.

Copy this and paste it where your tool keeps its instructions:

```
Be accurate before you are helpful. A confident wrong answer is worse
than no answer.
- If you are not sure about something, say so. Never present a guess
  as a fact.
- Do not make up sources, authors, links or book titles. If you can't
  name a real source, say so.
- Only say a real person said something if you are sure they did.
- If a number doesn't come from what I gave you, say how sure you are
  and suggest I check it. Counts from my own data don't need this.
- Tell me when something may have changed since your information was
  last updated.
- If something is unclear or missing, ask me instead of guessing.
```

- **Claude.ai:** select your initials in the lower left, then
  **Settings** > **Your Claude** > **Instructions**. (In some accounts
  it's **Settings** > **Account** > **Instructions for Claude**.)
- **Gemini:** open the menu, then **Settings & help** > **Personal
  Intelligence** > **Instructions for Gemini**, and choose **Add**.
- **Copilot Cowork:** open **Customize**, then the **Preferences** tab.

These instructions apply to every chat in that tool, not only Magpie.
Can't find the place? Ask your tool: *"Where do I add instructions that
apply to every chat?"*

### 2. Give it more time to think for analysis and reports

Most AI tools let you pick a **model**, which is the version of the AI
that answers you. Some also let it **think** longer before it answers.
A stronger model with more thinking is usually more careful with
transcripts, themes and reports. Answers come more slowly, and they may
use up your plan's limit faster. So it's worth it for analysis and
reports more than for quick questions.

- **Claude.ai:** select the model name next to the send button. Pick a
  model, and raise **Effort** or turn on **Thinking** if you see them.
- **Copilot Cowork:** the model picker starts on **Auto** and reasoning
  effort starts on **Medium**. You can pick a model and raise the effort.
- **GitHub Copilot in VS Code:** pick a model in the chat view instead of
  **Auto**, so the same model works on the whole study.
- **Gemini:** ask Gemini: *"How do I choose a different model?"*

### 3. Share transcripts as files, one per participant

Magpie checks each quote against the transcript it came from. That's
easiest when each participant has their own file, named with their
participant code, such as `P01.docx` or `P01.txt`. Pasting works too,
but files make it simpler for you to check Magpie's work later.

### 4. Know whether your tool remembers past chats (Gemini)

Some tools can remember things from past conversations. In Gemini this is
called **Memory**, under **Settings & help** > **Personal Intelligence**.
It's only available in some places and plans. If it's on, details from
an older study could slip into a new one. If that happens, tell Magpie
which study you're working on, or turn Memory off while you work.

## When something goes wrong

- **Your AI tool doesn't seem to know Magpie.** In Claude Code, check the
  file is at `~/.claude/skills/magpie/SKILL.md` (or in your project's
  `.claude/skills/magpie/`). In other tools, check the skill is installed
  and turned on, then say "magpie".
- **Gemini says Magpie "contains executable components" or "couldn't be
  loaded".** You uploaded `magpie.zip`. Replace it with `magpie-gemini.zip`.
- **It won't take the upload.** Use `magpie.zip` exactly as downloaded,
  without unzipping and re-zipping it. If it's still refused, try
  uploading the unzipped folder, and please open an issue saying what
  happened.
- **It asks questions when you just want a draft.** Say "just draft it".
  If something important is missing, Magpie shows its best guess first,
  and one "yes" is enough.
- **It's working on the wrong stage.** Say which stage you're at ("we're
  planning the study") and it switches.
- **The status line stopped appearing.** The session may have dropped in a
  long conversation. Say "Magpie, pick up where we were", or paste your
  study record. A new conversation always needs Magpie started again.
- **Magpie forgets things or asks again about what you settled.** The
  conversation has probably grown too long for the tool to hold all of
  it. Say "fresh start" and move to a new conversation (see "When to
  start a new conversation").
- **Magpie seems to follow old rules after an update.** You may have two
  copies. Ask your tool to list its skills, remove every copy of Magpie,
  install the new one again, and start a new conversation.
- **A file ends sooner in Magpie's list than in your copy.** Your AI
  tool cut it short. Share the rest, in smaller parts if it's long.
- **The quote or count check didn't run.** Not every AI tool can run
  small programs. When it can't, Magpie checks by reading and tells you so.

## Keep Magpie up to date

Magpie gets better often. Check for a new version every week or two.
Updating takes a few minutes.

**Keep only one copy.** If your AI tool has two copies of Magpie, it may
use the old one, or mix rules from both, without telling you. So each
time, remove the old copy before you add the new one.

1. **See what's new.** Open the
   [release notes](https://github.com/kirstenhosic/user-research-assistant/releases).
   The newest version is at the top, with the date and a short list of
   what changed. To see which version
   you have, ask Magpie: *"Which version of Magpie is this?"*
2. **Save your study record** if you're in the middle of a study (in a
   chat, say "show the record" and paste it into a document). Then you
   can carry on with the new version.
3. **Download the new version:**
   **[magpie.zip](https://github.com/kirstenhosic/user-research-assistant/releases/latest/download/magpie.zip)**,
   or `magpie-gemini.zip` or `magpie-copilot.zip` if you use Gemini or
   Copilot. Delete the old zip from your Downloads folder first. If you
   don't, your browser may save the new one as `magpie (1).zip`, and
   it's easy to upload the old one by mistake.
4. **Remove the old copy, then add the new one.** How you do this
   depends on your tool:
   - **Agent tool** (Claude Code, Codex, Gemini CLI, OpenCode): ask it,
     for example: *"Remove my old Magpie skill and install the new one
     from ~/Downloads/magpie.zip. Then check there's only one copy of
     Magpie left."* If you also put Magpie in a shared project folder,
     update that copy too.
   - **Chat with skills** (ChatGPT, Gemini, Copilot): delete the old
     Magpie skill, then upload the new zip. Check that only one Magpie
     is listed.
   - **Claude.ai project:** remove all the old Magpie files from the
     project's knowledge, add the new `.md` files, and replace the
     project instructions with the new `operating.md`. Or make a new
     project for the new version, and keep the old one only until you've
     finished the studies in it.
5. **Start a new conversation.** A conversation that's already open
   keeps using the version it started with. If you were mid-study, give
   Magpie your study record and it picks up from there.

Not sure how to do a step? Ask your tool, for example: *"How do I delete
a skill here?"*
