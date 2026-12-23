---
title: "AnchorBook and other \"design languages\""
date: 2026-12-23T14:15:29+01:00
---

In my [post on Bloom][] yesterday, I described Bloom as a *design language*. That's not a standard term, it's one I made up, but I think it's useful: it's meant to describe "some means of capturing the key ideas of a system without giving every detail". Bloom is one such system but it's an active space of exploration for a lot of people (and it has been for a long time). I want to write a series of posts covering other work in this space that I think is interesting, either examples of other "design languages" or just interesting books or projects I've been learning about.

[post on Bloom]: https://smallcultfollowing.com/babysteps/blog/2026/12/22/bloom/

First on the list: Kari Wilhelm's [ideas around Anchor Engineering](https://nappingtoheavymetal.com/post/2026-09-15-principles-of-anchor-engineering/) and specifically her open source [AnchorBook](https://anchor-book.github.io/anchor-book/explore/anchor-graph.html) tooling. What's really cool about AnchorBook is that it goes a bit beyond capturing the *design* of the system and also includes information on the *rationale* behind that design as well as an opinionated take on an "AI-powered SDLC".

## What do I mean by *design language*?

Before I dive into Anchor Engineering, let me just briefly opine a bit on one possible future for AI-empowered engineering and on what I mean by *design language*. It's pretty clear that agentic development is where things are going. What's not clear is what the heck that means!

I see two trends taking place. One of them I call **"evolutionary software"**. The basic idea is to give the agents high-level goals and then stand back and let them iterate their way to success. I call this "evolutionary" because, in this model, humans really have no insight into why or how the software works: they interact with it purely as a black box. There is plenty of evidence that this works well when you have clear success criteria. The Anthropic C compiler was the first large scale experiment of this kind that I'm aware of, but I think we're seeing it be really successful in smaller, targeted libraries where the full success criteria can be formally defined. Good reads in this area include [Why Lean is faster than Rust](https://kim-em.github.io/blog/2026-7-24-why-lean-is-faster-than-rust/) and Marc Brooker's ["What's easy now? What's hard now?"](https://brooker.co.za/blog/2026/05/18/whats-easy-whats-hard.html). At "YOW!" recently, [Annie Vella](https://annievella.com) gave a [really cool talk](https://annievella.com/files/yow-australia-december-2026-the-wrong-side-of-the-equation.pdf) about the science of Cybernetics and how we should rethink the SDLC as a control system, which I think tends in this direction.

The other trend though is **"high-level design"**. In this model, humans continue to own the design itself, but they delegate many of the details to agents. This delegation is similar in some sense to how we delegate assembly generation to a compiler, but also different, in that agents can tackle tasks that include ambiguity.

The high-level design concept sounds simple, but once you start digging in, you realize it's got a ton of open questions. For example, how detailed *is* the "design"? What kinds of details should be included, and which should be elided? What does a "design" even look like -- does it capture details of the code structure, or just focus on tests or observable behavior? Is it a series of use cases? Where and how does natural language fit in? Also, how do you fit this into collaborative development, or working with a team? And is it different in closed source vs open source?

I think what all "design languages" share is the intent for humans to *understand* the design and be able to predict how the system works and behaves. Those of you who have worked for long enough on a large piece of software know how this works: you know the *shape* of the code, you have a "mental model" for how it fits together -- [what Peter Naur might call the "theory" of the code](https://pages.cs.wisc.edu/~remzi/Naur.pdf) -- even though any particular line has likely changed since you last looked at it. I think the challenge for a design language is how to **model the "theory" of a program more directly**, without depending on the source code.

I think these two trends are both complementary and in tension. Complementary in that "evolutionary software" presupposes that we can define a *goal*, or some other kind of "success metric", for the agents to work against, and this is precisely what a *design language* provides. But they are in tension too, because it's very unclear what *level* of detail will ultimately be needed, and it's easy for design languages to wind up overconstraining agents with unnecessary specifics (e.g., the choice of data structure).

## What is an AnchorBook?

OK, enough preamble, let me talk about AnchorBook! Kari is a good friend of mine at Amazon and she's built out a really neat system that I think can be seen as a design language. The system was originally developed within Amazon (there are over 100 anchorbooks in use now!) but she's also created an [open-source version](https://anchor-book.github.io/anchor-book/) that you can use today (in fact, I'm using it to build my bloom prototype!).

### Anchors capture what must be true

The core idea in AnchorBook is the **anchor**. An **anchor** defines something that must be true of the final design. Anchors have structure:

* They each have an *identifier* like `A-foo-bar`,
* they begin with a *summary phrase* that captures the key idea of the anchor,
* then have a *property* that goes into more detail (in natural language),
* and finally they have a set of *verification criteria* that need to be checked (or proven!) to ensure the anchor holds.

Anchors are composed into a special kind of mdbook called an *anchorbook*. This anchorbook is the "design language". It captures the key parts of the design. Just as with Bloom, it doesn't contain *every detail*, just the "important ones" (to some extent, it's up to you to define what that is).

The easiest way to grasp what an anchor is is just to look at an example, and the easiest source for examples is the [anchorbook that defines anchorbook itself](https://anchor-book.github.io/anchor-book/). If you click that link, you'll see that anchorbook includes a nice rendering plugin that highlights anchors and hides the details unless you want to see them. I've copied the HTML inline here for one particular anchor, [`A-records-searchable-lines`](https://anchor-book.github.io/anchor-book/design/anchor-definitions.html#A-records-searchable-lines), that is part of the [Record Line Grammar](https://anchor-book.github.io/anchor-book/design/anchor-definitions.html), but it's worth looking at the actual book too. This anchor highlights how each anchor has an identifier and how that identifier can be used to find references to the anchor.

<style>
  /* Keep this example's styling local to this post. */
  .anchorbook-example {
    margin: 1.5rem 0;
    padding: 1rem 1.2rem;
    border: 1px solid #d5d9dc;
    border-left: 4px solid #409cf3;
    background: #fffefa;
    line-height: 1.45;
  }
  .anchorbook-example summary { cursor: pointer; }
  .anchorbook-example summary h3 {
    display: inline;
    margin: 0;
    font-size: 1rem;
    font-weight: 700;
  }
  .anchorbook-example .ab-record-meta {
    margin-right: 0.5em;
    color: #4f6173;
    font-size: 0.75em;
    font-weight: 600;
    text-transform: uppercase;
  }
  .anchorbook-example .ab-permalink {
    display: block;
    margin-top: 0.25rem;
    font-family: monospace;
    font-size: 0.8rem;
    font-weight: normal;
    overflow-wrap: anywhere;
  }
  .anchorbook-example .ab-field { margin-top: 1rem; }
  .anchorbook-example .ab-field h4 {
    margin: 0 0 0.25rem;
    font-size: 0.9rem;
    font-style: normal;
    font-weight: 700;
  }
  .anchorbook-example .ab-links,
  .anchorbook-example .ab-criteria { margin-top: 0.25rem; }
  .anchorbook-example .ab-criteria li + li { margin-top: 0.75rem; }
  .anchorbook-example .ab-criteria .ab-text,
  .anchorbook-example .ab-criteria p { margin-top: 0.25rem; }
  .anchorbook-example .ab-criteria p {
    color: #4f6173;
    font-size: 0.85rem;
  }
  .anchorbook-example .ab-link-id { font-family: monospace; }
  .anchorbook-example .ab-graph-link {
    display: inline-block;
    margin-top: 0.75rem;
    font-size: 0.85rem;
  }
</style>

<section class="ab-record ab-anchor anchorbook-example" id="A-records-searchable-lines" aria-label="A record's identifying facts are on one line">
<details class="ab-details ab-anchor-details"><summary>
<h3><span class="ab-record-meta">Anchor</span><span class="ab-anchor-title">A record's identifying facts are on one line</span><a class="ab-permalink" href="#A-records-searchable-lines" aria-label="Permalink: A record's identifying facts are on one line">A-records-searchable-lines</a></h3>
</summary>
<div class="ab-field">
<h4>Property</h4>
<div class="ab-text">A record's heading gives its identifier, kind, and title on one line. The identifier's kind code states its kind. Every reference uses the code-spanned identifier. A text search for the identifier returns its definition and every reference, and the matched line alone distinguishes the definition from a reference.</div>
</div>
<div class="ab-field">
<h4>Authority</h4>
<ul class="ab-links">
<li><a class="ab-record-link" href="https://anchor-book.github.io/anchor-book/authority/requirements.html#R-searchable-records">Agents can find records and references with one text search <span class="ab-link-id">R-searchable-records</span></a></li>
</ul>
</div>
<div class="ab-field">
<h4>Verification criteria</h4>
<ol class="ab-criteria">
<li id="ab-criterion-A-records-searchable-lines--heading-search"><code class="ab-criterion-id">heading-search</code>
<div class="ab-text">For an independent fixture Book, a search for record headings returns exactly the authored records with their kind, identity, and title.</div>
<p>Required verification: test</p>
</li>
<li id="ab-criterion-A-records-searchable-lines--reference-search"><code class="ab-criterion-id">reference-search</code>
<div class="ab-text">For each fixture record, a search for its identifier returns its definition and exactly its authored references, and each matched line is classified correctly from its own text.</div>
<p>Required verification: test</p>
</li>
</ol>
</div>
</details><a class="ab-graph-link" href="https://anchor-book.github.io/anchor-book/explore/anchor-graph.html#ab-graph-A-records-searchable-lines">View in graph</a></section>

### Verification criteria are how you know the anchor holds (tests, proofs, and formal models)

A key part of the anchor definition is its *verification criteria*. These define specific criteria that should be true so that we know the anchor is true. These are kind of like "BDD-style tests" and are also similar to the "properties" I described being derived by a bloom flora. For example, `A-records-searchable-lines` has a criterion "heading search" that says "For an independent fixture Book, a search for record headings returns exactly the authored records with their kind, identity, and title." Each criterion also indicates how it is satisfied. The most obvious way is via a test but there is also support for formal verification and modeling (I'm not sure how much of that is present in the open-source version yet).

### The *authority* behind an anchor

Anchors capture the "what" or the "how" -- they nail down some part of the design. But each anchor also links to an *authority* that defines the "why" -- i.e., what is the rationale behind this anchor? What gave rise to this design? Authorities are either *design requirements* (design goals, basically) or *design decisions*.

### Roadmap

The final part of an anchorbook is the *roadmap*, which captures the state of the implementation. This is an interesting twist that I still haven't personally wrapped my head around, as it begins to stray into the Software Development Lifecycle and intersects with how Anchor Engineering is meant to be used on a team. Therefore, let me transition to that first, and then come back to the roadmap.

## Integrating anchors into the SDLC

It's clear that a senior engineer can move very fast using AI. It's much less clear how well AI works in the hands of junior engineers who don't have the experience to know when the agent is going awry. Traditionally in our industry people cut their teeth writing code by hand. As you gained experience in that, you came to internalize architectural principles and patterns, and then gradually moved into more senior roles where your primary purpose is to impart those patterns to others. But with AI it doesn't really make sense to write code by hand; what's more AI "kind of" knows many of those patterns (though it doesn't always know when to apply them). So what is the "pathway?"

### The AnchorBook runs ahead of the impl

One of the things I find most exciting about how Kari has approached AnchorBook is that she has been trying to tackle this problem head on. Her approach is to focus on the design side of things.

The idea was to take a small team of engineers -- usually 3-4 -- working on building out a new system. The team would begin with an intensive onsite, where they will focus on design and planning. This is the period where the principal engineer (PE) is heavily involved, basically teaching the team how to do architecture.

I sat in on some sessions that Kari held in Boston. The team worked at a high-level, working backwards from requirements to the system architecture, drawing on a whiteboard things like "ok, we need a lambda here, it will make this decision, and then a queue for the work", etc. Kari might push back, pointing out where a single component was serving multiple purposes, or where the system might fall over under heavy load. Overnight, the team would go encode those decisions as *anchors* and *decisions*. The next day, the group would review the anchors that had been written and resume iteration.

The cool thing with this approach is that, when the design has reached a usable state, the team as a whole has built a "theory" (in the sense of Peter Naur) for how the system works, even though they haven't actually written any code. In fact, at this point, the output of those design iteration sessions is just the anchorbook. It contains the design that the team settled on, along with rationale and decision records. But no code exists yet.

### Planning out the impl stage with the *roadmap*

Once the design has settled, the next step is planning out how implementation will proceed. This is the role of the **roadmap** that I mentioned earlier. The roadmap defines slices of the overall design that can be implemented and tested. You don't usually want to build something in one shot, you want to build out a core piece, validate the design, and then proceed to the next piece. (And perhaps make tweaks to the design based on what you find as you go.)

Learning how to break a complex task into an executable roadmap is another of those "high judgment" tasks that comes with experience, and so this is another place where the PE tutors the team so that they can create the roadmaps for future extensions on their own.

### Finally, implementation

Once the anchors have been written and the roadmap laid out, the implementation itself is generally straightforward. A typical agent harness can basically implement, validate, and test a slice of the roadmap on its own. Many teams using anchorbook generally dispense with code review because it isn't really necessary, although others prefer to stay "hands on" and make sure they know the code well. I think over time the trend seems clear, though, and reading code is becoming less and less common.

## Conclusion

OK, this brings my summary of AnchorBook to a close. I've given *my* view of what AnchorBook is, but Kari has also written her own explanations on [her blog](https://nappingtoheavymetal.com/) in the [Anchor Engineering Essay Collection](https://nappingtoheavymetal.com/series/anchor-engineering/), so I recommend you check those out to get more background. Obviously any mistakes in this post are mine.

What I've found in my personal experience is that the anchors are a nice tool for "regaining control" over a vibe-coded codebase. I usually start out basically just vibin' with the agent and letting it write anchors. At some point I think I know what I want and then I go back to reading the anchorbook. Invariably, the anchors are not what I had in mind, but by then I know enough about what I want that I can sit down and iterate on them, trying to pull out the key ideas, group them into useful chapters, and so forth. And once that is done, I feel pretty good about the codebase.

Another nice part with anchorbook is that it has good tooling for visualizing the book. You can see the graph of the anchors, follow them around to find the authorities and tests, and so forth.

I don't have a lot of experience with using anchorbook with a team. Just before I left for vacation, we were talking about adopting anchorbook for symposium, but if I'm honest with you I haven't had time to check back in on how that's going. But I definitely feel like the question of how to collaborate on an AI project is an important one -- we can't use "the code" anymore as our means of communication, we have to move higher level, and anchorbook has a promising start.

I see AnchorBook and Bloom as exploring related ideas from different directions: AnchorBook is a practical, tested system for capturing designs, rationale, and verification; Bloom is an experiment in giving parts of a design more structured, extensible forms. If I find that Bloom works out, I think it might fit well within an AnchorBook-like setting.
