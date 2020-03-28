添加热转化配方的中心，包括：
 - 在某温度下食物变成熟的变种
 - 食物“燃烧”并在温度过高时消失
 - 在坑窑中烧制陶具
 - 其他任何与热有关的转化。将由支持热转化的其他设备使用。

```zenscript
// 将与加热相关的method导入你的脚本
import mods.terrafirmacraft.Heating;
// 添加含有给定参数的配方
Heating.addRecipe(String registryName, IItemStack input, IItemStack output, float transformTemp, float maxTemp)
// 移除所有具有给定产物的配方
Heating.removeRecipe(IItemStack output)
// 通过注册表名移除单个配方
Heating.removeRecipe(String registryName)
```
重要注意事项：
- “转换温度” `transformTemp` 是配方完全将原料转换为产物时的温度。
- “最高温度” `maxTemp` 是原料被破坏的温度。

请参阅 [加热温度](Heating-Temperatures) 以完整了解群峦传说的加热部分。