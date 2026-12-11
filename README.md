# clone-lin-uniswap-v4-protocolfee

Experimental **LIN** clone of Uniswap v4 `ProtocolFeeLibrary` packed-fee decode
and swap-fee composition (`getZeroForOneFee` / `getOneForZeroFee` /
`isValidProtocolFee` / `calculateSwapFee`).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** — this repo is the LIN copy only.

- **Upstream (hash-pinned, not vendored):** [Uniswap/v4-core](https://github.com/Uniswap/v4-core) `0f17b65aa61edee384d5129b7ea080f22905faa0`
  - `src/libraries/ProtocolFeeLibrary.sol` sha256 `f8d96d9c8b5d12ab927b34551699bd7086750475f70254c9505e636f2cafe56a` blob `c155b86aae9b4aee580db976f77582f7b52d3579`
  - License MIT (SPDX on that file). This repository does **not** vendor the Solidity source.
- **LIN kernel:** [`src/lin_uniswap_v4_protocolfee.lin`](src/lin_uniswap_v4_protocolfee.lin) (identical to lin-open)
- **C11 oracle copy:** [`test/oracles/uniswap_v4_protocolfee_c11.c`](test/oracles/uniswap_v4_protocolfee_c11.c)
- **Transpilable kernel:** [`test/oracles/uniswap_v4_protocolfee_kernel.c`](test/oracles/uniswap_v4_protocolfee_kernel.c)
- **Proofs (lin-open only):** `examples/uniswap_v4_protocolfee/` and `make uniswap-v4-protocolfee-proof`
- **Class:** EXPERIMENTAL. Pips are native (`PIPS=1e6` fits i64). Not `Pool.swap`. Not a production Uniswap v4 replacement.

Named goldens (pips, 1e6 = 100%):

| id | inputs | result |
|---|---|---|
| LP 0.30% | proto=0 lp=3000 | **3000** |
| proto 0.10% + LP 0.30% | proto=1000 lp=3000 | **3997** (not 4000) |
| proto only | proto=1000 lp=0 | **1000** |
| 100% LP cap | proto=1000 lp=1e6 | **1000000** |
| half LP | proto=1000 lp=5e5 | **500500** |
| packed max ok | packed=(1000<<12)\|1000 | **valid=1** |
| over max | packed=1001 | **valid=0** |
| packed ofz | packed=(500<<12)\|1000 | **ofz=500** |

`proto` / `lp` / packed `self` are arguments (Solidity uses Yul
`assembly ("memory-safe")` and packed `uint24`). `7e18+3e18` fail-closes while
naive i64 wraps. Distinct from Uniswap V2 mint/burn and V3 sqrt/tick clones.

## Reproduce proofs (in lin-open)

```
make uniswap-v4-protocolfee-proof
```

## Not claimed

`Pool.swap` / hook dynamic fees / `PoolManager` storage. LIN replacing Uniswap
or the EVM. TVL or dollar savings. zk soundness. Hidden Yul wrapping
`mul`/`add`/`sub`. uint256 `PIPS_DENOMINATOR` host type.
