# Why I moved from an on-device model to a cloud model

This tool reads job postings and pulls out structured fields: call type, shift,
schedule, benefits, specialties. It uses Apple's on-device Foundation Models.
In December 2026 I moved production to Claude Haiku 5.5, a small hosted model.
This page covers why, and what I measured.

## Why I started on-device

It cost nothing per posting, needed no API key, and kept the text on my machine.
The model is small, so nothing it returned was trusted: separate Go code checked
each copied passage against the posting and each category against a fixed list
before anything was published.

## Why I switched

**It could not run on a server.** Apple's framework needs a Mac, so every import
meant running commands by hand on my laptop. I wanted imports to run on a
schedule. That was the main reason.

**The first comparison showed it guessing.** On December 13, I ran both models
over the same 138 saved postings. The on-device model filled call and shift on
about 90% of them, which looked good until I read the answers: 32 postings that
never mention call had been given a call type. Haiku did that on none, and the
whole set cost $0.07.

The hosted model went in behind the same interface and the same checks. Imports
now run daily on a server.

## Checking the decision

Fill rates only show how often a model answers, not whether it is right. So on
December 30, after the switch, I ran both on 50 fresh postings from 11 sources
and scored them against an answer key. Scores are for the final output, after
the Go checks. Ranges cover 2 on-device runs and 3 Haiku runs.

| | Apple on-device | Claude Haiku 5.5 |
|---|---|---|
| **Correct, all 8 fields** | 76–78% | 95–96% |
| Right when it filled a field | 71–72% | 97–98% |
| Found, when the posting states it | 78% | 92–93% |
| Values invented, of 367 graded answers | 40–44 | 1–2 |
| Time per posting | 14–18 s | under 1 s |
| Cost per posting | free | about $0.0006 |

Correct answers by field, counting a rightly empty field as correct. Specialty
tags are scored separately from the 8 fields.

| Field | Apple on-device | Claude Haiku 5.5 |
|---|---|---|
| Call type | 29–31% | 96–98% |
| Call ratio | 78–86% | 100% |
| Shift | 59–61% | 94–98% |
| Shift lengths | 92% | 94% |
| Schedule details | 89% | 94–96% |
| Benefits | 90% | 94% |
| Incentive | 91% | 95% |
| Responsibilities | 83–86% | 86–90% |
| Specialty tags found | 41% | 82–86% |

## What I took from it

- **The gap is mostly about knowing when not to answer.** The on-device model
  gave a call type to all 20 graded postings that say nothing about call.
- **It was close at copying text.** Leaving out call type, call ratio and shift,
  it scored 90% against Haiku's 94% (first run of each).
- **The checks could not catch every guess.** A copied passage can be checked
  against the posting. "In-house call" is a valid category even when it is wrong.
- **The two models fail differently.** Haiku's errors are mostly blanks, 12–13 a
  run, against 4–5 wrong or invented values. For a job board, a blank is better
  than a false claim.
- **On-device still has a place** where data must stay on the device, or where
  the job is copying text that can be checked.

## Limits

- Claude Opus 5.6 wrote the answer key, so one Claude model helped grade
  another. The key was finished before any model output was opened, but no person
  has checked it.
- After scoring, two phrases were added to the key because it had rejected
  correct answers. Both apply to both models. Before that, on-device scored
  75–77% and Haiku 95%.
- 50 postings is a small sample, and some large sources were missing.
- Only one posting states anything like a call ratio, so that row mostly
  measures inventing ratios, not finding them.
- A copied passage counts as right if it contains a key phrase. That does not
  check that it is complete.
- This compares two working setups, not just two models. On-device makes five
  calls per posting, with a 4,096-token window; Haiku makes one, with its own
  prompt.

The postings are not published here because they are employers' own text and
include recruiter contact details.
