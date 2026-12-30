# ![Abhyudaya B Tharakan · Consulting, research and engineering](./signature.png)

**Agent evaluation and automated oversight** · India · [Portfolio](https://www.abhyu.in/) · [Email](mailto:talksto@abhyu.in)

When should a coding agent be allowed to say “done”? I build systems that check the work and measure both mistakes a reviewer can make. One lets a broken solution through. The other sends a correct solution back for another round.

## Two results worth checking

**[What did it cost to catch eleven failures?](https://github.com/ALikesToCode/UntilProven/blob/main/benchmark/REPORT.md)** Five agents claimed success in 149 of 150 runs. Eleven of those claims failed hidden tests. The independent review gate stopped all eleven and also rejected 110 of the 138 solutions that passed. One of those 110 stopped before review because its evidence file was unreadable. Five of the eleven failures depended on requirements I found debatable.

**[What if the reviewer has to show a failing input?](https://github.com/ALikesToCode/UntilProven/blob/main/study/burden-of-proof/REPORT.md)** The study covered 749 submissions. In the paired comparison, the gate rejected 14.6% of 469 passing submissions, down from 18.1%. It caught 70.7% of 248 failing submissions, down from 74.9%. A plain question about correctness did about as well as requiring proof. How you count missing answers matters.

## Reproduce the work

- [UntilProven](https://github.com/ALikesToCode/UntilProven) checks evidence before closing a task. [Recount the study](https://github.com/ALikesToCode/UntilProven/tree/main/study/burden-of-proof#readme) or try judging a disputed case yourself.
- [IRAA](https://github.com/ALikesToCode/IRAA) pairs similar requests that need opposite actions. A calendar change can be right one day and impossible the next. Can the same model handle both?
- [CounterLab](https://github.com/ALikesToCode/CounterLab) tests claims about machine learning notebooks. [MultiLLM-Proxy](https://github.com/ALikesToCode/MultiLLM-Proxy) runs the model calls behind my experiments.

## Engineering in practice

I’m a principal consultant and technical lead in public education in Himachal Pradesh. I lead a cross-functional team of about 150 and built [SAARTHI](https://www.abhyu.in/work/saarthi) for teachers on the web and Android.

I maintain [Event Calendar for KDE Plasma](https://github.com/ALikesToCode/plasma-applet-eventcalendar). My [upstream work](https://github.com/pulls?q=is%3Apr+author%3AALikesToCode+-user%3AALikesToCode) focuses on how agent benchmarks score incomplete runs and missing answers.

[Research notes and systems work](https://www.abhyu.in/#writing) · [Consulting](https://www.abhyu.in/consulting) · [LinkedIn](https://www.linkedin.com/in/alovestocode/)

If you repeat a result, I’d like to hear where it breaks. [Send me the case](mailto:talksto@abhyu.in).
