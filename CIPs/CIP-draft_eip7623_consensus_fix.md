---
CIP No.: <to be assigned>
Title: Enforce the Calldata Gas Floor in Consensus
Author: Chenxing Li (@ChenxingLi)
Status: Draft
Type: Spec Breaking
Created: 2026-12-07
---

## Simple Summary

Reject blocks containing transactions whose gas limit cannot cover the EIP-7623 calldata gas floor, starting at a new activation height.

## Abstract

Conflux already applies the EIP-7623 calldata floor during transaction execution and local transaction admission. However, its block-validation gas specification leaves the EIP-7623 flag disabled, making the floor calculation return zero when checking received blocks. This CIP enables that missing consensus check at a separate activation height, preserving validation of historical blocks.

## Motivation

A block can currently contain a transaction that passes the intrinsic-gas check but cannot cover the calldata floor. The local transaction pool rejects such a transaction and execution treats it as having insufficient intrinsic gas, but the consensus layer still accepts its inclusion. The fix changes block validity and therefore requires a scheduled protocol upgrade.

## Specification

Let `H` be the height in the block's own header, including for non-pivot blocks. Let `EIP7623_HEIGHT` be the existing activation height of EIP-7623 and `FLOOR_CHECK_HEIGHT` be this CIP's activation height.

At heights satisfying both `H >= EIP7623_HEIGHT` and `H >= FLOOR_CHECK_HEIGHT`, each transaction included in the block MUST satisfy:

```
tokens = zero_bytes_in_data + 4 * nonzero_bytes_in_data
floor_gas = 21000 + 10 * tokens
tx.gas_limit >= max(intrinsic_gas, floor_gas)
```

`intrinsic_gas` is computed under the existing rules at `H`, including the applicable creation, access-list, and authorization costs. The calldata floor uses the transaction data for calls and the initcode for contract creations. The check applies to transactions in both Core Space and eSpace. Failure makes the containing block invalid.

Before either activation height, block validation follows the previous rules. This CIP does not change execution gas accounting, receipts, or the existing local transaction-admission checks. In particular, the original EIP-7623 activation continues to control execution and local admission.

### Activation plan

This CIP is proposed for the same next hard fork as the 64-bit nonce limit in [CIP-177](https://github.com/Conflux-Chain/CIPs/pull/177). The network-specific `FLOOR_CHECK_HEIGHT` and `NONCE64_HEIGHT` are intended to be equal; their concrete values remain to be scheduled. Leaving the repair unscheduled keeps the historical block-validation behavior.

## Rationale

The EIP-7623 floor must be checked without executing transactions, as required by [EIP-7623](https://eips.ethereum.org/EIPS/eip-7623). A separate activation height repairs the missing check without retroactively invalidating blocks accepted after the original EIP-7623 activation.

## Backwards Compatibility

This CIP is spec breaking: from activation, blocks containing a transaction below the calldata floor are invalid even if its gas limit covers the ordinary intrinsic cost. Earlier blocks retain their previous validity. Nodes must use the containing block's height, rather than their current chain tip or an execution epoch, to select the rule during synchronization and reorganizations.

## Test Cases

Assume EIP-7623 and EIP-2028 are already active and let `F` be the repair height. A call with data `0x0001` has intrinsic gas `21020` and floor gas `21050`.

| Gas limit | Block at `F - 1` | Block at `F` or later |
| --- | --- | --- |
| `21019` | Invalid | Invalid |
| `21020` | Passes these gas checks | Invalid |
| `21049` | Passes these gas checks | Invalid |
| `21050` | Passes these gas checks | Passes these gas checks |

Additional regression cases cover both spaces, zero-only data, creation transactions whose calldata floor exceeds their intrinsic cost, empty data, local admission before and after `F`, an unscheduled repair, and a repair height earlier than the original EIP-7623 height.

## Implementation

The reference implementation updates `CommonParams::consensus_spec()` in Conflux-Rust to set its EIP-7623 flag only after both activation heights. The existing received-block validator then enforces the floor using the same gas calculation as local admission and execution.

`next_hardfork_transition_height` schedules this repair together with the 64-bit nonce limit. The individual `cip_eip7623_consensus_fix_transition_height` and `nonce64_transition_height` parameters override the shared height for their respective rules. Resolution follows the existing configuration hierarchy: individual override, hard-fork height, `default_transition_time`, then the node-mode default. In production mode, leaving all these heights unset keeps the repairs inactive. Test/dev mode uses the existing default of zero. The original `eoa_code_transition_height` continues to control the existing EIP-7623 execution and local-admission rules.

## Security Considerations

The rule rejects transactions that cannot reserve enough gas for their calldata. All validators on a network must agree on its activation height. Applying the repair retroactively would change the validity of historical blocks; delaying execution-layer checks until the repair would also change existing behavior. Neither is permitted by this CIP.

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
