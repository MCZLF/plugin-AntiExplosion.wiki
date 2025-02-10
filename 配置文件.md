根据 [mloluyu](https://mcpps.cn/author/3091) 的建议, 我们添加了关于配置文件的 wiki 页.

你可以在[这里](https://github.com/MCZLF/plugin-AntiExplosion/blob/master/src/resources/config.yml) 找到一个简单的示例, 让我在本文中来一步步解释它.

在 `yaml` 文件中, `#` 后面的文本代表注释, 本文将配合注释解释该文件

```yaml
# 这个小段为全局字段, 你可以设置除去你标记范围外的缺省字段
﻿global:
  # 比如在这儿, 你可以设置 是否造成伤害, 当然在后续你可以为每个小范围应用单独的规则, 当然, 你可以用 Enable 来关闭整个世界的防爆, 只在小区域里启用它
  Hurt: true
# 在下面你可以创建若干的区域, 并为这些区域配置单独的规则
regions: 
  # 看! 在这里将 Enable 设置为 false, 你就可以为该区域关闭防爆了
  - Enable: false
    # 你可以选择爆炸是否会伤害到生物, 这里设为了 true, 那么大家会感受到爆炸带来的灼热感! boom!!!
    Hurt: true
    # 这里用于给这块区域配置一个简单好记的名字, 避免你弄混. 在 MCZLF 中, 我们令此字段与申请的工业区同名, 这样就能够很方便的管理
    Name: "Region 1"
    # Minecraft 有三个维度, 在这里设置它, 你可以使用 World 代表主世界, End 代表末地, Nether 代表下界, 如果你忽略这个字段, 插件就认为你想表达的是 World.
    World: "World"
    # 接下来就是愉悦的区域选择环节啦
    Select:
    # 这里应该能够很轻松看出来是一个对角坐标, 对的, 就是这样.
    - X: -88
      Y: 0
      Z: 187
      ToX: -105
      ToY: 255
      ToZ: 63
  # 你可以继续创建下一个区域, 直到满足你的需求
  - Enable: false
    Name: "Region 2"
    World: "World"
    Select:
    - X: -164
      Y: 0
      Z: 219
      ToX: -146
      ToY: 255
      ToZ: 202
```

这就是当前阶段能够配置的全部啦, 希望能够帮助到你~
