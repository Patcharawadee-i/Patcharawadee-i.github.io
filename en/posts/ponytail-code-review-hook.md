---
layout: post
lang: en
slug: ponytail-code-review-hook
series: agents
title: "The skills used in this project: ponytail, /code-review, and the trouble with reading review results"
date: 2026-12-26 12:00:00 +0000
description: "This project uses just two skills, ponytail and Claude Code's /code-review. The problem was that review results did not say which findings were only information and which needed a decision, so a hook now has them sorted into three groups."
tags: [claude-code, ai-agents, code-review, hooks, ponytail]
---

## TL;DR

Reading `/code-review` results from Claude Code, it was not clear what to do with each finding. Raising the effort level one step at a time always produced findings, even when the code had no real problem, and more of them at every step. Worse, after several rounds of fixes there was no telling whether a finding was about the code just changed, or about new code clashing with an older rule.

The fix was a rule that findings must be sorted into three groups (ต้องแก้แน่นอน "must fix", ต้องตัดสิน "needs a decision", แทบไม่เกิด "rarely happens"), attached by a hook on every review. It makes clear what definitely needs a decision. It does not make the review more accurate.

## What was used

- Claude Code 2.1.358 (the version on the day of writing)
- ponytail 4.10.0 (the installed one) from [`DietrichGebert/ponytail`](https://github.com/DietrichGebert/ponytail)
- `/code-review`, which ships with Claude Code

## Why try ponytail

People were recommending it online. The idea behind it is to use only what is needed, a form of lean.

ponytail has the agent take the simplest option that works, checked in order: does it need to exist, is it already in the codebase, the standard library, something the platform provides, an installed dependency, one line, and only then the smallest amount of new code. Once installed it turns itself on in every session.

Two parts of it got used:

- `ponytail`, the main skill, active while the system's code is being written
- `/ponytail-review`, which reads a diff only for things that are not needed. **It does not look for bugs.**

## The trouble with /code-review results

The results were readable, but took another two or three rounds of translating in your head, because it was unclear what each finding actually was, and whether what the LLM reported and what was understood were the same thing:

- only for information
- something to decide
- or a bug created by changing existing code to reach the agreed goal

Without knowing which, there is no deciding. Guessing is risky: if a finding did not really need doing, fixing it can break something elsewhere. Every finding is a choice, every choice has a trade-off, and no option is good on every count.

The other issue was that higher effort meant more findings, and many of them felt more like excessive worry than bugs.

One `xhigh` round on a checker script returned 15 findings, of which 6 were fixed. The ones left alone included:

- renaming a config file makes the script count it as a new file, which does not happen in normal use
- one name is a prefix of another, a case that did not exist at the time
- an exemption marker with no reason written after it, which did not exist at the time either

That does not mean most results were problems. Across the review records that could be read, `xhigh` found 1,159 items and 911 were fixed, and among the early fixes quite a few were things that would rarely happen. (The total includes documentation and comment fixes, and real bugs were never counted separately.)

There were real catches too. A script meant to enforce "if you change a config, restart what uses it" let a change through when a config had two users and only one was restarted. Trying it on real files confirmed it.

## Adding the rules with a hook

Another problem was reviews that never ended. Each round reopened the same area and found another 10 to 13 items. The rules added:

- state the scope before the review starts
- the first round is broad; round 2 onwards checks only the diff since the previous round
- findings outside the diff are set aside and not taken into the fix round
- rounds are counted per review kind, so the first `/ponytail-review` pass sees the whole task even after a code review
- sort results into three groups: ต้องแก้แน่นอน (must fix), ต้องตัดสิน (needs a decision), แทบไม่เกิด (rarely happens)

The rules live in `~/.claude/review-scope.md`. A hook attaches them when `/code-review` or `/ponytail-review` is called, both when typed by hand (`UserPromptSubmit`) and when Claude calls the skill itself (`PreToolUse`).

<details markdown="1">
<summary>The relevant part of ~/.claude/settings.json</summary>

```json
{
  "hooks": {
    "PreToolUse": [
      { "matcher": "Skill",
        "hooks": [ { "type": "command", "command": "perl ~/.claude/hooks/review-scope.pl" } ] }
    ],
    "UserPromptSubmit": [
      { "hooks": [ { "type": "command", "command": "perl ~/.claude/hooks/review-scope.pl" } ] }
    ]
  }
}
```

</details>

<details markdown="1">
<summary>The main part of review-scope.pl</summary>

```perl
my $in = eval { decode_json(do { local $/; <STDIN> }) } or exit 0;
my $ev = $in->{hook_event_name} // '';
my $hit = $ev eq 'UserPromptSubmit' ? (($in->{prompt} // '') =~ m{/(?:code-review|(?:ponytail:)?ponytail-review)\b})
        : $ev eq 'PreToolUse'       ? (($in->{tool_input}{skill} // '') =~ /^(?:code-review|ponytail:ponytail-review)$/)
        : 0;
exit 0 unless $hit;
open my $f, '<:encoding(UTF-8)', "$ENV{HOME}/.claude/review-scope.md" or exit 0;
my $rule = do { local $/; <$f> };
print encode_json({ hookSpecificOutput => { hookEventName => $ev, additionalContext => $rule } });
```

</details>

A second hook, on `Stop`, checks before a reply ends that the review results have all three groups. When they do not, this message appears (end trimmed).

<details markdown="1">
<summary>The message when the Stop hook blocks</summary>

```
Stop hook feedback:
This review reply lacks the groups: ต้องแก้แน่นอน ต้องตัดสิน แทบไม่เกิด (~/.claude/review-scope.md). Sort every finding under all three, ...
```

</details>

> **Warning:** the script above still has a flaw. If pasted text contains `/code-review`, the review rules are attached even though no review was asked for.
> This turned up while collecting material for this post. Strip pasted text before matching.

> **Warning:** a hook that works by matching words can cut off a reply and leave the model going round in circles, or keep the machine working in a loop.
> This happened with the planning rules. Claude had read-only access there and could change nothing, and it still went round and round. With a Claude that can also edit, the result could be worse.

## The current order of work

1. commit the work
2. `/code-review xhigh` at least once per task (not needed for documentation-only tasks)
3. sort the results into three groups; fix the first group right away and pick from the rest
4. if a lot was changed, decide whether to run a narrow round 2

`/ponytail-review` was something tried out. No rule says it has to run alongside `/code-review`.

There was never a before-and-after measurement of the hook. One example: on one task, round 1 found 10 items (all three groups together), and round 2, checking only what had been fixed, found 4 (4 in "must fix", other groups not counted). All 4 were caused by the round 1 fixes.

## How /code-review behaves now

Since around the time Opus 5.6 came out, raising the effort no longer increases the number of findings the way it used to. In some rounds with these rules, there are only as many findings as there are real problems, or only the things that genuinely need asking.

The description of `/code-review` on the day of writing says that on Fable and on Opus 5.5 or later, every effort level except `max` leaves out nits and bugs that predate the change, unless `--include-nits` or `--include-pre-existing` is passed.

This is an observation from use, not a measured comparison, so there is no separating the effect of the model version, `/code-review` itself, and the added rules.

## Next: the new ponytail

ponytail has changed a lot. According to the [5.0.0 release notes](https://github.com/DietrichGebert/ponytail/releases/tag/v5.0.0), the core rules were rewritten, and `/ponytail-review` now checks bugs and security, not only unneeded code.

The plan is to move to the new one and use it alongside `/code-review`. It has not been tried yet.

## What was learned

| What happened | What to know |
|---|---|
| `/ponytail-review` 4.10.0 finds no bugs | It looks for unneeded code. Use `/code-review` for bugs |
| Reviews never end | From round 2, check only the diff since the previous round |
| Fixing review findings can create new problems | After many fixes, check the fixed parts again |
| A hook fires because of pasted text | Match only words the user typed |
| A hook guesses from the shape of the reply | A separate hook that checked plans once blocked wrongly 36 times out of 37. Go by what the user asked for instead |
