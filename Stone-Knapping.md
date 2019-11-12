# 石子塑形
石子塑形配方管理器工作起来和其他那些塑形有一点点区别。它三个用于处理配方的method：

```zenscript
StoneKnapping.addRecipe(String registryName, IItemStack[] output, String[] rockCategories, String... pattern)
StoneKnapping.removeRecipe(IItemStack output)
StoneKnapping.removeRecipe(String registryName)
```

群峦传说中有四种岩石种类，根据你正在塑形的石子所属于的不同岩石种类，每一个都会有不同的产物。默认地，这一区别仅体现在石质工具的不同岩石类别上，这体现为石质工具的不同耐久度。你可以使用这个管理器为不同的岩石类别添加不同的产物。

岩石类别有：
* sedimentary 沉积岩
* metamorphic 变质岩
* igneous_intrusive 侵入型火成岩
* igneous_extrusive 喷出型火成岩

示例脚本：

```zenscript
// 让所有种类的石子都产出一个石锄头。
StoneKnapping.addRecipe("testrecipe", [<minecraft:stone_hoe>], ["all"], "     ", "XXXX ");
// 只让沉积岩产出石锄头。
StoneKnapping.addRecipe("testrecipe2", [<minecraft:stone_hoe>], ["sedimentary"], "     ", "XXXX ");
// 让沉积岩产出石锄头，而让变质岩产出石镐头。
StoneKnapping.addRecipe("testrecipe3", [<minecraft:stone_hoe>, <minecraft:stone_pickaxe>], ["sedimentary", "metamorphic"], "     ", "XXXX ");
// 只让侵入型火成岩和变质岩产出石锄头。
StoneKnapping.addRecipe("testrecipe4", [<minecraft:stone_hoe>, <minecraft:stone_hoe>], ["igneous_intrusive", "metamorphic"], "     ", "XXXX ");
```