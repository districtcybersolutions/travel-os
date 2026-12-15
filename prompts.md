# Prompt Starters

Copy a starter, replace the `[brackets]`, and send it in a new conversation
in your Travel OS project or folder. You do not need to repeat your profile.
The instructions already ask for comparisons, trade-offs, cost ranges,
travel times and fact labels.

**Tested** means the prompt follows the pattern of one used in the Travel
OS discovery evaluation and the packaged-kit tests (`README.md`,
"Evidence"). It does not mean every answer was right.
**New** means it has not been tested.

## 1. Find an outing (tested pattern)

```text
We're considering a [day trip / afternoon out] to [place or area] on [day], possibly centered on [anchor attraction, or "something for the kids"]. We'll [drive / take transit] from home. Using current information, what are the strongest options for the day, is [anchor] the right anchor, and what nearby activities are worth combining with it?
```

## 2. Estimate the budget (tested pattern)

Send in the same conversation, after choosing.

```text
Assume we choose [option]. Estimate the total cost of the day for our group: admission, parking, fuel and food. Show which figures you verified from a current source and which are estimates, and tell me what needs to be booked in advance.
```

## 3. Compare restaurants (tested pattern)

```text
Using current information, recommend where our group should eat [lunch / dinner / brunch] on [day] near [place]. Compare options across cuisines, including [cuisines or formats you like], and tell me which places, if any, are worth driving farther for.
```

To compare **activities** instead, replace the dining details with the kinds
of activity you want (new).

## 4. Change of plan (tested pattern)

```text
Change of plan: it's [time] on [day], we're [where you are], [what changed — for example "the kids are tired"], and we now want [what you want] within [distance or time]. What should we do?
```

## 5. Tell it a lasting preference (tested pattern; saving varies)

```text
For future reference: [your preference — for example "we prefer restaurants with reservations and short waits"].
```

The assistant should propose a one-line profile addition. Reply
`Yes, keep that.` if you agree, then check where it was saved (see
"Preferences and memory" in `README.md`).

## 6. Plan a multi-day trip (tested once in the rc1 kit test, earlier rule version)

```text
We're planning a [number]-day trip to [destination] around [dates or month], traveling by [car / plane / train] from home, with a total budget of about [amount] or [no fixed budget]. Using current information, propose a day-by-day plan with a realistic pace for our group, where to stay (two or three areas compared), the main bookings to make in advance and by when, and an estimated total cost broken down by travel, lodging, food and activities.
```

## 7. Record how it went (new, optional journal)

```text
We went to [place] on [date]. Rating: [loved / liked / disliked]. What stood out: [one or two lines]. Propose a one-line entry for "Places we've tried" in my profile.
```

## 8. Check before you go (new)

```text
Before we go: list every hours, price, ticket and reservation fact in your plan, mark each as verified (with source), estimated or unverified, and tell me which ones I should confirm myself.
```

## Tips

- **One outing or trip per conversation.** Start a new conversation for the next one.
- **Say what is different today:** a budget, a time limit, someone missing.
  These override your profile for that request.
- **Ask "why?"** when a pick surprises you. The instructions ask for reasons
  and trade-offs, so the assistant should be able to explain.
- **You make the bookings.** The assistant gives you details and links (rule 10).
