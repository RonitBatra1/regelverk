# regelverk-analyse

A small tool for finding **obligations (plikt), prohibitions (forbud), rights (rettighet) and exceptions (unntak)** in Norwegian regulations, and for measuring how well different methods do it.

It compares two methods on the same hand-labelled text:

1. **Rule-based baseline**: looks for modal verbs and key phrases (*skal, må, plikter, kan ikke, har rett til, gjelder ikke* …).
2. **LLM method**: sends each sentence, with its § and title, to a language model and asks for a label, the actor ("hvem") and the action ("hva").

The point is not the extractor itself but the loop: **build → measure against labelled data → look at the errors → improve.**

## How it works

```
regulation text ──► segment.py ──► sentences tagged §-ledd-sentence (e.g. §4-1-2)
                                        │
                     ┌──────────────────┴──────────────────┐
                baseline.py                              llm.py
                     └──────────────────┬──────────────────┘
                                   evaluate.py  ◄── hand-made labels (JSON)
                                        │
                     accuracy, precision/recall/F1 per class, list of errors
```

`segment.py` splits on `§ N. Title` headers and treats each line as one *ledd*. It does not split sentences on Norwegian abbreviations such as *jf.*, *f.eks.* or *nr.*.

## Usage

Requires Python 3.10+. There are no dependencies (pytest only for the tests).

```bash
# List norms found by the baseline
python -m regelverk extract data/eksempelforskrift.txt

# Score the baseline against the labels
python -m regelverk evaluate data/eksempelforskrift.txt data/eksempelforskrift.labels.json

# Same with the LLM (needs an Anthropic API key; results are cached in results/)
export ANTHROPIC_API_KEY=...
python -m regelverk evaluate data/eksempelforskrift.txt data/eksempelforskrift.labels.json --method both

python -m pytest -q
```

## Baseline results on the sample regulation

| | |
|---|---|
| Sentences | 19 |
| Accuracy | 0.84 |
| Macro-F1 | 0.81 |

The three errors show where keyword rules break down:

| Sentence | Correct | Baseline | Why the rules fail |
|---|---|---|---|
| *Forskriften **skal** bidra til at …* (§ 1) | ingen | plikt | "skal" in a purpose clause states a goal, not a duty |
| *Kommunen **kan** unnta opplysninger …* (§ 3) | unntak | rettighet | "kan" + exempting = an exception, not a right |
| *Statsforvalteren **fører** tilsyn …* (§ 8) | plikt | ingen | Norwegian law often states duties in the present tense, with no modal verb |

These are the cases the LLM method has to get right before it is worth its cost.

## Limitations / next steps

- `data/eksempelforskrift.txt` is a **made-up regulation** written for testing. Next step: run it on real regulations from [Lovdata](https://lovdata.no) (e.g. personopplysningsloven or forvaltningsloven) and label a sample by hand.
- The labels were made by one person. Real evaluation needs two annotators and an agreement measure (Cohen's κ).
- The baseline's actor guess is crude. For passive sentences (*Oversikten skal gjøres …*) it returns the object, not who is responsible.
- A single sentence can contain more than one norm, and a norm can span several sentences. Both are ignored for now.
