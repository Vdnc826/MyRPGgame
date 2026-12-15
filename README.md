# MyRPGgame — 3D 动作 RPG 学习项目

一个基于 **团结引擎（Tuanjie 1.8.3 / Unity 2022.3.62t5）** 制作的 3D 动作 RPG 演示项目，包含主角移动与攻击、敌人 AI 追踪与受击、生命值系统、场景导航、粒子特效与背景音乐等核心玩法。

## 操作说明

| 输入 | 行为 |
| --- | --- |
| 鼠标左键 | 点击地面移动 / 点击敌人进行攻击（射线检测） |
| 鼠标右键 | 释放技能（射线检测目标） |
| 空格键 | 触发粒子特效 |
| Esc | 退出游戏 |

## 核心脚本

| 脚本 | 作用 |
| --- | --- |
| `Assets/Scripts/HeroController.cs` | 主角控制：射线点击移动、攻击、与敌人/血量交互 |
| `Assets/Scripts/EnemyController.cs` | 敌人 AI：巡逻、追击、攻击与受击逻辑 |
| `Assets/Scripts/HPScript.cs` | 生命值与血量事件（受伤、死亡） |
| `Assets/Scripts/HeroAnimator.cs` / `EnemyAnimator.cs` | 角色 / 敌人动画状态机参数控制 |
| `Assets/Scripts/AttackTriggerBox.cs` | 攻击判定盒触发伤害 |
| `Assets/Scripts/HeroCamera.cs` | 第三人称相机跟随与 Esc 退出 |
| `Assets/Scripts/GameMusic.cs` | 背景音乐播放 |
| `Assets/Scripts/paricleController.cs` | 粒子特效开关控制 |

## 项目结构

```
Assets/
  Animators/     角色与敌人的动画控制器、动画片段
  MainAsset/     模型、材质、地形、天空盒、音频等美术资源
  ParticleFX01/  粒子特效资源包
  Perfabs/       预制体
  Scenes/        RPG游戏项目.unity（主场景）
  Scripts/       C# 游戏逻辑脚本
Packages/        包依赖（manifest.json / packages-lock.json）
ProjectSettings/ 引擎项目设置（含 NavMesh、标签、输入等）
```

## 如何运行

1. 安装 **团结引擎 1.8.3**（或兼容的 Unity 2022.3 系列版本）。
2. 用引擎 Hub「打开项目」，选择本仓库根目录（含 `Assets`、`Packages`、`ProjectSettings` 的文件夹）。
3. 首次打开会自动重新导入资源并生成 `Library/` 缓存，等待导入完成。
4. 打开 `Assets/Scenes/RPG游戏项目.unity`，点击 Play 运行。

> 说明：`Library/`、`Temp/`、`Logs/`、`UserSettings/` 等由引擎自动生成的目录已通过 `.gitignore` 忽略，不纳入版本管理。

## 第三方资源声明

项目中使用到的美术与音效资源（如粒子特效包 ParticleFX01、天空盒 Skybox Cubemap Extended、动画资源等）版权归各自原作者所有，仅用于学习与课程实践，请勿用于商业用途。
