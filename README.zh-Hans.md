# rime-predict-zh

[English](README.md) · [繁體中文](README.zh-Hant.md) · **简体中文**

**RIME** 输入法的上屏联想词库 — 简体 / 繁体 / 简繁合并。

打完一个字或词上屏后，候选区会自动给出**下一个常用字 / 词**——打「我」出「们」、打「問」出「題」。此功能适用于**任何中文 RIME 方案**（仓颉、拼音、五笔、注音……），并非绑定某一种输入法。

文件为 `Rime::Predict/1.0` 格式的二进制词库，由官方 [`librime-predict`](https://github.com/rime/librime-predict) 插件读取。

> 下方配置示例使用仓颉五代（Cangjie5_SC）仅为演示。词库本身与方案无关——拼音等方案用法完全相同。

---

## 前提

这些文件只是**数据**，本身不会做任何事——它们要由 `librime-predict` 插件来读取，而这个插件必须存在于你的 RIME 发行版里。没有插件时，RIME 会直接跳过 predictor：打字一切正常，就是没有联想，也不会有任何错误提示。（Rime 的 log 会记一行 `error creating processor: 'predictor'`。）

| 平台 | `librime-predict` | 现成的 `dist/*.db` |
|---|---|---|
| **Windows** — 小狼毫 Weasel 官方安装包 | 内建 | 可用 |
| **macOS** — 鼠须管 Squirrel 官方安装包 / `brew install --cask squirrel-app` | 内建 | 可用 |
| **Arch Linux** — `librime` | 内建 | 推断可用，未实测 |
| **Fedora** — `librime-predict` | 独立包 | 推断可用，未实测 |
| **Alpine** — `librime-plugin-predict` | 独立包 | 推断可用，未实测 |
| **Debian / Ubuntu** | **没有打包** | **需要额外处理——见[在 Linux 上使用](#在-linux-上使用)** |

*查核日期 2026-09-20。* 小狼毫与鼠须管的「内建」，是指它们的安装包所带的 librime 二进制由 librime 官方 release CI 产生，而该 CI 的插件清单包含 `rime/librime-predict`；这两个平台是作者日常实际使用的环境（Weasel 0.17.4 / librime 1.13.1、Squirrel 1.1.2）。「推断可用」是指该发行版在 librime 源码树**内**编译这个插件——这正是现成 `.db` 能兼容的关键，见[技术备注](#技术备注)——但目前还没有人回报实测结果。Debian 与 Ubuntu 只打包了 `charcode`、`lua`、`octagram` 三个插件。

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

1. 从 `dist/` 选一个 `.db`，复制进 RIME 的**用户目录**，重命名为 `predict.db`——或保留原名，在第 2 步用 `predictor/db` 直接指定。

   | 发行版 | 用户目录 |
   |---|---|
   | 小狼毫 Weasel（Windows） | `%APPDATA%\Rime\` |
   | 鼠须管 Squirrel（macOS） | `~/Library/Rime/` |
   | fcitx5-rime（Linux） | `~/.local/share/fcitx5/rime/` |
   | ibus-rime（Linux） | `~/.config/ibus/rime/` |

   > `~/.config/fcitx/rime/` 是 **Fcitx 4** 的目录，Fcitx 5 不会读。

2. 建立一份以你的方案命名的 patch 文件来启用 predictor。**文件名必须是 `<schema_id>.custom.yaml`**——`schema_id` 来自方案本身，不一定等于 `.schema.yaml` 的文件名，也不一定等于菜单上显示的名称。查法：

   ```bash
   grep -H schema_id ~/.local/share/fcitx5/rime/*.schema.yaml   # Linux（fcitx5）
   ```
   ```powershell
   Select-String -Path "$env:APPDATA\Rime\*.schema.yaml" -Pattern schema_id   # Windows
   ```

   举例：[cangjie-system/rime-cangjie-integrated](https://github.com/cangjie-system/rime-cangjie-integrated) 的仓颉三代方案声明的是 `schema_id: cangjie`，所以它的 patch 文件要叫 `cangjie.custom.yaml`，**而不是** `cangjie3.custom.yaml`。下面示例用的是 `cangjie5_sc.custom.yaml`。

   ```yaml
   patch:
     "engine/processors/@before 0": predictor
     "engine/translators/@before 0": predict_translator
     "switches/+":
       - { name: prediction, states: [ 关闭预测, 开启预测 ], reset: 1 }
     predictor:
       db: predict.db          # 想直接指定某一版，改成 predict-zht.db 等即可
       max_candidates: 6
   ```

   若该文件已经存在，请把上面这些项**合并**进它原有的 `patch:` 区块——不要再加第二行 `patch:`，也不要整个覆盖掉。

3. 从托盘菜单「重新部署」（Linux 则是重启输入法，例如 `fcitx5-remote -r`）。打个「我」，候选区应弹出 `我们 · 我见 · 我行我素 …`。

上面这份 patch 是启用联想的**最小配置**，对任何方案都安全。另有一份加了注释、并附上形码方案（仓颉等）几项可选偏好的完整示例：[`docs/example.custom.yaml`](docs/example.custom.yaml)。

**切换版本**（多个 `.db` 都丢进用户目录，改一行即可）：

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

## 联想不等于编码补全

有两个功能很容易混淆，而本 repo 提供的只是其中一个：

| | 作用 | 由谁提供 |
|---|---|---|
| **逐键提示**（编码补全） | 在你**还在打码的过程中**，把「编码以你已输入的码开头」的候选一并列出——仓颉打了「人」，就先提示「人月」「人金」…… 会出什么字 | 形码方案内建的 `table_translator`，默认开启。开关：`translator/enable_completion` |
| **上屏联想** | 在一个字或词**上屏之后**，给出下一个可能的字或词——上屏「我」，出「我们」 | `librime-predict` 加一份 `predict.db`，也就是**本 repo**。开关：`prediction` 这个 switch |

两者互不相干：`enable_completion` 不会影响联想，反之亦然。[`docs/example.custom.yaml`](docs/example.custom.yaml) 把逐键提示设为**开**（`translator/enable_completion: true`），这通常是学形码方案时想要的行为。若你只想看到所输入编码的精确匹配，把它改成 `false` 即可。

---

## 在 Linux 上使用

> **社区实测，非作者验证。** 我只在 Windows 和 macOS 上用过 RIME。本节的内容全部出自 [Hunt-hash7](https://github.com/Hunt-hash7) 在 **Debian 13（Trixie）+ Fcitx 5** 上的实测，步骤原文见 [rime/home 讨论串 #2174](https://github.com/orgs/rime/discussions/2174)，在此致谢。下面的包名与路径是 Debian / Ubuntu 专用；Arch、Fedora、Alpine 只要装[前提](#前提)那张表里列的插件包，然后照一般的[快速使用](#快速使用)做即可。

### 1. 先确认系统里有没有这个插件

```bash
ls /usr/lib/*/rime-plugins/
```

看得到 `librime-predict.so` 就没问题，回到[快速使用](#快速使用)即可。在 Debian 和 Ubuntu 上你只会看到 `librime-lua.so` 和 `librime-octagram.so`，因为 predict 插件没有被打包。

### 2. 对着系统的 librime 编译插件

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

`darts`、`libx11-dev`、`libgoogle-glog-dev` 是必要的，但 `librime-dev` 不会自动帮你带进来。接着确认系统的 librime 支持插件（必须至少打印出一行）：

```bash
TRIPLET=$(dpkg-architecture -qDEB_HOST_MULTIARCH)   # x86_64-linux-gnu、aarch64-linux-gnu …
nm -D /usr/lib/$TRIPLET/librime.so.1 | grep PluginManager
```

然后编译并安装：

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

ldd librime-predict.so | grep rime      # 必须指向 /usr/lib/$TRIPLET/librime.so.1

sudo mkdir -p /usr/lib/$TRIPLET/rime-plugins
sudo cp librime-predict.so /usr/lib/$TRIPLET/rime-plugins/
```

> 一定要对着**系统的** `librime-dev` 编。版本对不上的话，插件会加载失败，而且是无声无息地失败。

### 3. 用 `.tsv` 重新编出 `.db`

**在 Debian 和 Ubuntu 上，现成的 `dist/*.db` 配这样编出来的插件是不能用的**——它会毫无怨言地加载，然后查不到任何东西，原因见[技术备注](#技术备注)。请改用 `src/` 里的纯文本源自行编库，而 `build_predict` 要用跟插件完全相同的方式编译：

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

成功时会打印 `created: …/predict.db`，而且没有 `E...` 开头的行。同一头字底下的行序会被保留，所以候选顺序跟现成文件一样。

接着回到[快速使用](#快速使用)第 2 步，最后重启输入法：

```bash
fcitx5-remote -r      # 或：killall fcitx5; fcitx5 -d
```

若还是没反应，在 `default.custom.yaml` 里把 log 等级调高（`patch: {'logger/level': 3}`），重新部署后在 `~/.local/share/fcitx5/rime/rime.*.log` 里找 `predict` 相关的行。

### 4. 可选：让现成的 `.db` 直接能用——**未经实测**

第 3 步之所以必要，纯粹是因为编译时抓到的是哪一份 `darts.h`。如果改成对着 **librime 自己的** `darts.h` 编译插件，`dist/` 里的文件理论上就能像在小狼毫、鼠须管上一样直接加载，不必重编：

```bash
mkdir -p ~/rime-darts
curl -fsSL -o ~/rime-darts/darts.h \
  https://raw.githubusercontent.com/rime/librime/master/include/darts.h
```

然后在上面两条 g++ 命令里，把 `-I ~/rime-darts` 放在 include 路径的**最前面**——要排在 `-I /usr/include` 之前，否则会被它盖过去。（librime 那份 `darts.h` 从 1.10.0 到 master 逐字节相同，所以从哪个分支抓都一样。）

> **这条路是从源码推导出来的，目前没有任何人实测过。** 已验证的做法是第 3 步。如果你试了——不管成功还是失败——欢迎到[讨论串 #2174](https://github.com/orgs/rime/discussions/2174) 回报一声。

### 5. librime 升级之后

自行编译的插件跟编译时所用的 librime 是绑在一起的。当发行版升级 librime 时（Debian 13 与 Ubuntu 25.10 是 1.13.1，Debian forky 与 Ubuntu 26.04 以后已经是 1.16–1.17），请对着新的 `librime-dev` 重新编译 `librime-predict.so`。若之后联想失效，就连 `.db` 一起重编，用同一批重编出来的 `build_predict`。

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

> `build_predict` 需链接 librime，Windows 本机搭这套较麻烦，走 Linux 环境最省事。但请务必在 **librime 源码树内**编译它——clone [librime](https://github.com/rime/librime)，把 `librime-predict` 放到 `plugins/predict`——这样它用到的才是 librime 自己的 `darts.h`。若拿发行版 `darts` 包编出来的 `build_predict` 产生 `.db`，那份 `.db` 在小狼毫、鼠须管上会加载成功却一个候选都不出。详见[技术备注](#技术备注)。

---

## 技术备注

- **显示顺序 = db 存储行序，不按 weight 重排。** `librime-predict` 取候选是从库里顺序读到 `max_candidates` 截断；所以「常用词排前面」是靠**生成 TSV 时的行序**实现的，`weight` 列只作记录。
- **纯繁版覆盖 88.5%**（低于简体 99.1%）：rime-ice 词库是简体导向，少数台湾用语经 t2s 转简后对不上（如 愛滋病→爱滋病、阿茨海默症），这些词拿不到词频、排在该头字常用词之后，但仍在候选里。常用词（問題、我們、愛情 …）全部转换正确、排序无误。
- **合并版同形头**会在尾部拖几个繁体陪跑候选，沉在 `max_candidates` 末端，简体输入基本无感。
- **librime 版本。** 这些 `.db` 是用 librime 1.10 的 `build_predict` 编的，日常运行于小狼毫 0.17.4（librime 1.13.1）与鼠须管 1.1.2。`Rime::Predict/1.0` 的结构自 2023 年 10 月起没有变过——`librime-predict` 最后一次改动 `predict_db.h` 是 2024 年 2 月，用今天的定义仍能完整解析这些文件。要注意加载器只检查 `Rime::Predict/` 这个**前缀**，所以将来若真的改了格式，它不会大声拒绝，而是表现为「没有候选」。
- **必须保持 `simplification` 关**（default「漢字」），否则会强制全转简，破坏简繁双向取字。（此项属方案配置，与 `predict.db` 无关，一并记此备忘。）

### `.db` 究竟是什么，以及它什么时候可以通用

一份 `predict.db` 是三样东西的内存映射映像：

1. librime `MappedFile` 的 metadata——用的是 32-bit **相对**偏移，所以不依赖产生它的机器的指针大小；
2. 一个 **Darts 双数组**，把每个头字对应到它那串候选的偏移；
3. 一个 **marisa** string table，存放候选的文字。

撇开字节序不谈，真正决定兼容性的是：**`build_predict` 和插件是对着哪一份 `darts.h` 编译的**。

- librime 自己带了一份 `include/darts.h`，那是 **darts-clone**，每个 unit **4 bytes**。这个文件在 librime 1.10.0、1.13.1、1.17.0 与 master 逐字节完全相同，所以所有官方构建彼此一致，也跟本 repo 的 `.db` 一致。
- Debian 和 Ubuntu 的 `darts` 包装在 `/usr/include/darts.h` 的却是**另一套实现**——Taku Kudo 的原版 Darts，每个 unit **8 bytes**。两者类名相同、方法也相同，所以代码对着任何一份都能顺利编译。

而 metadata 记录的 trie 大小是**单位数（units）**、不是字节数，加载器也从不验证它。于是两边对不上的时候，词库会「加载成功」、每一次查询都落空，最后就是没有候选、也没有错误信息。这正是 Debian / Ubuntu 上发生的事：`librime-dev` 没有安装 librime 的 `darts.h`，但它安装的 `rime/dict/prism.h` 又 `#include <darts.h>`——所以在源码树外编译插件时，抓到的是系统 `darts` 包那一份。至于在 librime 源码树**内**编译插件的发行版（Arch、Fedora、Alpine），拿到的是 darts-clone，不受影响。

---

## 致谢 / 来源

本项目站在许多人的工作之上。诚挚感谢：

- **[chinesecj.com（倉頡之友）](https://chinesecj.com)** — 原始中文联想词库（`jtlx.txt` / `ftlx.txt`），是本词库的骨干。
- **[iDvel/rime-ice（雾凇拼音）](https://github.com/iDvel/rime-ice)** — 词频数据来自 `cn_dicts/base.dict.yaml`，用于接续排序。
- **[rime/librime-predict](https://github.com/rime/librime-predict)** — 预测引擎及编译 `.db` 的 `build_predict` 工具。
- **[RIME / librime](https://rime.im)** — 底层输入法引擎。
- **[OpenCC](https://github.com/BYVoid/OpenCC)** — 简繁转换（`t2s`）。
- **[Hunt-hash7](https://github.com/Hunt-hash7)** — 摸索并实测出[在 Linux 上使用](#在-linux-上使用)一节的整套 Debian 13 + Fcitx 5 步骤。

若你再分发或基于本作品二次开发，请保留此致谢。

---

## 授权

依 **GNU General Public License v3.0** 发布（见 [LICENSE](LICENSE)），沿用本作品所衍生之上游 rime-ice 词频数据的授权条款。

上游联想词库来自 **倉頡平台 2022**（chinesecj.com）。其作者在官方论坛声明，平台及码表「完全免費、公開，歡迎大家齊來推廣倉頡」（[出处](https://www.chinesecj.com/forum/forum.php?mod=viewthread&tid=195320)）。本项目据此精神再分发 `raw/` 词库并注明来源。底层仓颉输入法本身无专利限制——朱邦复先生已放弃专利、允许自由使用与修改。同类项目 [Jackchows/Cangjie5](https://github.com/Jackchows/Cangjie5)（同样衍生自仓颉平台码表）采用相同做法。

---

*最后更新：2026-09-20*
