# When contact looks right but placement goes wrong

[中文笔记](README.zh-CN.md) · [Profile](../../README.md)

In a generated suitcase motion, contact F1 reached **0.93**. The suitcase still ended **25.9 cm** from its reference position. That example made me ask how often accurate contact timing and inaccurate placement occur together.

![Final position errors for 150 motions with high contact F1. Of these, 35 exceeded 10 cm.](endpoint-error.svg)

## What I measured

I helped evaluate [DecHOI](https://arxiv.org/abs/2512.19049) using the authors’ public checkpoint. Our run covered **482 sequences from 13 object categories**, one sample per sequence, with 120 frames and 1,000 DDPM steps. I checked the metric definitions and compared sequence-level results. The table shows two of the measures I examined.

| Measure | Paper, Table 1 | Our run |
|---|---:|---:|
| Mean contact F1 | 0.67 | 0.6705 |
| Mean final object position error | 6.91 cm | 6.93 cm |

The [evaluation code](https://github.com/kuai-lab/cvpr26_Decoupled_HOI/blob/fe97e4712cd4f370610116911a0ab840ac11f205/evaluation_metrics.py) estimates contact from a 5 cm hand-to-object distance threshold. F1 compares the resulting contact labels with the reference labels. Final position error measures the distance between the predicted and reference object centers in the last frame. A hand can follow an object closely while both drift off course.

## How sensitive is the count to the cutoff?

I grouped the same sequences using four minimum F1 scores. The rows overlap. The cutoffs are exploratory and do not define success on the original benchmark.

| Minimum contact F1 | Sequences | Final error above 10 cm | Share |
|---:|---:|---:|---:|
| 0.80 | 239 | 49 | 20.5% |
| 0.85 | 188 | 41 | 21.8% |
| 0.90 | 150 | 35 | 23.3% |
| 0.95 | 82 | 22 | 26.8% |

Even at 0.95, 22 sequences exceeded 10 cm. The mix of objects changes across rows. These counts cannot establish that improving contact harms placement.

## Research log

- **October 2026** — Reproduced selected public-weight inference metrics. I checked how the evaluator computes hand contact and final position error. This run did not reproduce training or the full paper.
- **November 2026** — Examined how contact timing changes during approach, transport and release. I started separating the question of when the hand touches an object from whether it slips during transport.
- **December 2026** — Reviewed contact, hand penetration and motion continuity together. For a placement task, I would define a task-specific tolerance first, then use contact timing and slip to diagnose failures.

These observations concern generated human motion. I have not tested the conclusions on a physical robot. This personal log shares aggregate observations from the public baseline. I used AI assistance for coding, analysis checks and editing.
