# Recipes

This page details information on how to edit or create custom Synthetic Forge recipes, or create custom Synthetics Item outputs

## Synthetic Forge

The Synthetic Forge is a custom recipe type used primarily for the creation of Installable parts. For more general information on the Forge, [check here](../Players/Forge.md)

Example Synthetic Forge recipes are [seen here](https://github.com/TheDrOfDoctoring/Synthetics/tree/master/src/generated/resources/data/synthetics/recipe/synthetic_forge). 

In most ways, the Synthetic Forge recipe type is similar to that of a Crafting Table, however there are a couple of additional parameters:

- ``recipe_time``. Recipe Time is how long the recipe will take in ticks to complete

- ``required_research``. The required research, either in the form of a Blueprint, or a present player, to complete the research. Should be the ID of a Research Node.
- ``lava_cost``. The amount of lava, in mB, to complete the recipe


### KubeJS
Synthetics does not offer direct KubeJS integration, however this does not prevent you from adding custom Synthetic Forge recipes through KubeJS

Instead, you can use the ``custom`` recipe system from KubeJS.

For example, the following can be used to replicate the Inertial Dampeners recipe.

```js
ServerEvents.recipes(event => {
    event.custom({
    "type": "synthetics:synthetic_forge",
    "key": {
        "A": {
        "tag": "c:ingots/iron"
        },
        "B": {
        "tag": "minecraft:wool"
        },
        "C": {
        "item": "minecraft:redstone"
        },
        "D": {
        "item": "minecraft:paper"
        }
    },
    "lava_cost": 50,
    "pattern": [
        " C ",
        "BDB",
        "A A"
    ],
    "recipe_time": 100,
    "required_research": "synthetics:inertial_dampeners",
    "result": {
        "components": {
        "synthetics:augments": "synthetics:inertial_dampeners"
        },
        "count": 1,
        "id": "synthetics:synthetic_augment_item"
    }
    })
})
```

## Installable Recipe Outputs

Synthetics items are special, each augment and body part is only represented by an installable item, with the data on what each augment or body part the item is within the item stack's component data.

This means you cannot for example, simply create a recipe with ``synthetics:inertial_dampeners`` as an output.

Instead, recipe outputs are formatted like this in json:

```json
"result": 
  {
    "components": {
      "synthetics:augments": "synthetics:advanced_solar_tissue"
    },
    "count": 1,
    "id": "synthetics:synthetic_augment_item"
  }
```

The output item ID depends on what type of Installable the output is. 

For Augments: ``synthetics:synthetic_augment_item``

For Body Parts: ``synthetics:body_part_item``

The result also has to have the component data specified, in json this is the following part:

```json
    "components": {
      "synthetics:body_parts": "synthetics:organic_hands"
    },
```

For augments, it should be ``synthetics:augments``, for body parts it should be ``synthetics:body_parts``. 

The corresponding value to this should then be the ID of the installable the item corresponds to. This can be found by looking [here](https://github.com/TheDrOfDoctoring/Synthetics/tree/master/src/generated/resources/data/synthetics/synthetics). Check the folder for the corresponding installable, such as augments, or body parts, then select the installable json and look for the id. This almost always matches the name of the file.

In KubeJS for example, this can be represented like this:

``  Item.of('synthetics:synthetic_augment_item[synthetics:augments="synthetics:extended_grip"]', 1)``

This would create an augment item stack, of the Extended Grip augment type.

## Installable Recipe Inputs

As mentioned above, Synthetic Items are special. This means using them as ingredients isn't as easy as regular items, but it's still possible.

Synthetics requires the usage of a custom ingredient type, ``neoforge:components`` to use installable ingredients.

An example of this can be seen here:

```json
  "type": "synthetics:synthetic_forge",
  "key": {
    "A": {
      "type": "neoforge:components",
      "components": {
        "synthetics:body_parts": "synthetics:organic_hands"
      },
      "items": "synthetics:body_part_item"
    },
    "B": {
      "item": "minecraft:iron_ingot"
    },
    "C": {
      "item": "minecraft:gold_ingot"
    }
  },
  ```

This works similarly to Installable Recipe Outputs, so look there for more detail on how this works.

### KubeJS
However, recipes with a custom Installable ingredient may require the usage of the ``custom`` recipe type, as custom ingredient types are difficult in KubejS.