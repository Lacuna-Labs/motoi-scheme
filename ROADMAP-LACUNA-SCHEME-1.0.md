# Lacuna Scheme 1.0 for Motoi: the first work when we return (roadmap, 2026-10-31)

BLUF: when work returns to Motoi, this is the first milestone. Motoi's semantics become the core of the one language: it already
passes 80 of 84 R7RS checks, more than any of our engines. Its libraries become the Motoi profile, its REPL and console run on
the one engine, and its helper runs on a small open model. Motoi stays the free and open-source one, under Apache-2.0, and it
never carries the LME. No code changes yet: each item names the code as it is, and what it becomes.

Status: ROADMAP, written by the lead at the owner's word on 2026-10-31: "When we get back to Motoi, that's the first thing we got
to do." The designs live in the lacuna repository (`~/code/lacuna`): `docs/eng/scheme-1.0/OPUS.md`, the language's final form
(approved), with its appendices A2 and A3, and `docs/eng/slat-1.0/`.

## 1. Where Motoi stands today (read 2026-10-31)

| Part | Today |
|---|---|
| the engine | motoi-scheme 0.75.0-beta: `src/reader.js`, `src/interp.js`, `src/macro.js`, `src/repl.js`, `src/ide-server.js`, `src/slat.js` and the rest |
| conformance | 80 of 84 R7RS checks: real pairs, the numeric tower, hygiene. It fails re-entered continuations, `... ...`, `define-library`, and recursion 100,000 deep |
| the libraries | `lib/`: ai, audio, base, book, brand, composer, game, graphics, math, media, net, security, std, system |
| how it calls a model | `lib/ai/llm.js` (734 lines): `llm/ask`, one `curl` per call; the helper is `motoi-copilot/` |
| the console | `bin/motoi`: the REPL, the framebuffer, the beat maker; 51 carts in `carts/` |
| the license | Apache-2.0; `ROADMAP.slat` lists the gaps to Sakura's parity |

## 2. The milestone, in order

1. **Motoi's semantics become the core.** The reference engine is rebuilt on them: real pairs, the numeric tower, full hygiene.
   It gets Lacuna's systems, on an explicit stack. That closes Motoi's four failures.
2. **`lib/` becomes the Motoi profile.** Graphics, sound (audio, composer), game AI (steering, behavior trees), math and the books
   become R7RS libraries on the one upstream.
3. **The helper on a small open model.** It runs behind a port, with the Motoi book as its recall and the whole-language grammar
   on its output. It never uses the LME, which stays Lacuna's.
4. **The REPL and the console run on the one engine,** and later on the VM: one binary for the Mac and Linux, and WebAssembly in
   the browser.
5. **The books teach R7RS,** with `#!r7rs`; the dialect adds the fun parts.
6. **The five additions** (A2 of the Scheme design, §3):
   - a learner's time machine;
   - blocks or text, one program in two views;
   - music with units, such as `(tempo 120bpm)`;
   - the helper on the learner's own machine;
   - a plug-in registry for the community.
7. **Support from the box.** A GitHub issue reaches the box, a 4B drafts the answer, and the owner presses (the slat design's A2,
   §4).
8. **The license line.** The language's core ships with Motoi under Apache-2.0, and the proprietary tools stay out. The owner
   rules this at the release.

## 3. Not in this milestone

The release itself: the factory that builds and supports Motoi comes first (the owner, 2026-10-31).

## 4. The gates

- The probe reads 84 of 84.
- The 51 carts run byte-identical on the profile.
- The books' examples run in the CI.
- The helper never calls the LME.
