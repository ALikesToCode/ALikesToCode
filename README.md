# Abhyudaya B Tharakan

I'm an applied AI engineer and technical lead based in India. I build tools to check the work of coding agents. As a consultant, I also build and run teacher assessment software for Himachal Pradesh.

**Open to applied AI and forward deployed engineering roles.** [Email me](mailto:talksto@abhyu.in) · [LinkedIn](https://www.linkedin.com/in/alovestocode/) · [Portfolio](https://www.abhyu.in/)

## When is a coding agent actually done?

I built [UntilProven](https://github.com/ALikesToCode/UntilProven) to check the evidence behind a completion claim. It runs from the command line, in Claude Code and in Jira.

I ran five coding agents on 30 Python tasks. Of 149 runs that claimed success, **11 failed hidden tests**. When I checked the grader, five failures hinged on ambiguous requirements. For instance, should joining an empty path with `a` give `a` or `/a`? [The test expected `a`](https://github.com/ALikesToCode/UntilProven/blob/main/benchmark/tasks/t30_normpath/hidden/disputed.json). I published the results with and without the disputed tests.

[Read the benchmark and disputed cases](https://github.com/ALikesToCode/UntilProven/blob/main/benchmark/REPORT.md) · [Inspect the results](https://github.com/ALikesToCode/UntilProven/blob/main/benchmark/records/full/results.md)

## Systems I build and run

**[MultiLLM-Proxy](https://github.com/ALikesToCode/MultiLLM-Proxy) · Python, Flask, Cloudflare Workers**

I built a gateway for 25 model providers. If one provider fails, the gateway can switch to another before the first response token reaches the caller. Once streaming starts, it keeps the answer with one provider.

**[SAARTHI](https://www.abhyu.in/work/saarthi) · TypeScript, PostgreSQL, Flutter**

By November 2026, teachers had submitted over 114,000 answers on the web and Android platform I built. We piloted the assessment and a bilingual AI coach with 100 teachers. The case study covers the privacy checks and the load test that broke the home screen.

## Machine learning and open source

**[Order book forecasting](https://github.com/ALikesToCode/wnn-connectome/blob/main/TECHNICAL_REPORT.md)**

I trained a recurrent model in PyTorch, then rewrote inference in NumPy and Numba. The challenge was to score 39.4 million rows on one CPU core in under an hour.

**[Event Calendar for KDE Plasma 6](https://github.com/ALikesToCode/plasma-applet-eventcalendar)**

I maintain the Plasma 6 port and have merged seven pull requests from six outside contributors.
