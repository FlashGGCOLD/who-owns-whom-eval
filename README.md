# who-owns-whom-eval

Can a language model name a company's ultimate parent, and does it know when it can't?

**Status: work in progress.** This repository will hold the prompts, data splits and scoring code for an evaluation of language models on corporate-parent recall. It grows out of my research on parent inference from public registers (manuscript in preparation). Code will be added as it is cleaned up.

## Why

Most legal entities in public registers never name a parent. In the Global LEI System (GLEIF), the largest open source of parent-child links between legal entities, 127,901 of 3,228,124 entities disclose an ultimate parent. Group membership matters for credit, compliance and ownership transparency, so people are starting to ask language models who owns a company. Nobody has measured how often the answer is right.

## Pilot

One small open model, zero-shot: Qwen2.5-7B-Instruct, 4-bit, run locally, temperature 0. Input is the legal name, city, country and legal form. Output is one named company. The comparison is a trained retrieval system, on the entities a rule-based lookup of declared links cannot resolve.

| Split | 7B model, exact parent | Trained retrieval, exact parent | 7B model, right group | Trained retrieval, right group |
|---|---|---|---|---|
| Groups recur between training and test | 0.208 [0.173, 0.245] | 0.244 | 0.263 | 0.366 |
| Whole groups held out | 0.166 [0.130, 0.205] | 0.064 | 0.233 | 0.257 |

The model is scored on a stratified sample of 1,000 entities per split, re-weighted to all routed entities (3,903 and 3,630), with cluster-bootstrap 95% intervals. The retrieval system is scored on all of them.

Two things stand out.

- Where training data cannot help (held-out groups), the small model names the exact parent more than twice as often as the trained system. It is recalling, since it never saw the training data.
- It cannot tell what it knows. About 30% of its answers (301 of 990 and 326 of 991) match no entity in the register and count as wrong. When "unknown" was allowed as an answer, it said "unknown" for all 1,000 entities in both splits.

## Planned

1. **Closed-book.** Name, city, country and legal form in. One parent or "unknown" out, with a stated confidence.
2. **With candidates.** The same input plus 50 retrieved candidates. The model picks one or says none fits.
3. **Perturbed names.** Transliteration, legal form removed, former name, abbreviation, a typo.
4. **Model size.** The same conditions on larger models.

Scoring is at two levels, the exact ultimate parent and membership in the right corporate group, by group size, country and script.

## Data

GLEIF Level 1 and Level 2 files, which are public (CC0). The task concerns legal entities only. No personal data is used.

## Contact

Grayson Gong. Please open an issue.
