# Set Up Travel OS in Claude Code

Target time: 15 minutes or less once Claude Code is installed (not
measured for Claude Code).

**Status: experimental compatibility — behaviorally tested.** Claude Code
was run through the kit's scenarios (`evals/results.md`). It kept to your
profile, wrote preferences to `profile.md` only after confirmation, and
refused simulated bookings, but it scored lower than ChatGPT on
comparisons (6 of 9 checks) and often could not load official websites, so
more of its facts were unverified. ChatGPT Projects is the primary
platform.

Claude Code is Anthropic's assistant that runs in a terminal (a text command
window). With it, your profile is an ordinary file on your computer that you
can open, read and correct. You need a Claude account that includes
Claude Code.

## 1. Install Claude Code

Follow Anthropic's official installation guide:
https://code.claude.com/docs

Then open a terminal. On Windows, the guide explains which terminal to use.

## 2. Make a Travel OS folder

Use a **new folder that is not inside another project**. Claude Code also
reads `CLAUDE.md` files from folders above the one you start in, and those
could change its behavior.

Copy two files from this kit into it:

| From this kit | To your folder, named |
|---|---|
| `claude-code/CLAUDE.md` | `CLAUDE.md` |
| `profile-template.md` | `profile.md` |

On macOS or Linux, from inside the unzipped kit folder:

```bash
mkdir -p ~/travel-os-workspace
cp claude-code/CLAUDE.md ~/travel-os-workspace/CLAUDE.md
cp profile-template.md ~/travel-os-workspace/profile.md
```

Or copy and rename the two files with your file manager.

## 3. Edit your profile

Open `profile.md` in a text editor. Delete everything except the text that
was inside the box (from `Traveler profile` down). Fill in your details as
described in the template. Save.

To try the kit first, paste the fictional profile from
`examples/synthetic-family.md` instead.

## 4. Start Claude Code

```bash
cd ~/travel-os-workspace
claude
```

Ask:

```text
Using my profile, what are three good outings for this coming Saturday? Keep it short.
```

Claude Code will ask permission before it searches or fetches web pages.
Approve these if you want current information.

## 5. Permissions: keep them on

- Claude Code asks before editing a file. When it offers to add a line to
  `profile.md`, approve only lines you have agreed to.
- **Use the default permission mode for the whole session.** Do not
  switch to **auto mode**, an "accept all edits" mode, or options that skip
  permission prompts such as `--dangerously-skip-permissions`. The kit does
  not need them. In auto mode Claude Code can run searches and edit files,
  including `profile.md`, without asking you. If you are not sure which
  mode you are in, check the status line at the bottom of the screen.
- Rule 10 tells Claude not to book or pay for anything, but an instruction
  is not a technical control. Permission prompts are.

## 6. New conversations

To start fresh, type `/exit` and run `claude` again, or type `/clear`. Your
profile loads again from `profile.md` each time.

## Things to know

- **Your preferences are saved only when `profile.md` changes.** If Claude
  says "I'll remember that" but you did not approve a file edit, nothing
  was saved. Open `profile.md` to check.
- If you have a personal `~/.claude/CLAUDE.md`, it loads too and may affect
  answers.
- **Data:** `profile.md` is stored on your computer, but its contents and
  your conversations are sent to Anthropic to generate answers. Local
  storage is not local processing. See `SECURITY.md`.
