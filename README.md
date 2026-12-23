# SovereignVault-SSE-Core (archived)

This repository is archived and no longer maintained. I'm keeping it public as a record of an early experiment, not as something to build on.

## What this was

A small native C++ experiment in blind-token lookup: a single `main.cpp` that maps token strings to document IDs in a `std::unordered_map`, indexes two hardcoded sample documents, and times one lookup with `std::chrono`. The token generation was a placeholder string concatenation, not a real hash or HMAC — the idea was to sketch the shape of searchable encryption, not to implement it securely.

## Where the work continued

The maintained implementation is [PhantomEye-SSE](https://github.com/Alaaaa88/PhantomEye-SSE). That's where I document the actual design, threat model, and what the scheme leaks — start there if you're interested in this direction.

## A note on the earlier claims

Earlier versions of this README quoted a specific search latency and described the search as "zero-knowledge." Those numbers came from a single timed run in a demo, with no benchmark methodology behind them, and the privacy wording overstated what this code did. Please don't rely on either claim.

— Alaa Aljohani
