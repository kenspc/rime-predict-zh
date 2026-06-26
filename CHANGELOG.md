# Changelog

All notable changes to this project are documented here.
The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/).

本项目的重要变更记录于此，格式遵循 [Keep a Changelog](https://keepachangelog.com/)，版本号遵循 [语义化版本](https://semver.org/)。

## [Unreleased]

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

[Unreleased]: https://github.com/kenspc/rime-predict-zh/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/kenspc/rime-predict-zh/releases/tag/v1.0.0
