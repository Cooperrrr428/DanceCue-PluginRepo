# DanceCue 舞序 · Dalamud 自定义插件仓库

FF14 单人本地编舞插件 **DanceCue 舞序 v0.1.3**（Dalamud API 15）。

## 添加到 Dalamud

在 Dalamud 插件安装器的「自定义插件仓库」中填入：

```text
https://cooperrrr428.github.io/DanceCue-PluginRepo/pluginmaster.json
```

添加后刷新插件列表，启用 **DanceCue 舞序 v0.1.3.0**。进入游戏后输入 `/dancecue` 或使用自动弹出的窗口。

## 本仓库内容

- `pluginmaster.json`：Dalamud 自定义仓库索引
- `DanceCue-0.1.3.0.zip`：插件发行包
  - 插件本体
  - 内置 **6 秒冒烟测试**（通用舞 → 挥手 → 通用舞）
  - 使用说明
- 没有内置完整编舞或演示曲目；请使用自己的 `.dance.json` / FF14 宏 `.txt`。

## 0.1.3 变动

- 修复通过 Dalamud 自定义仓库安装时“插件包损坏”：发行包内清单不再带入本地 `WorkingPluginId`。
- 移除内置完整编舞示例及其按钮和默认加载逻辑。
- 保留 6 秒冒烟测试。
- 从旧版升级时会忽略旧的内置示例路径，自己的脚本目录不受影响。

## 说明

- 需要本机已有 XIVLauncherCN + Dalamud API 15。
- 插件是单人本地版：不联网、没有房间/多人同步，只在本机发送游戏聊天框命令。
- 这是第三方自定义仓库，不是 Dalamud 官方主仓库。
- 本仓库只保存用于安装的静态文件，不接收账号信息或上传数据。
