---
navigation:
  parent: crazyae2addons_index.md
  title: 无线通知终端
  icon: crazyae2addons:wireless_notification_terminal
categories:
- Monitoring and Automation
item_ids:
- crazyae2addons:wireless_notification_terminal
---

# 无线通知终端

无线通知终端是一种无线终端，可监控你的 ME 存储，并在选定的物品、流体或其他资源跨过已配置的库存阈值时显示通知。

它用于简单的“库存高于或低于 X”警报。

## [视频教程](https://youtu.be/l7OcgG5FD_s&list=PLB8Rr5Xojkr5T1qoPr_4JdETiBkF4qF6r)

---

## 需求

* 终端必须连接到 AE 网络（与其他无线终端相同）。

---

## 快速开始

1. 打开终端 GUI。
2. 在第一行中，将你想要监控的物品或流体放入过滤槽。
3. 在其旁边的字段中输入一个阈值。
4. 对更多行重复此操作（最多 32 行）。

当存储量发生变化并跨过阈值时，你会收到一条弹窗提示：

* 高于门槛（数量变得大于或等于门槛）
* 低于门槛（数量变得小于门槛）

检查和更新每秒进行一次。

## 注释

* 只有当状态发生翻转时才会触发通知（低于变为高于，或高于变为低于）。
* 更改过滤物品或编辑阈值时，会重置该行的已存储状态（因此在再次越过阈值前不会立即通知）。
* 即使 GUI 已关闭，它也会正常工作，只要终端物品在你的物品栏中即可（服务器端每秒检查一次）。
* 同样也适用于无线通用终端（WUT）。