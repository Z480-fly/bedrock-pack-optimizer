# Add existence checks for loot and trade table files

## Summary

Spyglass checks that loot and trade table paths are namespaced. It does not check that the files exist. A typo can pass validation today. I would like to add a file-existence check for:

- `minecraft:loot` paths
- trade-table components
- nested `type: "loot_table"` entries

## What I found

- `ItemClassifier` recognizes `loot_table` and `trade_table`, but `CrossReferenceCollector` has no collector for either. The link model has 11 ID kinds and no loot or trade kind.
- `PACK/302` lists all link kinds; loot and trade are not there. `ADDON/211` only checks that their paths are namespaced.
- The link code was created in the first commit. It never had loot or trade support, so this is not a removed feature.
- I could not find an issue, PR, discussion, or changelog entry for this. This looks like an unbuilt feature, not a rejected one.

## Vanilla paths

A check must not report vanilla tables as missing. `VanillaHashes.json` currently has 338 loot tables and 27 trading tables. I would use `VanillaLoader.hasPath()` and accept a path if it exists in the add-on or in the selected vanilla data. I would normalize case and the `.json` suffix.

Loot and trade tables can be placed outside `loot_tables/` and `trading/`. They can also come from another pack or a runtime reference. I would check explicit component fields only, accept a matching file anywhere in the pack, and warn instead of error when the table may come from outside the input.

## Proposal

If this scope is wanted, I can open a small pull request with:

- new `loot_table` and `trade_table` link kinds
- collectors for `minecraft:loot` and trade-table components
- tests for vanilla, custom, missing, external, and out-of-folder tables
- docs and changelog updates

Would a pull request be welcome? I will not start code until you confirm the scope.
