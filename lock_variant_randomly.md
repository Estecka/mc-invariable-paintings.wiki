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

### `variants`

This argument is optional.
When absent, the function will pull from **all** possible paintings known to the game. 
When present, it will only pick variants from the specified pool.
If the pool ends up being empty, no change is made to the item.




It is an array of string, that works similarly to vanilla tags, with some added functionality.
Like tags it can contain both the ids of variants, and the ids of other tags (prefixed with `#`).

Unlike vanilla tags, it can also contain _negative_ tags and variants (prefixed with `!`)
