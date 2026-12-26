# Windows 办公软件自动化 Skill 合集与项目索引

[下载最新正式版完整安装 ZIP](https://github.com/EagleRanger/windows-app-automation-skills/releases/latest) · [全部发布记录](https://github.com/EagleRanger/windows-app-automation-skills/releases)

**v1.1.3 分发说明**　本版保留 13 个可安装 Skill。图册复刻和 WPS 报告共用新版回执检查器，核对演示文稿或 PDF 的实际页数、证据所属版本和整页复用条件。PPT Master 将默认文字样式、起始页码等全局变动计入重渲染范围。旧快照需重新生成并全量复核。另补充照片留白、叠字对比度与保留原图颜色的检查方法。Photoshop 增加原生文字图层核对和换图比例、边界及来源检查。ArcGIS Pro 补充图层换源后重开核对数据集与坐标系的步骤，插件和接口不变。Obsidian v1.0.1 附件和 CAD 组件保持原样。

本次完成离线文件校验、合成案例、模拟接口和安装预览。未执行实际安装、软件连接、真实文档渲染或视觉验收。PDF 计页需 pypdf 或 PyMuPDF。仅凭 DOCX 无法确定物理页数，请核对实际导出件。

主分支只提供索引，使用发布页明确命名的安装包。若最新正式版仍显示旧版本，请按对应版本的安装说明操作。

先在解压目录运行 `python -B verify_distribution.py`，再用 PowerShell 7 运行 `pwsh -File .\install.ps1 -Skill wps-local-sync -WhatIf` 预览。按需替换组件名，确认后去掉 `-WhatIf`。全选用 `-All`。安装器先检查全部所选项，遇到冲突停止。升级前备份并移出需更新的旧组件，回滚时移出新组件并恢复备份。保留本机配置，单独合并自定义文件。

## 工具目录

| 项目 | Skill / 来源 | 分发 |
| --- | --- | --- |
| CAD / 天正图纸校审与标注 | [独立项目](https://github.com/EagleRanger/tianzheng-cad-automation-skills)，3 个 Skill | v1.1.1 含标注执行源码，也可从原项目下载 |
| GIS / ArcGIS Pro 控制 | [独立项目](https://github.com/EagleRanger/arcgis-pro-local-automation-skill)，1 个 Skill | 随合集，也可从原项目下载 |
| GIS / 奥维地图后台自动化 | [独立项目](https://github.com/EagleRanger/ovital-local-automation-skill)，`ovital-local-automation` | 独立下载；单独维护 |
| WPS 控制与报告排版 | [独立项目](https://github.com/EagleRanger/wps-local-automation-skills)，2 个 Skill | 随合集，也可从原项目下载 |
| Photoshop 控制与图层生产 | [独立项目](https://github.com/EagleRanger/photoshop-local-automation-skills)，3 个 Skill | 随合集，也可从原项目下载 |
| Chrome 受管浏览器 | [独立项目](https://github.com/EagleRanger/chrome-local-automation-skill)，1 个 Skill | 随合集，也可从原项目下载 |
| 建筑学长网页生图 | [独立项目](https://github.com/EagleRanger/jianzhuxuezhang-image-skill)，1 个 Skill | 随合集，也可从原项目下载 |
| **PPT Master 景观文本增强版** | [原项目](https://github.com/EagleRanger/ppt-master-landscape-text-enhanced)，`ppt-master` | 基于 2026-10-13 快照，补入重渲染判断、回归测试和照片叠字说明。独立版另行维护 |
| **图册与报告范本复刻** | `report-template-replication`，1 个自包含 Skill | **随合集分发，可单独安装此目录** |
| Obsidian 本地知识库 | [独立项目](https://github.com/EagleRanger/obsidian-vault-setup) | 独立原发布 ZIP 随包附带，按其说明安装 |

图册与 PPT 都已直接放入 ZIP 的 `skills/` 下；不用再从附件拆第二层 PPT 包。CAD 的已有算法与执行源码放在批量标注 Skill 的 `runtime/`，不附作者私有图纸、状态和商业软件。新机器的实际软件连接、字体与渲染仍需接收方验证。

## GIS 自动化

- [奥维地图自动化](https://github.com/EagleRanger/ovital-local-automation-skill)：Windows 官方消息接口后台控制、收藏夹与几何读写、KML/KMZ、影像缓存导出、道路封面及外扩/合并/裁切/差集。普通几何计算使用 Shapely/pyproj，不强制依赖 ArcGIS 进程或许可。
- [ArcGIS Pro 自动化](https://github.com/EagleRanger/arcgis-pro-local-automation-skill)：ArcGIS Pro 的本地连接、工程/图层控制和对应 GIS 工作流，依赖其自身环境。

这是两个独立项目的分类索引，不把其中一个装进另一个目录。奥维单独发布，未收录在合集内。按对应仓库入口下载最新版本。

## 本次范围

合集不再包含签到、模型桥接/额度补丁、金融或游戏自动化。通用 PPT 图标和图表模板可以有金融/游戏题材的文件名，它们仅为可选制图素材，不是相应自动化程序。真实项目文件、业务数据库、账号和凭据不随包公开。

机器可读清单见 [catalog.json](catalog.json)，包内另附各 Skill 指纹和 SHA-256。历史版本说明见 [HISTORICAL_RELEASES.md](HISTORICAL_RELEASES.md)。

## 来源与支持

保留 [分项许可](LICENSES.md) 和 [第三方来源](THIRD_PARTY_NOTICES.md)。PPT Master 基于 Hugo He 的 MIT 项目，Theme Factory 资料保留 Apache-2.0；其他组件沿用各自声明。

如果实际下载、使用或借鉴后觉得对开发有帮助，欢迎自愿给对应项目 Star。EagleRanger 提出需求与验收，OpenAI Codex 协助整理、打包和核验。
