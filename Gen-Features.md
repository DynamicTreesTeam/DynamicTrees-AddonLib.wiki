## Gen Features

Generation features are additional things added to trees either during world generation or when growing naturally.

Features can be further configured by modifying their properties. Each feature has its own configuration, and some properties must be included for it to work properly. If no property needs to be modified the feature with its default configuration can be added by including the name directly instead of using an object.
<details>

<summary>Including default properties without configuring them</summary>

```json
    "features" : [
        "bottom_flare",
        "mound",
        "roots"
    ]
```

</details>
<details>

<summary>Using a configured feature</summary>

```json
    "features" : [
        {
            "name": "rot_soil",
            "properties": {
                "rotten_soil": "podzol"
            }
        },
        "mushroom_rot",
        "bee_nest"
    ]
```

</details>

### New Features :
<ul>
<li><code>"big_bottom_flare"</code>: Put a big flare on the bottom of trees like dark oak. </li>

<li><code>"extra_bottom_flare"</code>: Put an extra flare on the bottom of trees. 
<details><summary>properties:</summary>

  * `"min_radius"`: The minimum radius of a tree trunk to generate a flare.(Default: 6)
  * `"secondary_min_radius"`: The minimum radius of a tree trunk to generate an extra flare. (Default: 8)

</details></li>
</ul>
<ul>
<li><code>"biome_predicate"</code>: The biome predicate allows to configure a feature to only generate in certain biomes. The "gen_feature" property is <b>required</b>.
  <details><summary>properties:</summary>

  * `"gen_feature"`: The generation feature to apply the predicate to.
  * `"biome_predicate"`: A [biome selector](https://github.com/DynamicTreesTeam/DynamicTrees/wiki/Tree-Packs:-World-Generation#biome-selectors) for the biomes where the feature will be generated. (Default is any biome)
  * `"only_world_gen"`: Whether the feature should only be applied in world gen. (default: false)

</details></li>

<li><code>"top_leaves"</code>: Adds a leave block at the top of a tree. The "leaves_properties" property is <b>required</b>.
  <details><summary>properties:</summary>

  * `"leaves_properties"`: The leave that will be generated at the top. It must first be defined in the [leaves_properties](https://github.com/DynamicTreesTeam/DynamicTrees/wiki/Tree-Packs:-Leaves-Properties) folder.

</details></li>

<li><code>"alt_branch"</code>: Randomly replaces branches from a tree. The "alternative_branch_block" property is <b>required</b>.
  <details><summary>properties:</summary>

  * `"alternative_branch_block"`: The branch that will replace the current branch. It must be a valid DynamicTrees branch. The [family](https://github.com/DynamicTreesTeam/DynamicTrees/wiki/Tree-Packs:-Families) used for this specie must be an `alt_log` type.
  * `"worldgen_place_chance"`: The chance for a branch to be replaced during worldgen. (default: 0.2)
  * `"place_chance"`: The chance for a branch to be replaced during growth. (Default 0.04)
  * `"minimum_radius"`: The minimum radius of a branch to be replaced. (default: 4)
  * `"fruiting_radius"`: The minimum radius for the base of the trunk for the gen feature to be active. (default: 6)

</details></li>

<li><code>"lush_vines"</code>: Generates lush vines hanging from the leaves. 
  <details><summary>properties:</summary>

  * `"block"`: The vine block used. It must have the property `"berries"`.(Default: `minecraft:cave_vines`)
  * `"tip_block"`: The block at the tips. (Default: none)
  * `"berries_chance"`: The chance for a vine to have berries. (default: 0)
  * `"quantity"`: The amount of vines that will be attempted to be placed. (Default 4)
  * `"max_length"`: The maximum length of the vine column. (Default: 8)
  * `"vertical_spread"`: The variation in angle (degrees) for the ray used to place the vines. (Default: 60)
  * `"ray_distance"`: The max distance from the ray used to place the vines. (Default: 5)
  * `"fruiting_radius"`: The minimum radius for the base of the trunk for the gen feature to be active. (Default: -1, meaning no vines generate during growth)

</details></li>

<li><code>"alt_leaves_with_heigth_limit"</code>: Replaces leaves with other ones only on trees above a y level. 
  <details><summary>properties:</summary>

  * `"alternative_leaves"`: The leave block that will replace the current one. It can be a block or a LeavesProperties, defined in the [leaves_properties](https://github.com/DynamicTreesTeam/DynamicTrees/wiki/Tree-Packs:-Leaves-Properties) folder. (Default: `minecraft:air`)
  * `"quantity"`: The amount of leaves that will be attempted to be replaced. (Default 5)
  * `"place_chance"`: The chance for a leave to be replaced. (Default 0.5)
  * `"min_height"`: The minimum y level for the gen feature to be active. (Default 0)

</details></li>

<li><code>"above_leaves_block"</code>: Places blocks above leaves. 
  <details><summary>properties:</summary>

  * `"block"`: The block that will be placed on the leaves. (Default: `minecraft:red_mushroom`)
  * `"quantity"`: The amount of blocks that will be attempted to be placed. (Default 4)
  * `"vertical_spread"`: The variation in angle (degrees) for the ray used to place the blocks. (Default: 60)
  * `"ray_distance"`: The max distance from the ray used to place the block. (Default: 5)
  * `"fruiting_radius"`: The minimum radius for the base of the trunk for the gen feature to be active. (Default: -1, meaning no blocks generate during growth)

</details></li>

<li><code>"fallen_leaves"</code>: Places blocks on the ground under leaves. 
  <details><summary>properties:</summary>

  * `"carpet"`: The block that will be placed on the ground. (Default: `minecraft:air`)

</details></li>

<li><code>"hanger_vines"</code>: Generates vines blocks hanging under the leaves, like the vines genfeature with ceilling type.
  <details><summary>properties:</summary>

  * `"block"`: The vine block used. (Default: `minecraft:vines`)
  * `"quantity"`: The amount of vines that will be attempted to be placed. (Default 4)
  * `"max_length"`: The maximum length of the vine column. (Default: 8)
  * `"vertical_spread"`: The variation in angle (degrees) for the ray used to place the vines. (Default: 60)
  * `"ray_distance"`: The max distance from the ray used to place the vines. (Default: 5)
  * `"fruiting_radius"`: The minimum radius for the base of the trunk before fruit start to grow. (Default: -1, meaning no vines generate during growth)

</details></li>

<li><code>"spores"</code>: Generates spores blocks at the top of a tree.
  <details><summary>properties:</summary>

  * `"block"`: The spore block used. (Default: `minecraft:air`)
  * `"place_chance"`: The chance for a spore to be placed. (Default: 0.01)

</details></li>

</details></li>

<li><code>"vines_on_trunk"</code>: Generates vines blocks on the trunk.
  <details><summary>properties:</summary>

  * `"block"`: The vine block used. (Default: `minecraft:vines`)
  * `"place_chance"`: The chance for a vine to be placed. (Default: 0.8)
  * `"max_height"`: The maximum height for the placed vine. (Default: 10)
  * `"place_fruit_chance"`: The chance for a fruit to be placed. The block must have the property `"age_2"` for this setting to work. (Default: 0.1)

</details></li>

<li><code>"plant_suckers"</code>: Generates plant suckers blocks next the trunk, like banana trees.
  <details><summary>properties:</summary>

  * `"sucker_block"`: The sucker block used. (Default: `minecraft:air`)
  * `"place_chance_worldgen"`: The chance for a vine to be placed during worldgen. (Default: 0.06)
  * `"place_chance"`: The chance for a vine to be placed during growth. (Default: 0.06)

</details></li>

</details></li>

<li><code>"change_grass"</code>: Replaces soil types under trees with another soil block. 
  <details><summary>properties:</summary>

  * `"block"`: The block that will replace the current one. It must first be defined in the [soil_properties](https://github.com/DynamicTreesTeam/DynamicTrees/wiki/Tree-Packs:-Soil-Properties) folder. (Default: `minecraft:air`)
  * `"max_depth"`: The maximum depth where the current soil will be replaced. (Default: 6)
  * `"replaceable_soils"`: Soils types that can be replaced. (Default: `dirt_like`)

</details></li>

<li><code>"palm_fruit"</code>: This feature generates a specified pod under the tree's leaves. The "pod" property is <b>required</b>
  <details><summary>properties:</summary>

  * `"pod"`: The pod that will be generated. It must first be defined in the [pods](https://github.com/DynamicTreesTeam/DynamicTrees/wiki/Tree-Packs:-Fruits-and-Pods) folder.
  * `"quantity"`: The amount of attempts during growth on every tree pulse. (Default: 8)
  * `"fruiting_radius"`: The minimum radius for the base of the trunk before pod start to grow. (Default: 6)
  * `"place_chance"`: The chance on every attempt that a pod block will be placed. (Default: 0.25)
  * `"expand_up_fruit_height"`: Maximum additional blocks fruits can extend upward from their base position. (Default: 0)
  * `"expand_down_fruit_height"`: TMaximum additional blocks fruits can hang downward from their base position. (Default: 0)

</details></li>

<li><code>"banana_fruit"</code>: This feature generates a specified fruit under the tree's leaves. The "fruit" property is <b>required</b>
  <details><summary>properties:</summary>

  * `"fruit"`: The fruit that will be generated. It must first be defined in the [fruits](https://github.com/DynamicTreesTeam/DynamicTrees/wiki/Tree-Packs:-Fruits-and-Pods) folder.
  * `"quantity"`: The amount of attempts during growth on every tree pulse. (Default: 8)
  * `"fruiting_radius"`: The minimum radius for the base of the trunk before fruit start to grow. (Default: 6)
  * `"place_chance"`: The chance on every attempt that a fruit block will be placed. (Default: 0.25)
  * `"expand_up_fruit_height"`: Maximum additional blocks fruits can extend upward from their base position. (Default: 0)
  * `"expand_down_fruit_height"`: TMaximum additional blocks fruits can hang downward from their base position. (Default: 0)

</details></li>

<li><code>"dragon_fruit_fruit"</code>: This feature generates a specified fruit under the tree's leaves, like the banana feature, but in this feature, fruits can also generate at the corners of the tree, down by 1 block. The "fruit" property is <b>required</b>
  <details><summary>properties:</summary>

  * `"fruit"`: The fruit that will be generated. It must first be defined in the [fruits](https://github.com/DynamicTreesTeam/DynamicTrees/wiki/Tree-Packs:-Fruits-and-Pods) folder.
  * `"quantity"`: The amount of attempts during growth on every tree pulse. (Default: 8)
  * `"fruiting_radius"`: The minimum radius for the base of the trunk before fruit start to grow. (Default: 6)
  * `"place_chance"`: The chance on every attempt that a fruit block will be placed. (Default: 0.25)
  * `"expand_up_fruit_height"`: Maximum additional blocks fruits can extend upward from their base position. (Default: 0)
  * `"expand_down_fruit_height"`: TMaximum additional blocks fruits can hang downward from their base position. (Default: 0)

</details></li>

<li><code>"random_stripped_branches"</code>: Replaces the trunk with stripped version of the log randomly. The specie's family must have a stripped log.
  <details><summary>properties:</summary>

  * `"place_chance"`: The chance on every attempt that a log block will be replaced. (Default: 0.2)

</details></li>

<li><code>"trunk_block"</code>: Randomly places a block on the trunk.
  <details><summary>properties:</summary>

  * `"block"`: The block that will be placed. It must have the property `"facing"`. (Default: `minecraft:torch`)
  * `"worldgen_max_count"`: The maximum number of block that will be placed during worldgen. (Default: 2)
  * `"max_height"`: The maximum height of a tree to place a block. (Default: 20)
  * `"min_radius"`: The minimum radius of a trunk to place a block. (Default: 7)
  * `"place_chance"`: The chance on every attempt that a block will be placed during growth. (Default: 0.06)

</details></li>

<li><code>"trunk_branches"</code>: Randomly places a branch on the trunk, for blocks that can be connected to dynamic trees branches.
  <details><summary>properties:</summary>

  * `"block"`: The block that will be placed. (Default: `minecraft:air`)
  * `"blocks_per_branch"`: The number of block that will be placed during worldgen and growth. (Default: 10)
  * `"place_chance"`: The chance on every attempt that a block will be placed during growth. (Default: 0.1)

</details></li>

<li><code>"syrup"</code>: Randomly places a branch on the trunk, for blocks that can be connected to dynamic trees branches.
  <details><summary>properties:</summary>

  * `"base_syrup_chance"`: The chance during favorable season to produce syrup, or if there are no seasons. (Default: 0.05)
  * `"out_of_season_syrup_chance"`: The chance out of the favorable season to produce syrup. (Default: 0.001)
  * `"seasonal_offset"`: The offset of the favorable season to produce syrup. (Default: 3.5) (Min: 0.0, Max: 4.0)
  * `"seasonal_range"`: The length of the favorable season to produce syrup. (Default: 1.0) (Min: 0.0, Max: 4.0)
  * `"syrup_item"`: The item that will be produced. (Default: `minecraft:air`)
  * `"tint"`: The tint of the syrup. (default: #FF00FF, ugly purple)

</details></li>

<li><code>"shroomlight"</code>: This feature generates a block under branches just like shroomlight in nether fungi trees. This is a copy of the shroomlight feature from base dynamic trees.
  <details><summary>properties:</summary>

  * `"shroomlight"`: The block that gets generated. (Default: `minecraft:shroomlight`)
  * `"max_height"`: The maximum height that a block will be placed on. (Default: 32)
  * `"place_chance"`: The chance for a block to be placed on each attempt. (Default: 0.4)
  * `"max_count"`: The maximum ammount of blocks. (Default: 4)

</details></li>






</ul>

### DynamicTreesPlus Features :
<ul>
<li><code>"mushroom_vines"</code>: This feature generates a specified vine under the tree's leaves. The specie <b>must be</b> a "mushroom" type.
  <details><summary>properties:</summary>

  * `"block"`: The vine that will be generated. It must have the property `"age"`. (Default: `minecraft:weeping_vine`)
  * `"tip_block"`: The amount of attempts during growth on every tree pulse. (Default: `minecraft:weeping_vine_plant`)
  * `"max_length"`: The maximum length of the placed vine. (Default: 8)
  * `"vine_place_chance"`: The chance on every attempt that a vine block will be placed. (Default: 0.05)

</details></li>
</ul>