---
title: "Beating Blood on arena trees with zero unsafe"
date: 2026-12-31T12:00:00-08:00
draft: false
TocOpen: true
description: "My holiday project: QME, an experimental language, measured against Blood, Clang and Cranelift. Two type-system ideas that made code faster, one and a half still open, and the bugs that roasting it found."
images:
- /assets/images/qme/og.png
categories:
- programming-languages
- compilers
tags:
- qme
- rust
- type-theory
- cranelift
- benchmarks
- webmcp
---

*Three and a half ideas from recent programming-language research, and which of them made the generated code faster.*

> **Disclaimer:** This post was drafted with AI assistance from my benchmark results, notes and the QME repository.

In 2020 everyone kept a sourdough starter alive. In 2026 it's boutique systems languages. [This post from @shinzui](https://x.com/shinzui/status/2137270189268107409) kicked off mine: [**QME**](https://github.com/prasincs/qme), for *quantitative, modal, effectful*.

It's my holiday project. I don't get much free time, so when the holidays give me a little, I pick a hard problem I'm curious about. Last time it was an operating system project: [TPM 2.0 measured boot on seL4](https://github.com/prasincs/formal-verification-experiments/pull/11), on a Raspberry Pi 4, in my formal verification experiments. This time it's a language.

On `binary-trees-arena` (`N = 16`), QME runs in **74.95 ms**. The best build of `blood 0.0.26` takes 116.88 ms, and Clang 18.1 at `-O3` takes 79.68 ms. The Rust that QME emits starts with `#![forbid(unsafe_code)]`.

Three qualifiers belong right next to that number:

- **It uses wrapping arithmetic.** With overflow checks on, QME takes 101.61 ms. That still beats Blood, but not Clang. QME now traps on overflow by default, so you need `--overflow wrap` to get the fast figure.
- **GCC is faster.** In [a separate run on the same CPU model](https://github.com/prasincs/qme/blob/main/docs/case_studies_abstractions.md), GCC 13.3 with `-O3 -march=native` took 51.98 ms against QME's 73.65 ms.
- **It's the only clear win of four kernels.** Across all four, QME's geometric mean is 0.941× Blood's best time, or 0.997× with overflow checks. Without the arena kernel it's 1.069×, which is behind.

The rest of this post covers what I learned: two ideas that produced the arena win, a third that is mostly about latency, and half an idea whose ergonomics I haven't worked out.

## What kind of types, and why

[@shinzui's post](https://x.com/shinzui/status/2137270189268107409) is an argument against the easy version of this project:

> Programming language design isn't an exercise in feature aggregation. […] we should start by asking what guarantees we want to express, what abstractions we want to preserve, and what trade-offs we're willing to make.

It goes on to describe an ideal functional language: unrestricted types by default, linear and affine types only where they earn their keep, polymorphic effects, row polymorphism, and **dependent types**, which are types that can mention values. The case for those is about AI. When generating code is nearly free, the bottleneck moves to saying what the code must do, and a dependent type is a specification that the compiler checks.

QME stops short of that. It has dependent types only in a limited form, and the [type design note](https://github.com/prasincs/qme/blob/main/docs/decisions.md#adr-016-three-tier-type-architecture--refinement-first-exec-pure-ts-comptime-and-prop_0-proof-escape-hatch) gives two reasons. Full ones make you write casts to convince the compiler that `n + m` and `m + n` are the same length. They also make it harder to check an edit in under 250 ms. So QME splits the job into three tiers:

1. **Refinements in ordinary code.** A type can carry a length or a condition, and an SMT solver discharges it. This is the tier you'll see in this post.
2. **Compile-time evaluation.** Pure, terminating functions can compute types and constants, such as the limb layout for a Curve25519 field element.
3. **Separate proofs.** Deeper properties are proved in Lean, outside the running code. They aren't [linked to it yet](#whats-still-open).

Here is the first tier at work. The index type depends on the value `n`:

```rust
// QME
fn pick(n: Nat, xs: local Array<Int, n>, i: { v: Nat | v < n }) -> Int {
  return xs[i];
}

fn bad(n: Nat, xs: local Array<Int, n>) -> Int {
  return pick(n, xs, n);   // off by one
}
```

```text
error[E-SMT-RefinementFailed]: refinement `{ v: Nat | (v < n) }` violated by `n`
in call to `pick` arg 3 (counterexample {__qme_ref_v=0, n=0})
```

That catches a bounds bug. It won't express the richer domain rules @shinzui has in mind. That's the trade: you can say less, but it's checked without a hand-written proof. QME is behind on other parts of that list too. It has linear and affine types and tracks how often a continuation can resume, but functions can't yet be polymorphic over effects or over multiplicities. The [core calculus](https://github.com/prasincs/qme/blob/main/specs/core_qme_calculus.md) has the formal rules. The rest of this post asks a narrower question: when the compiler does know something, can it use it to make the code faster?

## The two ideas that did the work

Here is the kernel's inner function, lightly trimmed from [the source](https://github.com/prasincs/qme/blob/main/examples/clbg_binary_trees_arena.qme). It allocates an arena, builds a tree in it, and counts the nodes:

```rust
// QME
fn make_tree_into(arena: unique Array<TreeNode, cap>, id: U32,
                  depth: { d: Nat | d <= 24 }) -> unique Array<TreeNode, cap> { /* … */ }

fn check_tree(arena: local Array<TreeNode, cap>, id: U32) -> Int { /* … */ }

fn build_and_check_tree(depth: { d: Nat | d <= 24 }) -> Int {
  let none: U32 = 4294967295;
  let nodes: Int = (1 << (depth + 1)) - 1;
  let mut arena: unique Array<TreeNode, cap> =
    Array::fill(nodes, TreeNode { left: none, right: none });
  arena = make_tree_into(arena, 0, depth);
  return check_tree(arena, 0);
}
```

Read literally, that allocates and frees an arena on every call, and at `N = 16` there are 87,377 calls. This is what the compiler emits (I removed redundant parentheses and casts):

```rust
// Generated Rust
fn __qme_reuse_build_and_check_tree(depth: i64, __qme_slab: &mut Vec<TreeNode>) -> i64 {
    let none: u32 = 4294967295;
    let nodes = 1_i64.wrapping_shl(depth.wrapping_add(1) as u32).wrapping_sub(1);
    let __qme_rlen = nodes as usize;
    let __qme_rinit = TreeNode { left: none, right: none };
    if __qme_slab.len() < __qme_rlen { __qme_slab.resize(__qme_rlen, __qme_rinit); }
    let arena: &mut [TreeNode] = &mut __qme_slab[..__qme_rlen];
    arena.fill(__qme_rinit);
    __qme_inplace_make_tree_into(&mut *arena, 0, depth);
    return check_tree(&*arena, 0);
}
```

The caller owns one slab and passes it in. I added counters to the generated code: 87,377 calls, and the slab grows once.

<p><picture><source media="(max-width: 600px)" srcset="/assets/images/qme/arena-slab-narrow.svg"><img src="/assets/images/qme/arena-slab.svg" alt="Per-tree allocation as written compared with one reused slab as compiled"></picture></p>

Two mechanisms make that rewrite legal:

1. **Modes, from OxCaml.** `unique` says nobody else holds a reference. `local` says a callee may look but not keep. That's enough to lower the recursive passes to `&mut [T]` and `&[T]`, with no lifetime annotations in the source.
2. **Resource counting tied to reuse, from quantitative type theory and Perceus.** When the compiler knows statically that a buffer is dead, it can hand the memory to the next allocation instead of checking a reference count at run time.

Both are enforced, not assumed. Using a `unique` buffer twice doesn't compile:

```text
error[E-Mode-UniqueViolation]: cannot use `buf` in expression: already consumed uniquely at 10:31
  --> examples/adversarial/40_oxcaml_double_unique_consume.qme:11:31
   |
11 |   let b: Int = consume_unique(buf);
   |                               ^^^
```

None of this is a "Rust is bad" pitch. Rust started in 2009, before these ideas were on the shelf. QME is what happens when you feed the newer static proofs into codegen instead of treating them as a safety tax.

Most of those ideas are related. ML leads to OCaml, Haskell and Rust, and all three turn up again further down. Linear logic reaches QME twice, through OxCaml's modes and through Idris 2's quantities. Perceus came out of Koka, but it builds on the reference counting in Lean, which is also what checks QME's proofs.

<p><picture><source media="(max-width: 600px)" srcset="/assets/images/qme/lineage-narrow.svg"><img src="/assets/images/qme/lineage.svg" alt="Influence graph from typed lambda calculus, ML and linear logic through Rust, OCaml, Koka, Lean and others down to QME"></picture></p>

It's a selection, not a full family tree. The [README](https://github.com/prasincs/qme#languages--systems-that-shaped-qme) says what QME took from each language and where it differs.

## The other three kernels

<p><picture><source media="(max-width: 600px)" srcset="/assets/images/qme/kernels-vs-blood-narrow.svg"><img src="/assets/images/qme/kernels-vs-blood.svg" alt="Run time of QME and Clang relative to Blood on four kernels"></picture></p>

All runs used the same machine (Intel Xeon at 2.30 GHz, `x86-64-v3`), with two warmups, seven interleaved rounds, and matching output checked before timing. Times are medians in milliseconds.

| Kernel (`N`) | Blood best | QME, wrapping | QME, checked | Clang 18.1 C |
| :--- | ---: | ---: | ---: | ---: |
| `binary-trees-arena` (16) | 116.88 | **74.95** | 101.61 | 79.68 |
| `spectral-norm` (2,500) | 425.25 | **425.05** | 432.79 | 433.24 |
| `nbody` (5,000,000) | 383.14 | 404.51 | 410.89 | **294.85** |
| `fannkuch-redux` (10) | **316.75** | 366.50 | 330.07 | 343.07 |
| **Geomean vs. Blood** | 1.000× | 0.941× | 0.997× | 0.872× |

### spectral-norm: a refinement that removes a trap

The overflow-checked build originally took 501.56 ms. One overflow check on `ij * (ij + 1)` stopped LLVM from unrolling the inner loop. The fix was to tell the compiler how big the indices can get:

```rust
// QME
fn eval_a(i: { v: Nat | v < 1000000000 }, j: { v: Nat | v < 1000000000 }) -> Float {
  let ij: Nat = i + j;
  let denom: Nat = (ij * (ij + 1)) / 2 + i + 1;
  return 1.0 / int_to_float(denom);
}
```

With that bound, an interval analysis proves the product fits in 64 bits and drops the check. `Nat` also turns `/ 2` into a shift. Without the bound, the checks stay:

```rust
// Generated, i and j bounded
let denom = (ij.wrapping_mul(ij.wrapping_add(1)) >> 1).wrapping_add(i).wrapping_add(1);

// Generated, i and j plain Nat
let denom = __qme_add(__qme_add(__qme_mul(ij, __qme_add(ij, 1)) >> 1, i), 1);
```

That took 68.8 ms off the checked build, which now runs in 432.79 ms. This is the [first tier](#what-kind-of-types-and-why) paying for itself: a length, a bound, and no proof to write by hand.

### fannkuch-redux: checked is faster, and I don't know why

The checked build beats the wrapping one, 330.07 ms to 366.50 ms. I haven't confirmed the cause. Code layout is a suspect: my sieve benchmark once swung between 13 and 21 ms with identical hot loops, depending only on alignment. I wouldn't read much into either number.

### nbody: Clang wins

Clang fuses multiplies and adds by default. QME and Blood keep strict IEEE-754 semantics here, and Clang without fusion took 676 ms.

## Cranelift for building, LLVM for running

QME can also skip Rust and LLVM and generate machine code directly through Cranelift. On these kernels that produces 19–23 KB executables in 138–450 ms, where the Rust route produces about 4.5 MB. The output runs much slower:

<p><picture><source media="(max-width: 600px)" srcset="/assets/images/qme/backends-narrow.svg"><img src="/assets/images/qme/backends.svg" alt="QME run time via LLVM and via direct Cranelift on four kernels"></picture></p>

This came from a separate three-round session, so the LLVM times differ slightly from the table above. Against Blood (also re-timed in that three-round run), Cranelift is 1.85× to 3.13× slower. It lacks the slab reuse, the overflow-check removal and the vectorization. I'm keeping both: Cranelift for the edit-run loop, LLVM for releases.

## The roast agent that broke the proofs

After every milestone I set adversarial "roast agents" on the language. Their only job is to find soundness holes, benchmark cheats and bad ergonomics.

The best hit came from roast #4. QME lets you define effect handlers, and it lets you state facts that an SMT solver checks. A handler could change a variable after the solver had recorded a fact about it. With a stale fact in scope you can prove anything, and **`assert 1 == 2` passed**. This is the regression test, minus the effect declaration:

```rust
// QME: must be rejected
fn pwn_smt() -> Int {
  let mut x: Int = 5;
  provide h : Cap<Step> with {
    op step() -> () { x = -10; }
  } in {
    let _ = perform h.step();
    proof { assert x == 5; }          // stale: the handler ran
    let pos: { v: Int | v > 0 } = x;  // and so is this
    pos
  }
}
```

The checker now forgets what it knew about `x` at every `perform`. In this recording a script loads the exploit through the playground's agent tools, gets it rejected, fails to run it, and then replaces it with a version that tests `x` first:

<figure class="interactive">
<video controls muted playsinline preload="none" width="1920" height="1200" style="width:100%;height:auto" poster="/assets/images/qme/roast-check-poster.webp" aria-label="Recording of the QME playground rejecting a program with two SMT errors, then accepting a corrected version">
<source src="/assets/images/qme/roast-check.mp4" type="video/mp4">
</video>
<figcaption>The whole compiler front end runs in the browser. The strip at the bottom shows each WebMCP call and its result.</figcaption>
</figure>

Some other receipts:

- **Roast #7**, just before going public, found a 393,216× precision error in the `no_std` square root for subnormal inputs. It also found that my own Wasm size benchmark compared two different crate types.
- **Roast #4** also found handlers that could resume twice, and file I/O that bypassed the effect system.
- **Upstream test suites found what the roasts missed.** Run against JSONTestSuite, my JSON parser example accepted 69 of 188 inputs it had to reject. It now rejects all 188.

Each one became a regression test. If you take one thing from this post, take that last bullet: agents are good at inventing attacks, and somebody else's conformance suite is still better at finding the boring bugs.

## The third idea: effects without async coloring

In QME, yielding, cancelling and failing are effects, and a function says which ones it uses. There's no `async` keyword splitting the library in two. The interesting part is what the checker does with resources. This function takes a lock guard that must be used exactly once, and forgets it:

```rust
// QME: must be rejected
fn forgot_to_unlock(guard: 1 once unique LockGuard<Int>) -> Int {
  let val: Int = guard.read();
  return val;
}
```

```text
error[E-QTT-LinearDrop]: early/normal `return` drops unconsumed linear/once binding `guard`
```

The same rule covers cancellation. If an effect can abort while you hold a handle, the code must have a `defer` that cleans it up.

Resuming a handler costs 1.28 ns, but that's synchronous code. There's no `epoll` or `io_uring` suspension behind it yet, which is why I count this idea as latency work and not a win.

## The half idea: Semantic Zoom

Bret Victor's [*Up and Down the Ladder of Abstraction*](https://worrydream.com/LadderOfAbstraction/) is about moving between a concrete system and its abstract description. Semantic Zoom is my attempt to do that with code. The async channel example has four levels, from a 382-line ring buffer (`L0`) up to a 13-line specification (`L3`):

<figure class="interactive">
<video controls muted playsinline preload="none" width="1920" height="1200" style="width:100%;height:auto" poster="/assets/images/qme/semantic-zoom-poster.webp" aria-label="Recording of the Semantic Zoom slider moving from a 382-line ring buffer to a 13-line specification and back">
<source src="/assets/images/qme/semantic-zoom.mp4" type="video/mp4">
</video>
<figcaption>Moving from L0 to L3 and back. The page's "proven" wording is stronger than what the tools establish today; see below.</figcaption>
</figure>

The useful part isn't the slider. It's what the compiler refuses to hide on the way up. You can't zoom out past an obligation to close something:

```rust
// QME: must be rejected
fn tx_impl(tx: 1 once Int) -> Int { return tx + 1; }

zoom BadOnceLaundering : tx_impl <=[TS] TxSpec {
  sequential_bounded: true;
  invariant tx >= 0;
  witness out := tx + 1;
  collapse mode tx: unique -> pure;   // tx is `once`, not just `unique`
}
```

```text
error[E-Zoom-OnceCollapse]: `once` handle `tx` cannot be collapsed or weakened to `many`
without proved lexical discharge
```

It also won't let a loop that might not terminate sit under a claim of liveness.

Now the reason it's half an idea. This passes:

```rust
// QME: accepted, and wrong
spec SortedSpec { op sort(xs: Seq<Int>) -> Seq<Int>; }

fn not_sort(n: Int) -> Int { n + 1 }

zoom Lie: not_sort <=[TS] SortedSpec { invariant n == n; witness w := n; }
```

The checker validates the *structure* of the contract. It doesn't prove that the code implements the spec. The command line used to label this `VERIFIED`. Now it says `CONTRACT-CHECKED`, and this program is in the test suite to keep it that way.

## How I recorded these

The [playground](https://prasincs.github.io/qme/) registers nine [WebMCP](https://github.com/webmachinelearning/webmcp) tools, so an agent can call the page's functions directly instead of guessing where to click. The recordings are a script doing this in Chrome 159 with `--enable-features=WebMCP`:

```js
const tools = await document.modelContext.getTools();
const run = (name, args) =>
  document.modelContext.executeTool(tools.find(t => t.name === name), args);

await run("qme_load_example", { id: "33_handler_smt_ex_falso" });
await run("qme_check", {});
// {"diagnostics":[{"code":"E-SMT-Refuted","col":13,"line":20, … }], … "ok":false, … }
```

In a browser without WebMCP, the page offers the same tools through `window.__qmeWebMcp.callTool(name, args)`.

## What's still open

QME is pre-alpha (`v0.1`), built end-to-end with the **Google Antigravity** agent harness (**Gemini 4 Nano** and **Helium**, with **Carbon** as reviewer/roaster). Don't ship it.

The real open problem is the gap between the model and the code. There are 71 Lean 4 theorems with no `sorry`, and they verify the *calculus*. The checker that runs, [`checker.rs`](https://github.com/prasincs/qme/blob/main/crates/qme-core/src/lang/checker.rs), is hand-written Rust, and nothing proves that the two agree. The next roast is aimed at finding a program that the model accepts and the checker rejects, or worse, the reverse.

A few years ago, a compiler, an SMT proof kernel, a set of Lean proofs, a language server and a Wasm playground would have taken a team years. All of this was built inside **Google Antigravity** using **Gemini 4 Nano** and **Helium** (with **Carbon** as the reviewer/roaster), turning the loop into idea, prototype, roast, fix, benchmark, repeat. Language design can be iterated like any other software, as long as you're honest about what the last round proved.

If you have a nasty program to throw at it, the [repo](https://github.com/prasincs/qme) takes issues and the [playground](https://prasincs.github.io/qme/) takes paste.
