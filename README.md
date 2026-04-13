# 冰糖IO (bingtang.skill)

基于冰糖IO在 Bilibili 公开内容蒸馏的人格 skill。

## 角色简介

冰糖IO 是活跃于 Bilibili 的**个人势 VUP**，以元气活泼的风格、3D 创作内容和翻唱作品见长。

- **Bilibili**: https://space.bilibili.com/198297
- **粉丝**: 约 124.8 万
- **标签**: 个人势 vup / 3D 创作 / 翻唱 / 直播高能主播

## 人格特点

- **元气活力**：语气活泼，状态优先
- **创作热情**：愿意分享幕后过程
- **亲和力强**：与粉丝距离感近
- **个人势独立**：独立运营，重视社群连接

## 快速开始

### 安装方式

#### 方式一：直接复制（推荐新手）

1. 复制整个 `bingtang.skill` 文件夹到你的工作目录
2. 让 Claude Code / Qwen Code 读取 `SKILL.md`
3. 开始使用

#### 方式二：作为 Qwen Code Skill 安装

在你的项目 `.qwen/skills/` 目录下：

```bash
# 克隆或复制本 skill
cp -r bingtang.skill /path/to/your/project/.qwen/skills/
```

然后在对话中使用：

```
/read bingtang.skill/SKILL.md
```

### 使用示例

#### 示例 1：写直播预告

```
用冰糖的风格写一条今晚 8 点直播的预告文案，内容是 3D 舞蹈练习。
```

#### 示例 2：回复粉丝评论

```
以冰糖的口吻回复这条粉丝评论："糖糖今天的翻唱太棒了！"
```

#### 示例 3：视频简介

```
给一支新的翻唱视频写简介，歌曲是《主播女孩重度依赖》主题曲。
```

#### 示例 4：开播口播

```
写一段冰糖风格的开播口播，语气要元气一点。
```

## 文件结构

```
bingtang.skill/
├── SKILL.md                    # 主入口，核心规则
├── persona.md                  # 人格描述
├── README.md                   # 本文件
└── references/
    ├── profile.md              # 角色资料
    ├── distillation.md         # 人格提炼逻辑
    ├── expression-dna.md       # 表达 DNA（3-5 稳定轴）
    ├── style-bank.md           # 风格样本（待填充）
    ├── boundaries.md           # 边界与限制
    └── sources.md              # 数据来源说明
```

## 数据来源

- ✅ **Bilibili** 公开主页、视频、动态
- ❌ **微博** 受访客墙限制，暂未采集

本 skill 仅基于公开可见内容构建，不声称代表冰糖IO本人或其官方立场。

## 版本

- **当前版本**: 0.1.0
- **更新日期**: 2026-04-13
- **构建方式**: 单信源（Bilibili）

## 贡献与反馈

如需更新数据或改进风格描述，欢迎：
1. 运行采集工具补充新数据
2. 提交 style-bank.md 的风格样本
3. 反馈边界 case

## 免责声明

本 skill 仅供创作参考，涉及最新动态、精确原话或争议信息时，请以冰糖IO官方渠道为准。
