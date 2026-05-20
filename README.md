# Project2-UE-ChallengeGame

Unreal Engine 5.7 挑战闯关游戏。

## 环境要求

- Unreal Engine 5.7+
- Visual Studio 2022 / Rider（如需添加 C++ 代码）
- Git LFS

## 快速开始

```bash
git lfs clone https://github.com/Yufang-cloud/Project2-UE-ChallengeGame.git
```

右键 `ChallengeGame.uproject` → **Generate Visual Studio project files**（可选），然后双击打开。

## 关卡

- **Level_Scene_01** — 主游戏关卡（默认加载）

## 项目内容

| 目录 | 说明 |
|------|------|
| `Content/ChallengeGame/` | 场景关卡、材质、网格体、贴图等环境美术资源 |
| `Content/Code/` | 游戏逻辑蓝图 — 角色控制、机关机制（检测点、弹射板等） |
| `Content/RPG_Character/` | RPG 角色模型（Adventurer）+ 动画 |
| `Content/FestivalFX/` | 特效资源包（粒子、烟火、灯光等） |
| `Config/` | 引擎、输入、编辑器配置 |

## 技术特性

- **纯蓝图项目**（暂无 C++ 代码）
- **增强输入系统** — Enhanced Input（IA_Move / IA_Look / IA_Jump）
- **Lumen** 全局光照与反射
- **虚拟阴影贴图（VSM）**
- **光线追踪** 已启用
- **DX12 / SM6** 渲染管线
