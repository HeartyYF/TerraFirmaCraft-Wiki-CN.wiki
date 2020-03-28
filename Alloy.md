一个配方生成器用于处理合金配方：
```zenscript
// 将与合金相关的method导入你的脚本
import mods.terrafirmacraft.Alloy;
import mods.terrafirmacraft.AlloyRecipeBuilder;

//获取指定金属的配方生成器
AlloyRecipeBuilder builder = Alloy.addAlloy(String metal);
//从注册表中移除指定金属
Alloy.removeAlloy(String metal);

//在该合金配方中添加金属成分
AlloyRecipeBuilder.addMetal(String input, double min, double max);
//完成配方，生成并注册
AlloyRecipeBuilder.build();
```

请参阅 [金属](Metals) 部分以完整了解群峦传说的金属部分。

示例脚本：
```zenscript
Alloy.addAlloy("bronze").addMetal("copper", 0.88, 0.92).addMetal("tin", 0.08, 0.12).build();
Alloy.addAlloy("bismuth_bronze").addMetal("copper", 0.5, 0.65).addMetal("bismuth", 0.1, 0.2).addMetal("zinc", 0.2, 0.3).build();
```