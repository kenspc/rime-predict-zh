# rime-predict-zh

[English](README.md) · **繁體中文** · [简体中文](README.zh-Hans.md)

**RIME** 輸入法的上屏聯想詞庫 — 簡體 / 繁體 / 簡繁合併。

打完一個字或詞上屏後，候選區會自動給出**下一個常用字 / 詞**——打「我」出「們」、打「問」出「題」。此功能適用於**任何中文 RIME 方案**（倉頡、拼音、五筆、注音……），並非綁定某一種輸入法。

檔案為 `Rime::Predict/1.0` 格式的二進位詞庫，由官方 [`librime-predict`](https://github.com/rime/librime-predict) 外掛讀取。

> 下方設定範例使用倉頡五代（Cangjie5_SC）僅為示範。詞庫本身與方案無關——拼音等方案用法完全相同。

---

## 檔案清單

| 檔案 | 內容 | 頭字數 | 條目數 | 詞頻覆蓋 | 大小 |
|---|---|---|---|---|---|
| `dist/predict-zhs.db` | **純簡體** | 4,169 | 52,780 | 99.1% | 524 KB |
| `dist/predict-zht.db` | **純繁體** | 4,409 | 54,381 | 88.5% | 550 KB |
| `dist/predict-merged.db` | **簡繁合併**（簡體優先 + 繁體兼顧） | 6,061 | 94,810 | — | 924 KB |
| `src/*.tsv` | 各版純文字源（`頭字 ⇥ 接續 ⇥ 詞頻`），審計 / 重建用 | | | | |
| `raw/*.txt` | chinesecj.com 上游原始聯想詞庫 | | | | |

> **命名說明：** `zhs` = 簡體，`zht` = 繁體，`merged` = 合併。
> RIME 載入的是名為 `predict.db` 的檔案（由方案中的 `predictor/db` 指定）。所以「啟用哪一版」= 把想用的版本複製成 `predict.db`，**或**在設定裡把 `predictor/db` 指向具體檔名。`predict.db` 本身不收錄於本 repo——請自行複製一份。

---

## 快速使用

1. 從 `dist/` 選一個 `.db`，複製進 RIME 使用者目錄（Windows 為 `%APPDATA%\Rime\`），重新命名為 `predict.db`——或保留原名並在第 2 步直接指定。
2. 在 `<你的方案>.custom.yaml` 啟用 predictor（範例用 `cangjie5_sc.custom.yaml`）：

```yaml
patch:
  translator/enable_sentence: false
  translator/enable_encoder: false
  translator/enable_completion: false
  translator/enable_user_dict: false

  "engine/processors/@before 0": predictor
  "engine/translators/@before 0": predict_translator
  "switches/+":
    - { name: prediction, states: [ 關閉預測, 開啟預測 ], reset: 1 }
  predictor:
    db: predict.db          # 想直接指定某一版，改成 predict-zht.db 等即可
    max_candidates: 6
```

3. 托盤選單「重新部署」。打個「我」，候選區應彈出 `我們 · 我見 · 我行我素 …`。

可直接套用的設定範例見 [`docs/example.custom.yaml`](docs/example.custom.yaml)。

**切換版本**（多個 `.db` 都丟進 `%APPDATA%\Rime\`，改一行即可）：

```yaml
  predictor:
    db: predict-zhs.db      # 或 predict-zht.db / predict-merged.db
```

改完「重新部署」。

---

## 三個版本怎麼選

- **純簡體 `predict-zhs.db`** — 只輸入簡體時用，最乾淨。詞頻覆蓋 99.1%。
- **純繁體 `predict-zht.db`** — 只輸入繁體時用。覆蓋 88.5%（見下「技術備註」）。
- **簡繁合併 `predict-merged.db`** — 簡繁都打、以簡體為主時用（推薦日常）。
  - 異形頭（問≠问、愛≠爱、國≠国 …）key 天然不同，兩套資料各走各的，**零干擾**；
  - 同形頭（我 / 中 / 你 …）同一 key 下 **簡體在前、繁體陪跑在後**，簡體輸入幾乎無感。

---

## 這些庫怎麼來的

```
chinesecj.com 聯想詞庫 (GBK/GB18030)
   ├─ jtlx.txt  簡體源
   └─ ftlx.txt  繁體源
        │  ① 解析：每行「頭字 + 接續」拆成 (head → [接續...])
        │  ② 排序：接續按「常用度」重排（原始詞庫是拼音序，需要這一步）
        │        詞頻取自 rime-ice 霧凇拼音 cn_dicts/base.dict.yaml
        │        繁體詞先經 OpenCC t2s 轉簡再查頻（簡繁同一把尺）
        │  ③ 合併（僅 merged）：簡體 tier 在前、繁體 tier 在後，同形重複詞去重
        ▼
   key ⇥ 接續 ⇥ weight   (src/predict-*.tsv)
        │  ④ librime-predict 的 build_predict 工具編成二進位
        ▼
   dist/predict-*.db   (Rime::Predict/1.0)
```

---

## 重建方法

`.db` 是二進位，**不能手改**；要改內容請改對應 `.tsv` 後重新編庫，或重跑整條管道。

- 想微調排序 / 增刪詞：編輯 `src/predict-*.tsv`（`頭字 ⇥ 接續 ⇥ weight`，**同一頭字下的行序 = 候選顯示順序**），再用 `build_predict` 重編。
- chinesecj 出新版詞庫：把新的 `raw/jtlx.txt` / `raw/ftlx.txt` 換掉後重跑管道即可。

> `build_predict` 需連結 librime；Windows 本機搭這套較麻煩，重建走 Linux 環境最省事。

---

## 技術備註

- **顯示順序 = db 儲存行序，不按 weight 重排。** `librime-predict` 取候選是從庫裡順序讀到 `max_candidates` 截斷；所以「常用詞排前面」是靠**生成 TSV 時的行序**實現的，`weight` 欄只作記錄。
- **純繁版覆蓋 88.5%**（低於簡體 99.1%）：rime-ice 詞庫是簡體導向，少數台灣用語經 t2s 轉簡後對不上（如 愛滋病→爱滋病、阿茨海默症），這些詞拿不到詞頻、排在該頭字常用詞之後，但仍在候選裡。常用詞（問題、我們、愛情 …）全部轉換正確、排序無誤。
- **合併版同形頭**會在尾部拖幾個繁體陪跑候選，沉在 `max_candidates` 末端，簡體輸入基本無感。
- **librime 版本：** 庫用 librime 1.10 編譯；`Rime::Predict/1.0` 格式跨版本穩定，載入器只校驗 `Rime::Predict/` 前綴，Weasel 1.13.x 正常載入。若某天不彈候選 / log 報 predict db 錯誤，重編即可。
- **必須保持 `simplification` 關**（default「漢字」），否則會強制全轉簡，破壞簡繁雙向取字。（此項屬方案設定，與 `predict.db` 無關，一併記此備忘。）

---

## 致謝 / 來源

本專案站在許多人的工作之上。誠摯感謝：

- **[chinesecj.com（倉頡之友）](https://chinesecj.com)** — 原始中文聯想詞庫（`jtlx.txt` / `ftlx.txt`），是本詞庫的骨幹。
- **[iDvel/rime-ice（霧凇拼音）](https://github.com/iDvel/rime-ice)** — 詞頻資料來自 `cn_dicts/base.dict.yaml`，用於接續排序。
- **[rime/librime-predict](https://github.com/rime/librime-predict)** — 預測引擎及編譯 `.db` 的 `build_predict` 工具。
- **[RIME / librime](https://rime.im)** — 底層輸入法引擎。
- **[OpenCC](https://github.com/BYVoid/OpenCC)** — 簡繁轉換（`t2s`）。

若你再分發或基於本作品二次開發，請保留此致謝。

---

## 授權

依 **GNU General Public License v3.0** 發布（見 [LICENSE](LICENSE)），沿用本作品所衍生之上游 rime-ice 詞頻資料的授權條款。

上游聯想詞庫來自 **倉頡平台 2022**（chinesecj.com）。其作者在官方論壇聲明，平台及碼表「完全免費、公開，歡迎大家齊來推廣倉頡」（[出處](https://www.chinesecj.com/forum/forum.php?mod=viewthread&tid=195320)）。本項目據此精神再分發 `raw/` 詞庫並註明來源。底層倉頡輸入法本身無專利限制——朱邦復先生已放棄專利、允許自由使用與修改。同類項目 [Jackchows/Cangjie5](https://github.com/Jackchows/Cangjie5)（同樣衍生自倉頡平台碼表）採用相同做法。

---

*最後更新：2026-06-26*
