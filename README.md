# ZKsync L1 Transaction Filter: Whitelist-Only Mode

Based on the
[SophonTransactionFilterer](https://etherscan.io/address/0x9D06B34adc3026eF876e4DABb859C424DbDA3063#code)
this repo goes through how L1 transaction filterers work and how to set up a
stricter variant that blocks all L1→L2 priority transactions except from
whitelisted addresses. It is meant to be repeatable for future ZKsync chains.

## Target behavior (stricter)
- Block all L1→L2 priority txs unless the sender is whitelisted (or a designated superuser).
- Do **not** allow “empty calldata” passthrough for arbitrary senders.
- Only allow arbitrary L2 calls from L1 if the sender has `SUPERUSER_ROLE` or the L2 target contract has `WHITELISTED_ROLE`.
- Block direct ETH/self deposits from non-whitelisted senders.

## Role management (whitelist lifecycle)
- **Grant privileged sender access (L1 caller)**: `grantRole(SUPERUSER_ROLE, sender)`.
- **Grant target L2 contract access**: `grantRole(WHITELISTED_ROLE, L2contract)`.
- **Revoke**: `revokeRole(ROLE, address)`.
- **Admin**: The constructor grants `DEFAULT_ADMIN_ROLE` only to `initialAdmin` (the address you pass in). The deployer is an admin only if you set `initialAdmin` to the deployer. You can add/remove additional admins with `grantRole(DEFAULT_ADMIN_ROLE, admin)` / `revokeRole(DEFAULT_ADMIN_ROLE, admin)`.
- Best practice: keep `SUPERUSER_ROLE` to a minimal set (or none) and prefer whitelisting only the specific L2 contracts that should accept calls.

## Operational checklist (per environment)
- [ ] Deploy filterer with correct admin.
- [ ] Grant `SUPERUSER_ROLE` to required addresses (and optionally
  `WHITELISTED_ROLE` to L2 contracts).
- [ ] Call `setTransactionFilterer` on the chain’s admin facet with the filterer address.
- [ ] (Optional) Add monitoring/alerts for `grantRole`/`revokeRole` events.
- [ ] Document the whitelisted targets and superusers for change control.

## Effects
- Asset Router calls are not specially exempted in this variant; they must be
  explicitly whitelisted (sender or target) if needed to open deposits for anyone.

## Ops flow
- **Who sets the filterer**: the ChainAdmin owner (often a multisig) calls `setTransactionFilterer` via the Admin facet. If it is a multisig, you submit the multicall through the multisig UI/tooling; the calldata is the same, only the signer/executor differs.
- **Who manages roles**: holders of `DEFAULT_ADMIN_ROLE` on the filterer (ideally the same multisig) grant/revoke `SUPERUSER_ROLE` and `WHITELISTED_ROLE`.
- **Standard flow**:
  1) Admin deploys filterer and sets it on the diamond.
  2) Multisig (ChainAdmin owner) submits the multicall to set the filterer; the transaction is executed once the multisig confirms.
  3) Multisig (as filterer admin) grants `SUPERUSER_ROLE` to tightly controlled ops addresses (or none), and optionally grants `WHITELISTED_ROLE` to specific L2 contracts.
  4) Changes go through multisig approvals; monitor events.
- **No defaults**: start with an empty whitelist; add only what is required.

## Foundry step-by-step (direct deployment)
Assumptions: you have RPC URL, chain ID, and a deployer key.

1) **Deploy the filterer**  
   ```bash
   forge create src/L1TransactionFilterer.sol:L1TransactionFilterer \
     --rpc-url $RPC_URL \
     --chain $CHAIN_ID \
     --private-key $DEPLOYER_PK \
     --constructor-args $INITIAL_ADMIN_ADDRESS
   ```
   - Note the deployed address (`FILTER_ADDR`).

2) **Set on the diamond (Admin facet)**  
   - The diamond’s owner must call `multicall((address,uint256,bytes)[],bool)` on `ChainAdmin` (or the contract exposing multicall) with an entry targeting the Admin facet and calldata for `setTransactionFilterer(address)`. Example (for calldata generation):
     ```bash
     cast calldata "multicall((address,uint256,bytes)[],bool)" \
       "[("$DIAMOND_ADMIN_FACET_ADDR",0,"$(cast calldata "setTransactionFilterer(address)" $FILTER_ADDR)")]" \
       false
     ```
   - If the ChainAdmin owner is a multisig (e.g., Safe), paste that calldata into the multisig UI/tx-builder targeting `$CHAIN_ADMIN_ADDR` and submit/execute there. If it is an EOAA, you can send directly with `cast send ... --private-key`.
   - Replace addresses/placeholders accordingly; the boolean flag controls failure behavior (e.g., `false` to revert on failure).

3) **Grant roles**  
   - Grant superuser (bypass) to a sender:
     ```bash
     cast send $FILTER_ADDR \
       "grantRole(bytes32,address)" $SUPERUSER_ROLE $SENDER_ADDR \
       --rpc-url $RPC_URL \
       --chain $CHAIN_ID \
       --private-key $ADMIN_PK
     ```
   - (Optional) Whitelist an L2 contract:
     ```bash
     cast send $FILTER_ADDR \
       "grantRole(bytes32,address)" $WHITELISTED_ROLE $L2_CONTRACT_ADDR \
       --rpc-url $RPC_URL \
       --chain $CHAIN_ID \
       --private-key $ADMIN_PK
     ```
   - Revoke similarly with `revokeRole(bytes32,address)`.

4) **Verify state**  
   - `cast call $FILTER_ADDR "hasRole(bytes32,address)" $SUPERUSER_ROLE $SENDER_ADDR ...`
   - `cast call $DIAMOND_ADMIN_FACET_ADDR "getTransactionFilterer()" ...` (if available) to confirm wiring.
