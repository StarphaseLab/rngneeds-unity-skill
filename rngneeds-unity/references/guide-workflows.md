# Guide Workflows

These workflows are distilled from the docs guides so the skill can answer in the same shape as RNGNeeds documentation, not only as raw API help.

## Selecting distinct values

Recommend this order:

1. Use **Depletable Lists** as the primary solution.
2. Set the list as depletable.
3. Keep each unique reward at `1 / 1` units unless duplicates are desired.
4. Turn on `MaintainPickCountIfDisabled` when the caller expects an exact number of unique results.
5. Refill before each independent reward session if the pool should reset between sessions.

Docs-backed nuance:

- disabled items still remain in the probability space
- if selection lands on a disabled item, that pick is ignored
- this can reduce the final pick count unless `MaintainPickCountIfDisabled` keeps trying

Reference pattern:

```csharp
// Setup (once, or in the inspector): rewards.IsDepletable = true;
//                                    rewards.SetAllItemsDepletableProperties(true, 1, 1);
public List<Reward> PickRewards(int count)
{
    rewards.RefillItems();
    rewards.MaintainPickCountIfDisabled = true;
    return new List<Reward>(rewards.PickValues(count)); // copy: PickValues returns a shared list
}
```

If `count` is more than the remaining units, expect fewer results (or none, with a hint in the console, when maintaining the count is impossible).

Only mention the older “pick then disable” loop as a fallback or historical approach.

## Probability influence quick setup

For tutorial-style help, teach this sequence:

1. Start with a simple `ProbabilityList<bool>` or another tiny example.
2. Explain that the influence controls only show when **Preferences > RNGNeeds > Drawer Options Level** is **Advanced**: then the drawer's cog panel has **Show Influence Toggle**, and each item row gets an influence toggle that opens the provider field, **Invert Influence**, and the spread slider. A list that is already influenced shows them anyway. (Same place as in v1.1.)
3. Introduce `IProbabilityInfluenceProvider` with both `ProbabilityInfluence` and `InfluenceInfo`.
4. Explain **Spread** as the designer-facing control for how much the provider can move the final chance.
5. Show one `PickValue()` call at the end so the system feels concrete.

Default examples that fit well:

- hacking success chance
- critical strike chance
- monster spawn chance

## Probability influence in code

When the user asks for a code-first setup:

1. Put the list and the gameplay stats on the same component when that makes sense.
2. Have the component implement `IProbabilityInfluenceProvider`.
3. Build the list in `Start()` or another initialization step.
4. Assign the provider to both the positive and negative outcomes if the design wants mirrored behavior.
5. Use `InvertInfluence` on the counter-outcome when one signal should raise one result while lowering the other.

Docs-backed helper methods that are valid to use:

- `SetItemInfluenceProvider(index, provider)`
- `SetItemInfluenceSpread(index, spread)`
- `SetItemInvertInfluence(index, true)`

Direct `ProbabilityItem<T>` property assignment is also fine when the code already holds item references.

This is the clearest docs-backed pattern for crit chance, skill checks, and binary success/failure systems.

## PLCollection workflow

For grouped content, teach `PLCollection<T>` as a named container for multiple lists.

Good docs-shaped advice:

1. create a collection
2. name the lists clearly
3. retrieve or pick by name when the categories are content-facing
4. use index-based access only when the system is tightly controlled internally

Good example categories:

- Friendly / Neutral / Hostile responses
- biome encounter groups
- loot families

## Depletable list examples

Use the docs examples when the user is really asking about gameplay design, not only API syntax.

Strong examples to reach for:

- resource deposit with common infinite resources plus limited rares
- deposit depletion triggered by mining attempts
- deposit depletion triggered by one tracked resource running out
- card/deck style limited draws

This is useful when the answer should explain design tradeoffs, not only method names.

## Card deck extensions workflow

When the user is really describing a card-flow system, teach this sequence:

1. Author a starting deck recipe with a `ProbabilityList<Card>`.
2. Build one live `ProbabilityList<Card>` per zone such as draw pile, hand, discard, or table.
3. Use deck helpers for card movement and reordering.
4. Shuffle or cut the live deck when order should change.
5. Use weighted picks only if another part of the design is actually probability-table driven.

Good docs-shaped advice:

- top of deck is index `0`
- moving a `ProbabilityItem<T>` between zones preserves card-level state better than recreating raw values
- `TryDrawTopItem(...)` plus `TryPlaceItemOnBottom(...)` is the core draw/discard pattern; if the place fails, put the card back
- `TryDealItemToDeck(...)` moves the top card of one zone to the **bottom** of another and checks the target first, so a failed deal changes nothing

## Inspectable shuffle-plan workflow

When the user wants the shuffle itself to be visible or explainable, teach this sequence:

1. choose a shuffle method such as `DeckShuffleMethods.Riffle`, `Overhand`, or `CutNearHalf`
2. call `CreateShufflePlan(...)`
3. inspect or log the plan steps
4. apply the plan with `ApplyShufflePlan(...)`

Use this framing for tutorial content, debug tools, and “make the shuffle feel physical” requests.

## Tone and framing

When responding in a docs-like mode:

- start with the gameplay goal
- recommend the feature before dumping code
- explain what the designer configures in inspector versus what the coder adds in code
- call out the Drawer Options Level = Advanced requirement only when it matters to the setup (influence controls)

## Inspector and drawer settings (v1.2)

Use this when the question is about the ProbabilityList inspector, drawer looks, team setup, or upgrading a project from v1.1. All of it is editor-only: none of it changes runtime behavior or the API.

Where things are:

- **Preferences > RNGNeeds** (per user): Drawer Options Level (Basic / Advanced), Hide Drawer Tooltips, default drawer settings, palettes (import / export), stripe and units-shortcut options, logger settings, and maintenance actions: **Remove Unused Drawer Settings**, **Reset All Drawers**, **Clear My UI State**. In v1.2 the page is rebuilt with UI Toolkit; the options work as before.
- **Window > RNGNeeds > Welcome Window**: quick start, samples, docs and change log links. It opens once after install and is UI Toolkit in v1.2.
- **Drawer header**: the cog (drawer options), the show/hide list entries button, and a new **Hide Stripe** button next to it that hides the probability stripe for a minimal look.
- **Cog panel**: Get New Drawer ID, Reset Settings to Default, Set as Default Settings, plus the advanced options (influence toggle and sliders) when Drawer Options Level is Advanced.

How drawer settings are stored in v1.2:

| What | File | Commit it? |
|---|---|---|
| Preferences, palettes, project default drawer settings | `ProjectSettings/RNGNeedsSettings.asset` | yes |
| Per-drawer look (palette, columns, digits, stripe height, Hide Stripe ...) | `ProjectSettings/Packages/com.starphaselab.rngneeds/DrawerSettings.json` | yes |
| Per-user drawer UI state (open section, hidden entries, depletable tool values) | `UserSettings/Packages/com.starphaselab.rngneeds/DrawerState.json` | no |
| Per-user preferences such as Hide Drawer Tooltips | `UserSettings/Packages/com.starphaselab.rngneeds/Preferences.json` | no |

- The JSON files hold one line per drawer, only for drawers that differ from their defaults, so diffs and merges stay small. An untouched drawer stores nothing.
- Drawers follow the project defaults: changing them (Preferences, or Set as Default) reaches every drawer that has not overridden that field.
- Each drawer is identified by an ID saved with the list in its scene or asset. A list duplicated in a plain array or `List` gets its own ID automatically, starting from the source's look. Other copies (duplicated objects, PLCollection entries) share the ID, and so the look; use **Get New Drawer ID** to style one separately.
- `UserSettings/` is already excluded by Unity's standard `.gitignore`.

Upgrading from v1.1:

- The first time v1.2 loads, it moves the old per-drawer settings out of `RNGNeedsSettings.asset` into the new files automatically, verifies nothing was lost, and logs one line with the counts. No manual step.
- A backup of the old asset is kept at `UserSettings/Packages/com.starphaselab.rngneeds/RNGNeedsSettings-v1.1-backup.asset`.
- Teams: let one person upgrade and commit `ProjectSettings/` (the asset and the new JSON). The migration is deterministic, so two people migrating the same commit get identical files.
- After the migration the old per-drawer list in `RNGNeedsSettings.asset` is emptied (the asset keeps preferences, palettes and project defaults, and shrinks a lot). The backup holds the original.
- Going back to v1.1 loses nothing, but custom drawer looks show as defaults until v1.2 is installed again.
- A teammate still on v1.1 ignores the new JSON files and starts writing per-drawer settings into the asset again. When v1.2 next loads, it imports those entries if their drawer isn't in the JSON yet or the v1.1 edit is newer than the migration; otherwise the JSON wins. Upgrade the whole team together to avoid this.

Samples:

- Each sample folder ships an `RNGNeedsDrawerPresets.json` that styles its lists. Presets are editor-only (v1.1 used `Resources/plds_*.json`, which ended up in builds). Deleting a sample folder removes its presets.

Influence spread slider:

- The per-item spread slider is RNGNeeds' own control in v1.2, so it looks and behaves the same on 2022.3, Unity 6 and Unity 7. One drag is one undo step.

If a settings file is broken (for example by a bad merge), RNGNeeds logs an error naming the file, uses defaults for the affected drawers, and does not overwrite the file until it parses again.
