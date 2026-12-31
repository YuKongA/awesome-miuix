# Contributing

[English](#english) | [简体中文](#简体中文)

## English

### Inclusion criteria

- **Scope**: Resources must relate directly to Miuix—such as applications, extensions, themes, templates, or learning material.
- **Actual Miuix usage**: Applications must build their UI with Miuix. Visual similarity alone is not accepted.
- **Open source and access**: Applications must be open source under a license that permits reuse. All linked resources must be accessible without login or payment.
- **Accuracy**: Links must work, and descriptions must reflect the project's current state. Disclose archived status and important limitations.
- **Community threshold**: Community source repositories must have **at least 50 GitHub Stars** at review time. This threshold does not replace quality review.
- **Authorship and maintenance**: Code and documentation must have no obvious AI-generation artifacts. AI-assisted work requires human review, testing, and ongoing maintenance.
- **UI layout quality**: Applications must handle padding, safe areas, and display cutouts properly, with no obvious overlap, clipping, duplicate padding, or excessive blank space.

### Categories

Top-level sections are organized by **resource type**:

- **Official Resources**: the library and official documentation.
- **Examples and Demos**: example apps and interactive demos showing Miuix usage.
- **Applications**: projects whose UI is built with Miuix, grouped into alphabetically ordered subcategories:
  - **AI**: AI assistants, agents, and LLM clients.
  - **Media**: music, video, and other media players or managers.
  - **Productivity**: schedule, note-taking, and daily productivity tools.
  - **Root**: solutions and tools for obtaining or managing root access.
  - **Social / Communication**: social, forum, and community clients.
  - **System Tools**: update, extraction, and package installation utilities.
  - **VPN / Proxy**: VPN and network proxy clients.
  - **Xposed**: Xposed applications and modules, including system customization and lyrics modules.

Assign each entry to a single category based on its primary purpose. Requiring root access or offering optional root features does not place an app in **Root**. Xposed applications and modules belong in **Xposed** even when they require root access. Do not classify complete applications by individual UI components.

Propose a new category when no existing one fits. Add sections for extensions, themes, templates, or tutorials only when qualifying entries exist; do not create empty sections.

### Pull request checklist

- **Entry format**: Use `- [Name](https://github.com/owner/repo) ![GitHub Stars](https://img.shields.io/github/stars/owner/repo?style=flat) - Short, factual description.` for GitHub repositories (omit the stars badge for non-GitHub links), ending with a period.
- **Description quality**: State what the project does objectively and concisely without promotional wording.
- **Canonical identity**: Use official project names and canonical links; prefer source repositories for code projects.
- **Ordering**: Append new entries to the bottom of their category by default, preserving the order of existing entries.
- **Verification**: Check every [inclusion criterion](#inclusion-criteria) before submitting, and include evidence of Miuix usage for applications (such as a dependency declaration, UI source file, or screenshots).
- **Bilingual parity**: Keep `README.md` and `README.zh-CN.md` aligned in names, links, and categories, and update both tables of contents when sections change.
- **License**: Contributions are released under this repository's [CC0 1.0 Universal](LICENSE) license. Linked projects retain their own licenses.

## 简体中文

### 收录要求

- **范围**：资源须与 Miuix 直接相关，如应用、扩展、主题、模板或学习资料。
- **实际使用 Miuix**：应用须使用 Miuix 构建界面，仅视觉风格相似不予收录。
- **开源与可访问性**：应用须在允许复用的开源许可证下开源；所有资源均须无需登录或付费即可访问。
- **准确性**：链接须有效，描述须符合项目现状，并明确说明已归档状态与重要限制。
- **社区门槛**：社区源码仓库在审核时须拥有**至少 50 个 GitHub Stars**；该门槛不替代质量审核。
- **人工审核与维护**：代码与文档不得有明显的 AI 生成痕迹；AI 辅助成果须经人工审阅、测试与持续维护。
- **界面布局质量**：应用须妥善处理内边距、安全区与屏幕缺口适配，不得有明显遮挡、裁切、重复内边距或异常留白。

### 分类规则

一级章节按**资源类型**划分：

- **官方资源**：库源码与官方文档。
- **示例与演示**：展示 Miuix 用法的示例应用与交互演示。
- **应用**：使用 Miuix 构建界面的项目，子分类按英文名称字母顺序排列：
  - **AI**：AI 助手、Agent 与大模型客户端。
  - **影音媒体**：音乐、视频等媒体播放与管理应用。
  - **效率工具**：课表、笔记与日常效率类工具。
  - **Root**：用于获取或管理 Root 权限的方案与工具。
  - **社交 / 通讯**：社交、论坛与社区客户端。
  - **系统工具**：更新、提取与安装类工具。
  - **VPN / 代理**：VPN 与网络代理客户端。
  - **Xposed**：Xposed 应用与模块，包括系统定制与歌词模块。

每个条目按核心用途仅归入一个分类。仅依赖 Root 权限或提供可选 Root 功能的工具，不因此归入 **Root**。Xposed 应用与模块即使依赖 Root 权限，也归入 **Xposed**。完整应用不按单个 UI 组件分类。

现有分类不适用时，可提出新分类。扩展、主题、模板或教程等章节须在有合格条目时再新增，不预建空章节。

### Pull Request 检查清单

- **条目格式**：GitHub 仓库使用 `- [名称](https://github.com/owner/repo) ![GitHub Stars](https://img.shields.io/github/stars/owner/repo?style=flat) - 简短、客观的描述。`（非 GitHub 链接省略 Stars 徽章），描述以句号结尾。
- **描述规范**：简洁、客观地说明项目用途，不使用宣传性措辞。
- **规范标识**：使用项目正式名称与规范链接，代码项目优先链接源码仓库。
- **排序方式**：新增条目默认追加至所属分类底部，保持现有条目顺序不变。
- **提交核验**：提交前逐项核对[收录要求](#收录要求)；提交应用须附使用 Miuix 构建界面的证据（如依赖声明、界面源码或截图）。
- **双语一致**：保持 `README.md` 与 `README.zh-CN.md` 的名称、链接与分类一致，修改章节时同步更新两份目录。
- **许可证**：贡献内容遵循本仓库的 [CC0 1.0 Universal](LICENSE) 许可证；链接指向的项目保留各自的许可证。
