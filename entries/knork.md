x---
title: "Don't just slopfork, knork!"
entry_root: knork
publish_date: December 30, 2026
tags:
  - python
  - code
  - software
  - knork
---

*Introducing a new way to cut your dependencies down to size, without fully cutting ties. Or, safely cutting LiteLLM down by 100x+ without breaking your tests.*

*First, some housekeeping: Even though this post is about building with AI, this post is NOT written by AI. Just like every other post on sedimental.org. In fact, if you want it extra human, you can listen to [my voice version](https://yap.so/p/HzsQw80URYo).*

<img align="right" width="27%" src="/uploads/illo/knork_med.png">

If you haven’t noticed yet, developers are starting to “slopfork” their dependencies. Could be to get the parts they need, or maybe just for some Rust-flavored clout. If you’re reading this in 2026, the clout might still be blood flavored. Sang est la coqueluche du moment.

Despite the trendiness, this is more than just a flash in the pan. It represents a tradeoff that's newly possible with AI, something that developers actually need, including myself.

In several of my projects, I use a Python library called [LiteLLM][litellm]. It is pretty huge, built by a startup, and they build a lot of functionality in that they need. It turns out I use a lot less of it than they build. Somehow LiteLLM ended up being a sizable part of my server workers’ memory footprint, and was really limiting the number of workers I could have running on a single server. When I actually went to debug a real bug that I had found like a year ago, I saw that it supported hundreds of providers (now over a thousand inference providers), not just the three or four big ones that I use.

So in the spirit of the season, I gave myself a gift. The gift of a hard fork.

# The gift of a hard fork

[Hard forking][fork] is forking without the intention of a literal merge to upstream. It has existed for a long time. Within Python, one of the first hard forks that caught my attention was [Stackless][stackless] early on in the lifetime of Python, which ended up conceptually coming back into Python with [Eventlet][eventlet] and [gevent][gevent] and [green threads][green_threads]. More recently, another Python hard fork was done by Meta called [Cinder][cinder], and that also has really influenced Python despite being a hard fork.

A similar thing has happened outside of Python with [BoringSSL][boringssl]. That began as [70 patches][boringssl_patches] that Google had been carrying on top of OpenSSL. It was a great deal of engineering effort with some really good ideas, and even though they vendored their version, anyone who is doing this has to [carefully reapply patches][pip_vendoring] over updates in order to upgrade. It is, frankly, very tedious.

What excels at tedious things? That is right: computers, and specifically AI agents.

And LLMs offer the prospect of something new: a **conceptual** hard fork. It doesn't even necessarily need to share a git tree, or even the same language, but it is sufficiently inspired by an origin dependency to still be called a fork. I just needed a lightweight tool to make it happen, while maintaining this in an automated way. I don’t want another slopfork that is going to [bit rot][bit_rot]. I wanted there to be a more explicit ongoing relationship.

Enter [knork][knork]. It is like a knife and a fork: it helps you cut forks. knork lets you fork, vendor, and agentically maintain a *derived* dependency. (Plus, it's fun to say. Try it!)

# Capturing decisions instead of diffs

Knork starts by interviewing you about the scope of the fork that you want to make.

LLMs are frankly pretty bad at telling what is important, especially if you are doing something very staff level, which is hard forking a mature library or service. Hence, we need a scope doc to keep ourselves grounded in what we are actually doing.

Critically, we don't just capture patches, we actually capture the intents. We are capturing the decisions and not just a diff.

I am a little bit opinionated about how knorking works, but the [bitter lesson][bitter_lesson] teaches us to keep a light touch. Improvements in models will actually improve the quality of your knork, and you should be able to re-knork a dependency from scratch as new models come out.

One of the lightweight opinions I have is that we should start with the upstream's tests. The goal is to start from the tests of those origin dependencies that inspired the new work. Don't just get it to be as good, but actually aim for better than the origin within the scope that we defined.

## Automated enhancement and maintenance

<img align="right" width="40%" src="/uploads/illo/knork_waterski_med.png">

A normal slopfork just stops when you implement it and it is done and it passes your tests. Instead, knork maintains a kind of subscription. Knork has a skill that checks the upstream for any notable changes and integrates anything incremental: bring in a bugfix if the knorked tests from the origin were wrong. Any major changes in the origin dependency give you a doc that helps you make decisions in the context of your codebase.

We want our fork to keep "waterskiing" behind the more-mature origin project that actually has momentum and more eyes on it.

<div style="clear: both">
<picture>
<source srcset="/uploads/illo/knork_lifecycle_dark.png" media="(prefers-color-scheme: dark)">
<img src="/uploads/illo/knork_lifecycle.png" width="100%" alt="The knork lifecycle. Cut, once: inventory (measure what you use), scope doc (agree on the scope), oracle (build it against upstream's own tests and your application's), cutover (switch your app over). Then every sync: upstream's changes that affect you get a recorded decision in the ledger, and come out as a completed port, a held change, or a brief. A dotted arrow leads out: go back (never say never!).">
</picture>
</div>

# A worked example: literllm

Architecturally, knork is a skill and a CLI for maintaining just the deterministic parts of this, like the decision log, the maintenance log, scope doc, etc. As with most things it’s easier to show than explain.

Normally I’d keep this private or vendored, but for the sake of illustration, I’ve shared my debut knork: [literllm][literllm]. The difference is palpable:

| Measure | LiteLLM 1.113.3 | literllm |
|---|---|---|
| Import time | 1,202.8 ms | 0.8 ms |
| Memory after import | 236.1 MB | 0.4 MB |
| Installed size | 237.1 MB | 2.7 MB |

Took 5-10m to do the scope doc, and then less than an hour later, I had a library that passed a subset of litellm’s tests and all of my application’s tests. Whenever I want to check in on litellm development to see if there’s something notable for my use case, knork has a skill and a companion CLI to manage maintenance.

I’ve got no intention of maintaining this for others, so it’s only on GitHub, not PyPI. You can knork your own, if it makes sense for you.

# When to knork

Knorking is signing up for more work, but it can be a useful trade-off. With this I am able to run two or three more web workers on the small machine I am running this side project on; it really increases my peak capacity. When you slopfork something, you are creating more work. When you knork something, you are still creating more work, but it is just structured and not as much hidden tech debt as a slopfork would introduce.

knork helps you do that assessment of how fundamental a dependency is as well. I want to caution people against accidentally forking something which relies on a Django stack and getting themselves off Django when so much of their application stack relies on Django. Ideally, the skill would caution you against that. In my case, I use [DSPy][dspy] for a couple of places in other projects; this literllm wouldn't work for that.

# The commons

I am pretty aware that this incrementally accelerates the [tragedy of the commons][commons]. In general, most slopforks I’ve seen are worse than what knork is able to do. I thought about for a moment having knork automatically register the fact that somebody is hard forking something with the upstream project, but just having myself been subject to so many slop issues and PRs, I am not going to subject the community to that antisocial behavior.

I did think that maybe there could be a third-party registry for reasons around the split, and somewhere agents could actually help drive towards some sort of consensus to lessen the amount of forking that is going on, and just generally help keep open source alive in our new, more AI-assisted environment.

To try it:

```sh
npx skills add mahmoud/knork
```

Then tell your agent: *knork litellm out of this app.*

Give yourself the gift of dependencies that do just what you need. But don't slopfork: knork!

*If you enjoyed this, you might also enjoy this live coding session I did on [The Modern Software Developer](https://www.youtube.com/watch?v=OMPUQuHe1cs) where I talk a lot about intent. More parts in this series to come, so be sure to subscribe below!*

[litellm]: https://github.com/BerriAI/litellm
[fork]: https://en.wikipedia.org/wiki/Fork_(software_development)
[stackless]: https://en.wikipedia.org/wiki/Stackless_Python
[eventlet]: https://eventlet.readthedocs.io/
[gevent]: https://www.gevent.org/
[green_threads]: https://en.wikipedia.org/wiki/Green_thread
[cinder]: https://github.com/facebookincubator/cinder
[boringssl]: https://en.wikipedia.org/wiki/BoringSSL
[boringssl_patches]: https://www.imperialviolet.org/2014/06/20/boringssl.html
[pip_vendoring]: https://pip.pypa.io/en/stable/development/vendoring-policy/
[bit_rot]: https://en.wikipedia.org/wiki/Software_rot
[bitter_lesson]: https://en.wikipedia.org/wiki/Bitter_lesson
[knork]: https://github.com/mahmoud/knork
[literllm]: https://github.com/mahmoud/literllm
[dspy]: https://dspy.ai/
[commons]: https://en.wikipedia.org/wiki/Tragedy_of_the_commons
