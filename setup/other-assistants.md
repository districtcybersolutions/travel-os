# Using Travel OS With Other Assistants

**Untested.** Travel OS has not been tested with any assistant other than
those marked in the platform table in `README.md`. This page explains how
to try it. It does not claim that it will work.

## What the assistant needs

- **A place for standing instructions** that applies to every conversation:
  a "project", "custom instructions", a saved assistant, or similar. Without
  one, you must paste the instructions at the start of every conversation.
- **Web search**, for current hours, prices and availability. Without it, every
  operational fact is a guess, and rule 4 should label it as unverified.

## Setup

1. Complete your profile from `profile-template.md`.
2. In the assistant's instructions field, paste **Part 1** of
   `instructions.md`, a blank line, your profile, a blank line, then
   **Part 2**.
3. Run the check in step 4 of `setup/chatgpt-project.md`, and compare the
   answer with the description there.

If there is no instructions field, paste the same three pieces as your first
message in each new conversation.

## Known differences

- Rule 9 says "remember it for future conversations in this project". Your
  assistant may have no project memory, or a memory that works differently.
  **Keep your profile file as the master copy** and update it yourself.
- Some assistants can act on websites or connected accounts. Rule 10 asks
  the assistant not to book or pay for you, and says a request is not
  approval, but it is not a technical control. Do not connect payment methods or accounts it does not
  need.

## Tell us what happened

If you try Travel OS with another assistant, an issue on the repository
noting the assistant, the date and what worked helps decide what to support
next. Do not include personal details.
