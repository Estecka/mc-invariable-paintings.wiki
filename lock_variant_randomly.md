```json
"entries": [
    {
        "type": "item",
        "name": "minecraft:painting",
        "functions": [
            {
                "function": "invarpaint:lock_variant_randomly",
                "variants": [
                    "!#invarpaint:exclusive",
                    "#invarpaint:elemental",
                    "minecraft:wither"
                ]
            }
        ]
    }
]
```

This loot function randomly applies a painting variant to an item.

### `"variants":`

This argument is optional.
When absent, the function will pull from **all** possible paintings known to the game. 
When present, it will only pick variants from the specified pool.
If the pool ends up being empty, the original item stack is passed through with no change.


It is an array of string, that works similarly to vanilla tags, with some added functionality.
Like tags it can contain both the ids of variants, and the ids of other tags (prefixed with `#`).

Unlike vanilla tags, it can also contain **negative** tags and variants (prefixed with `!`). The pool will then include all variants that are **not** in the given tag. The typical use case is including `!#invarpaint:exclusive`, which describes a "common" pool of variants obtainable from almost anywhere; this allows all modded painting to be included, without requiring changes to the data.

All variants from the resulting pool have the same chance of being picked. Odds are not affected by duplicates, nor by the way tags are structured.