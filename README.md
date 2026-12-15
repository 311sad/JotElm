# JotElm

用一张热力图找回写过的笔记，用一枚冰箱贴记录今天的习惯。JotElm 在 Obsidian 桌面端提供笔记与项目报表、打卡月历、速记、文件夹中栏和 Markdown 工具栏。

**简体中文 / English** · Obsidian Desktop 1.8.7+ · [下载最新版本](https://github.com/ShaneYa0/JotElm/releases/latest) · [English guide](#english-guide)

![使用示例数据展示年度笔记热力图和按文件夹分组的字数分布](./images/notes.png)

## 安装

1. 从 [GitHub Releases](https://github.com/ShaneYa0/JotElm/releases/latest) 下载同一版本的 `main.js`、`manifest.json` 和 `styles.css`。
2. 在你的库中创建 `.obsidian/plugins/roadmap-journal/`，把三个文件直接放进去。目录名沿用插件的内部标识。
3. 重新加载 Obsidian，在「设置 → 第三方插件」中启用 **JotElm**。
4. 界面默认跟随 Obsidian。可在「设置 → JotElm → 界面语言」中选择简体中文或 English。切换语言会保留已有笔记、文件夹名称和打卡记录。

升级时只替换上述三个文件。请保留 `data.json`，里面有你的打卡目标和记录。建议先在测试库中体验，并定期备份笔记和插件数据。

## 从一条笔记开始

- **笔记**　打开左侧的「JotElm 报表」，选择「笔记」。点击热力图中有颜色的一天，或点击字数分布右侧的文件夹，即可查看原文列表。默认按一级文件夹汇总，也可切换到「所在文件夹」或「优先按类型」。移动笔记、改名后会按新路径重新分组。
- **项目**　在「项目」页点击加号并选择保存位置。已有笔记可添加属性 `类型: 项目`。用 `状态` 和 `完成日期` 记录进度，日期采用 `YYYY-MM-DD`。
- **速记**　在命令面板搜索「记一条」。保存后可从「速记回顾与项目」找到它，转为独立笔记或引用到问题页。新建项目、问题和转成笔记时可分别选择现有目录。
- **浏览和编辑**　点击左侧文件夹打开笔记中栏，搜索、筛选或切换紧凑视图。使用「自定义格式工具栏与更多菜单」调整编辑器上方的按钮。

## 打卡月历

在「打卡 → 管理目标」里新建一个目标，例如「力量训练」。选择「按天循环」，填入连续打卡 2 天、休息 1 天，再选定周期起点。排期跨周延续，休息日不计为漏打。

![使用示例数据展示打卡月历与右侧清单](./images/habits.png)

灰色贴纸表示计划，点亮后代表已完成。可从右栏打卡、补打历史计划，或查看本月底之前的安排。上图与笔记报表均使用模拟数据，实际布局会随主题和窗口宽度变化。

- 把贴纸拖到另一格，或右键选择「移到其他日期…」跨月改期。只移动这一次，后续循环照旧。选中全部目标时，仍可在同一格内调整位置。
- 今天补记了昨天的打卡？把彩色贴纸拖到昨天同一目标的灰色贴纸上，昨天点亮，今天恢复待打卡。已完成的记录不能移到未来，也不会覆盖另一条完成记录。
- 右键「删除这一次」可移除当天的计划和完成记录。移动或删除后，可在提示中点「撤销」。

## 文件夹保护

右键单个文件夹选择保护方式。安装或升级不会自动加密普通笔记。

- **设置访问密码** 用于在本机防止误看。文件仍为明文，系统文件管理器、原生搜索及其他插件可能显示内容。
- **加密文件夹（实验性）** 原地加密 Obsidian 识别的笔记和目录内附件，包含子文件夹。文件名和目录结构可见。右键可以解锁、修改密码或选择「永久解除加密」恢复普通文件。旧版 `.jotelm` 私密空间仍可打开。

首次请在测试库中验证完整的加密、编辑、锁定和解密流程。操作前单独备份整个目录并暂停同步。**保管好密码和文件夹里的 `JotElm.folderkey`，任一丢失都可能导致无法恢复。** 修改密码后重新备份。停用或卸载前先永久解除加密。

加密模式会在当前库接管部分 Obsidian 文件读写操作。解锁后其他插件可能读到明文。隐藏文件、目录外附件、旧快照、索引缓存及同步历史不在保护范围内。外部工具写入的明文可能持续到下次解锁。请勿用其他编辑器修改密文。若转换中断，请保留密钥及所有暂存文件，重新解锁核对。

## 数据、快捷键与隐私

- 报表读取库内的 Markdown 文件和属性。字数按当前正文估算，归到笔记创建日。插件无需账号、付费或联网，无遥测。
- 速记写入 `日记/YYYY-MM-DD.md` 的「随手记」小节。创建日记时会使用可选的 `模板/日记模板.md`，没有模板时会包含 `[[首页]]` 链接。新建项目可使用 `模板/项目模板.md`。打卡摘要仅在你选择写入日记时保存到日记中。
- 主动选择、拖入或粘贴的附件会被读取并复制到库内的附件位置。打卡保存在本库插件目录中的 `data.json`，部分偏好和速记草稿使用 Obsidian 本地存储。
- 启用时会尝试注册系统快捷键 `Ctrl/Cmd + Alt + J` 打开桌面速记小窗，使用 Electron 窗口和全局快捷键接口。应用内「记一条」的默认快捷键为 `Ctrl/Cmd + Shift + J`。全局快捷键被占用时可以从命令面板打开小窗。

## English guide

JotElm is a desktop plugin for Obsidian in English and Simplified Chinese. Explore project and note activity, open notes from a heatmap, customize a Markdown toolbar, and track habits with weekly or repeating schedules.

1. Download the three release assets from [the latest release](https://github.com/ShaneYa0/JotElm/releases/latest) and place them in `.obsidian/plugins/roadmap-journal/` inside your vault.
2. Reload Obsidian and enable JotElm in Community plugins. Under **Settings → JotElm → Language**, follow Obsidian or select English or Simplified Chinese.
3. Open **JotElm reports** for projects, notes and habits. Drag a sticker to reschedule one occurrence, or right-click it to move or delete it. To correct a late check-in, drag a completed sticker onto the same goal’s gray sticker on the intended date. Use **Undo** in the notification to reverse the change.
4. Use **Quick capture** to save a thought to `Journal/YYYY-MM-DD.md`. JotElm also recognizes the existing `日记` folder and Chinese capture headings. Keep `data.json` when updating. It stores your habit records. Preferences and drafts use local storage.

JotElm works offline without accounts, payments or telemetry. It reads Markdown in your vault and copies attachments you explicitly select, drop or paste into your vault. The desktop capture window uses Electron and attempts to register the system-wide shortcut `Ctrl/Cmd + Alt + J` while the plugin is enabled.

### Folder protection

Right-click a folder to set a local access password (a visual guard only) or opt into experimental in-place encryption. Validate a complete round trip in a test vault first. Back up the directory separately and pause sync before conversion. Keep both your password and `JotElm.folderkey`. Losing either can prevent recovery. Decrypt the folder before uninstalling.

JotElm wraps selected Vault methods. Other plugins can read unlocked content. Names, hidden files, attachments outside the folder, old snapshots, caches and sync history remain outside this protection. External writes can remain in plaintext until the next unlock. Keep pending files intact if interrupted, then unlock again to check recovery.

## Source and license

`main.js` is the readable JavaScript source loaded directly by Obsidian. No build step is required. Run `node --check main.js` for a syntax check. For support, [open an issue](https://github.com/ShaneYa0/JotElm/issues) with steps to reproduce and a minimal example that contains no private notes.

[MIT](./LICENSE) © 2026 ShaneYa0
