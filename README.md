# ![Abhyudaya B Tharakan · Consulting, research and engineering](./signature.png)

**AI agent evaluation · Technical Lead & Principal Consultant** · India · [Portfolio](https://www.abhyu.in/) · [LinkedIn](https://www.linkedin.com/in/alovestocode/) · [Email](mailto:talksto@abhyu.in)

**How do we know when an AI agent has actually finished its work correctly?** Agents say "done" when they aren't. A reviewer that catches every false claim can also refuse most of the good work. I measure both mistakes, say where my own numbers are weak, and build tools from what I find.

## What I've found so far

- **[What should a rejection have to prove?](https://github.com/ALikesToCode/UntilProven/blob/main/study/burden-of-proof/REPORT.md)** When every refusal needed an input that breaks the code, a reviewing model refused 14.6% of the correct work instead of 18.1%, and it caught 70.7% of the wrong work instead of 74.9%. Asking it plainly whether the work is right did about as well.
- **[Five coding agents said "done" in 149 of 150 runs.](https://github.com/ALikesToCode/UntilProven/blob/main/benchmark/REPORT.md)** Eleven of those failed hidden tests, or six once I removed disputed assertions. A gate with an independent reviewer stopped all eleven and also refused 110 of 138 pieces of correct work.
- **[Twelve fresh chats agreed on the same wrong answer.](https://www.abhyu.in/blog/wrong-twelve-times)** I asked Claude Opus 5.6 to copy one feature of bash 5.3. All twelve functions followed version 5.2, and every reply said it was sure. The slip is small, 18 of 19,998 test words, but asking again would never have shown it.
- **[A model that does a job well can be bad at checking it.](https://github.com/ALikesToCode/IRAA#readme)** One small model prepared every release ticket correctly, then approved all six flawed proposals it was asked to review.
- **[Two passing examples hid the same bug eight times.](https://www.abhyu.in/blog/two-passing-examples)** All eight solutions passed both examples and deleted a saved label they should have kept. Swap the inputs and try it.

Nobody outside has repeated these measurements yet. If you'd like to try, start with the first two: their raw records are public, and one command counts them again. I'd love to hear what doesn't hold.

## The tools behind it

| Project | What it does |
| --- | --- |
| [UntilProven](https://github.com/ALikesToCode/UntilProven) | Keeps a task open until someone other than the agent has seen proof for every criterion. Works as a command line, a tool server, a Claude Code hook and a Jira app |
| [IRAA](https://github.com/ALikesToCode/IRAA) | Tests who should do a job and who should check it, on pairs of cases that look alike and need opposite actions. A pair counts only when both are right |
| [MultiLLM-Proxy](https://github.com/ALikesToCode/MultiLLM-Proxy) | The gateway my experiments run on: one API in front of 25 model providers, with scoped keys, failover and cost records |
| [CounterLab](https://github.com/ALikesToCode/CounterLab) | Tests a claim about a machine learning notebook: lock a prediction, run a controlled check, and let fixed code decide whether the evidence counts |

## Where it has to work

I lead a cross-functional team of about **150 people** in public education in Himachal Pradesh, as the primary author of our reports for state officials and the sole software engineer for our core platforms. I consult through the implementing agency for Samagra Shiksha.

I built [SAARTHI](https://www.abhyu.in/work/saarthi) for web and Android, where teachers had submitted **over 114,000 answers** by November 2026. My team developed 2,544 practice items under my direction, and the state's academic authority vetted them. [See the five live systems and reports](https://www.abhyu.in/#state).

## Fine-tuning and distributed systems

- **109 experiments on one forecasting problem.** The biggest gain came from a teacher network that could see 16 rows ahead while the student saw only current and past rows. I rewrote inference for two PyTorch networks in NumPy and Numba, and they processed **39.4 million rows on one CPU core in 37 minutes 32 seconds**. 116th of 5,840 on the 17 November 2026 public leaderboard. [Article](https://www.linkedin.com/pulse/forecasting-from-anonymised-order-book-87-per-row-b-tharakan-hjjmf/) · [All comparisons](https://www.abhyu.in/#writing) · [Earlier streaming engine](https://github.com/ALikesToCode/wnn-connectome/blob/main/connectome/engine.py)
- **On-device fine-tuning.** I trained a LoRA adapter for LFM2.5-2.6B and exported builds for phones. Loss fell and a judge model preferred the result. A separate check still flagged a broken rule in 17 of 18 replies from both models, and I held back three later candidates that failed it. [Three tests for model quality](./fine-tuning.md)
- **Model routing.** With a five-person team I fine-tuned models that route student questions: [Qwen3-32B](https://huggingface.co/Alovestocode/router-qwen3-32b-merged) and [Gemma 3 27B](https://huggingface.co/Alovestocode/router-gemma3-merged).
- **Distributed inference.** I built and run [MultiLLM-Proxy](https://github.com/ALikesToCode/MultiLLM-Proxy) for **25 model providers**. When two workers race for the last slot, an optional [concurrency limit](https://github.com/ALikesToCode/MultiLLM-Proxy/blob/main/docs/admission-leases.md) grants a lease that expires if the worker dies. [When a stream is safe to retry](https://github.com/ALikesToCode/MultiLLM-Proxy/blob/main/docs/stream-preflight.md)
- **WebRTC.** For voice interviews, 12 of 110 test connections had unanswered ICE checks. Sending the offer before gathering candidates brought that to 0 of 101. [Notes](https://www.abhyu.in/#also)

I also maintain [Event Calendar for KDE Plasma 6](https://github.com/ALikesToCode/plasma-applet-eventcalendar), where I've merged seven pull requests from six outside contributors.

## Work with me

**[AI reliability review](https://www.abhyu.in/consulting?utm_source=github&utm_medium=profile&utm_campaign=ai_reliability)** (paid). I test one workflow with your engineers before you switch models or let an agent act for a customer. You keep the regression test and a written recommendation to ship, limit the rollout or hold.

[Email me](mailto:talksto@abhyu.in) about research engineering, technical leadership or advisory work.
