# MHO

The (3,3) reserve currency of Robinhood Chain.

The mho is the unit of conductance: the ohm, turned around. MHO takes the OHM model (stake, bond, treasury) and removes the friction. Rebases land every five minutes, bonds are read from the chain before anything is credited, and the treasury is a single wallet anyone can check.

- Site: https://mhoprotocol.xyz
- App: https://mhoprotocol.xyz/app
- Docs: https://mhoprotocol.xyz/docs
- X: https://x.com/MHOProtocol
- $MHO on Robinhood Chain: `0x072339f8915fa208e2f0c05055a82bc10b995804`

## How it works

- **Stake.** MHO becomes sMHO. The index steps up at every rebase, so the balance compounds without a claim.
- **Bond.** Pay ETH, WETH or USDG to the treasury and receive MHO below market, vesting over five days.
- **Treasury.** One wallet on Robinhood Chain. Its ETH and USDG balances are read live.

A bond or a stake is a real transfer. The server reads the transaction receipt from Robinhood Chain, checks the sender and the amount that arrived, and credits it once. The same transaction is refused a second time.

## Run it

Node 18 or newer. No dependencies.

```sh
node server/index.js
```

| Variable | What it does |
| --- | --- |
| `PORT` | Port to listen on (default 8340) |
| `DATA_PATH` | Where the ledger file is kept. Put it on a persistent disk |
| `TREASURY_WALLET` | The treasury address. Bonds and stakes are refused until it is set |
| `MHO_MINT` | The token address. Staking opens when it is set |
| `ADMIN_KEY` | Enables the admin routes (pause, mint, boost, payouts) |
| `X_URL` | Link for the X icon |
| `RPC_URL`, `CHAIN_ID`, `EXPLORER` | Robinhood Chain mainnet by default (4663) |

## License

MIT
