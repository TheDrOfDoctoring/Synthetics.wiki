# Abilities

This section is divided into two parts, the datapack section and the code section

## Synthetic Ability

This is the datapack representation of abilities. Each Synthetic Ability is an instance of an ability type, with all the data required to create an instance of that ability type. The most common ability type is the ``attribute_type``. This is just a passive attribute modifier applied to the player. Additionally, most ability data contains a ``factor`` field, determining the magnitude of the ability.

Each Installable, such as augments or parts, contains a list of instances of synthetic abilities it should have. These instances should be __unique to that installable__.

An example of the attribute type ability can be seen here:

```json
{
  "ability_data": {
    "type": "synthetics:attribute",
    "attribute": "minecraft:generic.safe_fall_distance",
    "factor": 4.0,
    "operation": "add_value"
  },
  "ability_type": {
    "ability_id": "synthetics:attribute_type"
  },
  "id": "synthetics:inertial_dampener_safe_fall"
}
```

The ``id`` field should be unique for this ability instance.

``ability_type`` contains a field ``ability_id``, specifying the type of ability. In this case, it is simply an attribute type ability.

``ability_data`` is the important part. This contains all the information about the ability itself. In our case, it means this ability simply adds ``4.0`` to the safe fall distance attribute of a player.

Valid operations include: ``add_multiplied_base``, ``add_value``, ``add_multiplied_total``.

Attribute can be any attribute, check the Minecraft wiki for information on available vanilla attributes.

There are also active ability instances.

Here is an example of the Leap lasting ability instance.

```json
{
  "ability_data": {
    "type": "synthetics:generic_active_ability",
    "active_data": {
      "cooldown": 15,
      "duration": 5,
      "power_cost": 100
    },
    "factor": 2.5
  },
  "ability_type": {
    "ability_id": "synthetics:leap"
  },
  "id": "synthetics:launchboot_launch"
}
```

It is similar to the above attribute type ability in some ways, such as factor, however the ``ability_data`` is completely different.

``active_data`` represents the active ability options.

The full list of fields is as follows:

- ``cooldown``: The cooldown, in seconds of the ability
- ``duration``: The duration, in seconds of the ability.
- ``power_cost``: The required power cost to turn on the ability 
- ``power_drain``: The required power every 5 ticks to continue using the ability



## Ability Types

This is information on how abilities work in code, it is not useful for Datapack developers.

Creating a new ability type is essentially 3 elements, depending on whether it requires additional datapack information.

### Passive Abilities

First, if the ability type does something when added, removed, or in any of the events provided by ``IAbilityEventListener``, you should create a new class, extending the base passive ability type.

If no additional data needs to be stored in the ability datapack instance, then this simply needs to be registered to the ``ABILITY_REGISTRY``. Please refer to Synthetic's own Ability registration class for this.

However, if additional data is needed, please refer to the below Ability Data section.



### Active Abilities

Active Abilities are abilities that do something when activated by the player. These are subdivided into two main parts, lasting and non-lasting abilities.

To create one of these, if it doesn't require additional data, simply create a new ability type extending either ``ActiveAbilityType`` or ``LastingAbilityType``, then register that to the ``ABILITY_REGISTRY``.


However, if additional data is needed, please refer to the below Ability Data section.


### Ability Data

However, if additional data is needed, you also need to create a custom ``AbilityInstance`` and ``AbilityData`` class. Ability Instance should be a convenient wrapper to access stored ability data, and by convention the ``AbilityData`` extension should be a static class inside of the new ability instance.

In your custom ability type, you should then override ``createInstance``, check if the provided ``AbilityData`` matches the ability data for your ability type, then either return an optional of that instance or an empty optional.

``AbilityData`` should contain both a stream codec and codec for serialising that additional ability data, for example:

```java
    public static class AttributeAbilityData extends AbilityData {

        private final AttributeModifier.Operation operation;
        private final Holder<Attribute> attribute;

        public AttributeAbilityData(double factor, AttributeModifier.Operation operation, Holder<Attribute> attribute) {
            super(factor);
            this.operation = operation;
            this.attribute = attribute;
        }

        public AttributeModifier.Operation operation() {
            return operation;
        }

        public Holder<Attribute> attribute() {
            return attribute;
        }

        public static final MapCodec<AttributeAbilityData> CODEC = RecordCodecBuilder.mapCodec(instance -> instance.group(
                Codec.DOUBLE.optionalFieldOf("factor", 1d).forGetter(AttributeAbilityData::factor),
                AttributeModifier.Operation.CODEC.fieldOf("operation").forGetter(AttributeAbilityData::operation),
                Attribute.CODEC.fieldOf("attribute").forGetter(AttributeAbilityData::attribute)
        ).apply(instance, AttributeAbilityData::new));

        public static final StreamCodec<RegistryFriendlyByteBuf, AttributeAbilityData> STREAM_CODEC = StreamCodec.composite(
                ByteBufCodecs.DOUBLE, AttributeAbilityData::factor,
                AttributeModifier.Operation.STREAM_CODEC, AttributeAbilityData::operation,
                Attribute.STREAM_CODEC, AttributeAbilityData::attribute,
                AttributeAbilityData::new);

        @Override
        public MapCodec<AttributeAbilityData> codec() {
            return CODEC;
        }

        @Override
        public StreamCodec<? super RegistryFriendlyByteBuf, AttributeAbilityData> streamCodec() {
            return STREAM_CODEC;
        }
    }
```

Then, both the codec and stream codec should be registered to  the ``ABILITY_DATA_TYPE_REGISTRY`` and ``ABILITY_DATA_STREAM_TYPE_REGISTRY``  respectively.