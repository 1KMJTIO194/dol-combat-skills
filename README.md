# DoL 战斗技能扩展 CombatSkills

《Degrees of Lewdity》**ModLoader 模组**：战斗技能面板 + 战斗成长 + 战利品 + 拳击俱乐部 + 酒吧斗殴。
**不修改任何游戏文件**，全部通过 ModLoader 的段落替换（TweeReplacer）与脚本注入实现。

> 当前版本：**v1.14.0** · 适配 **DoL 0.5.12.13**（0.5.11.9 的补丁锚点同样兼容）
> 语言：中文 · 许可：MIT（代码）

## ⚠️ 本仓库只包含 CombatSkills

另外两个模组已拆分到独立仓库，**请勿混装/混淆**：

| 模组 | 仓库 | 说明 |
|---|---|---|
| **CombatActionsExt** | https://github.com/1KMJTIO194/dol-combat-actions-ext | 战斗互动动作扩展（NSFW / 18+） |
| **LocationsExt** | https://github.com/1KMJTIO194/dol-locations-ext | 旅店 / 公寓可购买房间 / 森林快速旅行 |

## 功能

| 内容 | 说明 |
|---|---|
| 战斗技能面板 | 特征面板武器技能下方新增「战斗技能」：攻击 / 防御 / 敏捷，16 档 F- ~ S |
| 战斗成长 | 攻击敌人 → 攻击 +1；被击中 → 防御 +1、敏捷 +1；敏捷判定成功 → 敏捷 +10 |
| 数值效果 | 攻击力每点 +1% 伤害；防御力每点 -1% 受伤（上限 -90%）；敏捷计入舞蹈/运动/游泳/足部判定 |
| 战利品 | 击败人类：掉钱/物品/扒衣服（40% 概率进衣柜）；非人类：掉身上的物品；战斗结束显示战利品面板 |
| 拳击俱乐部 | 康努达塔斯街：陪练挣钱 / 拳击训练 / 更衣室 / 淋浴间 |
| 酒吧斗殴 | 丰收街 Pub：赢拿彩头，输被丢出酒吧 |
| 反剪双臂 | 战斗中把对方手臂反剪到背后，锁住对方双手 |
| NPC 遭遇主动开战 | 室外非战斗 NPC 遭遇时可选「主动开战（先手一击）」 |

## 安装

1. ModLoader → 添加 zip → 选 `CombatSkills_v1.14.0.zip`
2. 刷新页面
3. 前置：ModLoader + TweeReplacer

## 构建

```powershell
powershell -ExecutionPolicy Bypass -File .\build.ps1
# 指定游戏目录：
powershell -ExecutionPolicy Bypass -File .\build.ps1 -GameDirOverride '<游戏目录>' -OutDir '<输出目录>'
```

## 目录

```
CombatSkills/
  boot.json
  twee/CombatSkills.tw
  dist/CombatSkillsPatch.js
  dist/CombatSkillsClothes.js
  dist/js/installCombatSkillsPatch.js
  CombatSkills.css
build.ps1          构建脚本
tools/             测试与维护脚本
docs/              发布/维护说明
```

## 声明

- 非官方模组，《Degrees of Lewdity》版权归 **Vrelnir** 所有，请支持正版
- 本 mod 只含自写代码与文本，不含任何游戏资源；免费发布、禁止商用