# rime-predict-zh

[English](README.md) · **繁體中文** · [简体中文](README.zh-Hans.md)

**RIME** 輸入法的上屏聯想詞庫 — 簡體 / 繁體 / 簡繁合併。

打完一個字或詞上屏後，候選區會自動給出**下一個常用字 / 詞**——打「我」出「們」、打「問」出「題」。此功能適用於**任何中文 RIME 方案**（倉頡、拼音、五筆、注音……），並非綁定某一種輸入法。

檔案為 `Rime::Predict/1.0` 格式的二進位詞庫，由官方 [`librime-predict`](https://github.com/rime/librime-predict) 外掛讀取。

> 下方設定範例使用倉頡五代（Cangjie5_SC）僅為示範。詞庫本身與方案無關——拼音等方案用法完全相同。

---

## 前提

這些檔案只是**資料**，本身不會做任何事——它們要由 `librime-predict` 外掛來讀取，而這個外掛必須存在於你的 RIME 發行版裡。沒有外掛時，RIME 會直接跳過 predictor：打字一切正常，就是沒有聯想，也不會有任何錯誤提示。（Rime 的 log 會記一行 `error creating processor: 'predictor'`。）

| 平台 | `librime-predict` | 現成的 `dist/*.db` |
|---|---|---|
| **Windows** — 小狼毫 Weasel 官方安裝包 | 內建 | 可用 |
| **macOS** — 鼠鬚管 Squirrel 官方安裝包 / `brew install --cask squirrel-app` | 內建 | 可用 |
| **Arch Linux** — `librime` | 內建 | 推斷可用，未實測 |
| **Fedora** — `librime-predict` | 獨立套件 | 推斷可用，未實測 |
| **Alpine** — `librime-plugin-predict` | 獨立套件 | 推斷可用，未實測 |
| **Debian / Ubuntu** | **沒有打包** | **需要額外處理——見[在 Linux 上使用](#在-linux-上使用)** |

*查核日期 2026-09-20。* 小狼毫與鼠鬚管的「內建」，是指它們的安裝包所帶的 librime 二進位由 librime 官方 release CI 產生，而該 CI 的外掛清單包含 `rime/librime-predict`；這兩個平台是作者日常實際使用的環境（Weasel 0.17.4 / librime 1.13.1、Squirrel 1.1.2）。「推斷可用」是指該發行版在 librime 原始碼樹**內**編譯這個外掛——這正是現成 `.db` 能相容的關鍵，見[技術備註](#技術備註)——但目前還沒有人回報實測結果。Debian 與 Ubuntu 只打包了 `charcode`、`lua`、`octagram` 三個外掛。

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

1. 從 `dist/` 選一個 `.db`，複製進 RIME 的**使用者目錄**，重新命名為 `predict.db`——或保留原名，在第 2 步用 `predictor/db` 直接指定。

   | 發行版 | 使用者目錄 |
   |---|---|
   | 小狼毫 Weasel（Windows） | `%APPDATA%\Rime\` |
   | 鼠鬚管 Squirrel（macOS） | `~/Library/Rime/` |
   | fcitx5-rime（Linux） | `~/.local/share/fcitx5/rime/` |
   | ibus-rime（Linux） | `~/.config/ibus/rime/` |

   > `~/.config/fcitx/rime/` 是 **Fcitx 4** 的目錄，Fcitx 5 不會讀。

2. 建立一份以你的方案命名的 patch 檔來啟用 predictor。**檔名必須是 `<schema_id>.custom.yaml`**——`schema_id` 來自方案本身，不一定等於 `.schema.yaml` 的檔名，也不一定等於選單上顯示的名稱。查法：

   ```bash
   grep -H schema_id ~/.local/share/fcitx5/rime/*.schema.yaml   # Linux（fcitx5）
   ```
   ```powershell
   Select-String -Path "$env:APPDATA\Rime\*.schema.yaml" -Pattern schema_id   # Windows
   ```

   舉例：[cangjie-system/rime-cangjie-integrated](https://github.com/cangjie-system/rime-cangjie-integrated) 的倉頡三代方案宣告的是 `schema_id: cangjie`，所以它的 patch 檔要叫 `cangjie.custom.yaml`，**而不是** `cangjie3.custom.yaml`。下面範例用的是 `cangjie5_sc.custom.yaml`。

   ```yaml
   patch:
     "engine/processors/@before 0": predictor
     "engine/translators/@before 0": predict_translator
     "switches/+":
       - { name: prediction, states: [ 關閉預測, 開啟預測 ], reset: 1 }
     predictor:
       db: predict.db          # 想直接指定某一版，改成 predict-zht.db 等即可
       max_candidates: 6
   ```

   若該檔案已經存在，請把上面這些項目**合併**進它原有的 `patch:` 區塊——不要再加第二行 `patch:`，也不要整個覆蓋掉。

3. 從托盤選單「重新部署」（Linux 則是重啟輸入法，例如 `fcitx5-remote -r`）。打個「我」，候選區應彈出 `我們 · 我見 · 我行我素 …`。

上面這份 patch 是啟用聯想的**最小設定**，對任何方案都安全。另有一份加了註解、並附上形碼方案（倉頡等）幾項可選偏好的完整範例：[`docs/example.custom.yaml`](docs/example.custom.yaml)。

**切換版本**（多個 `.db` 都丟進使用者目錄，改一行即可）：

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

## 聯想不等於編碼補全

有兩個功能很容易混淆，而本 repo 提供的只是其中一個：

| | 作用 | 由誰提供 |
|---|---|---|
| **逐鍵提示**（編碼補全） | 在你**還在打碼的過程中**，把「編碼以你已輸入的碼開頭」的候選一併列出——倉頡打了「人」，就先提示「人月」「人金」…… 會出什麼字 | 形碼方案內建的 `table_translator`，預設開啟。開關：`translator/enable_completion` |
| **上屏聯想** | 在一個字或詞**上屏之後**，給出下一個可能的字或詞——上屏「我」，出「我們」 | `librime-predict` 加一份 `predict.db`，也就是**本 repo**。開關：`prediction` 這個 switch |

兩者互不相干：`enable_completion` 不會影響聯想，反之亦然。[`docs/example.custom.yaml`](docs/example.custom.yaml) 把逐鍵提示設為**開**（`translator/enable_completion: true`），這通常是學形碼方案時想要的行為。若你只想看到所輸入編碼的精確匹配，把它改成 `false` 即可。

---

## 在 Linux 上使用

> **社群實測，非作者驗證。** 我只在 Windows 和 macOS 上用過 RIME。本節的內容全部出自 [Hunt-hash7](https://github.com/Hunt-hash7) 在 **Debian 13（Trixie）+ Fcitx 5** 上的實測，步驟原文見 [rime/home 討論串 #2174](https://github.com/orgs/rime/discussions/2174)，在此致謝。下面的套件名稱與路徑是 Debian / Ubuntu 專用；Arch、Fedora、Alpine 只要裝[前提](#前提)那張表裡列的外掛套件，然後照一般的[快速使用](#快速使用)做即可。

### 1. 先確認系統裡有沒有這個外掛

```bash
ls /usr/lib/*/rime-plugins/
```

看得到 `librime-predict.so` 就沒問題，回到[快速使用](#快速使用)即可。在 Debian 和 Ubuntu 上你只會看到 `librime-lua.so` 和 `librime-octagram.so`，因為 predict 外掛沒有被打包。

### 2. 對著系統的 librime 編譯外掛

```bash
sudo apt update
sudo apt install -y \
  build-essential git \
  librime-dev librime-bin librime-data \
  darts libx11-dev \
  libleveldb-dev libmarisa-dev libopencc-dev \
  libgoogle-glog-dev libgflags-dev \
  libboost-dev libboost-locale-dev libboost-regex-dev \
  libyaml-cpp-dev

sudo apt install -y fcitx5 fcitx5-rime fcitx5-config-qt
```

`darts`、`libx11-dev`、`libgoogle-glog-dev` 是必要的，但 `librime-dev` 不會自動幫你帶進來。接著確認系統的 librime 支援外掛（必須至少印出一行）：

```bash
TRIPLET=$(dpkg-architecture -qDEB_HOST_MULTIARCH)   # x86_64-linux-gnu、aarch64-linux-gnu …
nm -D /usr/lib/$TRIPLET/librime.so.1 | grep PluginManager
```

然後編譯並安裝：

```bash
git clone https://github.com/rime/librime-predict.git ~/librime-predict
cd ~/librime-predict

g++ -shared -fPIC -std=c++17 -O2 \
  -I /usr/include -I src \
  $(pkg-config --cflags yaml-cpp 2>/dev/null) \
  src/predict_module.cc src/predict_db.cc src/predictor.cc \
  src/predict_translator.cc src/predict_engine.cc \
  -L /usr/lib/$TRIPLET -lrime \
  -o librime-predict.so

ldd librime-predict.so | grep rime      # 必須指向 /usr/lib/$TRIPLET/librime.so.1

sudo mkdir -p /usr/lib/$TRIPLET/rime-plugins
sudo cp librime-predict.so /usr/lib/$TRIPLET/rime-plugins/
```

> 一定要對著**系統的** `librime-dev` 編。版本對不上的話，外掛會載入失敗，而且是無聲無息地失敗。

### 3. 用 `.tsv` 重新編出 `.db`

**在 Debian 和 Ubuntu 上，現成的 `dist/*.db` 配這樣編出來的外掛是不能用的**——它會毫無怨言地載入，然後查不到任何東西，原因見[技術備註](#技術備註)。請改用 `src/` 裡的純文字源自行編庫，而 `build_predict` 要用跟外掛完全相同的方式編譯：

```bash
cd ~/librime-predict

g++ -std=c++17 -O2 \
  -I /usr/include -I src \
  $(pkg-config --cflags yaml-cpp 2>/dev/null) \
  tools/build_predict.cc \
  src/predict_module.cc src/predict_db.cc src/predictor.cc \
  src/predict_translator.cc src/predict_engine.cc \
  -L /usr/lib/$TRIPLET \
  -lrime -lleveldb -lmarisa -lopencc -lglog \
  -o build_predict

# 挑你要的版本：predict-zhs.tsv / predict-zht.tsv / predict-merged.tsv
./build_predict ~/.local/share/fcitx5/rime/predict.db < /path/to/rime-predict-zh/src/predict-zht.tsv
```

成功時會印出 `created: …/predict.db`，而且沒有 `E...` 開頭的行。同一頭字底下的行序會被保留，所以候選順序跟現成檔案一樣。

接著回到[快速使用](#快速使用)第 2 步，最後重啟輸入法：

```bash
fcitx5-remote -r      # 或：killall fcitx5; fcitx5 -d
```

若還是沒反應，在 `default.custom.yaml` 裡把 log 等級調高（`patch: {'logger/level': 3}`），重新部署後在 `~/.local/share/fcitx5/rime/rime.*.log` 裡找 `predict` 相關的行。

### 4. 可選：讓現成的 `.db` 直接能用——**未經實測**

第 3 步之所以必要，純粹是因為編譯時抓到的是哪一份 `darts.h`。如果改成對著 **librime 自己的** `darts.h` 編譯外掛，`dist/` 裡的檔案理論上就能像在小狼毫、鼠鬚管上一樣直接載入，不必重編：

```bash
mkdir -p ~/rime-darts
curl -fsSL -o ~/rime-darts/darts.h \
  https://raw.githubusercontent.com/rime/librime/master/include/darts.h
```

然後在上面兩條 g++ 指令裡，把 `-I ~/rime-darts` 放在 include 路徑的**最前面**——要排在 `-I /usr/include` 之前，否則會被它蓋過去。（librime 那份 `darts.h` 從 1.10.0 到 master 逐位元組相同，所以從哪個分支抓都一樣。）

> **這條路是從原始碼推導出來的，目前沒有任何人實測過。** 已驗證的做法是第 3 步。如果你試了——不管成功還是失敗——歡迎到[討論串 #2174](https://github.com/orgs/rime/discussions/2174) 回報一聲。

### 5. librime 升級之後

自行編譯的外掛跟編譯時所用的 librime 是綁在一起的。當發行版升級 librime 時（Debian 13 與 Ubuntu 25.10 是 1.13.1，Debian forky 與 Ubuntu 26.04 以後已經是 1.16–1.17），請對著新的 `librime-dev` 重新編譯 `librime-predict.so`。若之後聯想失效，就連 `.db` 一起重編，用同一批重編出來的 `build_predict`。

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

> `build_predict` 需連結 librime，Windows 本機搭這套較麻煩，走 Linux 環境最省事。但請務必在 **librime 原始碼樹內**編譯它——clone [librime](https://github.com/rime/librime)，把 `librime-predict` 放到 `plugins/predict`——這樣它用到的才是 librime 自己的 `darts.h`。若拿發行版 `darts` 套件編出來的 `build_predict` 產生 `.db`，那份 `.db` 在小狼毫、鼠鬚管上會載入成功卻一個候選都不出。詳見[技術備註](#技術備註)。

---

## 技術備註

- **顯示順序 = db 儲存行序，不按 weight 重排。** `librime-predict` 取候選是從庫裡順序讀到 `max_candidates` 截斷；所以「常用詞排前面」是靠**生成 TSV 時的行序**實現的，`weight` 欄只作記錄。
- **純繁版覆蓋 88.5%**（低於簡體 99.1%）：rime-ice 詞庫是簡體導向，少數台灣用語經 t2s 轉簡後對不上（如 愛滋病→爱滋病、阿茨海默症），這些詞拿不到詞頻、排在該頭字常用詞之後，但仍在候選裡。常用詞（問題、我們、愛情 …）全部轉換正確、排序無誤。
- **合併版同形頭**會在尾部拖幾個繁體陪跑候選，沉在 `max_candidates` 末端，簡體輸入基本無感。
- **librime 版本。** 這些 `.db` 是用 librime 1.10 的 `build_predict` 編的，日常運行於小狼毫 0.17.4（librime 1.13.1）與鼠鬚管 1.1.2。`Rime::Predict/1.0` 的結構自 2023 年 10 月起沒有變過——`librime-predict` 最後一次改動 `predict_db.h` 是 2024 年 2 月，用今天的定義仍能完整解析這些檔案。要注意載入器只檢查 `Rime::Predict/` 這個**前綴**，所以將來若真的改了格式，它不會大聲拒絕，而是表現為「沒有候選」。
- **必須保持 `simplification` 關**（default「漢字」），否則會強制全轉簡，破壞簡繁雙向取字。（此項屬方案設定，與 `predict.db` 無關，一併記此備忘。）

### `.db` 究竟是什麼，以及它什麼時候可以通用

一份 `predict.db` 是三樣東西的記憶體映射映像：

1. librime `MappedFile` 的 metadata——用的是 32-bit **相對**偏移，所以不依賴產生它的機器的指標大小；
2. 一個 **Darts 雙數組**，把每個頭字對應到它那串候選的偏移；
3. 一個 **marisa** string table，存放候選的文字。

撇開位元組序不談，真正決定相容性的是：**`build_predict` 和外掛是對著哪一份 `darts.h` 編譯的**。

- librime 自己帶了一份 `include/darts.h`，那是 **darts-clone**，每個 unit **4 bytes**。這個檔案在 librime 1.10.0、1.13.1、1.17.0 與 master 逐位元組完全相同，所以所有官方組建彼此一致，也跟本 repo 的 `.db` 一致。
- Debian 和 Ubuntu 的 `darts` 套件裝在 `/usr/include/darts.h` 的卻是**另一套實作**——Taku Kudo 的原版 Darts，每個 unit **8 bytes**。兩者類別名稱相同、方法也相同，所以程式碼對著任何一份都能順利編譯。

而 metadata 記錄的 trie 大小是**單位數（units）**、不是位元組數，載入器也從不驗證它。於是兩邊對不上的時候，詞庫會「載入成功」、每一次查詢都落空，最後就是沒有候選、也沒有錯誤訊息。這正是 Debian / Ubuntu 上發生的事：`librime-dev` 沒有安裝 librime 的 `darts.h`，但它安裝的 `rime/dict/prism.h` 又 `#include <darts.h>`——所以在原始碼樹外編譯外掛時，抓到的是系統 `darts` 套件那一份。至於在 librime 原始碼樹**內**編譯外掛的發行版（Arch、Fedora、Alpine），拿到的是 darts-clone，不受影響。

---

## 致謝 / 來源

本專案站在許多人的工作之上。誠摯感謝：

- **[chinesecj.com（倉頡之友）](https://chinesecj.com)** — 原始中文聯想詞庫（`jtlx.txt` / `ftlx.txt`），是本詞庫的骨幹。
- **[iDvel/rime-ice（霧凇拼音）](https://github.com/iDvel/rime-ice)** — 詞頻資料來自 `cn_dicts/base.dict.yaml`，用於接續排序。
- **[rime/librime-predict](https://github.com/rime/librime-predict)** — 預測引擎及編譯 `.db` 的 `build_predict` 工具。
- **[RIME / librime](https://rime.im)** — 底層輸入法引擎。
- **[OpenCC](https://github.com/BYVoid/OpenCC)** — 簡繁轉換（`t2s`）。
- **[Hunt-hash7](https://github.com/Hunt-hash7)** — 摸索並實測出[在 Linux 上使用](#在-linux-上使用)一節的整套 Debian 13 + Fcitx 5 步驟。

若你再分發或基於本作品二次開發，請保留此致謝。

---

## 授權

依 **GNU General Public License v3.0** 發布（見 [LICENSE](LICENSE)），沿用本作品所衍生之上游 rime-ice 詞頻資料的授權條款。

上游聯想詞庫來自 **倉頡平台 2022**（chinesecj.com）。其作者在官方論壇聲明，平台及碼表「完全免費、公開，歡迎大家齊來推廣倉頡」（[出處](https://www.chinesecj.com/forum/forum.php?mod=viewthread&tid=195320)）。本項目據此精神再分發 `raw/` 詞庫並註明來源。底層倉頡輸入法本身無專利限制——朱邦復先生已放棄專利、允許自由使用與修改。同類項目 [Jackchows/Cangjie5](https://github.com/Jackchows/Cangjie5)（同樣衍生自倉頡平台碼表）採用相同做法。

---

*最後更新：2026-09-20*
