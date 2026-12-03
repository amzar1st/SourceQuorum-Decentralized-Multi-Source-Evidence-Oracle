# Bradbury Phase 3 deployment preparation — December 3, 2026

The contract is migrated and checked. **Deployment is not yet complete.** There is no testnet contract address or deployment transaction to submit as evidence.

## Runtime migration

- Pin GenVM v0.4 runner `py-genlayer:kzybg95x1gn21dw72m7hyg0maaap04n4nx55j9yt6fkdqxtz6bz0`.
- Use `import genlayer as gl`, `gl.contract.Contract`, and `TreeMap` from `genlayer.storage`.
- Use current `gl.vm.run_nondet` for the custom independent validator. The verdict algorithm, evidence validation, state machine, access controls and deadlines are retained.
- Pin tests/demo to `genvm-manager` release `v0.6.0-rc18`, with `genlayer-test==0.30.2` and `genvm-linter==0.11.1rc2`.
- Encode model mocks as the text returned by the current SDK; install cloudpickle so closure serialization checks actually run.

The official migration guidance identifies unknown/stale runner pins as the cause of `invalid_contract runner malformed`: [GenLayer write-contract guidance](https://github.com/genlayerlabs/skills/blob/0ff254f01a887349e7171f46ee140e6a315e4881/plugins/genlayer-dev/skills/write-contract/SKILL.md).

## Checks performed

GenVM lint, SDK validation and type checking passed (6 write methods, 2 view methods, no constructor parameters). All **33 SDK tests passed without warnings**, including captured validator agreement/dissent and challenge/deadline tests. The four-case offline demo matched its committed expected output. These semantic scenarios use controlled web/model mocks rather than live archived reports.

The hosted Studio, connected to Bradbury, loaded `source_quorum_bradbury_checked.py` and displayed its deployment form. The uploaded source is byte-identical to `contracts/source_quorum.py`. This confirms schema/runtime compatibility; it is not a successful deployment receipt.

## Outstanding prerequisite

The selected built-in deployer is `0xd410A16A05022918E5F8FBC0f4aCBA41AD86F00C`. An independent RPC read returned a native balance of **0 wei** on chain ID **4221**; block zero matched `0x17d89764d4f4f963158fc4c5e8f2cb670c2837740b35f37081c12860c3df97e4`. Studio also displayed 0 GEN. Automatic approval review blocked the deployment action because the claimed funding had not been verified. No transaction was submitted and no fee was spent by that attempted action.

Once funding is confirmed for this address on this chain, deploy the checked source, inspect execution success and finalization, and record the actual contract address, transaction hash, source hash and explorer URL in [deployments/bradbury.json](../deployments/bradbury.json). Do not reuse the historical Studio address as testnet evidence or infer successful execution from finalization alone.

The old November 18 Studio record remains available at [deployments/studio.json](../deployments/studio.json), pinned to the legacy source commit.
