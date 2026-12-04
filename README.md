# OrderCast Trade Copier

**OrderCast Trade Copier** copies selected positions and pending orders from one MetaTrader account to receiving accounts on the **same Windows PC or VPS**. There is an MT4 build and an MT5 build. On each terminal, set the EA's `Role` to **Master** (source) or **Slave** (receiver).

The Master publishes trade data to MetaTrader's common files folder. Each Slave reads the matching channel, applies its own lot and symbol settings, then manages copied orders on its account. This local communication does not use an external relay or a third-party DLL.

> Test your exact setup on demo before using a live account. A connected dashboard does not mean the receiving broker accepted an order. Check the receiving terminal and journal.

## Features

- **Trade selection:** copy all eligible trades, manual trades only, or trades with a chosen magic number.
- **Lot settings per Slave:** match Master volume, multiply it, or use a fixed lot, subject to `MaxLot` and the receiving account's volume rules.
- **Symbol mapping:** use exact names, manual `Master=Slave` pairs, or automatic matching. An ambiguous or missing match blocks copying for that symbol.
- **Order updates:** follow supported SL/TP changes, pending orders, full closures, and partial volume reductions according to Slave settings and execution rules.
- **On-chart panels:** view Master trades and active Slaves; inspect copied trades, pending orders, connection state, and symbol mapping on the Slave. The Master panel also includes trade-management controls for its source account.

The shared protocol is designed for MT4→MT4, MT4→MT5, MT5→MT4, and MT5→MT5. Verify your intended pairing on demo. This README does not promise a measured latency, a fixed terminal capacity, or execution on every account and instrument.

## How it works

**Diagram 1. Conceptual flow created for this README, not a product screenshot.**

```mermaid
flowchart TB
    M["Master<br/>MT4 or MT5"]
    F["Common files<br/>same Windows host"]
    S["Slave terminals<br/>MT4 or MT5"]
    A["Receiving accounts"]
    M --> F --> S --> A
```

The Master writes selected trades to MetaTrader's common files. Each Slave reads them, applies its own lot and symbol settings, and sends the resulting orders to its receiving account. Use **one active Master per channel**. Give that Master and its Slaves the same `ChannelName` and compatible builds. The number of allowed Slaves depends on the distributed build and license configuration. Slave mapping files link source trades to copied orders; keep those files while copied orders remain open.

## Requirements

| Item | Requirement |
| --- | --- |
| Host | All terminals in a copying group run on the same Windows PC or VPS and share MetaTrader's common files folder. |
| Platform | Use the MT4 build in MT4 and the MT5 build in MT5. Keep the terminals running and allow automated trading for order actions. |
| MT5 account | Hedging mode is required for Master and Slave. The EA rejects netting accounts. |
| Channel | Use the same `ChannelName` within one group; choose another channel for a separate group. |
| Receiving account | Confirm available symbols, contract specifications, minimum/step volume, margin, and permitted order types. |

## Quick start

1. Attach the release build matching each terminal platform to a chart.
2. On the source terminal, select `ROLE_MASTER`, set `ChannelName`, and choose `CopyFilter`.
3. On each receiving terminal, select `ROLE_SLAVE` with the **same** `ChannelName`. Review `LotMode`, `MaxLot`, and `SymbolMappingMode` for that account.
4. Enable automated trading as needed. Check the channel and connection status on both panels.
5. Test a small trade on demo. Confirm its symbol, volume, SL/TP, and result in the receiving terminal and journal. Test modification and closure too.

`SyncIntervalMs` defaults to 200 ms. The source applies a 100 ms lower bound. This is a polling interval, not guaranteed execution latency. `CopyExistingTrades=false` skips the first snapshot, but later timer updates can still include existing trades.

## Main inputs

| Input | Role | Purpose |
| --- | --- | --- |
| `Role`, `ChannelName`, `SyncIntervalMs` | Both | Select the role, pair terminals, and set the scan timer. |
| `CopyFilter`, `MasterMagicNumber` | Master | Select source trades. |
| `CopyExistingTrades` | Master | Control the first snapshot at startup; see the limitation above. |
| `LotMode`, `LotMultiplier`, `FixedLot`, `MaxLot` | Slave | Calculate and cap receiving volume. |
| `SymbolMappingMode`, `ManualSymbolMappings` | Slave | Match source symbols to available receiving symbols. |
| `CopyStopLoss`, `CopyTakeProfit`, `EnableCopyClose`, `CopyPartialClose` | Slave | Control which changes the Slave follows. |
| `SlaveMagicNumber`, `MaximumSlippage` | Slave | Identify copier orders and request price deviation in points. |

For multiple manual pairs, enter mappings such as `XAUUSD=GOLD;US30=DJ30.cash`. `EnableSymbolMapping`, `MasterSymbol`, and `SlaveSymbol` define one additional pair. Confirm the receiving instrument's contract, not only its name.

## Dashboard and troubleshooting

| Status or symptom | What to check |
| --- | --- |
| `WAITING FOR MASTER` | Is the Master running on the same host with the same channel and access to common files? |
| `REJECTED - SLAVE LIMIT REACHED` | Check the active Slave allowance for the distributed build. |
| `INVALID SNAPSHOT` | Check build compatibility and terminal journals; do not hand-edit communication files. |
| `MASTER CHANGED - REVIEW` | Review open copied orders and mapping after a Master session change. |
| `MAPPING RECOVERY REQUIRED` | Review mapping and orders; do not delete mapping files to clear the warning. |
| `CONNECTED`, but no copied order | Check Master filter, symbol mapping, trading permissions, lot and margin rules, and the receiving journal. |

Dashboard connection status describes local communication. The receiving terminal shows whether an order was accepted and filled.

## FAQ

**Can Master and Slave run on different computers?**  
The included copier uses MetaTrader's local shared files. Run participating terminals on one Windows PC or VPS.

**Can MT4 and MT5 be paired?**  
The merger builds share a protocol. Use compatible builds on a channel and test the desired direction on demo. MT5 accounts must use hedging mode.

**Can I remove Slave mapping files?**  
Keep them while copied orders are open; the Slave uses them to identify corresponding source trades.

**Does `CONNECTED` guarantee copying?**  
No. Check the receiving account's trades and journal for the order outcome.

## Releases and support

Use the `.ex4` build for MT4 or `.ex5` for MT5 from the **published release** matching your license. Follow the instructions shipped with that build. Do not mix the older protocol-v3 Master/Slave files with protocol-v4 merger builds on one channel.

For product support, see the [DensFridel website](https://densfridel.com) or [Telegram support](https://t.me/DensFridel) listed in the product's Blogger material.

Order copying does not remove trading risk. Review each receiving account's settings before use.
