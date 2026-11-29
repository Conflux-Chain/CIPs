---
CIP No.: <to be assigned>
Title: Limit Proof-of-Work Block Nonce Width
Author: Peilun Li (@peilun-conflux)
Status: Draft
Type: Spec Breaking
Created: 2026-11-29
---

## Simple Summary

Limit the block nonce to 128 bits from the first activation height and to 64 bits from the second.

## Abstract

Conflux uses Octopus for proof of work. A block's height determines the maximum value of its header nonce. Validators check the decoded integer against that limit before verifying the proof of work.

## Motivation

The header can represent a 256-bit nonce, while Octopus takes a 64-bit nonce as hash input. Miners and validators need a common rule for which header values are admissible at a given height.

## Specification

Let `H` be the height in the block's own header, including for non-pivot blocks. `NONCE128_HEIGHT` is the activation height of the 128-bit nonce limit. The next hard fork will set `NONCE64_HEIGHT`, the activation height of the 64-bit limit, for each network.

A block is invalid if its decoded nonce exceeds the maximum for its height.

| Block height | Maximum nonce |
| --- | --- |
| `H < NONCE128_HEIGHT` | `2^256 - 1` |
| `NONCE128_HEIGHT <= H < NONCE64_HEIGHT` | `2^128 - 1` |
| `H >= NONCE64_HEIGHT` | `2^64 - 1` |

## Rationale

A height-gated range check keeps historical block validation compatible and aligns the accepted nonce range with the Octopus input width from activation. [CIP-3](https://github.com/Conflux-Chain/CIPs/blob/master/CIPs/cip-3.md)

## Backwards Compatibility

This CIP is spec breaking. Clients enforcing different nonce limits may disagree on block validity. Nodes must use the network's activation heights when verifying both historical and incoming blocks.

For jobs at or above `NONCE64_HEIGHT`, Stratum miners must submit a nonce that fits in 64 bits. Hexadecimal submissions may include leading zeros.

## Test Cases

The activation-boundary test is included in [Conflux-Rust PR #3635](https://github.com/Conflux-Chain/conflux-rust/pull/3635).

## Implementation

In Conflux-Rust, `cip_hn_fix` and `nonce64_transition_height` supply the two heights, respectively. The CPU miner generates 64-bit nonces in all modes, including before activation. [Reference implementation](https://github.com/Conflux-Chain/conflux-rust/pull/3635)

## Security Considerations

Implementations must check the full decoded nonce before narrowing it to the Octopus input width.

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
