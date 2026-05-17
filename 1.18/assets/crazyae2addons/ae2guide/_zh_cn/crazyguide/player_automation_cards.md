---
navigation:
  parent: crazyae2addons_index.md
  title: 玩家/自动化卡牌
  icon: crazyae2addons:player_upgrade_card
categories:
- Monitoring and Automation
item_ids:
- crazyae2addons:player_upgrade_card
- crazyae2addons:automation_upgrade_card
---

# 样板供应器升级卡

这两种升级卡可用于疯狂样板供应器，以控制谁被允许使用其中的样板进行自动合成。

它们不会更改配方本身。它们只会筛选在给定的合成请求中，样板供应器是否会被视为有效的样板来源。

---

## 卡片

### 玩家升级卡

安装后，此样板供应器中的样板只能用于由玩家发起的合成请求，例如从终端发起的合成。

### 自动化升级卡

安装后，此样板供应器中的样板只能用于自动化或由机器发起的合成请求，例如由网络中的 AE2 方块或其他自动化系统发起的合成。

---

## 如何使用

1. 在你的应用能源网络上放置一个疯狂样板供应器。
2. 打开它的升级界面。
3. 插入以下任意一种：
    * 玩家升级卡，或
    * 自动化升级卡。
4. 像平常一样将你的样板放入该供应器中。

---

## 注意事项与提示

* 过滤会同时应用于合成计算期间（样板搜索）和合成执行期间（提供方选择），因此合成任务会保持一致。