# Settings

Open the dashboard with **O** or `/arachne`. Display and price choices do not erase your saved history.

## HUD

Use **HUD** or `/arachne hud edit` to position and resize the live overlay, choose its layout, and toggle the background. The editor shows a preview outside the Sanctuary.

`/arachne hud on` and `/arachne hud off` control visibility. `/arachne hud always` toggles display throughout SkyBlock, including the waiting status. The HUD stays visible while chatting.

## Prices

Set loot unit values and Calling costs on **Prices**. Items without a value still appear in the drop counts, but add no coins. Pet prices are manual.

Crystals use the configured value of **2 Arachne Fragments + 16 Enchanted Spider Eyes + 16 Enchanted String** by default. Choose a fixed cost if you buy them at a different price. `/arachne crystal <coins>` sets that cost; `/arachne recipe` restores recipe valuation.

Automatic Bazaar pricing is off by default. **Use Bazaar items** opts supported materials into automatic pricing; **Manual/Auto** controls an individual item. A manual override wins, including an explicit zero.

| Bazaar mode | Estimate |
| --- | --- |
| Instant sell | Current buyer-bid estimate |
| Sell offer | Current seller-ask estimate; the offer may take time or remain unfilled |

Both estimates are before tax. Prices refresh at most once every five minutes, with saved fallback values if a request fails. The screen shows update age and errors. No API key is needed.

**Saved entries keep their recorded value.** Changing prices affects future entries. **Reprice session** deliberately updates the current session; older sessions keep their values.

## Salvage and purse income

Choose armor and tools/weapons separately on **Salvage**. NPC mode uses the saved sale value. Salvage mode values each base Arachne armor piece or Arack as **5 Spider Essence**, using your essence price. The two values are not added together. Switching back preserves the saved sale-price override.

These settings value drops; they do not sell or salvage items. Upgraded gear bonuses are not inferred from floating labels. **Scavenger coins** controls the eligible marked purse income described in [Tracking and profit](https://github.com/olliehope/arachne-ledger/wiki/Tracking-and-Profit).

## Notifications and participation

The default minimum damage is **10,000**. `/arachne mindamage <damage>` changes it for future fight results. `/arachne chat on|off` controls the local kill summary.

`/arachne rng on|off` controls rare-drop titles, and `/arachne rng value` toggles their recorded values. `/arachne rng test [epic|legendary|fang]` previews a title without recording loot. Titles last four visible seconds; menus and F1 pause their lifetime.

## Sessions and profiles

`/arachne session` and `/arachne total` choose the displayed scope. `/arachne new` begins a new session without deleting lifetime totals. `/arachne pause` stops automatic tracking and its active timer.

Saves are separate per Minecraft account. If you change SkyBlock profiles on the same account, use `/arachne profile <name>` to select a separate ledger. Profile names use 1–32 letters, digits, `_`, or `-`; the server profile is not selected automatically.
