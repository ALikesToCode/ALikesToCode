# ![Abhyudaya B Tharakan · Consulting, research and engineering](./signature.png)

**Technical Lead & Principal Consultant** · India · [Portfolio](https://www.abhyu.in/) · [LinkedIn](https://www.linkedin.com/in/alovestocode/) · [Email](mailto:talksto@abhyu.in)

I lead a cross-functional team of about **150 people** in public education in Himachal Pradesh. I’m the primary author of our reports for state officials and the sole software engineer for our core platforms. I also [fine-tune language models](./fine-tuning.md) and [run distributed systems](https://github.com/ALikesToCode/MultiLLM-Proxy).

**[Paid AI reliability review](https://www.abhyu.in/consulting?utm_source=github&utm_medium=profile&utm_campaign=ai_reliability)** · Is it safe to retry a failed stream, switch models or let an agent change customer data? I test one workflow with your engineers. You keep the regression test, run instructions and a written recommendation on whether to ship, limit the rollout or hold.

**[How two passing examples hid the same bug eight times](https://www.abhyu.in/blog/two-passing-examples)** · I gave a coding agent two examples of when to delete a setting. All eight solutions passed both and deleted a saved label they should have kept. Try swapping the inputs, then [check the results of all 360 runs](https://www.abhyu.in/blog/two-passing-examples#data).

## Five live systems in public education

I consult through the implementing agency for Samagra Shiksha, Himachal Pradesh. I built [SAARTHI](https://www.abhyu.in/work/saarthi) for web and Android. District officers can track completion while feedback stays private to the teacher. Teachers submitted **over 114,000 answers** by November 2026.

My team developed 2,544 practice items under my direction. The state’s academic authority vetted them. I also built Samarth for training and certification, a lesson-plan portal and the TLM Lab catalogue. I lead technology and publishing for Manthan, the training-needs assessment app. [Explore the five systems and reports](https://www.abhyu.in/#state).

## 109 experiments on one forecasting problem

I trained a model to predict price movements from an order book. The biggest gain in my 109 comparisons came from letting a teacher network see 16 rows ahead during training. The student learnt from that teacher but could only see the current and past rows.

With one hour to process **39.4 million rows on one CPU core**, I rewrote inference for two PyTorch networks in NumPy and Numba. Sharing the feature calculations helped the pair finish in **37 minutes 32 seconds**. I ranked **116th of 5,840** on the 17 November 2026 public leaderboard.

[Technical article](https://www.linkedin.com/pulse/forecasting-from-anonymised-order-book-87-per-row-b-tharakan-hjjmf/) · [All 109 comparisons](https://www.abhyu.in/#writing) · [Earlier streaming engine](https://github.com/ALikesToCode/wnn-connectome/blob/main/connectome/engine.py)

## Language models, from training to deployment

**On-device fine-tuning.** I trained a rank-32 LoRA adapter for LFM2.5-2.6B and exported 4-bit and 8-bit builds for phones. I wrote [three tests for model quality](./fine-tuning.md) to separate lower loss, judge preference and adherence to constraints.

**Model routing.** At IIT Madras, our five-person CourseGPT team fine-tuned models to route student questions. Explore the merged [Qwen3-32B](https://huggingface.co/Alovestocode/router-qwen3-32b-merged) and [Gemma 3 27B](https://huggingface.co/Alovestocode/router-gemma3-merged) checkpoints.

**Distributed inference.** I built and run [MultiLLM-Proxy](https://github.com/ALikesToCode/MultiLLM-Proxy) for **25 model providers**. When two workers race for the last slot, an optional [concurrency limit](https://github.com/ALikesToCode/MultiLLM-Proxy/blob/main/docs/admission-leases.md) grants a renewable lease. If the worker dies, the lease expires. [When a stream is safe to retry](https://github.com/ALikesToCode/MultiLLM-Proxy/blob/main/docs/stream-preflight.md)

## How I test systems

- **[Coding agents](https://github.com/ALikesToCode/UntilProven/blob/main/benchmark/REPORT.md).** I tracked [46,856 runs](https://www.abhyu.in/#fleet) across my work. In a separate benchmark, 149 of 150 runs claimed success. Eleven of those failed hidden tests. Removing disputed assertions left six failures on the same submissions.
- **[WebRTC](https://www.abhyu.in/#also).** I built Vettara for voice interviews. In interleaved Chromium trials with relay routes available, **12 of 110 connections** had unanswered ICE checks. When I sent the offer before gathering candidates, that fell to **0 of 101**.

## More of my work

For my [Bhilai Steel Plant capstone](https://www.abhyu.in/#also), I traced a rolling stand failure in load data. I also maintain [Event Calendar for KDE Plasma 6](https://github.com/ALikesToCode/plasma-applet-eventcalendar) and have merged seven pull requests from six outside contributors.

[Email me](mailto:talksto@abhyu.in) about technical leadership, research engineering or advisory work.
