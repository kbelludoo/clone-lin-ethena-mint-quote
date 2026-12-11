# clone-lin-ethena-mint-quote

Experimental LIN clone of Ethena `EthenaMinting` route 10000-bps collateral split, per-block mint cap, and nonce slot/bit (uint64-scale).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** (`examples/ethena_mint_quote/`, `make ethena-mint-quote-proof`).

## What this is

Original LIN (`src/lin_ethena_mint_quote.lin`) plus a pointer-free C11 kernel eligible for `lin_from_c`. Amounts, ratios, used/add/cap, nonce and bitmap are function arguments.

## What this is not

- Not mainnet uint256 / USDe mint parity
- ECDSA recover, EIP712 typed-data, keccak256, EnumerableSet, mapping, SafeERC20, and `block.number` are **not executed**
- `uint64(nonce)` truncation of a 256-bit nonce is not executed; nonce bits 63..255 fail-close
- Upstream Solidity is **hash-pinned, not vendored** (GPL-3.0)

## Upstream pin

- Repo: [code-423n4/2023-10-ethena](https://github.com/code-423n4/2023-10-ethena) `contracts/EthenaMinting.sol`
- Commit: `9fd8e26fc596601c3359ceac8951740c4d5e09c7`
- Blob: `32da3a5bd653dd9eac723abd7e0988c86488d2e4`
- SHA-256: `6681b846cc2307ac6c6944e3661b48151dfa1300baf602a544aea39a3aedaf33`

## Class

`EXPERIMENTAL` uint64-scale. No TVL or zk overclaim.
