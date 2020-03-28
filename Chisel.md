```zenscript
// 将与凿类相关的method导入你的脚本
import mods.terrafirmacraft.Chisel;
// 添加含有给定参数的配方
Chisel.addRecipe(String registryName, IItemStack input, IItemStack output);
// 移除所有具有给定产物的配方
Chisel.removeRecipe(IItemStack output);
// 通过注册表名移除单个配方
Chisel.removeRecipe(String registryName);
```

注意：原料与产物必须是方块。