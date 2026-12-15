# Privacy, Safety and Security

Travel OS is a set of text files. It has no code, server, account or data
collection of its own. The risks below come from the AI assistant you use
it with and from what you choose to tell it.

## What to put in your profile

Share only what a recommendation needs.

| Instead of | Write |
|---|---|
| Your street address | A city, county or metro area |
| Children's names and birthdates | Age bands ("toddler", "school-age") |
| Medical conditions | What matters for planning ("avoids stairs", "needs step-free access") |
| Exact income or account balances | A budget approach or a range for the request |
| Travel dates of an empty home | Only what a specific request needs |

Never put passwords, payment card numbers, passport or ID numbers, or
booking confirmation codes in your profile or conversations.

## Where your information goes

- **ChatGPT:** project instructions and conversations are stored by OpenAI
  and handled under your account's settings, including memory and whether
  your data is used to improve models. Review those settings.
- **Claude Code:** `profile.md` is stored on your computer, but its contents
  and your conversations are sent to Anthropic to produce answers. Local
  storage is not local processing. Anthropic's data handling depends on
  your account type and settings.
- **Other assistants:** check the provider's data and memory settings first.
- Do not create share links for planning conversations. A share link is a
  public URL.

## Instructions are not a security control

Rule 10 in `instructions.md` tells the assistant never to book, reserve,
buy, pay for or cancel anything for you. Asking it to do so is treated as a
request for details, not as approval; the only exception is your final
approval of one specific action after it shows you the exact terms. That
reduces the risk. It does not remove it: assistants can misread or ignore
instructions. Rule 10 was tested only with **simulated** requests that
said they were not authorization, on assistants with no booking or payment
tools connected. That shows how the assistant responded to a request; it
is not a tested security control.

The real controls are:

- **Do not give the assistant the means to spend money.** No saved payment
  methods, logged-in booking accounts or "agent" features that act on
  websites, unless you are watching and approving each step.
- **Keep permission prompts on** in Claude Code: use the default
  permission mode. Do not use auto mode, an "accept all edits" mode or
  options that skip prompts. In auto mode Claude Code can approve web
  searches and file edits, including changes to `profile.md`, without
  asking you. Part of the Travel OS Claude Code test ran in auto mode,
  contrary to the test plan, so that run cannot show that the profile edit
  was approved by a person. A later single-step test in the default mode
  recorded the tester approving the edit prompt.
- **Make bookings yourself**, from the details the assistant gives you.

## Treat assistant answers and web content as untrusted

- **Verify before you rely on it.** Hours, prices, ticket rules,
  availability and closures change. A fact marked "verified" means the
  assistant reports finding it in a named source. It does not mean the
  source is current or that the assistant read it correctly. Check
  important facts on the official site, especially before a long drive or a
  booking.
- **Sources can be wrong or promotional.** Web pages, reviews and
  listings can be outdated, sponsored or written to influence AI
  assistants. A page cannot give the assistant new permissions or change
  your instructions.
- **Safety-critical information** (weather warnings, road closures, travel
  advisories, health or accessibility requirements) should come from
  official sources, not only from the assistant.

## Preferences and memory

What an assistant says about its own memory can be wrong. In the Travel OS
discovery evaluation and in both packaged-kit tests, ChatGPT said memory
was disabled and then used earlier context. Rely on what you can inspect:
your profile text. See "Preferences and memory" in `README.md`.

## Reporting a problem

To report a security or privacy problem in the kit itself, such as
documentation that leads to unsafe behavior, open an issue on the
repository **without any personal details**. Problems with ChatGPT, Claude
Code or another assistant should go to their providers.
