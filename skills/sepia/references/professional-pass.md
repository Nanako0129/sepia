# Professional pass — shared layer for non-fiction

Applies to every non-fiction domain (release notes, PR/issue replies, postmortems, tickets, technical articles, long-form journalism, and anything else that isn't invented narrative). The premise that the shape gives professional AI prose away, not the word choice, has been measured once outside this repository: on 2,250 human company blog posts against 11,250 mirrors from five models, 187 structural features alone separated them at 98.0 macro-F1 on held-out companies and 98.1 after each model reworded its own post, and the AI shape is described as tidy and self-announcing — payoff promised in the title, structure announced before the first section, conclusions that restate the thesis (`SLOPSHAPE-2026`). Reading those three observations as the shapes checks 6, 7 and 8 already hunt is a Sepia inference: the study tested detection and model self-rewording, never these checks and never a human editing pass. It is a preprint whose features are LLM-scored, its human corpus predates ChatGPT so publication date is confounded with authorship, and its rewording test is a model rewriting itself rather than an editor working on the draft: it says the shape carries the signal, not that any fix below removes it. Evidence: the slop taxonomy (Shaib et al., S), expert AI-detector studies (Russell et al., R), genre-alignment findings (Reinhart et al., P), and the Wikipedia/humanizer corpus of documented tells (W). Stable source identities live in the repository research ledger; single-letter aliases in this file are file-local. Prescriptions are Sepia design inferences unless a cited source explicitly tested the intervention.

> In professional genres the goal is not "fool a detector" — it is that the text carries information, has a stance, and sounds like it came from the person whose name is on it. Conventional structure is *fine* here; slop is the filler inside the structure.

## Read the venue first

Before writing or editing, sample 2–3 recent human-written artifacts from the same venue — the repo's past release notes, the maintainer's recent replies, the team's last postmortem — and match their register, length norms, and formatting habits. Reinhart et al. report that instruction-tuned models favor an informationally dense, noun-heavy style and struggle to match genre-aligned variation (P). A rewriting study saw a similar gap on student forum posts: under style instructions alone Qwen-2.5-72B-Instruct kept the content but not the register, and the authors conclude that for non-mainstream registers in-context exemplars "convey information that instructions alone do not" (`SEAMS-2026`; the authors' reading of example outputs, not a controlled comparison; linking it to Reinhart is a Sepia reading). The venue corpus, not this skill, defines the target voice. When no corpus exists, the domain file's baseline applies.

## The checklist

Run these one at a time (a combined pass goes blind — measured on this very taxonomy). Slop is **cumulative**: one hit means nothing; clusters mean rewrite.

| # | Check | What to hunt |
|---|---|---|
| 1 | Chatbot residue | "Great question", "Thanks for raising this!", "I hope this helps", "Certainly!", "You're absolutely right", offers of further help, apology openers, "Let's dive in". Delete — a colleague doesn't talk like a support desk. |
| 2 | Density | Could this say the same at half the length? Generic statements true in any context ("in today's fast-paced world", "it's important to note") carry zero information — cut. Length must be proportional to stakes, in both directions: a trimmed answer that lost a required caveat or the next step fails too. |
| 3 | Relevance | Does every paragraph serve *the reader's task* — the thing they came to find out? Background the reader already has, restated questions, and scope tours are filler. |
| 4 | Stance | Where a judgment is required, commit to one. Absent subjectivity is a measured slop dimension (S): a review without a verdict, a comparison without a recommendation, a postmortem without an admitted mistake. Hedge once per genuinely fragile claim, not per sentence. On refactor and recreate, a stance the source lacks is not added: refactor keeps only the additions `SKILL.md` *Deletion beats addition* lists, and recreate follows Operations, recreate, which also keeps the qualifications the source states (only a stacked hedge goes). |
| 5 | Specificity | Versions, numbers, file:line, commands, error text verbatim, names — present and **real**. Never pad with invented specifics; a wrong fact stated confidently is itself a top-tier tell (R). Missing info → ask or leave an explicit TODO. |
| 6 | Formatting tells | Bold-mini-heading bullet lists where prose would do; emoji as decoration; Title Case headings; every section the same length (uniformity); lists of exactly three, everywhere (uniformity); a heading restated by its first sentence; fractal summaries (announce → say → recap at every level) (W) (uniformity: the repetition across levels; a single closing recap is check 7). The absence of these is not evidence of a human: which formatting a model over- or under-uses changes with its release (see the prose layers in `model-fingerprints.md`). |
| 7 | Conclusion residue | "In conclusion/summary" sections, restating what was said, generic future outlook ("we will continue to improve…"). End when the content ends. |
| 8 | Templatedness | The same sentence frame recycled ("X, a Y at Z, said that…" three times); every item phrased identically. Vary or tabulate. |
| 9 | Sameness of rhythm | Uniform paragraph and sentence lengths throughout. Human professional prose is uneven — depth where it matters, one-liners where it doesn't. Measure sentence rhythm with the check in `style-pass.md` §5. |
| 10 | Fluency | Grammatically correct but unsayable ("the earthen area that formerly held the puddle"). Read it aloud; if no one would say or write it in an email, redo it in speech-shaped syntax. |

Then finish with the vocabulary/syntax scan in `style-pass.md` §2–3 and the sentence-rhythm check in §5, and on refactor the closing paragraph of §4 (the ban tables apply to professional prose too; the fiction-slop table does not; on text with no running prose the rhythm check reports `none`).

## Domain weighting

Which checks dominate depends on document shape (measured: S):

| Document shape | Weight first |
|---|---|
| Article-like (postmortem, tech article, announcement) | Relevance, density, stance/tone, coherence |
| Short answers (PR/issue replies, review comments, tickets) | Factuality, specificity, templatedness — density and tone matter less at short length |

Weighting sets the order and depth of attention, not an exemption: a short reply drowning in filler still fails density.

On every route that loads `discourse-pass.md` §1–3 (SKILL.md routing), also run its outline test and QUD check: extract first sentences per paragraph; a clean-summary outline and a briefing→justification→consequences→reflection question-sequence are both machine shapes.

## Report format (review; refactor stage 1 prints the same report before editing)

```text
SEPIA REVIEW — <document type, venue>
Loaded: <files used>
Model: author=<value> executor=<value>   (value: unknown | <family> version=unknown | <family> <release>; a release is an exact tag like Fable 5.1 or GPT-5.6 — "GPT-5" alone is a family, write "GPT version=unknown")
Prose layer: author=<operative | prior | none> executor=<operative | prior | none>   (operative = the release's own table is operative and the family's other tables are priors)
Venue corpus: <artifacts sampled, or "none — using domain baseline">
Discourse: <findings from the discourse-pass.md sections this route loads (SKILL.md routing), with quoted evidence, or none>   (omitted on routes that load none)
Style scan: <findings from the style step this route runs (style-pass.md and the files that step loads), with quoted evidence, or none>
Failed: <#n check-name — quoted evidence>   (one line per failed check)
Deferred: <#n check-name or the finding line's name, or the `SKILL.md` guardrail that held it back — quoted evidence — needs human | none>   (unattended runs only; omitted otherwise)
Protected: <#n check-name or the finding line's name — quoted evidence | none>   (when ranges were declared or protected quoted material holds a defect, omitted otherwise; the passage is identified by its quoted words, never by a number the model derives)
Passed: <check numbers only>
Verdict: <clean / isolated hits / cluster> → <ship / refactor / recreate>   (read from every finding above, each defect counted once)
```

## Whitelist — conventional ≠ slop

| Do not flag | Why |
|---|---|
| Changelog categories, issue/PR templates, RFC sections, runbook formats | Formulaic containers by convention; the community expects them |
| Formal register in a formal venue | Register match beats forced casualness |
| Bullets for genuinely enumerable items | Tables and lists are correct for enumerable facts |
| Terse, unadorned replies | Brevity is the human default in dev venues, not a tell |
| The author's own verified habits | Edit toward their voice, not a generic "human" |
