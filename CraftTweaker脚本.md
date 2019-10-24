为了修改配方，物品的大小/热度/锻造功能，群峦传说向CraftTweaker脚本添加了hook。要这么做，你首先需要import `mods.terrafirmacraft.[配方类型]` 这么一个配方管理器。现在群峦传说的配方管理器如下：

* `Alloy` - 添加/移除合金配方。
* `Anvil` - 添加砧类配方，需要温度和规则。
* `Welding` - 添加将两个零件焊接在一起的配方。
* `Barrel` - 添加多种类型的转换，即桶中的流体和物品。
* `Loom` - 添加织机配方。由于需要附加的材质或资源进行渲染，所以更复杂一些。
* `PitKiln` - 添加坑窑转换配方。也用于木炭炉和篝火在 `炽白` 热度时的转换。
* `Quern` - 添加手推磨研磨配方。
* `ClayKnapping` - 添加粘土塑形配方。
* `FireClayKnapping` - 添加耐火粘土塑形配方。
* `LeatherKnapping` - 添加皮革塑形配方。
* `StoneKnapping` - 添加石子塑形配方。与岩石类别（火成岩，变质岩等）一致。

用于热度，锻造和大小功能的三合一物品注册表：
* `ItemRegistry`