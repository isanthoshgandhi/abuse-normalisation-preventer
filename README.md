# Abuse normalisation preventer

Teaching AI to recognise content that makes sexual abuse look funny, ordinary, wanted or deserved: memes, captions, stories and private links, in Indian languages and English, including those typed in English letters.

**Languages:** the patterns apply in any language. Example words are listed for English, Hindi, Tamil, Telugu, Malayalam, Kannada, Bengali, Marathi, Gujarati and Punjabi. None has been checked by native speakers, coverage is thin outside Tamil, and only Tamil text posts have been tested on a public dataset. Corrections from speakers are wanted.

It is a **skill**: plain text that any model or agent reads as context. It is not a trained detector.

**Status: draft, open for correction.** Patterns and context only, no samples.

## What is inside

- [The skill](skills/abuse-normalisation-preventer/SKILL.md): the job, levels, responses and reporting routes.
- [Nuance catalogue](skills/abuse-normalisation-preventer/references/nuances.md): what a joke hides and how a machine misreads it.
- [Three checks](skills/abuse-normalisation-preventer/references/three-checks.md): abuse normalisation, cyberbullying, not safe for children.
- [Grooming research](skills/abuse-normalisation-preventer/references/grooming-research.md): how to rank seriousness.

## What has been tested

Read this before relying on it. The tests were run on an earlier version.

- **On the author's own examples,** AI agents with the skill judged disguised memes much better than without it. The author and an AI wrote both the skill and the answers, so this is not independent proof.
- **On 150 plain-text Tamil posts** from the public [Uli dataset](https://github.com/tattle-made/uli_dataset), the skill made no difference. It is not a general abuse detector.
- **Not yet done:** an independent test on memes, and review by enough of the people this content targets.
- **The latest rules are untested.**

## Install

```
npx skills add isanthoshgandhi/abuse-normalisation-preventer
```

Or add `SKILL.md` to any model's system prompt, with the files in `references/`.

Claude Code: `/plugin marketplace add isanthoshgandhi/abuse-normalisation-preventer`, then `/plugin install abuse-normalisation-preventer@abuse-normalisation-preventer`.

## Corrections wanted

- Tell us where it flags something innocent, or misses something harmful.
- Describe the pattern in your own words. Never attach images, videos, real names, page handles or explicit lines.
- Do not collect or attach abuse material. Report it instead: https://cybercrime.gov.in, or https://stopncii.org.

## Tracking and credit

The skill never reports back. The main skill file and the nuance catalogue carry the label `cha-dna-7738667210f4`, which is only text.

[CC BY 4.0](LICENSE). Credit: Abuse Normalisation Preventer by Santhosh Gandhi, CC BY 4.0.
