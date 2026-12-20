# Villager News 简体中文翻译包

[![License](https://img.shields.io/badge/license-CC%20BY--NC--SA%204.0-lightgrey)](LICENSE)

为 Minecraft 基岩版官方扩展 **Villager News Add-On**（Oreville Studios × Element Animation）制作的中文字幕资源包，简体中文与繁體中文双语。

村民不再只会 "Hmmmm"——现在他们会用中文跟你播报新闻、吐槽你的操作、接受采访。本包覆盖 **Villager News 1.1 Add-On**（v1.0.11）的**全部 14753 条文本**：

- 10757 条语音字幕（村民、幼年村民、圣诞老人、精灵等全部台词与合唱歌词）
- 3695 条手册图鉴词条
- 106 条更新与提示文本
- 62 个物品名 + 24 个实体名 + 20 个方块名
- 其余界面、袋子、动作与杂项文本

翻译对准 **Villager News 1.1 Add-On / v1.0.11** 的键格式。v1.1 官方几乎重排了全部翻译键，旧版 v1.0.2 仅剩 24 个键有效，升级前请务必替换本版。

## 安装

**前置条件**

- Minecraft 基岩版（Windows 10/11、手机、主机均可）
- 已在 Marketplace 购买并安装 **Villager News Add-On**
- 游戏语言设置为**简体中文**或**繁體中文**（两种语言各自生效）

**步骤**

1. 下载本仓库 [Releases](../../releases) 中的 `.mcpack` 文件，双击导入（或在游戏内「设置 → 全局资源」中导入）
2. 新建或编辑存档 →「设置 → 资源包」
3. 将 **Villager News 简体中文** 拖到 **Villager News Add-On** **上方**（高亮位置更高优先）
4. 进入世界即可。村民手册（首次进世界自动发放）中的文字同样为中文

> 提示：字幕显示在快捷栏上方，初次游玩建议在手册设置中开启「语音字幕」。

## 从源码构建

```bash
zip -q VillagerNews_SimplifiedChinese_v$(grep -o '"version": \[[^]]*\]' manifest.json | head -n1 | grep -o '[0-9.]*' | tr -d ' ').mcpack manifest.json pack_icon.png texts/zh_CN.lang texts/zh_TW.lang
```

## 翻译说明

- 双关语、谐音梗、流行文化引用均按中文语境重译，部分台词经原声核对
- 术语口径：citizen→同胞、市民；fellow Villager→村民朋友；nitwit→傻子村民；potato→马铃薯；Creaking→嘎枝；Saxophone→简中「萨克斯」、繁中「薩克斯風」
- 繁中 `zh_TW.lang` 按基岩版官方译名对齐（翡翠、地獄、終界、終界使者、地獄幽靈、鐵魔像、組合包、生成蛋、嘎枝等）
- 分页排版遵循中文阅读习惯：转折揭示用破折号接缝，修饰语扩展重复中心词，词组内部不跨屏截断
- 合唱歌词卡拉 OK 占位符 `%1$s`–`%8$s` 与按键提示标记 `:_input_key.*:` 原样保留

## 声明

- 本包仅包含翻译文本（`zh_CN.lang` 与 `zh_TW.lang`），**不含** Villager News 的任何原始资源、音频或代码
- Villager News Add-On 的版权归 Oreville Studios 与 Element Animation 所有；Minecraft 归 Mojang/Microsoft 所有
- 本翻译为粉丝作品，与官方无关

## 致谢

- 原作：Oreville Studios × Element Animation
- 翻译：[@xiaoyueyoqwq](https://github.com/xiaoyueyoqwq)
