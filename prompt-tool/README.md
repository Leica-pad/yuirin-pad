# 画像→プロンプト生成

画像を添付すると、画像生成用の**プロンプト**と**ネガティブプロンプト**を生成するツールです。

公開URL: https://leica-pad.github.io/yuirin-pad/prompt-tool/

- 添付枠は1つ、最大4枚まで（タップ選択／ドラッグ＆ドロップ／貼り付け）
- 「タグで生成」と「文章で生成」の2ボタン
- 生成結果はボタンの下に、プロンプト／ネガティブプロンプトを分けて表示（コピー付き）
- キャラクター・人物・NSFW・グロテスク系の要素にも対応
- 複数枚の場合は共通要素を優先して1つのプロンプトに統合
- UIにネオン系統の発光色は使っていません

## 仕組み

- 解析はすべてブラウザ内で実行されます。画像が外部に送信されることはありません。
- モデル: [SmilingWolf/wd-convnext-tagger-v3](https://huggingface.co/SmilingWolf/wd-convnext-tagger-v3)（Apache-2.0）の
  INT8保存版 [olduvai-jp/wd-convnext-tagger-v3-int8-storage](https://huggingface.co/olduvai-jp/wd-convnext-tagger-v3-int8-storage)。
  初回のみ約100MBをダウンロードし、以降はブラウザのキャッシュを使います。
- 推論: ONNX Runtime Web（WebGPUが使える環境ではWebGPU、なければWebAssembly）

## ファイル

- `index.html` … ツール本体
- `tags.csv` … モデルのタグ一覧（selected_tags.csv）
- `LICENSE-model.txt` / `NOTICE.md` … モデルのライセンスと帰属表示
