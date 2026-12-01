---
layout: post
title: "Bayesian Updating: Realigning Myself"
date: 2026-11-30
permalink: /posts/realignment
description: "Frank Hu on how arriving at Yale and discovering AI alignment exposed the misspecified reward function behind his high school years, and what he is optimizing for now."
tags:
 - "Yale"
 - "Academic"
image: /images/posts/ineedmoreknowledge.png
---

Never before in my life have I been more regretful, excited, and nervous.

My first couple months at Yale have been really transformative. I think I lacked purpose before coming to college -- that is, purpose that wasn't getting into college. I remember being in elementary school when it was decided for me that Cornell would be a safety school (which, by the way, I think Cornell is a fantastic institution). Misguided and under the enormous pressure of having to get into Harvard and only Harvard (which, by the way, is a *terrible* institution, #huckfarvard), my "passion" or "purpose" was populating extracurricular and award lists. 

Besides the fact that those things, grades, test scores, are only a small component of what admission officers look at, I realize that so much of what I did in high school wasn't driven out of a pure, genuine interest to do those things. Being at college has given me the exposure that I was so lacking before; it's real life now. Some of the most impactful exposure I've received here is [YAIA](https://www.yaleaia.org/): Yale AI Alignment. A brief summary for those unfamiliar: AI is getting increasingly capable of doing lots of things, good and bad. How do we make sure that it does good things and not [bad things](https://openai.com/index/hugging-face-incident-and-the-road-ahead/)? 

[AI alignment clubs at colleges](https://www.lesswrong.com/posts/cGzQBRDrpNHoYtbKN/what-mistakes-has-the-ai-safety-movement-made) have received their fair share of scrutiny and criticism due to their [close ties with Effective Altruism and Open Philanthropy sponsors](https://www.nytimes.com/2025/08/04/technology/rationalists-ai-lighthaven.html), but though there may be political/corporate interests at play when it comes to this topic, that does not change the fact that, all of a sudden, I know what I want to work towards. 

This newfound interest of mine has really spawned regrets of how I spent my time prior to college. As a thought experiment, let me propose we look at this in terms of a [POMDP](https://en.wikipedia.org/wiki/Partially_observable_Markov_decision_process) (Partially Observable Markov Decision Process). POMDPs are frameworks for optimal decision-making when an agent (me) cannot directly observe the true state of its environment. In our toy POMDP, we can define a couple things: 

* S: *state space:* a set of possible situations or environments the agent can be in. In a POMDP, the agent can never see all of it.
* A: *action space:* the set of all possible actions I can choose from.
* O: *observations:* signals, evidence, or other information the agent has about the state(s) the agent is in/can be in.
* G: *discount factor:* a kind of weighting towards how much an agent values immediate vs future reward.
* R: *reward function:* how good or bad taking an action would be in a certain state for the agent.

This is not very rigorous at all, but bear with me. 

I'm currently in a state of excitement, learning, and productivity, because of the observations that being at college has afforded me. But now, one of my main regrets: why couldn't I have been doing this stuff sooner?

Let's go back to, say, high school. My reward function is almost completely defined by getting into college. Every action I take is scored based on helpfulness towards admissions. I'm super shortsighted. My discount factor is pretty short-term. I only want to take actions that would lead to maximal reward in terms of college acceptance. Wouldn't you say, *damn, what a silly agent this is! Why is his reward function defining success in terms of college?* 

Available to me in my action space, even before college, was a treasure trove of all kinds of resources on the internet. I could've developed the math background necessary to do the work I need to do now instead of playing catch-up. I could've been working on projects to flesh out my interest in different fields. Even if someone sympathetic to me could've argued that my observations were limited, I don't think that's a valid excuse when through the internet, almost everything I'm doing is publicly observable. Surely, if I had better priorities, I would've at least taken some time to learn more.

In AI alignment, one of the main problems is reward misspecification: setting a reward function as an incorrect proxy for the true goal. A bad house-cleaning robot may have a misspecified reward function as reducing the amount of visible dirt. The robot may then learn to sweep dirt under furniture and carpets, rather than learning to clean the house. A famous example is [training AI to play a video game about boat racing](https://openai.com/index/faulty-reward-functions/): instead of learning to complete the course, the AI learns to crash into obstacles repeatedly to collect coins.

You may be wondering, *why bring up reward misspecification?* My regrets are chiefly that I wasted my time in high school doing things that maximized a reward that was only optimal for a silly checkpoint that matters less than my actual skills. When I brought this up to my family, they pointed out the fact that I might not be talking like this had I not gotten into a "good" college (many thoughts on this, I am split on the matter; may become a blog post someday). 

Anyhow, as I start navigating real life, the fuzzy problem of what to set as my new reward function crosses my mind a lot. What does an optimal decision look like when I can't look that far ahead? When [timelines may be as short as a couple measly years](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/)? AI alignment organizations have been criticized for being overly-dramatic and fearmongering, especially before AI capabilities were where they are now. I mean, if I told anyone in 2016 that the Riemann Hypothesis would be proved by a bunch of matrix multiplications in ten years, I would've been labeled crazy. However, we live in a world where that is [now true](https://alpo.ge/remark.pdf). I think a rational person *should* be at least a little bit nervous. 

A lot of people similar to me have their college-prestige focused reward function replaced by one that optimizes for high-paying jobs. My friend and I have a running reference as response: a sad, pleading cry of "I need more knowledge!!"

![A meme of wojak saying "I don't want to work, I need more knowledge"](/images/posts/ineedmoreknowledge.png)

While we laugh at the prospect of dodging employment for x amount of time, I am very serious when I say I need more knowledge. I need to observe more, to learn what other people regard as their reward functions, to see the true nature of the state out there. I don't want to waste my time like I did before, and I want to take actions that matter. I guess, then, **I NEED MORE KNOWLEDGE!!**