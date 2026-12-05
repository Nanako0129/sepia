# Pass 3 — Surface style

Run last, after structure is fixed. Evidence: LAMP/CHI 2025 (L), Reinhart et al. PNAS 2025 (P), Russell et al. ACL 2025 (R), Shaib et al. slop taxonomy (S), fiction/RP community ban lists (F), Desaire et al. 2023 (D), Gude et al. 2026 (G), Muñoz-Ortiz et al. 2024 (M), 朱君輝 et al. CCL 2023 on Chinese (Z), Freeburg 2026 (E). Stable source identities live in the repository research ledger; single-letter aliases in this file are file-local. Prescriptions are Sepia design inferences unless a cited source explicitly tested the intervention. Editing operations should skew **replace 74% / delete 18% / insert 8%** (L) — when in doubt, cut. Text may grow for one reason, concrete specificity; repair is not growth (§4, last paragraph).

## 1 The seven artifacts (professional-editor taxonomy, L)

Ordered by how often professional writers actually fixed each, which is the priority order:

| # | Artifact | Fix |
|---|---|---|
| 1 | Awkward word choice (28%) | Replace misused or off-register words. "Seem to + verb" → the verb itself, unless uncertainty is real. Fix unclear pronouns and excess passives. |
| 2 | Poor sentence structure (20%) | Split run-ons into two sentences. One tangled thought = two plain ones. |
| 3 | Redundant exposition (18%) | Delete what the scene already implies. The pattern "[main clause], [trailing participial phrase restating it]" → delete after the comma ("cast long shadows over the desolate landscape" → "cast a long shadow"). |
| 4 | Cliché (17%) | Replace with fresh, scene-specific language — **never with a blander paraphrase** (that is the documented machine failure). If nothing fresh is available, delete the line. |
| 5 | Lack of specificity | The additive fix (§4, last paragraph): real names, objects, numbers, actions from lived detail. If you lack the material, ask the user — filling in more generic description makes it worse. |
| 6 | Purple prose | Simplify. Long abstract-noun sentences conveying one feeling → short concrete sentences ("She cried. She cried for unfairness. She cried without relief."). |
| 7 | Tense inconsistency | Pin the tense; hunt drift inside paragraphs. |

## 2 Syntax templates to hunt

These part-of-speech shapes were 2–5× overrepresented in LLM prose (P; GPT-4o and Llama 3 instruction-tuned models, 2024, continuations) and heavily edited out by professionals (L; paragraphs from GPT-4o, Claude 3.5 Sonnet and Llama 3.1 70B, fiction and creative nonfiction). One 2026 count on short English forum replies under a bare prompt, seven models, found lists of three still about 3× the human rate after correcting a counter that failed its human check, nominalizations about 1.7×, and could not confirm trailing participial clauses (that counter failed its human check too, which leaves the row unconfirmed, not refuted; ledger `OUYANG-TELLS-2026`, not peer reviewed). The rows below stay hunted as hits in a cluster (§3), not as proof:

| Template | Examples | Fix |
|---|---|---|
| a/the [abstract noun] of [noun] (and [noun]) | a mix of pride and fear · a sense of wonder · a pang of nostalgia · the weight of expectation | Name the concrete thing or cut the wrapper noun |
| the [adj] [noun] of [possessive] | the intricate tapestry of its · the unspoken plea in her | Rewrite from scratch |
| Trailing/leading participial clause | "…, evading Show's heavy blows" · "Stuffing his mouth, Joe ran" | Break into its own short sentence with a finite verb (LLM usage: up to 5× human) |
| Nominalization | realization, determination, transformation as sentence subjects | Turn back into verbs (2× human rate) |
| Paired abstractions "X and Y" | desperation and resolve · curiosity and caution | Keep one |
| not only X but also Y · it's not X, it's Y | — | Say the one thing you mean. An "it's not X, it's Y" frame may stay when it passes four checks taken from Peng et al. 2026's classification (ledger `PENG-NOTX-2026`): nothing in it is false, misattributed or pragmatically broken; X and its replacement are both recoverable; a concrete cue in the context, independent of the contrast itself, motivates excluding X; the contrast advances an open distinction or supplies a missing replacement for the question the passage is on. Using the checks as a keep test is a Sepia inference in every language (the paper tested no rewrite and no readers). A frame that stays still counts as one hit (§3). In English, on its own the frame is not evidence of a model: in that 2026 count it appeared in 6.7% of human replies and in 1.8–14.2% of each model's, and pooled over the seven models at 0.63 times the human share on a counter that misses more model frames, which the authors put "somewhat higher, but not near 2" (`OUYANG-TELLS-2026`). The Chinese frame measured differently (`languages/zh.md`). Where an operative release table in `model-fingerprints.md` lists the frame (GPT-6 Astra: "This isn't about X. It's about Y."), that table governs |
| Rule of three | three parallel adjectives/clauses/images, everywhere | Two or four; break the rhythm |

## 3 Vocabulary

Merged ban list (R Table 12 + P excess-vocab + L signature phrases + F fiction slop). A single hit is not a verdict — **slop is cumulative** (S): count hits, and rewrite when they cluster. Lists of this kind also age, measured so far in one corpus: on 207,111 astronomy papers, the aggregate excess of a fixed 72-word marker list in assisted prose fell from 3.5 times background in 2023 to 1.5 times in 2026, delve retreating after mid-2024 while underscore and notably kept rising (Saad & Ting 2026, ledger `SAAD-TING-2026`; astro-ph only, mixture-model estimate, no labelled human-vs-LLM corpus). That is a property of one list's aggregate signal in that corpus, not a discount on any word in this table; words are not added here from detector output.

| Class | Words/phrases |
|---|---|
| Abstract-grandeur nouns | tapestry, testament, symphony, kaleidoscope, landscape, realm, journey, beacon, camaraderie, solace, resilience, nuance, myriad |
| Performance verbs | delve, underscore, foster, harness, navigate, resonate, elevate, embrace, transcend, unravel, ignite, grapple, weave/weaving |
| Inflation adjectives | intricate, vibrant, palpable, profound, pivotal, crucial, seamless, robust, transformative, multifaceted, fleeting, bustling |
| Fiction slop (F) | ozone, petrichor, shimmering, thrums, gossamer, "barely above a whisper", "eyes gleam/glint/alight", "despite herself", "breath catches", "heart skips", "shivers down the spine", "voice like [material]" |
| Signature phrases (L) | unspoken, the weight of, hung in the air, the air was thick, in the pit of her/my stomach, a constant reminder of |
| Formula phrases (R) | paving the way, it's important to note, in a world of/where, a testament to, cautionary tale, "amidst" |
| Filter words (F) | felt, seemed, realized, noticed, knew, watched as — delete the filter, render the thing directly |

## 4 What to add back — the underused human register

Instruct-tuned models systematically suppress these (P: usage 13–80% of human rate). Restore them *to the degree the genre and the author's voice allow* — sprinkled, not poured:

| Restore | Examples |
|---|---|
| Contractions | don't, it's, wouldn't |
| Discourse particles and fillers | well, anyway, just, really, actually |
| Plain causal connectives | because (GPT-4o uses it at 20% of human rate), so |
| Hedges and emphatics | almost, sort of, for sure, obviously |
| Negation | "no answer was good enough" — synthetic negation runs at half human rate |
| Pro-verb do | "and she did" |
| Plain speech tags | *says/said* on repeat is human; rotating *notes, observes, remarks, muses* is machine elegance |
| First/second person, direct questions | where POV permits |
| Coarse or blunt language | where the register genuinely calls for it |

Polishing strips coarse language too: Llama-3.1-8B deleted profanity from 82% of the messages that had it, and across fourteen polishing conditions (four open-weight polishers, back-translation included) toxicity retention, how closely a model reader's scores over the whole test set still track the annotated hostility, fell by a fitted 9.7 points per tenth of tokens changed (Chen & Chen 2026, ledger `CHEN-POLISH-2026`; a population-level slope, not a loss measured per message; readers were models, not people).

**Restoring is not padding.** Machine editing of human prose leaves a trace of its own, and it is not the words it changes: relative to their human sources, machine-edited texts show a sharp fall in lexical density (share of content words; d = −3.10) with entropy down and lexical diversity barely up — the reverse of the generation footprint, which raises both (Shan et al. 2026, ledger `SHAN-EDIT-2026`; measured on English, extended to other languages as a Sepia inference). Read plainly: an editor's fingerprint is the filler it pours in around the content. Telling the editor to sound human does not clear its word choice either: when claude-sonnet-4-6 edited 1,501 dental abstracts published in 2021, held-out edits carried about 29 of the listed two-word formulas per 1,000 words against about 10 in the originals, and an added instruction to avoid machine-sounding wording cut the word-choice differences by only 10–32% (Better et al. 2026, ledger `BETTER-EDIT-2026`; one model, one field). So on refactor, before finishing, run two tests. The **deletion test** on every word or phrase you added: strike it; if the sentence still parses and still says the same thing, it was filler — delete it. The **reversion test** on every replacement: put back what it replaced; if the old wording was sound and said the same in fewer words, keep the old. Repair fails both tests and stays: the article and preposition a broken sentence needs, the subject a split run-on needs, the verb that replaces a nominalization, the reordering that makes an ungrammatical sentence grammatical; repair is not growth. The items in the table above are restored on purpose and would fail neither test's spirit, so they are allowed on one condition: the same edit must have removed filler somewhere in the passage, and the passage must not end longer than it began. Generation and editing leave different traces and are checked differently: §2–3 and §5 hunt the generation trace; this paragraph guards the editing trace.

## 5 Genre alignment and sentence rhythm

Reinhart et al. report that instruction-tuned models favor an informationally dense, noun-heavy style and struggle to match genre-aligned variation (P). Before editing, state the target register (literary / pulp / YA / essayistic) and edit toward *that* — a de-AI'd thriller and a de-AI'd literary story should not end up in the same voice. Sentence length variance, contraction rate, and vocabulary plainness are genre parameters, not universal constants.

**What is measured about sentence length.** The *spread* of sentence lengths inside a text is smaller in LLM output than in human writing wherever it was measured directly, and the tail shares point the same way for the generation each one covers: within-paragraph standard deviation and the length difference between consecutive sentences both run higher in human paragraphs (D, GPT-3.5 era, values not printed); Chinese answers show a per-answer sentence-length SD of 9.248 vs 6.729 words (Z, GPT-3.5 era); sentences of 41 tokens or more are 12.0% of human sentences against 5.5% for a 2023 base model (M); sentences of 1–15 tokens make up 32–33% of human news sentences against 1–4% for 2025 instruction-tuned models, but 35–39% for 2023 base models, more than human (G), so G's short tail supports the direction for the 2025 generation only. Tail shares are not a measure of spread, and that the direction holds across both generations is a Sepia reading of these four studies, not a result any one of them measured. Three further English studies find the same direction only *between* texts (the spread of per-essay means), which is consistent but is not evidence for a within-text check and is not counted here. The *mean* is not a signal: against 2023 base models human sentences were about 10–20% longer, while 2025 aligned models write sentences 15–30% longer than humans (G, the paper's own wording), and on one Chinese corpus the direction flips with the unit of count (Z). One English study prints a within-text SD, but not for raw model output: 90 students' own writing against writing they did with ChatGPT and then paraphrased and retyped, two prompt responses per condition joined into one sample, 14.67 vs 13.07 tokens (median over windows of each sample, p = .03; `KUMAR-2026`). That figure and the Chinese one above each come from one corpus, so no numeric threshold exists to quote, and none is set here. One reader-side study points the same way: across 124,615 ICLR reviews (2018–2025), human reviewers' scores rise with a paper's within-text sentence-length SD in every year (standardized β +0.045 pooled 2018–2020, +0.052 pooled 2023–2025), and a frozen LLM rater scoring the same papers shows no such association (−0.020, −0.001); the same reviewers stopped rewarding non-domain lexical complexity over the period (+0.142 in 2018 to −0.015 in 2025) while the frozen rater held at +0.080 to +0.082 (ledger `ZHENG-2026`; academic reviews only, and the size of the human sentence-length effect did not change across years). That is a preference of expert readers, not a detector feature, and it adds no threshold to the check below.

**Check (Sepia inference).** Look for runs of adjacent sentences of about the same length — three or more in a row; "three" and "about the same" are reading conventions, not measured limits. This is the within-text form of D's consecutive-sentence-difference feature, and it works in any language and any unit of count as long as the unit is used consistently. Such a run is a *candidate* signal that counts only alongside other hits (slop is cumulative, §3). Do not score a passage by counting sentences under or over a length cutoff: the tail rates above are corpus-level and genre-specific, measured in tokens on news leads (G, M) and in words on science paragraphs (D), so a paragraph with no very short or very long sentence is ordinary human prose, and no per-passage cutoff can be derived from them. The check needs running prose of at least paragraph length, which is the unit D measured: a one-line reply, a bullet list, a table, or a commit-style release note has no rhythm to measure, and the scan reports `none`. For Chinese, `languages/zh.md` gives the same check with the Chinese numbers.

**Fix.** Break the run by moving words, never by adding them (the 74/18/8 rule above): split one long sentence, merge two short ones, or delete a clause. Which way to break it comes from the text — a run of long sentences wants one short one, a run of short ones wants one long one. Do not shorten everything: a passage of uniformly short sentences is the same defect seen from the other side, and it reads as pastiche. One measured prior may inform the direction: when the model that produced the text under check — the author on review and on refactor's diagnostic stage, the executor on write — is one of the four 2025 aligned releases G measured (Qwen 2.5, LLaMA 3.3, Mistral v0.3, GPT-4o, on news leads), the short sentences are the ones that went missing; for every other family, including Claude and Gemini, no sentence-length study exists, and a current executor reviewing human or older-model text does not import the prior either.

## 6 The read-aloud test

Grammatically correct but unsayable is a distinct slop dimension (S: "the earthen area that formerly held the puddle was now dry"). Read dialogue and any sentence you rewrote aloud (mentally): if no native speaker would say it or write it in a letter, redo it in speech-shaped syntax.

## 7 False-positive whitelist

Do **not** flag or "fix" these — over-correction is its own fingerprint:

| Not evidence of AI | Why |
|---|---|
| Correct grammar and clean punctuation | Plenty of humans write cleanly; imperfection-injection is a detectable gimmick |
| A single em-dash, semicolon, or "delve" | One hit means nothing; only clusters count |
| Neutral or formal tone in a formal genre | Register match beats forced casualness |
| A banned word inside protected quoted material (`SKILL.md` quoted-material guardrail) | It keeps its texture |
| The author's own verified habits | If the user's samples use em-dashes or "moreover," those stay |
| Moderate ordinary sentences | Slack is human; do not polish every line to distinctiveness |
| Punctuation density, or a comma/period count | Measured directions contradict: on one Chinese Q&A corpus, punctuation density reads 0.135 human vs 0.136 ChatGPT (Z) while the punctuation share of tokens reads 16.0% vs 13.4% (Guo et al. 2023, same corpus); in English news the human share is 11.88% against 10.77–12.14% for four base models, one of them above human (M). No per-type human-vs-LLM count (comma, period, semicolon) exists for English or Chinese. The English pipeline that Pangram described in its 2025 workshop paper (a 12B-parameter classifier) lower-cased and unidecode-normalized input before scoring, which collapses typographic variants toward ASCII (an em dash arrives as two hyphens, curly quotes as straight ones) rather than erasing them; its 2026 architecture is different and its preprocessing undescribed. That weakens glyph choice as something such a detector reads without ruling it out; the whitelist rests on the contradictory measurements above, not on this |
| Em dash frequency as a model-agnostic tell | Measured per 1,000 words across 2025–26 releases: 10.62 (GPT-4.1), 9.09 (Claude Opus 4.6), 1.43 (GPT-5.4), 0.00 (Llama 3.x), against a human mean of 3.23 from eight essays (E). The rate moves with the writing condition as well as the release: Graphite's 2026 marketing report (ledger `GRAPHITE-OPUS-5-5-2026`) puts the same Opus 4.6 at 0.065× its human web articles under one web-article prompt, about 0.2 by Sepia's arithmetic. Em dash frequency is therefore never a tell on its own: an em dash is one hit within a cluster (the single em-dash row), and a release habit that uses one is hunted only where `model-fingerprints.md` names it. Chinese dash glyphs: `languages/zh.md` §1c |
| Paragraph count or average paragraph length | Directions contradict across corpora: LLM paragraphs longer in how-to text (82.01 vs 68.83 words), shorter in generated papers (39.82 vs 51.12), and more numerous in Chinese answers (3.681 vs 1.442). Only uniformity of paragraph length *within* the text is a signal (`discourse-pass.md` §3) |

> Informality is not a disguise. In Russell et al.'s tested humanization conditions, expert readers still detected other machine-patterned cues; adding casual language alone did not remove them. The claim does not establish that every informal model output is detectable.
