# The Expressibility Gap

Why humans can't fully specify what they want AI to do, and why that's actually a good thing.

## The Core Idea

When a client hires a developer to build software, what they describe at the start rarely matches what they actually want in the end. Their vision evolves as they learn more about the project. Details they couldn't have anticipated become clear only through the process of building.

This isn't a failure of communication. It's how human cognition works.

Humans can envision an end goal and see some steps along the path, but we most clearly see the first step. This is adaptive. It allows us to start the journey without being paralyzed by a million details we can't yet comprehend. If we had to fully specify everything before beginning, we might never begin anything.

This is the **expressibility gap**. It's the space between what we want and what we can articulate at any given moment.

## Standing on Solid Ground

This idea isn't new. It synthesizes decades of research across cognitive science, design theory, and software engineering philosophy.

Herbert Simon's **bounded rationality** established that human working memory has hard limits. We can hold roughly 7±2 items in mind at once. This isn't a flaw to be fixed. It's a structural constraint that shaped how we evolved to think and act. Simon framed our tendency to seek "good enough" solutions rather than optimal ones as adaptive, not deficient.

Rittel and Webber's work on **wicked problems** (1973) articulated a crucial insight. For ill-structured problems, "formulating the problem is essentially equivalent to finding a solution." You cannot fully specify what you want before building because the act of building is how you discover what you need.

Donald Schön's **reflection-in-action** captured how professionals operate. We know more than we can say. Expertise lives in tacit knowledge that surfaces through doing, not through upfront articulation.

The Agile movement translated these insights into practice. Dave Snowden's **Cynefin framework** explains why. In complex systems, cause and effect can only be understood in retrospect. The appropriate response is probe-sense-respond, not analyze-plan-execute.

## Two Types of Blind Spots

The expressibility gap shows up in two distinct ways, and distinguishing them matters because they require different interventions.

**Unknown Unknowns**

You don't know what you don't know. A client describes a login system but hasn't considered password reset flows, session timeouts, or edge cases. Not because they couldn't understand these things, but because they didn't know these were decisions that needed to be made. This connects to what researchers call **hypocognition**, lacking the conceptual framework to even perceive certain possibilities.

**Cognitive Overflow**

You *could* understand every piece if shown it individually, but you can't hold the whole system in mind at once. You understand the checkout flow, the inventory system, the notifications, the admin dashboard, but reasoning about how they all interact simultaneously exceeds working memory. This is **cognitive load** at its limits.

The first is a knowledge gap that can be closed through good questions. An experienced developer or well-designed AI interaction can surface what the client doesn't know they need to specify. The second is a fundamental constraint. No amount of expertise eliminates it. Even a brilliant architect who knows every detail of a system can't hold a sufficiently large system in working memory at once.

## This Is Why Agile Exists

The Agile methodology isn't a workaround for bad clients or sloppy planning. It's an acknowledgment that **discovery happens through building**. The specification emerges from the work, not before it.

Waterfall development fails not because people are lazy about planning, but because it demands something humans cannot provide. Complete upfront specification of a complex system. As philosopher Hasok Chang described with **epistemic iteration**, "Inquiry can begin in the absence of assured foundations, using the results to correct and refine its starting point."

This is why Kent Beck's YAGNI principle works. It's not just pragmatic advice. It reflects a truth about human cognition. We are systematically bad at predicting future needs because we can't fully envision systems we haven't yet built.

## The Same Pattern Applies to AI

When someone prompts an AI to build something large in a single request, the result rarely matches their expectations. This isn't an AI failure. It's the same dynamic that plays out between clients and developers, just compressed into a conversation.

**AI tools that demand complete upfront specification are making the same mistake as waterfall development.** They're treating the expressibility gap as a user failure rather than a fundamental constraint to design around.

This parallel hasn't been widely articulated. The discourse around prompt engineering often implies that better prompts will eventually solve the problem, that if users just learned to specify more completely, AI could deliver in one shot. But this misunderstands the constraint. The limitation isn't prompt skill. It's human cognition.

**Working iteratively with AI isn't a consolation prize because prompts aren't good enough yet. It's the correct methodology because humans discover what they want through iteration. Always have, always will.**

The shift required is from an extraction mindset ("What can AI do for me?") to a partnership mindset ("How can AI and I think better together?"). This reframes iteration not as inefficiency but as the natural shape of collaborative cognition.

## Design Implications

If we accept the expressibility gap as a feature rather than a bug, certain design patterns follow.

- **Incremental revelation.** Show intermediate results early and often. Each output changes what the user realizes they want.
- **Progressive specification.** Don't ask for everything upfront. Let requirements emerge through interaction.
- **Context accumulation.** Build up understanding over time rather than demanding it all at once.
- **Role separation.** Break complex orchestration into distinct cognitive chunks so no single interaction has to carry full project complexity.

These patterns don't fight human cognition. They work with it.

## What's Novel Here

This document synthesizes existing research rather than claiming to invent new concepts. However, three elements appear to be fresh contributions to the discourse:

1. **The explicit waterfall/agile parallel for AI tool design.** Framing AI interfaces that demand complete upfront specification as repeating waterfall's fundamental error.

2. **Distinguishing unknown unknowns from cognitive overflow.** These are often conflated under "bounded rationality," but they're mechanistically different and require different design responses.

3. **Iteration as epistemologically correct, not practically convenient.** The argument that iterative AI interaction isn't a workaround for current limitations but the right methodology given how human cognition works.

## Related Work

- [How Should We Talk to AI?](https://github.com/MartyBonacci/how-should-we-talk-to-ai) explores communication patterns for effective human-AI collaboration
- The Four Minds Pattern explores cognitive orchestration using multiple AI instances at different directory levels for distinct thinking roles

## A Note on Future Possibilities

If the expressibility gap exists because humans can't hold everything in mind at once, then systems that accumulate context over time might eventually help us "see around our own corners," anticipating needs we haven't yet articulated based on patterns in our preferences and past decisions.

This raises important questions worth exploring elsewhere. For now, the point is simpler. Understanding our cognitive constraints is the first step toward designing tools that genuinely augment human capability.

## References & Further Reading

- Rittel, H. & Webber, M. (1973). "Dilemmas in a General Theory of Planning" is the foundational paper on wicked problems
- Simon, H. (1956). "Rational Choice and the Structure of the Environment" introduced bounded rationality and satisficing
- Schön, D. (1983). *The Reflective Practitioner* examines how professionals think in action
- Snowden, D. & Boone, M. (2007). "A Leader's Framework for Decision Making" introduced the Cynefin framework
- Chang, H. (2004). *Inventing Temperature* explores epistemic iteration in scientific inquiry
- Sweller, J. (1988). "Cognitive Load During Problem Solving" established the science of working memory limits
- Wu, K. & Dunning, D. (2018). "Hypocognition" explores unknown unknowns in cognition
- Stellman, A. (2025). "Prompt Engineering Is Requirements Engineering" on O'Reilly Radar

---

*The expressibility gap isn't a problem to be solved. It's a constraint to be understood and designed around.*
