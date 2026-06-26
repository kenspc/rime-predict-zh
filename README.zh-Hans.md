# rime-predict-zh

[English](README.md) · [繁體中文](README.zh-Hant.md) · **简体中文**

**RIME** 输入法的上屏联想词库 — 简体 / 繁体 / 简繁合并。

打完一个字或词上屏后，候选区会自动给出**下一个常用字 / 词**——打「我」出「们」、打「問」出「題」。此功能适用于**任何中文 RIME 方案**（仓颉、拼音、五笔、注音……），并非绑定某一种输入法。

文件为 `Rime::Predict/1.0` 格式的二进制词库，由官方 [`librime-predict`](https://github.com/rime/librime-predict) 插件读取。

> 下方配置示例使用仓颉五代（Cangjie5_SC）仅为演示。词库本身与方案无关——拼音等方案用法完全相同。

---

## 文件清单

| 文件 | 内容 | 头字数 | 条目数 | 词频覆盖 | 大小 |
|---|---|---|---|---|---|
| `dist/predict-zhs.db` | **纯简体** | 4,169 | 52,780 | 99.1% | 524 KB |
| `dist/predict-zht.db` | **纯繁体** | 4,409 | 54,381 | 88.5% | 550 KB |
| `dist/predict-merged.db` | **简繁合并**（简体优先 + 繁体兼顾） | 6,061 | 94,810 | — | 924 KB |
| `src/*.tsv` | 各版纯文本源（`头字 ⇥ 接续 ⇥ 词频`），审计 / 重建用 | | | | |
| `raw/*.txt` | chinesecj.com 上游原始联想词库 | | | | |

> **命名说明：** `zhs` = 简体，`zht` = 繁体，`merged` = 合并。
> RIME 加载的是名为 `predict.db` 的文件（由方案中的 `predictor/db` 指定）。所以「启用哪一版」= 把想用的版本复制成 `predict.db`，**或**在配置里把 `predictor/db` 指向具体文件名。`predict.db` 本身不收录于本 repo——请自行复制一份。

---

## 快速使用

1. 从 `dist/` 选一个 `.db`，复制进 RIME 用户目录（Windows 为 `%APPDATA%\Rime\`），重命名为 `predict.db`——或保留原名并在第 2 步直接指定。
2. 在 `<你的方案>.custom.yaml` 启用 predictor（示例用 `cangjie5_sc.custom.yaml`）：

```yaml
patch:
  translator/enable_sentence: false
  translator/enable_encoder: false
  translator/enable_completion: false
  translator/enable_user_dict: false

  "engine/processors/@before 0": predictor
  "engine/translators/@before 0": predict_translator
  "switches/+":
    - { name: prediction, states: [ 关闭预测, 开启预测 ], reset: 1 }
  predictor:
    db: predict.db          # 想直接指定某一版，改成 predict-zht.db 等即可
    max_candidates: 6
```

3. 托盘菜单「重新部署」。打个「我」，候选区应弹出 `我们 · 我见 · 我行我素 …`。

可直接套用的配置示例见 [`docs/example.custom.yaml`](docs/example.custom.yaml)。

**切换版本**（多个 `.db` 都丢进 `%APPDATA%\Rime\`，改一行即可）：

```yaml
  predictor:
    db: predict-zhs.db      # 或 predict-zht.db / predict-merged.db
```

改完「重新部署」。

---

## 三个版本怎么选

- **纯简体 `predict-zhs.db`** — 只输入简体时用，最干净。词频覆盖 99.1%。
- **纯繁体 `predict-zht.db`** — 只输入繁体时用。覆盖 88.5%（见下「技术备注」）。
- **简繁合并 `predict-merged.db`** — 简繁都打、以简体为主时用（推荐日常）。
  - 异形头（問≠问、愛≠爱、國≠国 …）key 天然不同，两套数据各走各的，**零干扰**；
  - 同形头（我 / 中 / 你 …）同一 key 下 **简体在前、繁体陪跑在后**，简体输入几乎无感。

---

## 这些库怎么来的

```
chinesecj.com 联想词库 (GBK/GB18030)
   ├─ jtlx.txt  简体源
   └─ ftlx.txt  繁体源
        │  ① 解析：每行「头字 + 接续」拆成 (head → [接续...])
        │  ② 排序：接续按「常用度」重排（原始词库是拼音序，需要这一步）
        │        词频取自 rime-ice 雾凇拼音 cn_dicts/base.dict.yaml
        │        繁体词先经 OpenCC t2s 转简再查频（简繁同一把尺）
        │  ③ 合并（仅 merged）：简体 tier 在前、繁体 tier 在后，同形重复词去重
        ▼
   key ⇥ 接续 ⇥ weight   (src/predict-*.tsv)
        │  ④ librime-predict 的 build_predict 工具编成二进制
        ▼
   dist/predict-*.db   (Rime::Predict/1.0)
```

---

## 重建方法

`.db` 是二进制，**不能手改**；要改内容请改对应 `.tsv` 后重新编库，或重跑整条管道。

- 想微调排序 / 增删词：编辑 `src/predict-*.tsv`（`头字 ⇥ 接续 ⇥ weight`，**同一头字下的行序 = 候选显示顺序**），再用 `build_predict` 重编。
- chinesecj 出新版词库：把新的 `raw/jtlx.txt` / `raw/ftlx.txt` 换掉后重跑管道即可。

> `build_predict` 需链接 librime；Windows 本机搭这套较麻烦，重建走 Linux 环境最省事。

---

## 技术备注

- **显示顺序 = db 存储行序，不按 weight 重排。** `librime-predict` 取候选是从库里顺序读到 `max_candidates` 截断；所以「常用词排前面」是靠**生成 TSV 时的行序**实现的，`weight` 列只作记录。
- **纯繁版覆盖 88.5%**（低于简体 99.1%）：rime-ice 词库是简体导向，少数台湾用语经 t2s 转简后对不上（如 愛滋病→爱滋病、阿茨海默症），这些词拿不到词频、排在该头字常用词之后，但仍在候选里。常用词（問題、我們、愛情 …）全部转换正确、排序无误。
- **合并版同形头**会在尾部拖几个繁体陪跑候选，沉在 `max_candidates` 末端，简体输入基本无感。
- **librime 版本：** 库用 librime 1.10 编译；`Rime::Predict/1.0` 格式跨版本稳定，加载器只校验 `Rime::Predict/` 前缀，Weasel 1.13.x 正常加载。若某天不弹候选 / log 报 predict db 错误，重编即可。
- **必须保持 `simplification` 关**（default「漢字」），否则会强制全转简，破坏简繁双向取字。（此项属方案设置，与 `predict.db` 无关，一并记此备忘。）

---

## 致谢 / 来源

本项目站在许多人的工作之上。诚挚感谢：

- **[chinesecj.com（倉頡之友）](https://chinesecj.com)** — 原始中文联想词库（`jtlx.txt` / `ftlx.txt`），是本词库的骨干。
- **[iDvel/rime-ice（雾凇拼音）](https://github.com/iDvel/rime-ice)** — 词频数据来自 `cn_dicts/base.dict.yaml`，用于接续排序。
- **[rime/librime-predict](https://github.com/rime/librime-predict)** — 预测引擎及编译 `.db` 的 `build_predict` 工具。
- **[RIME / librime](https://rime.im)** — 底层输入法引擎。
- **[OpenCC](https://github.com/BYVoid/OpenCC)** — 简繁转换（`t2s`）。

若你再分发或基于本作品二次开发，请保留此致谢。

---

## 授权

依 **GNU General Public License v3.0** 发布（见 [LICENSE](LICENSE)），沿用本作品所衍生之上游 rime-ice 词频数据的授权条款。

上游联想词库来自 **倉頡平台 2022**（chinesecj.com）。其作者在官方论坛声明，平台及碼表「完全免費、公開，歡迎大家齊來推廣倉頡」（[出处](https://www.chinesecj.com/forum/forum.php?mod=viewthread&tid=195320)）。本项目据此精神再分发 `raw/` 词库并注明来源。底层倉頡輸入法本身无专利限制——朱邦復先生已放弃专利、允许自由使用与修改。同类项目 [Jackchows/Cangjie5](https://github.com/Jackchows/Cangjie5)（同样衍生自倉頡平台碼表）采用相同做法。

---

*最后更新：2026-06-26*
