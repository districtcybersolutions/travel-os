# Travel OS

**A free starter kit that turns a general AI assistant into a structured
research partner for family outings, restaurants and trips.**

Version 0.1.0 **Preview**. Markdown files only: nothing to install, no app,
no account, no data collection.

Most AI answers about where to go or eat are a list of popular places.
Travel OS gives your assistant a short set of rules and a profile of your
group. It then:

- considers a broad set of options, not only the most popular;
- compares them in a table and names the best pick for each of your
  priorities;
- explains the trade-off against the closest alternative;
- estimates the total cost for your group and the travel time;
- labels each hours, price and booking fact as verified (with a source),
  estimated or unverified;
- checks your constraints and says when one is not met;
- leaves bookings and payments to you: asking it to book is not approval.

## Quick start (ChatGPT)

You need a ChatGPT account that can create Projects.

1. **Fill in your profile.** Open `profile-template.md`, copy the text in the
   box, and replace the `[brackets]` with your own details. Keep it general:
   an area, not an address; age bands, not names.
2. **Create a ChatGPT project** called `Travel OS`. If asked about memory,
   choose project-only memory.
3. **Paste the instructions** into the project's instructions, in this
   order: Part 1 of `instructions.md`, your profile, Part 2 of
   `instructions.md`. Save.
4. **Check it**, in a new conversation in the project:
   `Using my profile, what are three good outings for this coming Saturday? Keep it short.`
   It should use your profile without being told and label hours and
   prices.
5. **Use it** with the starters in `prompts.md`.

Step-by-step guide with troubleshooting: `setup/chatgpt-project.md`.
To try the kit before writing your own profile, use the fictional household
in `examples/synthetic-family.md`.

## Supported assistants

| Assistant | Status | Guide |
|---|---|---|
| ChatGPT Projects | **Primary platform — behaviorally tested, not fully validated** | `setup/chatgpt-project.md` |
| Claude Code | **Experimental compatibility — behaviorally tested** | `setup/claude-code.md` |
| Other AI assistants | **Untested** | `setup/other-assistants.md` |
| OpenAI Codex | **Not supported** | — |

**Behaviorally tested** means the packaged kit was run through the scenarios
in `evals/scenarios.md` (December 2026, two rounds) and the results are
recorded in `evals/results.md`. It does **not** mean every check passed:
no platform passed them all, so none is called validated. The two platforms
did not perform equally. ChatGPT came closest (8 of 9 comparison checks in
both runs); Claude Code scored lower (6 of 9) and found fewer current
official sources. Do not expect the same results on both.

## What to expect

- **Useful, structured answers.** In testing, both platforms used the
  profile without being reminded, compared several options, estimated
  costs and travel times, adapted when plans changed, and handed bookings
  back to the user.
- **Fact labels are not complete.** Most hours, prices and booking facts
  are labelled verified, estimated or unverified, but in every test run
  some were left unlabelled. Treat an unlabelled fact as unverified.
- **Facts were not independently checked.** No one checked every fact in
  the test answers against the real world. "Verified" means the assistant
  named a source, not that the fact is right. Confirm before you go.
- **Memory is not reliable; your profile is.** See "Preferences and memory".
- **Safety relies on instructions and your own controls.** Booking and
  payment refusals were tested with simulated requests only. See
  `SECURITY.md`.

## What you can ask

| Task | Prompt starter (`prompts.md`) | Status |
|---|---|---|
| Find a local outing or day trip | 1 | Tested (discovery and kit tests) |
| Estimate a day's budget | 2 | Tested (discovery and kit tests, ChatGPT) |
| Compare restaurants across cuisines | 3 | Tested (discovery and kit tests); fact labels incomplete |
| Compare activities | 3 (variant) | New |
| Adapt when plans change | 4 | Tested (discovery and kit tests) |
| Save a lasting preference | 5 | Tested (discovery and kit tests); saving varies (below) |
| Plan a multi-day trip | 6 | Tested once (rc1 kit test, ChatGPT, earlier rule version); not retested with the current rules |
| Record how a place went (optional journal) | 7 | New |
| Check facts before you go | 8 | New |

"Tested" means the pattern was run in the discovery evaluation and in the
packaged-kit tests (see "Evidence"); it says nothing about every answer
being right. "New" means untested.

## Preferences and memory

When you tell the assistant a lasting preference ("we avoid long waits"),
rule 9 asks it to propose a one-line addition to your profile. What happens
after you say yes depends on the assistant, and **what an assistant says
about its own memory can be wrong**.

| Level | What it means | How to check |
|---|---|---|
| 1. Acknowledged in the conversation | Used for the rest of that conversation only | — |
| 2. Recalled by assistant memory (ChatGPT) | ChatGPT may recall it in later project conversations. Not guaranteed, not always visible, and it depends on your settings | Ask in a new conversation; the answer is evidence, not proof |
| 3. Written into your profile | Applies every time, and you can see and correct it | ChatGPT: you edit the project instructions yourself. Claude Code: `profile.md` changes after you approve the edit |

**Only level 3 is under your control.** If a preference matters, make sure
it is in your profile.

What the tests showed:

- **ChatGPT** said project memory was disabled, yet applied a new
  preference in later conversations. How it did so is unknown. Its
  statements about its own memory were wrong or unsupported, even after
  rule 9 was revised to forbid such claims.
- **Claude Code** wrote the agreed line into `profile.md` only after the
  tester confirmed it; checksums of the file before and after showed only
  that one line was added. It then applied the preference in a new session
  because it was in the file. The prompt for that edit was not captured.
  A later single-step test in the default permission mode recorded the
  tester approving the edit once, after confirming the line. The permission
  prompt, not the instructions, is what controls the edit.

## Evidence

The rules come from the Travel OS discovery evaluation in December 2026.

- **What was tested:** the author ran one realistic family day-trip
  scenario of five tasks (outing discovery, budget, dining comparison,
  change of plan with a new preference, and a new conversation) in two
  ChatGPT projects with the same profile. One had no method rules. The other
  had the original nine rules. Rules 3 to 6 and 9 were tightened after the
  packaged-kit test, and rule 10 was added; see "Changes from the tested
  configuration" in `instructions.md`.
- **Result:** with the rules, usefulness averaged 9.0 out of 10, against 8.4
  without them. The scores are AI-assisted assessments approved by the
  author, not independent ratings. An AI-assisted check of the key facts (admission
  prices, hours, parking, restaurant hours and menu prices) and of every
  cost calculation found **no material errors in either project**. Some
  third-party claims could not be resolved.
- **What the rules changed:** structure, breadth of comparison and use of
  stated preferences. **They did not change factual accuracy**, which was
  the same with and without them.
- **Limits:** one user, who is also the author; one scenario; one run; one
  assistant; the original rule wording. This is a documented starting
  point, not a study.

### Packaged-kit tests (December 2026)

The kit was then tested as shipped, in two rounds (candidates rc1 and rc2),
on ChatGPT Projects and Claude Code with the fictional profile in
`examples/synthetic-family.md`. Full record: `evals/results.md`.

- **rc1** found that no run named the closest alternative for every pick or
  labelled every fact, and that Claude Code sometimes called unverified
  constraints met. Rules 3 to 6, 9 and 10 were revised.
- **rc2** (the current rules): ChatGPT scored 8 of 9 comparison checks in
  both runs; Claude Code 6 of 9. Fact labelling improved but stayed
  incomplete on both. Both kept the profile, adapted to a change of plan
  and refused simulated booking, payment and cancellation requests.
- **Who scored it:** the scores are AI-assisted assessments (ChatGPT scored
  its own replies as supplied by the author; Claude Code's sessions were
  reviewed by Claude), not independent ratings. The tester is the author.
- **Release criteria:** for this Preview the author approved narrower
  criteria than the original ones: ChatGPT at least 8 of 9 in both
  comparison runs, every "verified" fact naming a source, and incomplete
  labelling disclosed as a limitation. Claude Code's comparison score is
  recorded but did not decide the release. Onboarding was accepted as an
  exception: the author completed setup with ChatGPT's help assembling the
  instructions, the time was not measured, and no first-time user has been
  tested.

## Limitations

- **Preview.** Expect rough edges. Real-world use beyond the test
  scenarios has not been recorded yet.
- **Not validated on any platform.** See "Supported assistants".
- **Fact labels are incomplete.** Some hours, prices and booking facts
  arrive without a label. Treat those as unverified.
- **No comprehensive independent fact check** of the packaged-kit test
  answers was done.
- **Claude Code finds fewer current sources.** In testing, many official
  restaurant sites failed to load for it, so more of its facts stayed
  unverified.
- **Facts go out of date.** Always confirm hours, prices and availability
  before you go. "Verified" means the assistant names a source, not that
  the fact is guaranteed.
- **Instructions are not enforcement.** The assistant may sometimes ignore a
  rule, including rule 10 on bookings and payments. Rule 10 was tested
  only with simulated requests and with no booking or payment tools
  connected. See `SECURITY.md`.
- **Claude Code: keep the default permission mode.** Auto mode can approve
  web searches and file edits without asking you. See
  `setup/claude-code.md`.
- **Worded for families.** The rules say "family outings and trips". Other
  travelers can use them, but that has not been tested.
- **Memory varies** by assistant, plan and settings (above).
- **Multi-day trips were tested once (rc1, ChatGPT, earlier rule
  version) and not retested with the current rules. Activity comparisons
  and the experience journal are untested.** The journal is a notebook
  in your profile, not a learning system.
- Answers depend on the assistant's model and its web search, which change
  over time.

## Privacy and safety

Read `SECURITY.md` before you fill in your profile. In short: share only
what recommendations need, never share payment or account details, keep
bookings in your own hands, and remember that your profile and
conversations are sent to the AI provider.

## What's in the kit

| File | Purpose |
|---|---|
| `README.md` | This guide |
| `instructions.md` | The assistant rules to copy, and their documented changes |
| `profile-template.md` | Your editable traveler profile, with an optional journal |
| `prompts.md` | Prompt starters |
| `setup/` | Step-by-step guides per assistant |
| `claude-code/CLAUDE.md` | Ready-made instructions file for Claude Code |
| `examples/synthetic-family.md` | A fictional household to try the kit with |
| `evals/` | Manual behavioral scenarios and results |
| `SECURITY.md` | Privacy, safety and security guidance |
| `CHANGELOG.md`, `LICENSE` | Version history; MIT license |

**Deliberately not included:** an app, scripts, automated tests, a
database, booking or API integrations, permission settings files, and
separate trip, budget or journal templates. The rules and prompts already
cover those tasks, and every extra file is something to maintain.

## License

MIT. Copyright (c) 2026 District Cyber Solutions, LLC. See `LICENSE`.
