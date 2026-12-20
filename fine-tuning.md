# A better loss curve can hide a broken rule

[Abhyudaya B Tharakan](https://github.com/ALikesToCode) · On-device language models · November 2026

I wanted a small language model to keep track of facts across a conversation. If two characters share a secret, a third character who wasn’t there shouldn’t know it. My first two tests made the fine-tune look like a clear improvement. Neither asked that question directly.

![Held-out loss fell from 2.698 to 2.047 over 225 updates. In a separate test the judge flagged at least one rule violation in 17 of 18 replies for each model.](./loss.svg)

## What improved

I fine-tuned LFM2.5-2.6B with a rank-32 LoRA adapter across the linear layers. I split the examples by conversation so the same conversation could never appear on both sides. After filtering, I had 1,800 training examples and 239 held out. Only the target tokens contributed to loss.

Two epochs took 225 optimiser steps. I merged the adapter and exported a 4-bit and an 8-bit build for LiteRT-LM. The files were 1.53 GB and 2.80 GB respectively.

| Optimiser step | 0 | 50 | 100 | 150 | 200 | 225 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Held-out loss per target token | 2.698 | 2.126 | 2.073 | 2.056 | 2.047 | 2.047 |

I also asked a judge model to pick the better reply for each of 47 prompts. I showed it each pair twice, reversing the order the second time. The fine-tune won **79 of 94 votes**.

Counting by prompt made the uncertainty easier to see.

- On **33 prompts**, the fine-tune won in both orders.
- On **one prompt**, the base model won in both orders.
- On **13 prompts**, the winner changed when I reversed the order.

Those were 47 comparisons. Counting both votes as independent observations would exaggerate the amount of evidence.

## What still broke

I set up three scenarios with explicit facts and constraints. Each model generated six replies per scenario, using the phone’s sampling settings on a laptop. A judge model saw the facts and the replies under shuffled labels. I counted a reply once if the judge found at least one hard rule violation.

| Model | Replies flagged | Replies without a flag |
| --- | ---: | ---: |
| Base | 17 | 1 |
| Fine-tuned | 17 | 1 |

Three scenarios give a useful failure case. They cannot establish a general failure rate, and identical counts do not tell me whether the models made the same mistakes. The test also says nothing about latency or accuracy on a particular handset.

## What I changed

I started testing the constraints separately from overall preference. A reply can be more fluent and still give someone a fact they never learnt. I held back three later candidates that failed the check.

The training conversations and individual replies are private. These are aggregate measurements from my run. [More of my experiments](https://www.abhyu.in/#also).
