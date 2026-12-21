# Subnet Stress Kit

**2026 Bittensor Global Hackathon — Track 2: Tools and Infrastructure (prototype, Checkpoint #2)**

A local, zero-dependency stress tester for Bittensor subnet incentive mechanisms. It simulates honest, lazy, copier and Sybil miner behaviour, flags output similarity and fingerprint patterns, and includes a metagraph analyser — so subnet designers can see how validator scoring holds up before going live.

## Status at Checkpoint #2

- CLI with JSON output, Python standard library only (no dependencies to install)
- 7/7 tests passing
- Seed 42 scenario: honest miners keep 85.12% of emissions; copier detection 4/4; Sybil detection 6/6
- Validator scoring is modelled locally; live metagraph fetch is on the roadmap (not claimed as done)

## Source

The prototype source is in `subnet-stress-kit.zip` in this repository — download and unzip to run it locally with Python 3.

## Roadmap

- Live metagraph fetch
- YAML scenario configs
- Multi-epoch simulations
- HTML report output

## Disclosure

New code written in December 2026 for this hackathon. All scenario data is synthetic and labelled as such; no live subnet data is presented as real results.

By Agun Gunawan.
