---
navigation:
  parent: epp_intro/epp_intro-index.md
  title: ME装罐机
  icon: expatternprovider:caner
categories:
- extended devices
item_ids:
- expatternprovider:caner
---

# ME装罐器

<BlockImage id="expatternprovider:caner" scale="8"></BlockImage>

ME装罐器是一台用于“装罐”各种内容的机器，包括流体、通用机械气体、植物魔法魔力，甚至还能装罐能量！

第一个槽位用于放入要填充的内容物，第二个槽位用于放入要被填充的容器。

它运行时需要能量，并且每次操作消耗 80 AE。

![GUI](../pic/caner_gui.png)

默认情况下它只能填充流体，你需要安装相应的附属模组才能让它填充其他东西。

### 支持的附属：
- 应用通量
- 应用能源：通用机械附属
- 应用能源：植物魔法附属

## 使用 ME装罐器进行自动合成

只有顶部和底部两个面可以接收能量并连接到网络。

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../structure/caner_example.snbt"></ImportStructure>
</GameScene>

ME装罐器的一个简单配置。当 ME装罐器从 <ItemLink id="ae2:pattern_provider" /> 接受原料后，会自动弹出填充好的物品。

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../structure/caner_auto.snbt"></ImportStructure>
</GameScene>

样板中只能包含要填充的内容物和要被填充的容器。以下是一些示例：

装满水桶：

![P1](../pic/fill_water.png)

强化能量板（需要安装 Applied Flux）：

![P1](../pic/fill_energy.png)

脱罐

ME装罐器也可以在排空模式下从容器中排出物品。你需要在样板中切换输入和输出。