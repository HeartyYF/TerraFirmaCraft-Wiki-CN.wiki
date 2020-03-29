# 鸽了
目前，群峦传说的矿石生成由一基于 JSON 配置的系统完成。无论是拓展作者还是整合包作者，他们都可以提供他们的矿石生成文件来自定义。它主要用于群峦传说或其拓展添加的矿石，但也（在一定意义上）可被其他模组使用。（在 1.15+ 版本中将被修改，会朝 Realistic Ore Veins 模组发展，与其更像、更可自定义）

#### 文件

TFC将递归地在 `config/tfc/` 目录中查找所有文件以生成矿石。如果未发现任何文件，则使用默认值。如果注意到矿石生成的问题，请**检查日志**，因为在绝大多数情况下，如果配置中存在问题，矿脉将输出各种错误。

文件必须都是有效的 `.json` 文件。 如果遇到 JSON 解析错误，请使用 [JsonLint](https://jsonlint.com/) 之类的工具检查有效性。

每个文件可以包含任意数量的矿脉。结构必须如下：
```json
{
    "vein_name": { "... 某一矿脉对象 ..." },
    "another_vein_name": { "... 另一矿脉对象 ..." },
    "..."
}
```

#### 矿脉名称

矿脉应基于绝对文件路径命名，与矿脉名称（在每个 JSON 条目中）相连。这些矿脉名称必须唯一。例如，用于 `/findveins` 命令中。

#### 矿脉参数

每一矿脉对象有一系列必须被提供的参数：
 - `minimum_height`：允许生成矿石的最小 Y 值。在其之下的矿脉边缘将被切除。
 - `maximum_height`：允许生成矿石的最大 Y 值。在其之上的矿脉边缘将被切除。严格不小于 `minimum_height`
 - `rarity`：矿脉的近似稀有度。必须是正整数。平均而言，会有 1 / `rarity` 个区块生成矿脉。
 - `density`：矿脉的密度。作为修正值作用于每个生成位置 - 不是百分比。必须是非负整数。平均而言，较高的密度意味着每条矿脉包含更多的矿石。
 - `width`：矿脉的近似宽度，以方块为单位。This is the width of the vein, approximately, in blocks.
 - `height`：矿脉的近似高度，以方块为单位。
 - `shape`：矿脉的形状。必须是字符串。目前（直到至少 1.15+ 之后才会变化），有效的形状是 `sphere`（球状）和 `cluster`（簇状）。簇状是在中心生成位置周围的球状的集合。 
 - `base_rocks`：矿脉生成的底岩列表，矿脉只能生成在这些岩石中。可以是岩石名称（例如，`granite` 花岗岩），或[岩石种类](#岩石种类)（例如，`metamorphic` 变质岩）。岩石种类表示矿脉可以在所有该种类的岩石中生成。

In addition to the above, the vein must specify either and ore, or a block to spawn. An ore is used for TFC / TFC Addon ores, and will automatically use the ore of the stone that it spawns in. A block will spawn the same block regardless of stone type. That is, one of the following is required:

 - To specify an ore, a `ore` field must be given. This must be a string, where the value is the name of the ore, as it is registered with TFC. Take a look at the default TFC ore generation for ore names, although when in doubt, the ore is always `lower_snake_case`, and prefixed with the mod that added it (e.g. `tfc:native_copper`).

 - To specify an external block requires a `block` field and an optional `meta` (metadata) field. The `block` must be a string, specifying an exact block name (e.g. `minecraft:iron_ore`). If necessary, the `meta` field may be an integer in the closed interval `[0, 15]`, which will be used to get the correct block state based on the block and metadata. (If not provided, it defaults to `0`).

Additionaly, to specify the loose rock (indicator item, found with sticks and rocks above ground), a `loose` field must be given. This must be a string, where the value is the name of the ore, as it is registered with TFC, or, the item/block registry name (e.g. `minecraft:egg`). If you need to specify a metadata, add an integer field called `looseMeta` (yes, `M` is upper case) with the value you want (e.g `"looseMeta": 30`)

#### 岩石种类

有效的岩石种类有 `tfc:sedimentary`（沉积岩） `tfc:metamorphic`（变质岩） `tfc:igneous_intrusive`（侵入型岩浆岩） `tfc:igneous_extrusive`（喷出型岩浆岩）这四个群峦传说提供的种类，以及其他模组添加的种类（尽管这不太可能，也不鼓励这样）。必须以添加了它们的模组的 mod ID 为前缀。例见[默认矿石生成文件](https://github.com/TerraFirmaCraft/TerraFirmaCraft/blob/1.12.x/src/main/resources/assets/tfc/config/ore_spawn_data.json)。

#### 岩石

岩石是所有群峦传说添加的岩石种类。必须以添加了它们的模组的 mod ID 为前缀。它们一定是 `小写_蛇型_命名法` （lower snake case）。例见[默认矿石生成文件](https://github.com/TerraFirmaCraft/TerraFirmaCraft/blob/1.12.x/src/main/resources/assets/tfc/config/ore_spawn_data.json)。
