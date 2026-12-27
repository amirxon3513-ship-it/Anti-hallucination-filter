# Anti-hallucination-filter
The system I have suggested is aimed to reduce the amount of hallucinations to the minimum with the help of the new discipline called Contextual Logic, which operates and processes context as much as possible 


## Formula core
Inside the zip, `core/formula_core.js` derives the verdict from K and a mark ("matches" / "contradicts") without reading text. The marks can later be set by an AI. Check: `node core/test_formula_core.js` (111,151 combinations, 0 mismatches).

The filter is only as good as the marks: a wrong mark gives a wrong verdict.

## AI mode (v2.13)
The AI only marks whether a claim matches or contradicts each fact; it does not see K. The verdict comes from the formula over K. Run on 40 claims (WIUT attendance and conflicting sources): 39 correct, 0 false confirmations, 1 rejection in a disputed case. One run, small set, claims written by an AI, a fast model.

## Tests, 26-27 December 2026
Small sets on WIUT attendance rules and invented conflicting sources; claims and expected answers were written by an AI. Not a pilot and not a product accuracy figure.

| Who checked | Result | False confirmations |
|---|---|---|
| Local engine v2.9, 100 claims | 40/100 | 5 |
| AI alone | 100/100 | 0 |
| AI matches + K formulas | 100/100, rerun 99/100 | 0 |
| Same, conflicting sources | 59/60, rerun 29/60 (matching broke) | 1, rerun 11 |
| Double matching, disagreement gives U | conflict 60/60 and 37/60; attendance 96/100 and 100/100 | 0 |
| AI alone, conflicting sources | 60/60 | 0 |

No advantage over an AI alone has been shown yet.

The site in `anti_hallucination_filter_github_pages.zip` is version v2.13.
