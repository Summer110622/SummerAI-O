# summer — AI Research & Engineering

AI の研究・開発ポートフォリオ。Attention アーキテクチャ、言語モデル、再現可能な実験を紹介しています。

## Website

[Portfolio を開く](https://profile.summera.io/) · [リポジトリ一覧](https://profile.summera.io/#github)

静的な `index.html` だけで構成したレスポンシブサイトです。ビルドや依存パッケージは不要です。

## GitHub repositories

### AI研究

- [Pixel](https://github.com/Summer110622/Pixel) — UTF-8を3バイトずつRGBにまとめて次の色を予測する言語モデル
- [PixelOmni](https://github.com/Summer110622/PixelOmni) — テキスト・画像・音声・動画から文章を生成するモデル
- [Engramer](https://github.com/Summer110622/Engramer) — 質問の言い換えを認識し、登録済みの回答で生成を補助
- [Summer Delta Attention](https://github.com/Summer110622/SummerDeltaAttention) — デルタ則と固定容量のKVアーカイブを組み合わせたAttention
- [RCLoRA](https://github.com/Summer110622/RCLoRA) — FFTと回帰分析で、逆伝播なしに言語モデルの出力層を調整
- [W-SDA](https://github.com/Summer110622/W-SDA) — 重みの差分を共有して言語モデルを分散学習する実験

### 開発ツール・アプリ

- [PixelMap](https://github.com/Summer110622/pixelmap) — バイト列をRGBのページ単位で読み込むPyTorch用データセット
- [Attention Board](https://github.com/Summer110622/Attention-Board) — ブロックでAttentionを設計し、PyTorchコードを出力
- [LongBook-GDN](https://github.com/Summer110622/LongBook-GDN) — Longbook27のGGUF向けローカル推論クライアント（開発中）
- [Summer.sh](https://github.com/Summer110622/Summer.sh) — Qwen3.5 MoEのGGUF情報からllama.cppの起動設定を生成
- [Ornith.sh](https://github.com/Summer110622/Ornith.sh) — 対話モードとAPIサーバーを選べるllama.cppランチャー
- [JavaMD](https://github.com/Summer110622/JavaMD) — ブラウザでコードを実行しながら学べる日本語のJava入門
- [pasta](https://github.com/Summer110622/pasta) — BukkitプラグインのバイトコードをFolia向けに変換
- [Life / EMBER](https://github.com/Summer110622/Life) — 物語の選択に応じて、ブラウザ上のAIが手紙を書くゲーム

[GitHubですべてのリポジトリを見る](https://github.com/Summer110622?tab=repositories)

## Hugging Face

- [Hugging Face / summerAIO](https://huggingface.co/summerAIO) — モデルとデータセット
- [Qwen3.8-27B-Longbook27-v2](https://huggingface.co/summerAIO/Qwen3.8-27B-Longbook27-v2)
- [Diffusion-Qwen3.8-27B](https://huggingface.co/summerAIO/Diffusion-Qwen3.8-27B)
- [LongBook-math-1M](https://huggingface.co/datasets/summerAIO/LongBook-math-1M)

## Development

```bash
python -m http.server 8000
```

ブラウザで `http://localhost:8000` を開いてください。直接 `index.html` を開くこともできます。

## Publish with GitHub Pages

GitHub の **Settings → Pages** で **Deploy from a branch**、branch **main** / **/(root)** を選択すると、GitHub Pages で公開できます（この設定はリポジトリ管理者が行います）。

## Notes

SDA の掲載数値は特定の合成的な exact-key recall 実験であり、メモリ条件が異なる比較です。実際の言語モデルでの優位性を意味しません。詳しくは研究リポジトリを参照してください。
