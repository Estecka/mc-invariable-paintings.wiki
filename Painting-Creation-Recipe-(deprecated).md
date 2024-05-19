> [!WARNING]
> This page describes features that have been removed from the core mod since v2.0.

## Mechanics
Creation recipe revolves around applying a combination of dyes to a painting, the exact amount of which can be configured in the datapack.
Combinadics are used to convert a set of dye into a variant. All the dyes used must be of different colours, and their order in the crafting grid does not matter.

**Dye requirement**       |  1 |   2 |   3 |    4 |     5 |     6 |      7 |      8 |
-------------------------:|:--:|:---:|:---:|:----:|:-----:|:-----:|:------:|:------:|
**Possible combinations** | 16 | 120 | 560 | 1,820| 4,368 | 8,008 | 11,440 | 12,870 |

Crafting will behave differently depending on the number of installed paintings and the number of possible dye combinations.

### Mapped crafting
If the amount of possible dye combinations is large enough to contain all painting variants, then the combination's rank is linearly remaped to the raw ID of a painting. In this case multiple similar combinations will result in the same variant.

Optimally I would like to make it so each dye is required to craft certain variants, but this is only partially true in the current state. Some dyes a required to craft a disproportionately large amount of variants, while other dyes are often not required for any variant at all. This worsens the greater the gap between the combination range and the mount of variants.

### Iterative crafting
If the amount of painting variants exceeds the amount of possible dye combinations, the variant list is partitionned into smaller groups. Each combination is mapped to a variant in every partition; the partition used for crafting will depend on the variant of the painting used as an ingredient.

The partition of the result will always be different from, but adjacent to the one the ingredient belongs to. Reusing the same dye combination over and over will always result in the same two paintings.

In this mode, the requirement of each dyes across variants is much more evenly distributed. No dye is more important than another.

## Json format
This is what a verbose crafting recipe looks like:

```json
{
	"type": "invarpaint:crafting_special_painting_creation",
	"category": "misc",
	"obfuscated": false,
	"ingredients": {
		"acceptsBlank": true,
		"acceptsFilled": true,
		"dyeCount": {
			"min_inclusive": 1,
			"max_inclusive": 8
		}
	}
}
```

It is technically possible to create multiple recipes that accept different dye counts for different canvases.

### Accepts Canvas
Controls what kind of paintings are accepted as ingredient. `acceptsBlank` defaults tor `true` and `acceptsFilled` defaults to `false`. At least one of them should be set to true, else the recipe won't do anything.

### Dye count
This element is mandatory.
It defines the range of how many dyes are required to use the recipe. Those values are always capped to min 1 and max 8.

### Obfuscated
Defaults to `false`.
This will spoof the packet sent to the client regarding the crafting result, stripping it of its NBT tags. The client will not be able to know see the resulting variant until they take the item out of the output slot.
