修改焊接配方时，有以下三种方法：

```zenscript
// 将焊接配方管理器导入你的脚本
import mods.terrafirmacraft.Welding;
// 添加含有给定参数的焊接配方
Welding.addRecipe(String registryName, IIngredient input1, IIngredient input2, IItemStack output, int minTier);
// 移除所有获得指定产物的焊接配方
Welding.removeRecipe(IItemStack output);
// 通过注册表名移除单个焊接配方
Welding.removeRecipe(String registryName);
```

与锻造（砧类）配方相同的原料规则适用于此处。原料必须是可锻造的（请参阅 [ItemRegistry](ItemRegistry) ，以注册物品的锻造性），并且不能堆叠。