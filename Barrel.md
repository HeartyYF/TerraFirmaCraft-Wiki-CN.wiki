# 桶类
桶类配方管理器有三个用于处理配方的method：
```java
// 将与桶类相关的method导入你的脚本
import mods.terrafirmacraft.Barrel;
// 添加含有给定参数的配方
Barrel.addRecipe(String registryName, @Optional IIngredient itemInput, ILiquidStack fluidInput, @Optional IItemStack itemOutput, @Optional ILiquidStack fluidOutput, int hours)
// 移除所有具有给定产物的配方
Barrel.removeRecipe(@Optional IItemStack outputItem, @Optional ILiquidStack outputLiquid)
// 通过注册表名移除单个配方
Barrel.removeRecipe(String registryName)
```

无论添加还是移除配方，至少要提供一个产物名称（流体或物品）。