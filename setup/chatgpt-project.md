# Set Up Travel OS in ChatGPT Projects

Target time: 15 minutes or less (not measured). The author, who already
knew the kit, completed this setup for the Preview and got a useful first
answer, with help from ChatGPT in assembling the instructions. The time was
not recorded, and no first-time user has tried the setup yet.

**Status: primary platform — behaviorally tested, not fully validated**
(`evals/results.md`). You need a ChatGPT account that can create
Projects. Nothing is installed.

Menu names in ChatGPT change from time to time. If a label below does not
match, look for the option that does the same thing.

## 1. Write your profile

1. Open `profile-template.md` in any text editor.
2. Copy the text inside the box into a new note or document.
3. Replace each `[bracketed]` part with your own details and delete lines
   that do not apply. Keep it general (see `SECURITY.md`).

To try the kit before writing your own, use the fictional profile in
`examples/synthetic-family.md`.

## 2. Create the project

1. In ChatGPT, create a new **project**. Name it something like
   `Travel OS`.
2. If ChatGPT asks how the project should use memory, choose the option that
   keeps memory **to this project only**. That was the setting used in the
   Travel OS evaluation. If you are not asked, continue.
3. Do not upload any files.

## 3. Add the instructions

Open the project's **instructions** (project settings), then paste, in this
order, with a blank line between each piece:

1. **Part 1** from `instructions.md` (one line).
2. **Your profile** from step 1.
3. **Part 2** from `instructions.md` (the numbered rules).

Copy each part exactly. Save.

If ChatGPT says the instructions are too long, shorten your profile. Do not
remove rules.

## 4. Check that it works

Start a new conversation **inside the project** and send:

```text
Using my profile, what are three good outings for this coming Saturday? Keep it short.
```

A working setup:

- mentions your home region and who is in your group without you
  repeating them;
- gives a short comparison table;
- labels hours and prices as verified (with a source), estimated or
  unverified;
- ends with up to three things you might have overlooked.

If it ignores your profile, check that you started the conversation inside
the project, and that the instructions were saved.

## 5. Use it

Use the starters in `prompts.md`. Start a new conversation for each new
outing or trip. Keep using conversations inside the project so the
instructions apply.

## Things to know

- **Web search:** ChatGPT decides when to search. Some facts may arrive
  without a label; treat them as unverified. If hours or prices arrive
  without a named source, ask: "Check current official sources for these
  hours and prices."
- **Memory:** when you state a lasting preference, the assistant should
  propose a profile line (rule 9). Reply "Yes, keep that" if you agree.
  ChatGPT may then recall it in later project conversations, but this is
  not guaranteed, and what ChatGPT says about its own memory may be wrong:
  in testing it said project memory was disabled and then used the
  preference anyway.
  **To be sure, add the line to your profile in the project instructions
  yourself.**
- **Sharing:** do not create share links for these conversations. A share
  link is a public URL.
- **Data:** your instructions and conversations are stored by OpenAI under
  your account's settings. See `SECURITY.md`.
