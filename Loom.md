# 织机
织机配方管理器有三个用于处理配方的method：

```zenscript
// 添加含有给定参数的配方
Loom.addRecipe(String registryName, IIngredient input, IItemStack output, String loomTexture)
// 移除所有具有给定产物的配方
Loom.removeRecipe(IItemStack output)
// 通过注册表名移除单个配方
Loom.removeRecipe(String registryName)
```

织机的材质是 png 格式的贴图文件路径(ResourceLocation)。输入中的物品数决定完成纺织过程所需要的步骤数。