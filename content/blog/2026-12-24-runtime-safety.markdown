---
title: "Rust in 2027: Runtime safety as the new normal"
date: 2026-12-24T15:49:47+01:00
---

"Memory safety is SO 2026"

I wrote in my earlier post on [Rust in 2027][rs1] that Rust's goal should be to make **proven runtime safety** the new normal. The "proven" part means that we would prove that all of your unsafe code is sound. The "runtime safety" part means we'd also prove that your *safe* code avoids errors like integer overflows, out-of-bounds indices, and failed assertions that can make it panic. This is a much higher level of safety than what Rust currently guarantees. This blog post dives into runtime safety. We show what is possible today with Verus -- which is quite a lot! -- and then look at what it would take to make this feel like a fully integrated part of Rust. One of the first questions we'll have to answer: Do we pick a winner or build an extensible platform?

[rs1]: {{< relref "2026-12-21-reflecting-on-2026.markdown" >}}

<!--more-->

## Proven runtime safety = memory safety + proofs + panic freedom

<img style="float:right" src="https://hedgedoc.nikomatsakis.com/uploads/64e71183-ea11-470c-8553-169ff00609ac.png" width="200" />

If you haven't heard of runtime safety, don't be surprised: I made it up. But I like it! I'm going to keep repeating it until it becomes a thing.

Anyway, if you like Rust, you've probably heard of **memory safety**. Safe Rust rules out errors like reading through a dangling pointer. Rust's distinguishing characteristic is that it guarantees memory safety without requiring a garbage collector. This is good. Great, actually!

But Rust's guarantee comes with two loopholes. The first is that the Rust compiler **assumes** that unsafe code is **sound**. If I wrap unsafe code in a safe API, it's on me to show that no safe caller can use it to trigger undefined behavior. In practice, that job tends to fall to a human reviewer, and humans have a poor track record with such audits[^rust], to say the least. [AI skills like this one can really help](https://github.com/google/rust-skills/tree/main/unsafe_rust_review), but I'd like to be able to check that argument with a theorem prover. This is where the "proven" part comes in.

[^rust]: Just because real-world unsafe code has bugs does not mean that Rust's guarantee is meaningless. The reduced surface area of unsafe code makes a *huge* difference in practice, and it's also much easier to know which code you ought to vet carefully. Moreover, there is a subtle advantage just to the fact that Rust unequivocally says that a "safe API" that can cause undefined behavior (UB) is buggy, full stop. This means that when you have a bug report saying "users can cause UB by passing an invalid value", it can't be closed as "well, then don't do that". You can't say the same for C++, where it is often considered acceptable to "fix" a hole like this by just putting a comment saying "[you're holding it wrong](https://www.wired.com/2010/06/iphone-4-holding-it-wrong/)".

But even with proofs, memory safety leaves another loophole. A program can *panic* and still be perfectly memory safe, whether the panic unwinds the stack or aborts the process. Remember the Cloudflare outage where a worker [called `Result::unwrap` on an error][outage]? To prove that call panic-free, you'd have to show that the worker could only get an `Ok` there. That's the bit Rust doesn't ask you to prove today.

[outage]: https://blog.cloudflare.com/18-november-2025-outage/

## Panics were a compromise for ergonomics

Panics in Rust were always a pragmatic compromise. Nobody *likes* `Option::unwrap` or bounds checks. They allow for runtime failures, which is bad, and they add runtime overhead, which is also bad. But statically preventing value-dependent errors like overflows requires complex machinery. We didn't want to add that to Rust because we felt, frankly, the borrow checker was already complex enough, and we didn't think people would be willing to learn it.

But the tradeoffs are different now. It's both *easier* to achieve runtime safety, since agents are doing the heavy lifting, and *more important*, since agents will happily p0wn your server if you don't plug those gaps.

## The end goal: all major libraries are runtime safe, and it is checked continuously

As a starting goal, we want to have every widely used Rust library proven to be runtime safe. This begins with the standard library, but it would extend to things like Tokio and regex. Hopefully the process is easy enough that it just becomes the new normal. These would be properties that get checked in CI so that they remain valid for every PR.

To reach this goal, I think we need a few things:

* The tooling has to be easy and effective. Agents seem able to work with common tools, so that helps.
* The tooling must work on stable so that libraries can integrate it into their CI.
* We need to extend the language with more kinds of annotations, like contracts, so that function signatures can carry richer information.
    * Consumers that aren't trying to use verification should be able to ignore these contracts.

## Let's make a library runtime safe with Verus

To help make things more concrete, I want to give examples based on Verus. Verus is a very powerful system with a well-rounded developer experience.

Verus isn't the only tool around by a long shot! Off the top of my head, there's [Anneal][], [Creusot][], [Aeneas][], [Prusti][], [Kani][], and I'm sure I'm forgetting some. And of course I'd be remiss if I didn't mention Anthropic's [Rattle](https://github.com/anthropics/rattle), a "Rust-like, dependently-typed language". Unlike the tools I mentioned first, Rattle is a new programming language, albeit one that follows Rust closely. So you can't just grab libraries off of crates.io and use them. But it's pretty close to Rust, and I'm starting to dig into it more deeply to better understand what lessons it has to teach.


[Verus]: https://verus-lang.github.io/verus/guide/
[Anneal]: https://github.com/google/anneal
[Creusot]: https://creusot.rs/
[Aeneas]: https://github.com/AeneasVerif/aeneas
[Prusti]: https://github.com/viperproject/prusti-dev
[Kani]: https://github.com/model-checking/kani

### Pinning stable versions

Verus is implemented by making use of compiler internals that aren't publicly exposed. As a result, you have to use it with a pinned toolchain. One nice thing, though, is that you only have to use that stable toolchain to do verification: you can have a library that can be consumed by any stable release so long as you use the correct pinned toolchain in your CI when you do checks.

### Language extensions are required

One key point about Verus (and most of the other tools) is that it does *modular* checking. Modular checking means that you check one function body at a time; for callees, you only look at information available in the function signature. Modular checking is an absolute must for scalability: otherwise, you have to check the entire program at once, which quickly becomes infeasible.

However, modular checking *does* mean you need to be able to put more information into the signature than Rust has today. To see why, suppose you're heating up a pot of water and you have a function `read_temperature(prev_reading: u32) -> u32` that gives you the latest reading in degrees Celsius. Here's a little Rust function that calls it:

```rust
fn degrees_until_boiling(prev_reading: u32) -> u32 {
    let reading = read_temperature(prev_reading);
    100 - reading
}
```

Can we say that `degrees_until_boiling` is runtime safe? Hmm, well, that depends. If `read_temperature` returns 101, the unsigned subtraction underflows. With overflow checks enabled, it panics. With checks disabled, it wraps around, leaving us with a rather long wait for tea. But maybe we know that `read_temperature` caps its readings at 100? Then the subtraction is fine. How do we tell the caller that?

### Contracts on functions (requires/ensures)

Here's how I'd write that contract in [Verus][]. For the sake of the example, let's simulate a thermometer that ticks up one degree at a time.

```rust
use vstd::prelude::*;

verus! {
    fn read_temperature(prev_reading: u32) -> (reading: u32)
        requires prev_reading <= 100,
        ensures reading <= 100,
    {
        // FIXME: replace with a real thermometer reading,
        // maxing out at 100
        if prev_reading == 100 { 100 } else { prev_reading + 1 }
    }

    fn degrees_until_boiling(prev_reading: u32) -> u32
        requires prev_reading <= 100,
    {
        let reading = read_temperature(prev_reading);
        100 - reading
    }
}
```

When Verus checks `read_temperature`, it gets to assume the `requires` clause. In the branch where we add one, the previous reading can be at most 99. That's enough to prove the addition fits in a `u32` and the result is at most 100, just as the `ensures` clause promises. The name `reading` in `-> (reading: u32)` lets us refer to that result in the contract.

Now look at the same contract from the caller's side. `degrees_until_boiling` has to establish `read_temperature`'s precondition, which follows from its own `requires` clause. In exchange, it gets to use `reading <= 100` to prove the subtraction is safe. Try deleting the `ensures` line and Verus flags `100 - reading` as a possible underflow:

```text
error: possible arithmetic underflow/overflow
  --> thermometer.rs:16:9
   |
16 |         100 - reading
   |         ^^^^^^^^^^^^^

verification results:: 1 verified, 1 errors
error: aborting due to 1 previous error
```

### Contracts on types

Another place to put that same information is in the type. A *refinement type* restricts the values of a type to those satisfying some predicate. In Verus today, we can wrap the reading in a Rust newtype and give it a [type invariant][type-invariants].

```rust
use vstd::prelude::*;

verus! {
    pub struct Temperature(u32);

    impl Temperature {
        #[verifier::type_invariant]
        spec fn in_range(&self) -> bool { self.0 <= 100 }

        pub fn new(raw: u32) -> Option<Self> {
            if raw <= 100 { Some(Self(raw)) } else { None }
        }
    }

    fn read_temperature(prev: Temperature) -> Temperature {
        proof { use_type_invariant(&prev); }
        if prev.0 == 100 { prev } else { Temperature(prev.0 + 1) }
    }
}
```

Now even an ordinary Rust caller gets `None` from `Temperature::new(101)`. Once we have a `Temperature`, its type carries the bound. The `proof` line lets Verus use that bound on `prev`, and Verus checks it again when we construct the next reading. Try dropping the `prev.0 == 100` case and Verus will point out that the new reading could be 101.

[type-invariants]: https://verus-lang.github.io/verus/guide/reference-type-invariants.html

Rust's proposed ["pattern types"][patterns] give us a way to express restrictions that fit in a pattern. To sketch what that might look like, suppose we wrote `T match P` for "a value of type `T` that matches the pattern `P`". Here's an imaginary Rust signature using that notation.

[patterns]: https://github.com/rust-lang/rust/issues/123646

```rust
fn read_temperature(
    prev_reading: (u32 match 0..=100)
) -> (u32 match 0..=100) {
    ...
}
```

### We need functions we can call in contracts

Once the same bound crops up in a few places, I'd like to give it a name. In Verus I can define a predicate with `spec fn`. A specification function describes a mathematical value. It has no side effects, and Verus checks termination for recursive definitions. Here's the predicate and the contract that uses it, again inside `verus!`.

```rust
spec fn valid_temperature(x: u32) -> bool {
    x <= 100
}

fn read_temperature(prev_reading: u32) -> (reading: u32)
    requires valid_temperature(prev_reading),
    ensures valid_temperature(reading),
{
    if prev_reading == 100 { 100 } else { prev_reading + 1 }
}
```

The predicate lives in the specification, so there's no extra call to `valid_temperature` at runtime.

### The standard library must be annotated

Verus already ships with `vstd`, its verification library, which supplies contracts for parts of Rust's standard library. Take [the contract for `slice::split_at`][split-at]. Verus checks that `mid <= slice.len()` at the call site, then trusts the standard library implementation to return the promised prefix and suffix.

I'd like those contracts to live alongside the implementations in Rust itself, starting with `core` and eventually covering `std`, so we can check them when the code changes. The [verify-rust-std project](https://model-checking.github.io/verify-rust-std/) has been paving the way towards this. The cool thing is that this means many of the promises made in doc comments go from random English text into actual, formalized constructs.

[split-at]: https://github.com/verus-lang/verus/blob/7c69201dc9760da87be2306d74fc2f281a4fbf50/source/vstd/std_specs/slice.rs#L622-L629

### We ought to optimize

One of the intriguing things is that we can use the fact that we know contracts hold to do optimizations. For example, if you know the user is building with Verus at each step, you could remove bounds checks, eliminate overflow checks, remove assertions, and so forth. This is a small win, but it's also the kind of small win that can unlock other *big wins*. Each, removing overflow checks may enable vectorization.

## Two big approaches

So, how do we get to the point where libraries can check these contracts on stable Rust? There are two basic approaches and, right now, I honestly don't know which one is better.

### "Pick a winner"

The most obvious approach is to pick a tool and declare it the winner. We could bundle Verus or Anneal together with rustc, for example. This is in many ways the easiest approach, but it makes me nervous. Quite frankly, there's a big space of approaches, and I'm not sure if it's obvious what tool is the right one. I expect we'll be seeing a lot of innovation in the space of formal methods over the next few years as people explore what agents are capable of.

### "Bring your own prover"

The other approach is to set up rustc as an extensible platform where people can deploy the tool of their choice. This is appealing to the pluralist in me, but it does come with several big challenges. For example, all tools wind up needing annotations on the libraries you use (starting with libstd), but the specifics of how contracts work differ from tool to tool. If I prove `read_temperature`'s contract with one prover, what would it take for a caller using a different prover to rely on it?

## Next steps and next explorations

At this point, I don't yet have a strong opinion about "pick a winner" versus "bring your own prover". I'm doing investigations and experiments and I'll defer more details to a future post.

What I do think, though, is that there are some "obviously good" next steps that we *know* we are going to want -- many of which are already underway! For example, work on pattern types has high value. Once we add `spec` functions, given that we already have `const fn` and `async fn`, it becomes clear that we are going to want a richer effect system: the [machinery we've been deploying for const generics](https://goals.rust-lang.org/2026/roadmap-constify-all-the-things.html) is relevant, and we'll want to generalize it. We need to continue with that.

Another thing is that we want better ways for tooling to query and inspect compiler state. Right now, tools like Clippy touch all kinds of compiler internals that change regularly. This is why we ship Clippy as part of the toolchain. But it's a pain in the neck and requires a lot of refactoring. If we started to ship a prover, that'd be that much more code that has to be kept in sync. Some of that is inevitable, but it'd be better if we could make things less coupled. Oli, Yara-blue and I talked about this earlier this year and laid out a [plan based on the work that's been done towards reflection](https://goals.rust-lang.org/2026/extend-reflection-for-code-analysis.html). We should move this work forward.
