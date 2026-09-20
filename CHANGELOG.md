# Changelog

All notable changes to this project are documented here.
The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/).

本项目的重要变更记录于此，格式遵循 [Keep a Changelog](https://keepachangelog.com/)，版本号遵循 [语义化版本](https://semver.org/)。

## [Unreleased]

## [1.1.0] — 2026-09-20

Documentation release — no dictionary data changed. 文档更新，词库数据未变。

### Added / 新增

- **"Requirements" section** in all three READMEs: the dictionaries need the `librime-predict`
  plugin, plus a per-platform table (Weasel / Squirrel / Arch / Fedora / Alpine / Debian / Ubuntu)
  stating whether the plugin is available and whether the prebuilt `.db` works /
  三份 README 新增「前提」一节：说明词库需要 `librime-predict` 插件，并附各平台现况表。
- **"Using on Linux" section** — the Debian 13 (Trixie) + Fcitx 5 procedure for building the plugin
  and rebuilding the `.db` from `src/*.tsv`, worked out and tested by
  [@Hunt-hash7](https://github.com/Hunt-hash7) in
  [rime/home discussion #2174](https://github.com/orgs/rime/discussions/2174); includes an untested
  alternative that makes the prebuilt `.db` usable, and a note on what to redo after a librime
  upgrade / 新增「在 Linux 上使用」一节。
- **"Prediction is not code completion" section** — 逐鍵提示 (`translator/enable_completion`) versus
  next-word prediction, and why they are independent / 新增「联想不等于编码补全」一节。
- **User-directory table** for Weasel, Squirrel, fcitx5-rime and ibus-rime, noting that
  `~/.config/fcitx/rime/` belongs to Fcitx 4 / 新增四个发行版的用户目录对照表。
- **`<schema_id>.custom.yaml` naming rules**, with commands to look up `schema_id` and a worked
  example (`schema_id: cangjie`, not `cangjie3`), plus a warning to merge rather than overwrite an
  existing patch file / 新增 custom.yaml 命名规则说明。
- **"What a `.db` actually is, and when it is portable"** under Technical notes: the file is a
  `MappedFile` + Darts double-array + marisa string table, and compatibility is decided by which
  `darts.h` was compiled in — librime's vendored darts-clone (4 bytes/unit) versus Debian's `darts`
  package (original Darts, 8 bytes/unit). A mismatch fails silently / 技术备注新增 `.db` 可移植性说明。
- Credit to [@Hunt-hash7](https://github.com/Hunt-hash7) in the credits section / 致谢新增 Hunt-hash7。

### Changed / 变更

- `docs/example.custom.yaml`: `translator/enable_completion` is now **`true`**, and the schema
  preferences are separated from the parts actually required for prediction, with a warning to
  delete them on phonetic schemas / 示例配置的 `enable_completion` 改为 `true`，并把方案偏好与
  联想必需项分开。
- The README quick-start patch is now the minimum needed for prediction; the shape-schema
  preferences live only in `docs/example.custom.yaml` / README 快速使用的 patch 精简为最小配置。
- "Rebuilding": `build_predict` must be built inside a librime source tree, or the resulting `.db`
  will load but return nothing on Weasel and Squirrel / 「重建方法」加上必须在 librime 源码树内
  编译的警告。

### Fixed / 修正

- "loads fine on Weasel 1.13.x" was wrong — 1.13.1 is the librime version. The tested environments
  are Weasel 0.17.4 (librime 1.13.1) and Squirrel 1.1.2 / 修正 Weasel 版本笔误。

## [1.0.0] — 2026-06-26

Initial public release. 首个公开发布。

### Added / 新增

- **Three prediction dictionaries** in `Rime::Predict/1.0` format / 三个 `Rime::Predict/1.0` 格式联想词库：
  - `predict-zhs.db` — Simplified only 纯简体 (4,169 heads / 52,780 entries / 99.1% frequency coverage)
  - `predict-zht.db` — Traditional only 纯繁体 (4,409 heads / 54,381 entries / 88.5%)
  - `predict-merged.db` — Simplified + Traditional, recommended 简繁合并，推荐日常 (6,061 heads / 94,810 entries)
- Plain-text sources (`src/*.tsv`) for audit and rebuild / 纯文本源，供审计与重建。
- Upstream raw word lists (`raw/jtlx.txt` / `raw/ftlx.txt`) from chinesecj.com / chinesecj.com 上游原始词库。
- Trilingual README (English / Simplified / Traditional) / 三语 README（英 / 简 / 繁）。
- Config example `docs/example.custom.yaml` / 配置示例。
- GPL-3.0 license, following upstream rime-ice frequency data / GPL-3.0 授权，沿用上游 rime-ice 词频数据。

### Source data versions / 来源数据版本

- Association word lists: chinesecj.com (倉頡平台 2022) / 联想词库：chinesecj.com（倉頡平台 2022）
- Word frequencies: [iDvel/rime-ice](https://github.com/iDvel/rime-ice) `cn_dicts/base.dict.yaml` / 词频：rime-ice
- Build tool: [rime/librime-predict](https://github.com/rime/librime-predict) `build_predict` (librime 1.10) / 编库工具
- Simplified/Traditional conversion: OpenCC `t2s` / 简繁转换：OpenCC

[Unreleased]: https://github.com/kenspc/rime-predict-zh/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/kenspc/rime-predict-zh/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/kenspc/rime-predict-zh/releases/tag/v1.0.0
