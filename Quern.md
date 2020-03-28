```zenscript
// 将与手推磨相关的method导入你的脚本
import mods.terrafirmacraft.Quern;
// 添加含有给定参数的配方
Quern.addRecipe(String registryName, IIngredient input, IItemStack output)
// 移除所有具有给定产物的配方
Quern.removeRecipe(IItemStack output)
// 通过注册表名移除单个配方
Quern.removeRecipe(String registryName)
```

配方基本形同原料 -> 产物，类似于熔炉配方，只不过不需要时间。