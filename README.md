# ML-Engineering-Lab

Pythonとscikit-learnを中心に、データ前処理からモデルの学習・評価・保存までを学ぶJupyter Notebook集です。全12 Chapterに83本のNotebookを収録しています。

## Chapter一覧

| Chapter | 主な内容 | Notebook数 |
|---|---|---:|
| [01](folder01/notebooks/) | NumPy、Irisデータセット、機械学習の基礎 | 9 |
| [02](folder02/notebooks/) | 前処理、特徴量変換、パイプライン | 9 |
| [03](folder03/notebooks/) | PCA、SVD、t-SNEなどの次元削減 | 7 |
| [04](folder04/notebooks/) | 線形回帰と正則化 | 7 |
| [05](folder05/notebooks/) | ロジスティック回帰、分類しきい値、ROC | 8 |
| [06](folder06/notebooks/) | クラスタリング、混合モデル、近傍法 | 9 |
| [07](folder07/notebooks/) | 交差検証、モデル選択、評価、モデル保存 | 14 |
| [08](folder08/notebooks/) | サポートベクターマシンによる分類と回帰 | 4 |
| [09](folder09/notebooks/) | 決定木、ランダムフォレスト、アンサンブル | 10 |
| [10](folder10/notebooks/) | 確率的勾配降下法と文書分類 | 2 |
| [11](folder11/notebooks/) | パーセプトロン、ニューラルネットワーク、スタッキング | 3 |
| [12](folder12/notebooks/) | カスタム推定器 | 1 |
| **合計** | | **83** |

## ローカルで開く

Pythonを利用できる環境で、リポジトリのルートから以下を実行します。Windows PowerShellでの例です。

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyterlab
```

JupyterLabのファイルブラウザーから、目的のChapterの `notebooks/` を開きます。依存パッケージの固定バージョンは `requirements.txt` に記載しています。新規環境での依存導入と全Notebookの実行互換性は検証していません。

## Notebookを実行する際の注意

- 一部のNotebookは、UCI、GitHub Raw、OpenML、またはscikit-learnのデータ取得機能を利用します。取得済みデータの有無によってインターネット接続が必要です。
- Chapter 06の画像量子化例は、Notebookと同じディレクトリにある `headshot.jpg` を相対パスで参照します。
- モデル保存の例は `*.clf` や `*.save` をローカルに生成します。PickleやJoblibで再読込する場合は、教材内で自分が生成したファイルを使用してください。
- Chapter 02の `2-4` の最終セルは、疎行列に負のしきい値を指定すると `ValueError` が発生することを示します。
- Chapter 04の `4-3`、`4-4`、`4-5` は見出しのみです。

## 静的レビュー

Git管理下のNotebook 83本は、JSON解析と `nbformat.validate` による構造検証に合格しました。コードセルは664、Markdownセルは105です。レビューはファイルの静的調査で、Notebookの再実行は行っていません。

## 出典・ライセンス

本リポジトリのNotebookは、Julian Avila、Trent Hauck 著
『scikit-learn Cookbook, Second Edition』（Packt Publishing、2017年11月、
ISBN 978-1-78728-638-2）のサンプルコードを参照しています。
一部の例では、データ取得先やコードを変更しています。

- [書籍情報（Packt）](https://www.packtpub.com/en-EC/product/scikit-learn-cookbook-second-edition-9781787286382)
- [公式サンプルコード](https://github.com/PacktPublishing/scikit-learn-Cookbook-Second-Edition)
- [公式サンプルコードのMIT License（Copyright (c) 2017 Packt）](https://github.com/PacktPublishing/scikit-learn-Cookbook-Second-Edition/blob/master/LICENSE)
<<<<<<< HEAD

公式サンプルコードのコピーまたは実質的な部分を再配布する場合は、上流の著作権表示と許諾文を含める必要があります。外部データセットの利用条件は、各配布元を参照してください。
=======
- [同梱のMIT License（Packt公式サンプルコード）](LICENSES/Packt-scikit-learn-Cookbook-Second-Edition.txt)

公式サンプルコードのコピーまたは実質的な部分を再配布する場合は、上流の著作権表示と許諾文を含める必要があります。外部データセットの利用条件は、各配布元を参照してください。
>>>>>>> 166b879 (docs: include Packt MIT license and link it from README)
