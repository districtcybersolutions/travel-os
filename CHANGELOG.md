# Changelog

## 0.1.0 Preview (unreleased)

First release, as a Preview.

- Assistant instructions: the nine-rule configuration from the Travel OS
  discovery evaluation, unchanged, plus a new rule 10 on bookings and
  payments.
- Traveler profile template with an optional "Places we've tried" section.
- Prompt starters for outings, budgets, dining comparisons, changes of
  plan, preferences, multi-day trips, experience notes and fact checks.
- Setup guides for ChatGPT Projects, Claude Code, and other assistants
  (untested).
- Fictional example household.
- Manual behavioral scenarios and a results sheet.
- Privacy, safety and security guidance.

### Candidate rc2 changes (after rc1 validation)

- Rules 3 to 6: name the closest alternative; treat "still open" as an
  operational fact; prefer official sources; mark old, undated or
  conflicting facts unverified; state met, not met or unverified for each
  constraint; search again when earlier options no longer fit; one
  comparison table, no repetition.
- Rule 9 (ChatGPT): report only what was done with a preference.
- Rule 10: a request to book or pay is not approval.
- Scenarios: simulated-test preface on S6; closed-venue follow-up (S4b);
  profile checksum before confirmation (Claude Code).
- Results: candidate rc1 results recorded.

### Preview preparation (after rc2 validation)

- Rules unchanged from rc2.
- Results: candidate rc2 results recorded; Preview release criteria noted.
- Platform labels: ChatGPT Projects primary, behaviorally tested, not fully
  validated; Claude Code experimental compatibility, behaviorally tested;
  other assistants untested; OpenAI Codex not supported.
- README: "What to expect"; packaged-kit test evidence; limitations on
  incomplete fact labels, memory statements, Claude Code source retrieval,
  simulated authorization testing and the absence of an independent fact
  check.
- SECURITY and Claude Code setup: use the default permission mode; risks
  of auto mode.

### Final candidate (documentation correction)

- Rules unchanged.
- ChatGPT setup guide: removed the claim that the author had timed setup;
  it now says setup was completed with help and the time was not measured.
- Results, README and SECURITY: onboarding recorded as an approved Preview
  exception; source-check scope stated; single-step permission-prompt test
  noted.
