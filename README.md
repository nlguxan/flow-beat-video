# flow-beat-video

一个面向 AI Agent（Antigravity 插件格式）的**同机位多态分区卡点 AI 视频制作工作流 Skill**。

将生成式视觉模型（Google Flow 的 Nano Banana 3、Veo 3.1 Lite、Omni 1.2 Flash）与确定性本地音视频工程（SAM 2.1、OpenCV、librosa、FFmpeg，以及可选的 RIFE / Real-ESRGAN）结合，用于制作受控机位下的多状态切换与音乐精确卡点视频。

## 适用边界

适合包含“同机位多状态切换 + 局部真实动态 + 按音乐节拍分区触发”的视觉题材：

- **发光增强**：城市夜景逐块点亮、机甲能源激活、汽车/硬件产品灯光广告
- **材质与颜色转换**：绘画/手办分步上色、产品换色、昼夜色温切换
- **结构与物体替换**：同机位四季流转、室内空间装修改造、跨次元画风变身
- **动态与音频驱动**：古画局部复活、音频响应音乐可视化

**不适用**：强剧情叙事、多人物连续对话、口型表演、大幅度复杂运镜或主体频繁换位的视频短剧。

## 双模式支持

在进入云端素材生成前，Skill 会按需询问用户选择以下模式之一（若已在提示词中指定则直接沿用）：

- **性价比优先模式**：控制云端积分消耗，统一以高性价比方案稳交付，也支持纯本地素材路径说明。
- **质量优先模式**：多抽择优、按镜头特征双模型分工（Veo 3.1 Lite 负责稳机位卡点，Omni 1.2 Flash 负责复杂流体与长镜头），配合云端 1080p 超分与更严格的分层质检。

## 目录结构

```text
flow-beat-video/
├── plugin.json
├── README.md
└── skills/
    └── flow-beat-video/
        ├── SKILL.md
        └── references/
            └── technical-pipeline.md
```

## 安装与使用

1. 将本仓库复制到 Antigravity 全局插件目录（`~/.gemini/config/plugins/flow-beat-video/`）。
2. 插件在 `plugin.json` 中默认设置 `"disabled": true`，安装后不会自动影响日常对话。
3. 需要使用时，在 Antigravity 的插件管理界面启用 `flow-beat-video` 即可。

## 环境要求说明

- 云端视频生成需自行在浏览器登录 Google Flow 或配置可用 API 凭据。
- 本地工程环节依赖 Python、OpenCV、librosa、FFmpeg 以及可选的 SAM 2.1、RIFE、Real-ESRGAN（有 GPU 加速时速度明显更快，纯 CPU 也可按需降级运行）。
