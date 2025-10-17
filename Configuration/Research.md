# Research

Research is how players unlock the ability to craft new parts and augments. The cost of this, and the layout of the research screen is determined [through data](https://github.com/TheDrOfDoctoring/Synthetics/tree/master/src/generated/resources/data/synthetics/synthetics/research_nodes).

## Research Node

Each Research Node json file contains information on experience cost, required items, parent nodes, unlocked parts, and its position.

### Modifying Existing Nodes

Modifying existing node requires copying a node and replacing it, this is similar to replacing a recipe in vanilla minecraft for exmaple.

The following documents what each field does:

``experience_cost``: The required experience points for the research to be completed. Used up when researched.

``required_items``: A list of ingredients, and corresponding amounts, that are required and consumed by researching the node.

``id``: Important, must be unique. Look below for further information

``parent``: The parent of the research node, the parent must be unlocked first before the research node can be unlocked.

``unlocked``: A list of installables, such as augments or parts that the Research Node unlocks. This does not need to be exact, but should contain at least one item to use as the icon for the node.

``x, y``, the x and y position of the research node in the research screen.

### Creating New Nodes

If you aren't already familiar with the basics of datapacks, please check in the [summary](Summary.md).

When you create your new research node, the most important thing is to ensure the ``id`` field is unique to your research node. Ideally, the location should also match the namespace and path of the json file.

For example, if you are creating a datapack named ``synthetics_example_addon``, and the research node is named ``research_example.json``, the ``id`` field should be ``synthetics_example_addon:research_example``

The ``unlocked`` field is not strictly important. While it should contain at least one part to represent the icon of the Research Node, it is not used directly for anything else as of 1.0.0. This may change in the future, so try to keep all unlocked parts roughly consistent in the unlocked field.

Try to ensure the positions of a node and its parent are roughly kept on a grid to ensure neatness in the tree.

