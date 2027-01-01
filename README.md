# ![Abhyudaya B Tharakan · Consulting, research and engineering](./signature.png)

**Technical Lead & Principal Consultant** · India · [Portfolio](https://www.abhyu.in/) · [All projects and repositories](https://www.abhyu.in/work) · [Résumé](https://www.abhyu.in/Abhyudaya-B-Tharakan-Resume.pdf) · [Email](mailto:talksto@abhyu.in)

I build and run education systems across multiple Indian states. In Himachal Pradesh alone, I’ve led technical delivery on projects worth millions of US dollars in total. I lead a cross-functional team of about 150 and am the sole software engineer for our core education platforms.

I write **Python, TypeScript and JavaScript**. I build distributed systems, run inference infrastructure and maintain the software after launch. When something breaks, I read the existing code, trace the failure and fix it. I personally review the code in every pull request merged into the projects I maintain.

## What I build and maintain

- **[Five live education systems](https://www.abhyu.in/#state).** I designed and built [SAARTHI](https://www.abhyu.in/work/saarthi) for the web and Android. Its bank has more than 10,000 questions. Teachers have submitted over 114,000 answers. The service has handled at least 10,000 production calls. I moved review allocation into one SQL function and cut the time from 338 ms to 21 ms in a separate local PostgreSQL test with 30 concurrent clients. I also train teachers and ship fixes for problems they report.
- **[Distributed inference](https://github.com/ALikesToCode/MultiLLM-Proxy).** I run a gateway across 25 model providers. If a worker crashes while holding a slot, its [lease expires](https://github.com/ALikesToCode/MultiLLM-Proxy/blob/ab37fe9d1809fff2535bbb076eae704e02e0b272/docs/admission-leases.md) so another worker can take over. A provider can send HTTP 200 and then stream an error. In strict mode the gateway [checks the start of the stream](https://github.com/ALikesToCode/MultiLLM-Proxy/blob/ab37fe9d1809fff2535bbb076eae704e02e0b272/docs/stream-preflight.md) before it sends anything to the client.
- **Fine-tuning and hosting.** I’ve fine-tuned DeepSeek and hosted large language models for inference. At IIT Madras, our five-person CourseGPT team fine-tuned [Qwen3-32B](https://huggingface.co/Alovestocode/router-qwen3-32b-merged) and [Gemma 3 27B](https://huggingface.co/Alovestocode/router-gemma3-merged) to route student questions. For phones, I [trained a LoRA adapter and exported 4-bit and 8-bit builds](./fine-tuning.md).
- **[Open Time for Care](https://open-time-for-care.cserules.workers.dev/).** I’m building hospital software for patients, doctors and staff. When a doctor needs a booked slot for an urgent case, what happens to the person who had it? I keep their request open until staff confirm a replacement. You can [plan a day across campuses](https://open-time-for-care.cserules.workers.dev/day) and [follow a visit from the patient’s phone](https://open-time-for-care.cserules.workers.dev/trial?case=outpatient-visit).
- **[SAIL Bhilai Steel Plant](https://bspbyabhyudaya.pages.dev/).** I scanned and digitised 24 months of handwritten Merchant Mill records covering 2,232 shifts. I built a workflow to check the entries against the logbooks and match events across three departments. That let me trace delays at shift handovers. A separate analysis of motor load showed a rise before an eight-hour stoppage at Stand 4. [Watch my discussion with the mill head](https://www.youtube.com/watch?v=azPrsLqNbpg).
- **[Forecasting under a CPU limit](https://github.com/ALikesToCode/wnn-connectome).** I rewrote inference for two PyTorch networks in NumPy and Numba. One CPU core processed 39.4 million rows in 37 minutes 32 seconds. My entry [ranked 116th of 5,840](https://www.abhyu.in/#forecasting) on the 17 November 2026 public leaderboard.
- **[Event Calendar for KDE Plasma](https://github.com/ALikesToCode/plasma-applet-eventcalendar).** I maintain the Plasma 6 port and have reviewed and merged seven pull requests from six outside contributors. When a Qt update made events disappear, I traced the missing dates to a handler that updated a copy of each event. [The fix](https://github.com/ALikesToCode/plasma-applet-eventcalendar/pull/54) makes the parser update the original.

## How I write software

I start with what users need and where the system can fail. That tells me which data structures, algorithms and tools fit. On the web I use **HTML, CSS, Vue.js and Next.js**. I care more about getting the implementation right and keeping it maintainable than following a trend.

In the hospital planner, two bookings can look fine on a calendar and still be impossible to attend. I sort the visits by time, look up the travel time between each pair of campuses and compare the arrival with the next clinic’s reporting deadline. I keep this logic separate from the screens so I can test it on its own.

I use the same approach in [HomeCrew](https://github.com/ALikesToCode/homecrew). Hiding a reserved time in the calendar can’t stop two simultaneous bookings. The database enforces that rule even if both requests arrive together.

## How I check AI systems

When a coding agent says a task is done, how often is it right? I test both ways a reviewer can fail. It can let a broken solution through or send a correct one back for another round.

**[What did it cost to catch eleven failures?](https://github.com/ALikesToCode/UntilProven/blob/main/benchmark/REPORT.md)** Five agents claimed success in 149 of 150 runs. Eleven of those claims failed hidden tests. The independent review gate stopped all eleven and also rejected 110 of the 138 solutions that passed. One of those 110 stopped before review because its evidence file was unreadable. Five of the eleven failures depended on requirements I found debatable.

**[What if the reviewer has to show a failing input?](https://github.com/ALikesToCode/UntilProven/blob/main/study/burden-of-proof/REPORT.md)** The study covered 749 submissions. In the paired comparison, the gate rejected 14.6% of 469 passing submissions, down from 18.1%. It caught 70.7% of 248 failing submissions, down from 74.9%. A plain question about correctness did about as well as requiring proof. How you count missing answers matters.

## Reproduce the work

- [UntilProven](https://github.com/ALikesToCode/UntilProven) checks evidence before closing a task. [Recount the study](https://github.com/ALikesToCode/UntilProven/tree/main/study/burden-of-proof#readme) or try judging a disputed case yourself.
- [IRAA](https://github.com/ALikesToCode/IRAA) pairs similar requests that need opposite actions. A calendar change can be right one day and impossible the next. Can the same model handle both?
- [CounterLab](https://github.com/ALikesToCode/CounterLab) tests claims about machine learning notebooks. [MultiLLM-Proxy](https://github.com/ALikesToCode/MultiLLM-Proxy) runs the model calls behind my experiments.

My [upstream work](https://github.com/pulls?q=is%3Apr+author%3AALikesToCode+-user%3AALikesToCode) focuses on how agent benchmarks score incomplete runs and missing answers.

[Research notes and systems work](https://www.abhyu.in/#writing) · [Consulting](https://www.abhyu.in/consulting) · [LinkedIn](https://www.linkedin.com/in/alovestocode/)

If you repeat a result, I’d like to hear where it breaks. [Send me the case](mailto:talksto@abhyu.in).
