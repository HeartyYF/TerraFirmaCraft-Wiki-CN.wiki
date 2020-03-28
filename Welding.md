焊接配方管理器有三个用于处理配方的method：

```zenscript
// 将与焊接相关的method导入你的脚本
import mods.terrafirmacraft.Welding;
// 添加含有给定参数的配方
Welding.addRecipe(String registryName, IIngredient input1, IIngredient input2, IItemStack output, int minTier);
// 移除所有具有给定产物的配方
Welding.removeRecipe(IItemStack output);
// 通过注册表名移除单个配方
Welding.removeRecipe(String registryName);
```

与砧类配方相同的原料规则适用于此处。原料必须是可锻造的（请参阅 [ItemRegistry](ItemRegistry) ，以注册物品的锻造性），并且不能堆叠。