[English](Home) | **中文**

# Skill Atlas Wiki

Skill Atlas 是一个可编辑的技能树模组，支持分类、点数池、多级技能、前置条件、互斥组和持续奖励。

本 Wiki 介绍 **内置的 KubeJS 集成**。从当前版本起，原来的独立附属 *Skill Atlas KubeJS* 已经合并进 Skill Atlas 本体。安装 KubeJS 后集成会自动启用。

## KubeJS 集成

| 页面 | 内容 |
| --- | --- |
| [入门](KubeJS-Getting-Started-zh) | 环境要求、支持版本、安装方法，以及从独立附属迁移 |
| [事件](KubeJS-Events-zh) | `SkillAtlasEvents` 服务端事件、取消、来源与行为计点 |
| [服务端 API](KubeJS-Server-API-zh) | `SkillAtlas` 全局查询与玩家助手 |
| [图谱构建器](KubeJS-Atlas-Builder-zh) | 用脚本创建、修改技能、分类和点数池 |
| [自定义类型与费用](KubeJS-Custom-Types-zh) | 自定义条件、奖励、行为获取类型与动态学习费用 |
| [客户端 API](KubeJS-Client-API-zh) | 扩展提示、打开图谱、定位技能 |
| [重载与编辑器](KubeJS-Reload-and-Editor-zh) | 脚本覆盖与 `atlas.json`、重载、游戏内编辑器的关系 |
| [示例](KubeJS-Examples-zh) | 完整示例脚本 |

## 支持版本

| Minecraft | 加载器 | KubeJS |
| --- | --- | --- |
| 1.20.1 | Forge 47.4+ | 2001.6.x（另需 Rhino 与 Architectury） |
| 1.21.1 | NeoForge 21.1+ | 2101.7.x |
| 26.1.2 | NeoForge 26.1.2+ | 26.1.2-8.0.x |

KubeJS 是**可选**依赖。不装 KubeJS 时 Skill Atlas 正常运行，也不会加载任何集成代码。
