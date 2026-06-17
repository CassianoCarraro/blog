---
title: "My Thoughts on DORA State of AI-Assisted Software Development 2025 Research"
date: 2026-06-22
---
*22 Jun 2026*

At the end of last year the DORA team released the DORA State of AI-Assisted Software Development Research. I've been used to reading their annual research because I like the methodology they use and the diversity of teams and people they interview. Research usually yields interesting insights about software development practices.

In the 2024 research, AI was the new thing to look ahead to for the next year. So, in last year's research, AI's impact on software development was the central question - it couldn't have been any different. DORA's 2025 research includes more than 100 hours of qualitative data and survey responses from nearly 5,000 tech professionals from around the world. The key takeaway of the research is:

> *AI is an amplifier*

But this takeaway works for both sides of amplification - the good, magnifying the strengths of high-performing organizations; and the bad, magnifying the dysfunctions of struggling ones.

Let's take a look at some of the research results and I'll give my opinion on them.

## AI Adoption

For me the most impressive value is that 90% of respondents report using AI at work, a 14% increase compared to the 2024 report. This shows that adopting AI in our workflow is not an option, but a necessity. And I also think that many companies are investing in and encouraging their workforce to adopt AI tools because of the wonderful promises of return.

With this increase in AI adoption, people are experiencing the reality of AI usage outcomes, and for me it's becoming clearer that AI tools should be used as an auxiliary tool - in a software development context - rather than a replacement for developers. As we can see, the major interaction modes used are those with human supervision, and the fully autonomous agent mode is used infrequently.

![DORA Research image](/images/dora-research.png)
*Source: [DORA AI Capabilities Model](https://services.google.com/fh/files/misc/2025_dora_ai_capabilities_model.pdf)*

I suppose that autonomous usage is a good fit for PoC or personal projects that are not critical business yet. This type of usage on legacy projects or production environments of complex business systems can lead us to a chaotic state, as we're seeing in many cases of deletion of production data, creation of critical security problems, data leaks, and many other types of incidents that could bankrupt a company.

A consensus is that AI has a positive impact on individual productivity. I have the same feeling presented in the study that my productivity has moderately increased. This doesn't mean that AI is capable of turning a beginner programmer into a 10x better one. On the contrary, AI can hinder the evolution and efficiency of programmers if used inappropriately. For me, a basic understanding of computer science has become even more essential in this new era we are living in.

## Platform Engineering

Platform Engineering gets stronger in this scenario; teams need a solid tools base, infrastructure, policies, and simple workflows to empower their outcomes. The study shows that the internal platform has a direct impact not only on outcomes but also on team well-being. We should treat our platform as a whole product, putting a lot of effort into the capabilities listed before. The study suggests three imperatives for the platform era:

- Embrace the holistic: you can't fix a bad platform by improving on one feature. You need to focus on the entire team journey, from feedback loops to automation.
- Make your platform the foundation for AI: your platform is the strategic prerequisite for unlocking the organizational value of AI.
- Use your platform to calibrate your risk appetite: a great platform changes your organization's relationship with risk by making failure cheap and easily reversed.

By my perspective, these imperatives make much sense and are a good guide for platform engineers starting to architect a good enough platform - which is not an easy task, by the way. Today we have many ways to reach this objective and there is no shortage of market solutions that promise to deliver everything your team needs. Some points that I've learned through my experimentations are:


**Avoid as much as possible vendor lock-in**

AI needs context to deliver better results for tasks that need to be executed. Many vendors sell a complete platform that works very well only if you keep every context of your software development cycle inside it - like code, issues, security analysis results, logs, tracing, etc. I like to think of every component in the platform as an independent solution that can be changed at any time. Of course this way of thinking will add some overhead in tooling and process integration. But for me, flexibility is more important than the integration overhead.

**Don't make big commitments**

The worst thing you can do is commit to a platform to implement AI in your team's workflow. The commitment will probably be for a substantial amount, because of the subscription level needed to have all the functionalities required to keep context for AI tools. If your organization doesn't have the culture prepared to deal with it, you'll be hindering your development process and wasting money unnecessarily. I like to start with open-source or community tools and extract as much value as possible to deliver a platform that the team needs. Without a commitment you are free to change whenever you want.

**Focus on solving real problems of your current process**

Predefined platforms can solve many common software development ecosystem problems. But this does not mean that the platform will solve your organization's problem. As shown in the study, team members are a key part of platform development, their feedback is valuable and this is a good starting point to think about how you can improve processes by adding AI solutions. Sometimes you can find that you don't need AI in a specific flow, and that's perfectly OK. Just put AI in a flow if it will in fact help solve a real problem that cannot be solved by a "deterministic" tool. Always remember AI is expensive; in addition to technical feasibility, you must consider economic feasibility.

## Relationship to Key Outcomes

In this perspective, the study relates AI usage to some outcomes such as: organizational performance, code quality, team performance, individual effectiveness, product performance, valuable work, software delivery throughput, friction, burnout, and software delivery stability. The study concludes that across all these different levels AI is having a positive impact on most outcomes, with exceptions: it has no measurable relationship with burnout and friction, and it continues its detrimental relationship with software delivery stability. And the researchers believe that the value of AI is not going to be unlocked by the technology itself, but by reimagining the system of work it inhabits.

That makes perfect sense to me because we need changes in many aspects of the software development cycle, such as changes in requirements gathering, appropriate methods of requirements description (like Spec-Driven Development), improvements in CI/CD systems, a more thorough code review process, following the best security practices, and improvements in monitoring and system recovery. So, just introducing AI tools without these changes will probably burden your workflow.

## Suggested Reading

DORA. *DORA AI Capabilities Model*. 2025. Google, https://services.google.com/fh/files/misc/2025_dora_ai_capabilities_model.pdf. Accessed 18 May 2026.

DORA. *State of AI-Assisted Software Development*. 2025. Google, https://services.google.com/fh/files/misc/2025_state_of_ai_assisted_software_development.pdf. Accessed 18 May 2026.

***That's all folks!*** 👋
