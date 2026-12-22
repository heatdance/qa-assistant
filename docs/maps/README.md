# The map (synthetic example)

A map of a demo shop, written to show the shape of each layer. The system, the pages and the paths are invented.

| Layer | File here |
|---|---|
| Platform index | [platform-index.json](platform-index.json) |
| Bridge index | [bridges/INDEX.json](bridges/INDEX.json) |
| One topic bridge | [bridges/purchase-limit.json](bridges/purchase-limit.json) |
| Its deep context | [deep/purchase-limit.md](deep/purchase-limit.md) |
| One verified flow | [flows/admin.product.purchase-limit.edit.json](flows/admin.product.purchase-limit.edit.json) |

## Add a bridge

1. Create `bridges/<id>.json` by the schema in [maps-contract.json](../maps-contract.json).
2. Check that every code path exists.
3. Optionally add `deep/<id>.md` and point to it with `deep_context`.
4. Register the id and its keywords in `bridges/INDEX.json`.
