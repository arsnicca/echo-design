# Echo

**第一人称 3D 探索潜行 · Unity · 48 小时开发**

**我的职责**　系统策划 / 关卡策划。我负责玩法设计与全部关卡设计，包括声源规则、主题空间、探索动线和电梯衔接。

[团队项目仓库 SOUND & SHELL](https://github.com/Reyar-Comb/Sound2) · [返回作品集](https://github.com/arsnicca)

## 设计案例

黑暗中，声波会短暂显出墙体、通道和物件。我把声音设计成三样东西：**看清路线的信息、暴露位置的风险、引开敌人的工具**。固定声源让玩家观察附近空间，一次性投掷物让玩家自己决定在哪里造声。比如在出口被堵时，可以把物件扔向侧房，让敌人调查撞击点，再趁机穿过主廊。

我让玩家从无怪物的白房间起步，随后用学校的岔路检验记路能力，在图书馆依赖敌人的移动声辨位，到医院时需要在危险区域和移动障碍之间持续推进。图书馆试玩后，我缩小了书架间距并增加敌人，让玩家更容易辨认通道，同时增加了判断通行时机的难度。

| 设计资料 | 可查看的内容 |
| --- | --- |
| [声呐探索与听觉潜行](design/systems.md) | 三种声音用途、玩法循环、敌人状态、参数及验收用例 |
| [关卡设计与试玩迭代](design/levels.md) | 八段主线各自的玩法目标、学校动线和图书馆迭代 |
| [主线地图](design/maps.md) | 当前主线全部 8 张，从起始白房间到 Boss |

![Echo 八张主线地图总览](media/maps/mainline-overview.png)

[查看 8 张主线地图原图](design/maps.md)

## 文档参考

系统页沿着发声规则、敌人响应和玩家选择展开。关卡页用主线图定位各节点，再说明学校的路线决策与图书馆的试玩调整。 [MDA](https://www.cs.northwestern.edu/~hunicke/MDA.pdf) · [The Level Design Book · Critical path](https://book.leveldesignbook.com/process/layout/criticalpath)
