# Part 5 結果の記録

# Pythonプログラミング入門：設定を1か所にまとめ、1つの実行ファイルから全体を回す

**散らばった設定を1か所にまとめ、全体を1つの実行ファイルから回し、結果を1つの表に記録する**流れを学びます。

Part 4では、4つのデータに、4つのスクリプトと、4つのPNGを作りました。基準の値は、スクリプトの中に4か所書かれています。基準を変えるたびに4つのファイルを開き直す必要があります。結果も、どのPNGがどの条件か、ファイル名を見ないと分かりません。

今回は、基準の値を `config.json` にまとめ、解析の入口を `run.py` 1つにします。`run.py` が4つの解析を読み込み、結果を `runs.csv` に1行ずつ記録します。そのうえで、全体が正しく揃っているかを確かめます。

## 今回の目標

- 基準の値とデータのパスを **`src/config.json` にまとめ**、解析から読み込める。
- 解析を **`analyses/run.py` から1回の実行で回せる**。
- 結果を **`outputs/runs.csv` に記録し**、同じ実行を繰り返しても行が増えないことを確かめる。
- **`>` と `>>`** の違いを使い分けられる。
- 出力の数が期待どおりかを、`find` と `wc -l` で点検できる。
- 仕様（`docs/specification.md`）と次の課題（`docs/issues.md`）を書ける。

### 進め方

Part 4と同じノートブックで、Colabのターミナルを開きます。`cd /content/survey_project` を実行し、`pwd` の表示が `/content/survey_project` になることを確認してから始めてください。

ランタイムを再接続してフォルダが消えている場合は、Part 4の手順でもう一度作ってください。

ファイルの作成と編集は、Part 4と同じく、左のフォルダ一覧から行います。

---

## 1. 設定を `src/config.json` にまとめる

### なぜ必要か

Part 4の4つのスクリプトには、`DATA_PATH`、`X_COL`、`Y_COL`、`THRESHOLD` がそれぞれ書かれています。基準を3つ試したいときは、4つのファイルを開き、同じ作業を12回繰り返すことになります。

設定を1か所にまとめれば、直すべき場所は1つです。

### 使い方

ターミナルで、`src/` フォルダと設定ファイルを作ります。

```bash
mkdir src
touch src/config.json
ls src
```

実行結果：

```text
config.json
```

左のフォルダ一覧から `src/config.json` をダブルクリックして開き、次の内容を貼り付けます。

```json
{
  "survey": {
    "data_path": "data/survey_responses.csv",
    "x_col": "age",
    "y_col": "satisfaction",
    "thresholds": [30, 35, 40]
  },
  "shop": {
    "data_path": "data/shop_sales.csv",
    "x_col": "temperature",
    "y_col": "sales",
    "thresholds": [20, 25, 30]
  },
  "fishing": {
    "data_path": "data/fishing_catch.csv",
    "x_col": "water_temp",
    "y_col": "catch_kg",
    "thresholds": [16, 18, 20]
  },
  "study": {
    "data_path": "data/study_scores.csv",
    "x_col": "study_hours",
    "y_col": "score",
    "thresholds": [2, 3, 4]
  }
}
```

JSONは、Part 1の辞書と同じく、`"キー": 値` の組で書きます。`{ }` の中に、データの名前（`survey` など）ごとの設定が並びます。

`"thresholds"` は**リスト**です。`[30, 35, 40]` のように、基準を複数書けます。解析はこのリストを1つずつ取り出して、基準ごとに結果を作ります。

設定が正しく書けたか確認します。

```bash
cat src/config.json
```

---

## 2. 解析を、設定を受け取る関数にする

### なぜ必要か

解析のスクリプトは、データごとに1つずつ作ります。ただし、中身は同じです。違うのは、どのデータを使うか、どの名前で保存するかだけです。その2つを**外から受け取る**形にすると、同じ中身を何度も書かずに済みます。

`run.py` から呼べるように、解析は **`run` という関数**にまとめます。関数は、データ名と設定を受け取り、`runs.csv` に書く行をリストで返します。

### 使い方

`analyses/survey_scatter.py` を、次のコードで置き換えます。左のフォルダ一覧から開き、中身をすべて消してから貼り付けてください。

```python
import pandas as pd
import matplotlib.pyplot as plt


def run(name, config):
    """1つのデータを解析し、PNGを保存して、runs.csv に書く行のリストを返す"""
    x_col = config["x_col"]
    y_col = config["y_col"]
    df = pd.read_csv(config["data_path"])
    rows = []

    for threshold in config["thresholds"]:
        high = df[df[x_col] >= threshold]
        low = df[df[x_col] < threshold]

        plt.figure(figsize=(8, 6))
        plt.scatter(high[x_col], high[y_col], color="red", label=f"{x_col} >= {threshold}", alpha=0.7)
        plt.scatter(low[x_col], low[y_col], color="blue", label=f"{x_col} < {threshold}", alpha=0.7)
        plt.xlabel(x_col)
        plt.ylabel(y_col)
        plt.legend()
        plt.savefig(f"outputs/{name}/{name}_scatter_th{threshold}.png", dpi=100, bbox_inches="tight")
        plt.close()

        rows.append(f"{name},{threshold},{len(high)},{round(high[y_col].mean(), 3)},{len(low)},{round(low[y_col].mean(), 3)}\n")

    return rows
```

書き換えた部分は次のとおりです。

| 行 | 役割 |
|---|---|
| `def run(name, config):` | 名前と設定を外から受け取る。`run.py` がこの関数を呼ぶ |
| `config["data_path"]` など | `config.json` の項目から、パスや列名を読む |
| `for threshold in config["thresholds"]:` | 基準のリストを1つずつ取り出して、繰り返す |
| `rows.append(...)` | 結果の表に書く1行を、ファイルに書かずにリストへ入れる |
| `return rows` | 行のリストを `run.py` に返す |

ファイルへの書き込みは、この関数では行いません。書き込みは、`run.py` が1か所で行います。

### 残りの3つを、コピーして作る

Part 4と同じように、`cp` で3つ複製します。

```bash
cp analyses/survey_scatter.py analyses/shop_scatter.py
cp analyses/survey_scatter.py analyses/fishing_scatter.py
cp analyses/survey_scatter.py analyses/study_scatter.py
```

4つのファイルの中身は**同じで構いません**。どのデータを解析するかは、`run.py` が渡す名前と設定で決まります。そのため、コピーしたファイルを書き換える必要はありません。

---

## 3. `run.py` で全部を1回の実行で回し、結果を `runs.csv` に記録する

### なぜ必要か

4つの解析を、1つずつ実行する必要はありません。`run.py` を1つ作り、そこから4つの解析を呼べば、1回の実行で全部が回ります。`runs.csv` の書き込みも `run.py` の1か所にまとめるので、何回実行しても、表が二重になりにくくなります。

### 使い方

`analyses/` の中に、`run.py` を作ります。

```bash
touch analyses/run.py
ls analyses
```

実行結果：

```text
fishing_scatter.py  run.py  shop_scatter.py  study_scatter.py  survey_scatter.py
```

左のフォルダ一覧から `analyses/run.py` を開き、次のコードを貼り付けます。

```python
import json

from survey_scatter import run as run_survey
from shop_scatter import run as run_shop
from fishing_scatter import run as run_fishing
from study_scatter import run as run_study

with open("src/config.json", encoding="utf-8") as f:
    config = json.load(f)

# (config.json の項目名, その解析の run 関数) の組
jobs = [
    ("survey", run_survey),
    ("shop", run_shop),
    ("fishing", run_fishing),
    ("study", run_study),
]

# runs.csv は、この実行で1回だけ作り直す
with open("outputs/runs.csv", "w", encoding="utf-8") as f:
    f.write("dataset,threshold,n_high,mean_high,n_low,mean_low\n")
    for name, run in jobs:
        for row in run(name, config[name]):
            f.write(row)
```

書き換えた部分は次のとおりです。

| 行 | 役割 |
|---|---|
| `from survey_scatter import run as run_survey` | 解析のファイルを読み込み、その `run` 関数に名前を付ける |
| `config = json.load(f)` | `config.json` を1回だけ読む |
| `jobs = [...]` | データの名前と、対応する解析を1つの表にまとめる |
| `open("outputs/runs.csv", "w")` | 表を**新しく作る**。実行のたびに作り直す |
| `run(name, config[name])` | 項目名と設定を渡して、解析を1つ実行する |

`"w"` は「書き込み（write）」の指定です。ファイルがあれば中身を消して、新しく書きます。

`run.py` は、`analyses/` の中にあるファイルと同じフォルダにあります。そのため、`from survey_scatter import ...` と書くだけで読み込めます。

### 実行する

`run.py` は、`survey_project` のフォルダで実行します。設定ファイルの `src/config.json` や、出力先の `outputs/` は、このフォルダからの相対パスで書いてあるためです。

```bash
pwd
python analyses/run.py
ls outputs/*
```

`pwd` の表示が `/content/survey_project` であることを確かめてから、`python analyses/run.py` を実行します。

`ls outputs/*` の結果は次のとおりです（一部を省略）。

```text
outputs/fishing:
fishing_scatter_th16.png  fishing_scatter_th18.png  fishing_scatter_th20.png
outputs/shop:
shop_scatter_th20.png  shop_scatter_th25.png  shop_scatter_th30.png
outputs/study:
study_scatter_th2.png  study_scatter_th3.png  study_scatter_th4.png
outputs/survey:
survey_scatter_th30.png  survey_scatter_th35.png  survey_scatter_th40.png
```

Part 4の4枚が、12枚に増えました。

`runs.csv` の中身を見ます。

```bash
cat outputs/runs.csv
```

実行結果：

```text
dataset,threshold,n_high,mean_high,n_low,mean_low
survey,30,10,3.8,10,2.2
survey,35,9,3.889,11,2.273
survey,40,7,4.0,13,2.462
shop,20,12,77.75,8,37.5
shop,25,9,85.889,11,41.818
shop,30,4,94.5,16,53.438
fishing,16,14,188.571,6,94.167
fishing,18,11,210.0,9,99.444
fishing,20,7,222.143,13,126.923
study,2,15,69.467,5,42.0
study,3,12,73.75,8,45.875
study,4,9,78.0,11,50.0
```

1行が、1つの基準の結果に対応します。データ名、基準、基準以上の件数と平均、基準未満の件数と平均が並んでいます。PNGの名前と、この表の行は、データ名と基準で対応しています。

---

## 4. 全体が正しく揃っているか点検する

### なぜ必要か

複数のデータを扱うと、**「作られるはずのものが揃っているか」**を確認しないと、欠けたまま気づかないことがあります。Part 2の「偽の成功」と同じで、エラーが出なくても、件数が足りないことはあります。

### 使い方

点検は、期待する数と、実際の数を比べることから始めます。

| 確認すること | コマンド | 期待する結果 |
|---|---|---|
| PNGの枚数 | `find outputs -name "*.png" \| wc -l` | `12` |
| 表の行数（見出しを含む） | `wc -l outputs/runs.csv` | `13` |
| 特定のデータの結果 | `grep shop outputs/runs.csv` | `shop` の3行 |
| 特定の基準の画像 | `ls outputs/*/ \| grep th30` | `survey_scatter_th30.png` など |

`find outputs -name "*.png" | wc -l` の `|` は、左のコマンドの結果を右のコマンドに渡す指定です。`wc -l` は、行数を数えます。

```bash
find outputs -name "*.png" | wc -l
wc -l outputs/runs.csv
grep shop outputs/runs.csv
```

実行結果：

```text
12
13 outputs/runs.csv
shop,20,12,77.75,8,37.5
shop,25,9,85.889,11,41.818
shop,30,4,94.5,16,53.438
```

Part 4の課題で、基準を35・28・20・4にして作った画像が残っている場合は、PNGの枚数が12より多くなります。その差が、残っているファイルの数です。**数が合わないときは、どのファイルが余分かを探します。**

### 演習1：同じ実行を2回すると、どうなるか

`run.py` は実行のたびに `runs.csv` を作り直すので、2回実行しても行は増えないはずです。確かめます。

1. `python analyses/run.py` をもう1回実行する。
2. `wc -l outputs/runs.csv` を実行する。

`13` のままであれば、表は二重になっていません。`runs.csv` の書き込みを `run.py` の1か所にまとめた効果です。

### 演習2：`>` と `>>` の違いを確かめる

`run.py` は `"w"`（作り直し）で書いています。シェルの `>` と `>>` でも、同じ違いが起きます。

1. `cp -r outputs outputs_backup` を実行し、今の `outputs` の控えを作る。
2. `echo "survey,30,1,1,1,1" >> outputs/runs.csv` を実行する。
3. `wc -l outputs/runs.csv` を実行する。

`14` になれば、`>>` は末尾に**追記**しています。`tail -n 1 outputs/runs.csv` で、末尾に1行足されたことを確認してください。

4. `echo "dataset,threshold,n_high,mean_high,n_low,mean_low" > outputs/runs.csv` を実行する。
5. `cat outputs/runs.csv` を実行する。

1行だけになれば、`>` は**中身を置き換え**ています。最後に、`python analyses/run.py` をもう一度実行し、`wc -l` が `13` に戻ることを確かめてください。

`>>` は、手で行を足すときに便利ですが、同じ実行を繰り返すと行が重なります。結果を残すときは、**どの実行の行かを確かめ、必要なら表を作り直す**習慣が大切です。

---

## 5. 控えを残し、文章を書く

### なぜ必要か

数字だけでは、データの列の意味や、次に何を調べるかは分かりません。一方で、数字を文章に書き写すと、直したときに食い違います。数字は `runs.csv` を正とし、文章は仕様と課題だけに絞ります。

### 使い方

`cp` と `mv` は、Part 4 の `cp` と同じ要領で使えます。

| コマンド | 役割 |
|---|---|
| `cp コピー元 コピー先` | ファイルを複製する。フォルダごとは `cp -r` |
| `mv 移動元 移動先` | ファイルを移動する。名前の変更にも使う |

今の `outputs_backup` のような控えは、消さずに残します。不要になったら、`mv` で別の場所へ移します。

```bash
mkdir docs
touch docs/specification.md
touch docs/issues.md
touch README.md
```

左のフォルダ一覧から各ファイルを開き、次のとおり貼り付けます。

#### docs/specification.md

```markdown
# データ仕様

教材用のモックデータです。単位は説明のための仮定です。

| ファイル | 内容 | 横軸（X） | 縦軸（Y） | 行数 |
|---|---|---|---|---|
| `data/survey_responses.csv` | アンケート | `age`（満年齢） | `satisfaction`（1不満〜5満足） | 20 |
| `data/shop_sales.csv` | 店舗の日次売上 | `temperature`（気温、℃） | `sales`（売上、千円） | 20 |
| `data/fishing_catch.csv` | 出漁ごとの漁獲 | `water_temp`（水温、℃） | `catch_kg`（漁獲量、kg） | 20 |
| `data/study_scores.csv` | 学習時間と得点 | `study_hours`（時間） | `score`（得点） | 20 |

基準（`thresholds`）は `src/config.json` に書きます。数値の結果は `outputs/runs.csv` を参照してください。
```

#### docs/issues.md

```markdown
# 調べること

- [Issue-1] 完了: アンケートで、年齢の基準を30・35・40に変えて満足度を比べる
- [Issue-2] 完了: 店舗の売上を、気温の基準を変えて比べる
- [Issue-3] 未着手: 漁獲は、水温の基準を何度にすると差がはっきりするかを決める
```

#### README.md

````markdown
# 複数データの散布図（survey_project）

## フォルダ

- `data/`: 生データ（編集しない）
- `src/config.json`: データのパスと、基準の値
- `analyses/`: 解析スクリプト（データごとに1つ）と、実行用の `run.py`
- `outputs/`: 結果（PNG と `runs.csv`）
- `docs/`: データ仕様と、次に調べること

## 実行方法

`survey_project` で実行する。

```bash
python analyses/run.py
```
````

`README.md` は、フォルダの役割と実行方法を書いておくファイルです。あとから見る人が、最初に読みます。

---

## 6. まとめ

今回のゼミでは、Part 4の4つのデータに対する解析を、設定と1つの実行ファイルと記録と点検で管理しました。

| 学んだこと | 役割 | 今回使ったもの |
|---|---|---|
| 設定の集約 | 基準とパスを1か所で管理する | `src/config.json` |
| 関数にまとめる | 解析は、名前と設定を受け取って結果を返す | `def run(name, config):` |
| 実行の入口を1つにする | 全データを `run.py` から1回で回す | `analyses/run.py`、`import`、`jobs` |
| 結果の記録 | 表は実行のたびに作り直す | `outputs/runs.csv`、`"w"`、`>`、`>>` |
| 点検 | 期待する数と実際の数を比べる | `find`、`wc -l`、`grep` |
| 控え | 変える前の状態を残す | `cp -r`、`mv` |
| 文章 | 数字ではなく、意味と課題を残す | `docs/specification.md`、`docs/issues.md`、`README.md` |

結果を見返すときは、次の順でファイルを開きます。

- 元データは `data/`。
- 試した条件は `src/config.json`。
- 解析と実行の流れは `analyses/`（入口は `analyses/run.py`）。
- 結果の数値は `outputs/runs.csv`。
- 画像は `outputs/データ名/`。
- 列の意味と次の課題は `docs/`。

---

## ゼミ後の課題

5つ目のデータを追加してください。

1. 自分で作った、または教材で用意した CSV（列は `id` と、X、Y の2列以上）を `data/` に置く。
2. `src/config.json` に、新しい項目を1つ足す。`data_path`、`x_col`、`y_col`、`thresholds` を書く。
3. `cp analyses/survey_scatter.py analyses/新しい名前_scatter.py` で複製する。ファイル名は、Python で読み込めるように英字（例: `energy_scatter.py`）にする。
4. `run.py` に2か所足す。1つは `from 新しい名前_scatter import run as run_新しい名前` の行、もう1つは `jobs` の中の `("新しい項目名", run_新しい名前),` の行。
5. `python analyses/run.py` を実行し、新しいデータの行が `runs.csv` に増えたか確かめる。

確認項目は次のとおりです。

- 新しい設定と、新しいファイルを足して、`run.py` に2行足しただけで済んだか。
- `runs.csv` に、新しいデータの行が増えたか。
- `docs/issues.md` の `[Issue-3]` を完了に変え、分からなかったことを `[Issue-4]` として1つ足したか。

5つ目を足すとき、どこを直したかを数えてください。直すべき行数が少ないほど、設定を1か所にまとめ、実行の入口を1つにした効果が出ています。
