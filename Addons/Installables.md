# Installables

For general information on how they work, [check here](../Players/Installables.md)

Installables are essentially split up in two ways. For players, they are represented in the forms of items. Item instances for each augment and body part is automatically created in JEI and the Creative Tab. 

When you create a new installable, the most important thing is to ensure the ``id`` field is unique to it Ideally, the location should also match the namespace and path of the json file.

For example, if you are creating a mod or datapack named ``synthetics_example_addon``, and the installable is named ``example_augment.json``, the ``id`` field should be ``synthetics_example_addon:example_augment``

## Augments

Texture Location: ``textures/item/installables/augments/(id).png``

- ``complexity``: The complexity added when this augment is installed
- ``power_cost``: The power that is drained every tick when this augment is installed
- ``max_copies_total``: The total copies of this augment that can be installed across the entire body
- ``max_copies_per_part``: The total copies of this augment that can be installed on a single body part type.
- ``valid_parts``: The collection of valid parts this augment can be installed onto. This should be a tag, and can be across multiple different body part types
- ``abilities``: The optional set of ``SyntheticAbility`` instances. Information on [Abilities](Abilities.md)
- ``augment_id``: As mentioned above, should be a unique identifier for this augment. Resource Location

## Body Parts

Texture Location: ``textures/item/installables/body_parts/(id).png``

- ``max_complexity``:
The maximum total complexity that can be installed onto this body part. This determines how many augment's complexity can be added before no more augments can be installed.

- ``segment``:
A reference to the set of BodySegments that this part occupies.
For example, the heart might belong to the ``torso`` body segment.

- ``type``:
The ``BodyPartType`` defining the overall category of this part (e.g. Heart, Lungs, Hands, Skull).

- ``abilities`` (optional):
A collection of SyntheticAbility instances provided innately by this body part.
These abilities function even without additional augments installed.

- ``id``: As mentioned above, should be a unique identifier for this body part. Resource Location


