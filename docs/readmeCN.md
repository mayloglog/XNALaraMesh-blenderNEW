# XPS Tools

> 面向 Blender 5.0+ 的 XNALara / XPS 模型与姿态导入导出插件

![Blender](https://img.shields.io/badge/Blender-5.0%2B-orange)
![Version](https://img.shields.io/badge/version-2.3.4-blue)
![License](https://img.shields.io/badge/license-GPL--3.0--or--later-green)

> English version: [README.md](../README.md)

---

## 简介

XPS Tools 是 [johnzero7 的 XNALaraMesh](https://github.com/johnzero7/XNALaraMesh) 的维护分支。原项目已多年未更新，无法在较新的 Blender 上运行，因此本分支持续适配 Blender 4.4 / 5.0 及以上版本，并修复了权重、注册流程、国际化等问题。

插件用于在 Blender 与 XNALara / XPS 之间交换模型、骨架、材质、贴图和姿态数据。

## 功能一览

| 类别   | 支持内容                                     |
| ---- | ---------------------------------------- |
| 模型导入 | `.ascii`、`.mesh`、`.xps`                  |
| 模型导出 | `.ascii`（默认）、`.mesh`、`.xps`              |
| 姿态   | 导入 / 导出 `.pose`；姿态与关键帧互转                 |
| NGFF | XPS NGFF 模型的 `.obj` 导入 / 导出              |
| 骨架   | 骨骼字典生成 / 重命名 / 还原；骨骼连接、AutoIK、按名称或权重隐藏骨骼 |
| 网格   | 材质与贴图还原、自定义法线、UV 位移、合并重合点、按接缝拆边、顶点色      |
| 其他   | 重设 Rest Pose；简体中文 / 繁体中文界面翻译             |

## 兼容性与版本

| Blender 版本 | 插件版本                  |
| ---------- | --------------------- |
| 5.0 及以上    | v2.2.0 及以上（当前 v2.3.4） |
| 4.4        | v2.1.0                |

当前插件在 Blender 5.3.1 上完成过完整导入导出回归测试。

## 安装

### 方式一：Blender 扩展库

在 Blender 中打开 `编辑 > 偏好设置 > 获取扩展`，搜索 **XPS Import/Export** 并安装，然后启用该扩展。

### 方式二：手动安装

1. 下载本仓库并解压。

2. 将 `io_xnalara` 文件夹复制到 Blender 的用户扩展目录，例如 Windows 下：
   
   ```text
   %APPDATA%\Blender Foundation\Blender\5.0\extensions\user_default\io_xnalara
   ```

3. 在 `编辑 > 偏好设置 > 插件` 中启用 **Import-Export: XPS Import/Export**。

> 目录名必须保持为 `io_xnalara`，否则插件内部的相对导入会失败。

## 使用

### 入口

- **文件菜单**：`文件 > 导入` / `文件 > 导出` 下的 `XNALara / XPS` 子菜单。
- **侧边栏**：3D 视图按 `N` 打开侧边栏，切换到 `XPS` 选项卡，其中包含 `XPS Tools`、`XPS Bones`、`XPS Anim` 三个面板（仅在物体模式下显示）。
- **拖放导入**：把 `.xps` 或 `.ascii` 文件直接拖到 3D 视图或大纲视图中即可导入。

### 导入模型

选择 `.ascii`、`.mesh` 或 `.xps` 文件。常用选项包括：

| 选项                             | 说明                    |
| ------------------------------ | --------------------- |
| Default Pose                   | 同时导入文件中保存的默认姿态        |
| Mark Seams                     | 把插件合并过的边重新标记为接缝       |
| Merge Doubles by Normal        | 合并位置与法线都相同的顶点         |
| Join MeshParts                 | 合并名称中含 `nPart!` 的网格部件 |
| Connect Bones / AutoIK         | 连接骨骼并设置 AutoIK        |
| Import Normals / Vertex Colors | 导入自定义法线 / 顶点色         |
| X / Y                          | UV 位移                 |

### 导出模型

选择要导出的网格，然后在导出对话框的 **Format** 中选择格式：

| 格式       | 说明                | 适用场景             |
| -------- | ----------------- | ---------------- |
| `.ascii` | 纯文本格式，默认选项        | 兼容性最好，便于人工检查     |
| `.mesh`  | 二进制格式，不含文件头       | XNALara 兼容的二进制模型 |
| `.xps`   | 完整二进制格式，含文件头与默认姿态 | 需要 `.xps` 文件头信息时 |

常用导出选项：`Only Selected`、`Default Pose`、`Preserve Seams`、`Custom Normals`、`Vertex Colors`、`UV Displace`；选择 `.xps` 时还可指定版本号。

> 插件会保证**文件扩展名与所选格式一致**。例如通过脚本调用时传入 `.ascii` 文件名但选择 `.xps` 格式，输出文件会被自动改写为 `.xps`，避免写出格式与内容不匹配的文件。

### 姿态与动画

- 导入 / 导出单个 `.pose` 文件。
- 将一组姿态导入为关键帧，或把当前帧范围导出为多份姿态文件。
- 使用 `XPS Anim` 面板配合骨架工具调整动画数据。

## 关于 `.xps` 二进制导出

早期版本曾因崩溃而禁用 `.xps` 导出。问题是提交 `364a35b` 在清理测试数据 helper 时，误删了正式导出器仍在调用的 `mock_xps_data.buildHeader()`，导致：

```text
AttributeError: module 'io_xnalara.mock_xps_data' has no attribute 'buildHeader'
```

该函数已从本仓库自身的 git 历史中恢复，`.xps` 导出现已可用。

### 技术细节

- **尚未验证的风险**：设置块第一个 uint32（代码中标注为 `Hash`）在不同文件中出现过 `6`、`142`、`180`、`233` 等取值。恢复的实现写入 `180`，与多数样本一致；本插件的导入器不读取该字段，但原版 XPS 是否校验它尚无定论。如果生成的文件被 XPS 拒绝打开，请提供该文件以便进一步分析。

## 注意事项与已知问题

- 导入时若贴图不在模型目录附近，会提示找不到贴图，需要手动指定路径。
- `.xps` 与 `.mesh` 均为二进制格式，用文本编辑器打开会显示乱码，属正常现象。
- 原版 XPS 对新生成 `.xps` 文件的兼容性尚未经过实机验证，详见上一节。

## 项目结构

```text
io_xnalara/
├── __init__.py                 # 插件入口、模块注册与卸载
├── blender_manifest.toml       # Blender 扩展清单
├── xps_tools.py                # 导入 / 导出操作符与文件菜单
├── xps_panels.py               # 侧边栏面板
├── xps_toolshelf.py            # 骨架与姿态工具
├── import_xnalara_model.py     # 模型导入流程
├── export_xnalara_model.py     # 模型导出流程
├── read_bin_xps.py             # 二进制读取
├── write_bin_xps.py            # 二进制写入
├── read_ascii_xps.py           # ASCII 读取
├── write_ascii_xps.py          # ASCII 写入
├── mock_xps_data.py            # 二进制文件头构造（正式导出器依赖 buildHeader）
├── xps_types.py / xps_const.py # 数据结构与常量
└── translations.py             # 中文翻译字典
```



## 致谢

- 原作者 johnzero7 及 XNALaraMesh 社区
- Clothoid 与原 XPS Tools 贡献者
- 当前维护者 maylog（Blender 5.0+ 适配与扩展平台提交）
- uitcis（权重修正）
- GPL-3.0-or-later
