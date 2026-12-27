# Why Uber Built Schemaless on MySQL — Beginner's Visual Guide

A beginner-friendly explainer page with diagrams and working animations:
why Uber, instead of adopting Cassandra, built Schemaless — a thin layer
on MySQL — choosing operational reliability over flashy tech.

- English default + Korean toggle
- Animated: 2014 growth wall, spec-sheet vs 3 a.m. outage lens,
  append-only version demo, sharding with add-server / bad-key,
  buffered writes with store-down toggle, trigger/index step-through
- Plain-language analogies first, jargon second
- Demo counters and bars are illustrations, not Uber's real figures

## Source

Threads thread by [@bear_dba](https://www.threads.com/@bear_dba/post/DhbZY36Dgv8)
(also [youtube.com/@bear_dba](https://www.youtube.com/@bear_dba)).
Explainer based on the thread, simplified for beginners. 2026-12-27.

## Run

Open `index.html` in any browser. No build step; the only external
resource is the Gowun Batang web font for Korean text.
