---
title: "Don't just slopfork, knork!"
entry_root: knork
draft: true
tags:
  - python
  - code
  - software
  - knork
---

<!-- MH: illustration, a knork cutting a fork. Pick from file:///tmp/knork-illo/index.html, then: <img align="right" width="30%" src="/uploads/illo/knork_med.png"> -->

All the developers are starting to just ad hoc slopfork their dependencies, maybe to just get the parts they need, or maybe just for some rust-flavored clout (might still be blood flavored if you're reading this in 2026, it's sang-du-jour). This is a trend that is more than just a flash in the pan. It is representing something that developers actually need, or at least something I needed.

In multiple of my projects, I use a Python library called [LiteLLM][litellm]. It is pretty huge; it is associated with a startup, and they build a lot of functionality into this. It turns out I use a lot less of it than they build. It basically ended up being a sizable part of my server workers' memories, and was really limiting the number of workers I could have running on a single server, and it was pretty slow on load. When I actually went to debug a real bug that I had found like a year ago, I saw that it supported hundreds of providers (now over a thousand inference providers), not just the three or four big ones that I use.

# The gift of a hard fork

<img align="right" width="25%" src="/uploads/illo/mjc/present_med.png">

I gave myself my own gift: the gift of a hard fork.

[Hard forking][fork] is just forking without the intention of a literal merge to upstream. It has existed for a long time. Within Python, one of the first hard forks that caught my attention was [Stackless][stackless] early on in the lifetime of Python, which ended up conceptually coming back into Python with [Eventlet][eventlet] and [gevent][gevent] and [green threads][green_threads]. More recently, another Python hard fork was done by Meta called [Cinder][cinder], and that also has really influenced Python despite being a hard fork.

A similar thing has happened outside of Python with [BoringSSL][boringssl]. That began as [70 patches][boringssl_patches] that Google had been carrying on top of OpenSSL. It was a great deal of engineering effort with some really good ideas, and even though they vendored their version, anyone who is doing this has to [carefully reapply patches][pip_vendoring] over updates in order to upgrade. It is, frankly, very tedious.

What is good at tedious things? That is right: computers, and specifically AI agents.

> What is good at tedious things? That is right: computers, and specifically AI agents.

I came up with this idea of a conceptual hard fork. It doesn't even necessarily need to be the same language or the same dependency stack or anything, but it is sufficiently inspired by an origin dependency. I wanted to make a tool for maintaining this in an automated way, so it is not just a slopfork that is going to [bit rot][bit_rot]. I wanted there to be a more explicit relationship.

I created [knork][knork]. It is like a knife and a fork: it helps you cut forks. knork lets you fork, vendor, and agentically maintain a derived dependency. Slopfork is what people did before knork, ideally.

# Capturing intent instead of diffs

knork starts by interviewing you about the scope of the fork that you want to make. LLMs are frankly pretty bad at telling what is important, especially if you are doing something very staff level, which is hard forking a mature library or service. Hence, we need a scope doc to keep ourselves grounded in what we are actually doing.

Critically, we don't just capture patches, we actually capture the intents. We are capturing the decisions and not just a diff.

> We are capturing the decisions and not just a diff.

I am a little bit opinionated about how knorking works, but ideally not too opinionated. Improvements in models will actually improve the quality of your knork, and you can re-knork something as a new model allows and you have got more tokens to burn.

One of the opinions I have is that we should start with the upstream's tests. The goal is to start from the tests of those origin dependencies that inspired the new work, and then don't just get it to be as good, but actually better than that origin within the scope that we defined in our scope doc.

A normal slopfork just stops when you implement it and it is done and it passes your tests. Instead, knork maintains a kind of subscription. I have a skill that checks the upstream for any notable changes and integrates anything incremental: some bug fixes if the original had a bug, for instance, if the tests of the origin were wrong. Any major changes in the origin dependency give you a doc that helps you make decisions in the context of your codebase.

<!-- MH: illustration, water skiing behind a huge ship. Pick from file:///tmp/knork-illo/index.html, then: <img align="right" width="30%" src="/uploads/illo/knork_waterski_med.png"> -->

It is reading LiteLLM's changelog and going through and being like, "Oh, here's a hundred changes related to providers that we don't use." And then there was this improvement in logging that we might want, and that would be way too tedious for me to do individually. It still keeps me water skiing behind this mature project that actually has momentum.

> knork still keeps me water skiing behind this mature project that actually has momentum.

Architecturally, knork is a skill and a CLI for maintaining just the deterministic parts of this, like the decision log, the maintenance log, scope doc, that kind of thing.

# Real metrics on literllm

[literllm][literllm] was my debut knork. For me, it brought the import time down from 1.2 seconds to less than a millisecond. The memory after import of LiteLLM was over 200 megabytes; with literllm, it is less than a megabyte, and the installed size of literllm is only two to three megabytes. It made a real difference.

| Measure | LiteLLM 1.113.3 | literllm |
|---|---|---|
| Import time | 1,202.8 ms | 0.8 ms |
| Memory after import | 236.1 MB | 0.4 MB |
| Installed size | 237.1 MB | 2.7 MB |

Knorking is signing up for more work, but it can be a useful trade-off. With this I am able to run two or three more web workers on the small machine I am running this side project on; it really increases my peak capacity. When you slopfork something, you are creating more work. When you knork something, you are still creating more work, but it is just structured and not as much hidden tech debt as a slopfork would introduce.

knork helps you do that assessment of how fundamental a dependency is as well. I want to caution people against accidentally forking something which relies on a Django stack and getting themselves off Django when so much of their application stack relies on Django. Ideally, the skill would caution you against that. In my case, I use [DSPy][dspy] for a couple of places in other projects; this literllm wouldn't work for that.

# The commons

I am pretty aware that this accelerates the [tragedy of the commons][commons], potentially. In general, these slopforks are worse. I thought about for a moment having knork automatically register the fact that somebody is hard forking something with the upstream project, but just having myself been subject to so many slop issues and PRs, I am not going to subject the community to that; that is pretty antisocial.

Maybe there could be a third-party registry for reasons around the split, and something where agents could actually help drive towards some sort of consensus to lessen the amount of forking that is going on, and just generally help keep open source alive in a new, more AI-oriented environment.

To try it:

```sh
npx skills add mahmoud/knork
```

Then tell your agent: *knork litellm out of this app.*

Give yourself the gift of dependencies that do just what you need, and don't just slopfork: knork.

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
[knork]: https://github.com/mahmoud/knork
[literllm]: https://github.com/mahmoud/literllm
[dspy]: https://dspy.ai/
[commons]: https://en.wikipedia.org/wiki/Tragedy_of_the_commons
