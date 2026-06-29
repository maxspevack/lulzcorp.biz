---
layout: default
title: The Workshop
description: Small useful tools the Founder uses every day. Lazy, Playoffs, and Tourney.
permalink: /subsidiaries/workshop/
---

<p class="eyebrow">OPERATING SUBSIDIARY</p>
<h1>The Workshop</h1>
<p class="dek"><em>Small useful tools, AI-built under Founder direction. Three products in regular personal use.</em></p>

## Mission

Build and ship small, single-purpose CLI tools the Founder uses every day. Products are designed by the Founder and built collaboratively with the Federated Specialist Fleet — typically Gafton on architecture, Klausner on documentation, occasional consultation with Bruce on threat model. The Founder is the editor; the personas are the staff; the LLM substrate is the labor pool. Each shipped product is a one-screen, one-binary, one-purpose thing. None has a roadmap. None is for sale. All are real.

## Operating Profile

<dl class="subsidiary-fact">
  <dt>Direction</dt><dd>Founder-led. Persona-staffed. AI-implemented.</dd>
  <dt>Domain holdings</dt><dd>0. Distribution via GitHub only.</dd>
  <dt>Operating principle</dt><dd>If it's longer than one file, it's a different subsidiary's problem. <em>(One standing variance: Filing No. 2026-06-29-001.)</em></dd>
</dl>

## Products

### Lazy

A zero-friction CLI task manager for people who find the act of opening a mobile app to be a Type 1 hurdle.

> *Three commands. Your tasks live in a private gist on GitHub so they're on every machine you own without further ceremony. You will not type `git clone`. You will not type `git push`. Lazy does the boring stuff so you don't have to.*

Lazy ships as a Python CLI. It is the replacement the Founder always wanted for [LazyMeter](https://lifehacker.com/lazymeter-helps-you-focus-on-todays-tasks-tracks-your-5827907) and was too lazy to build until AI could do it for him.

Repository: <code>github.com/maxspevack/lazy</code>.

### Playoffs

One-screen terminal dashboard for the NHL and NBA playoffs. Stdlib only, single Python file, fits in 80 columns.

```
PLAYOFFS  Fri May 1 2026   updated 10:52 PM PDT

RECENT
  3h ago     NHL  R1 G6   VGK 5 @ UTA 1       VGK advances 4-2
  4h ago     NBA  R1 G6   LAL 98 @ HOU 78     LAL advances 4-2
  ...
```

Repository: <code>github.com/maxspevack/playoffs</code>.

### Tourney

Rank any list of things by voting on head-to-head matchups, two at a time. A Glicko-2 rating engine with a Bradley-Terry final pass, so an early loss to an eventual champion does not bury a good item. Stdlib only; votes persist to SQLite, so you can stop and resume across as many sittings as you like.

```
example   vote #37   phase 2   12 still in contention   (~84 suggested)

   [1]  Rust
   [2]  Go

   1/2 pick  ·  s skip  ·  u undo  ·  l standings  ·  q save & quit
```

Tourney is the first Workshop product to exceed one file. It ships under a formal variance to the subsidiary's operating principle (Filing No. 2026-06-29-001): the constraint was always *one purpose*; *one file* was the usual consequence.

Repository: <code>github.com/maxspevack/tourney</code>.

## Status

Operational. All three products in active personal use by the Founder. No customer support is offered, as there are no customers.

<p class="filing-signoff" style="text-align: left;"><em>Domain holdings: zero (0). Distribution channel: GitHub.</em></p>
