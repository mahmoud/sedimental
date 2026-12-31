---
title: Open-source in the Age of AI
entry_root: foss_ai_age
---

> **It's hard to reach any other conclusion than AI is the last nail in the coffin of open source as I've known it.**

- I watched the tail end of the transformation of Free Software as primarily principled and ideological into open source: a practical playbook to get ahead in the market.
- We basically need space to have lots of mundane thoughts, pedestrian thoughts, to reach that point of an actual novel thought.
- There have been amazing advances, but nothing I've seen suggests AI can supplant the driving force that is human intention.

---

## Max Levchin's Palm OS code

I consider my claim to fame to be the amount of Max Levchin's code that I deleted. I did delete quite a few lines of Palm OS C in like 2014.

PayPal started as a way to exchange money between IR ports on Palms, and then the way it took off was that it was a demo site with a JPEG of two Palms, and you could enter an amount between them and it would transfer between bank accounts as kind of just a landing page sales demo thing. People started using that to pay for their eBay auctions.

That Palm OS code stayed in PayPal's codebase well past acquisition, past going public with eBay, past all the founders going, and the code was not great. It was encryption code, it had Alice, it had Bob, it was like grad student code, and it worked. It was pre-standardization elliptic-curve cryptography that was licensed from Certicom, which went on to get bought by BlackBerry. All of these things are just dust in the wind now, BlackBerry, Certicom. ECC is still around, but thankfully not the version that we deleted because there were a lot of problems with it. Alice and Bob are forever, immortal.

## A path to professionalization

Unlike a few of the past waves, this one is just undeniably exhilarating. Over a decade of manually coding, you just become very attuned to productivity and seeing the volume of stuff that you can produce. I just can't turn it off, so it's very exciting. That said, I'm maybe a little bit less excited about how all the resources are being managed and marshaled. At the very least, hopefully, we can all agree that it could be messaged better.

A surprising number of people have interest in open source as a path forward, and I've had to kind of step in and be like, "Hey, 2026 is not 2016." No one is more qualified to speak to that than I am. It's been this long road of chipping away at what is fundamentally free culture. Back in my college days, when I was studying Alice and Bob, we had a Free Culture club and Lawrence Lessig was all the rage. There was this idea that knowledge wants to be free. When open source began to rise, it carried me; I have to credit so much of my own success and career with open source. Without my open source projects I don't think I would have an O'Reilly publication.

It was this path to professionalization. As someone who ran a meetup and ran a conference, PyBay, it became the stepping stone in your career, this finishing school where strategic projects that were open source (I'm talking about Kubernetes, LLVM) had some strategy to them. You would make your way into the industry through strutting your stuff as an open-source debutante, and then you would find your way into a big company, and in many cases, just disappear from the face of the Earth.

A lot of this core web of trust was actually kept alive through the conference and convention circuit. Then COVID came, and COVID was another nail in the coffin. Here we are in the heyday of AI, and it's just a different beast now. I want to think that there's going to be a future for open source, but it's just not going to be the post it to Hacker News, get a few hundred stars, meet someone, start a meetup; that playbook has to change.

> That playbook has to change.

## Pragmatized into a playbook

Logistically, for this Google Summer of Code project I'm doing with the Wikimedia Foundation, we've got dozens, if not hundreds, of PRs of people where it's clearly just Claude wrote the issue, wrote the PR. People came out of the woodwork trying to get this position as a Google Summer of Code intern at Wikimedia Foundation. I would reply to some of them: "Look, you clearly used AI for this. Can you just share what model you used, what prompts you used, what your thoughts were?" You would get nothing but the shotgun approach, and it has made things a lot harder.

Open source became a strategy, another playbook where GitHub is the incumbent, notably closed source, and GitLab shows up, they're open source. Maybe that lets them move faster, maybe that lets them win a certain audience that's more interested in self-hosting and privacy. It effectively got pragmatized: it just became a practical playbook that you could do as opposed to something principled and ideological.

> Open source effectively got pragmatized: it just became a practical playbook that you could do as opposed to something principled and ideological.

Vendoring used to be a thing you can do and there were good reasons to vendor things, but there were trade-offs with that, and now a lot of those trade-offs have been removed. Whether you do it as formal vendoring or the much more common where the AI has just copied and pasted something from its memory into your codebase and you've vendored something without even knowing the provenance, that has become extremely common.

When talking about open source, I used to distinguish between open source applications and open source libraries. I made most of my stars selling libraries to Python devs. Selling applications is arguably still very alive and well, but the value prop has to be bigger, and there needs to be a clearer commitment that you're going to support this.

## Commodifying thought

A lot of the leaders in the AI space are getting up on stage saying that they want to commodify me. Imagine me at PyCon: there's always been some tension between the big tech people, of whom I've been a member, as well as the startup side people, of whom I've been a member. Some people are there because they are doing stuff in open source, and some people are there because they are a staff engineer at Microsoft, the historic evil in the open source world, and we always managed to get along okay. With AI, there's now this new tension where one is pointing the gun, nominally at least, at the other.

The messaging of wanting to commodify thought is a big problem. The reason for this is that we basically need space to have lots of mundane thoughts, pedestrian thoughts, to reach that point of an actual novel thought. That's the thing that AI probably will never be able to do. Whether you call it taste or design or vision, it just can't have it. If we get rid of thought, do we take the bridge out from being a non-participant to a great participant? There's no middle ground of pedestrian thoughts reaching that novel thought.

> We basically need space to have lots of mundane thoughts, pedestrian thoughts, to reach that point of an actual novel thought.

## Attention versus intention

There are people at South Park Commons working on software factories. The majority take and my own is that it's still too early. Even with Fable, there's just so much steering that still has to happen. There can be a software factory, but there has to be somebody who's directing the vision of it, and of course the architecture.

I don't think you're ever going to take humans fully out of the equation. When we talk about things like sustainability, maintainability, observability, all of it comes down to there's always some human counterpart: observable by whom, maintainable by whom, sustainable by whom.

I don't think that AI can really ever have vision because ultimately, it can't have intention. It doesn't exist in the same way that humans exist, and attention may be all they need, but humans, we need intention. We have skin to be in the game, and they just can't have skin to be in the game.

> Attention may be all AI need, but humans, we need intention.

If you find yourself asking AI what to do writ large, you've gone too far; you've ceded the game. You need to take a step back and form your own intentions.
