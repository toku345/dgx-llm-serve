# AGENTS.md / CLAUDE.md

このファイルは、このリポジトリで作業する **すべての AI コーディングエージェント** 向けの共通ガイドです。
（例: Claude Code, Codex, Cursor, Cline など）

## 基本方針（全エージェント共通）

- 変更は最小差分で行い、無関係なリファクタは避ける
- ユーザーが作成した既存変更は勝手に巻き戻さない
- 破壊的操作（`rm -rf`, `git reset --hard` など）は明示依頼がある場合のみ
- 実装後は、可能な範囲で検証コマンドを実行し、結果を報告する
- 不明点がある場合は、推測で進めすぎず短く具体的に確認する
- 新規依存や外部アクセスが必要な場合は、理由を明示して合意を取る

## プロジェクト概要

DGX Spark OEM機向け LLM 推論バックエンド（TensorRT-LLM, vLLM, NVIDIA NIM）を Docker Compose で管理するモノレポジトリ。

## ディレクトリ構造

```text
dgx-llm-serve/
├── backends/
│   ├── trtllm/    # TensorRT-LLM (Qwen3-FP4)
│   ├── vllm/      # vLLM (Gemma 4, Qwen4)
│   └── nim/       # NVIDIA NIM (DGX Spark 向け)
├── artifacts/     # ベンチマーク結果 (aiperf 出力)
├── docs/          # 共通ドキュメント
├── tools/aiperf/  # ベンチマーク用の独立した uv プロジェクト
└── scripts/       # ユーティリティスクリプト
```

## 主要コマンド

### サーバー起動

```bash
# TensorRT-LLM (Qwen3-FP4)
cd backends/trtllm && docker compose --profile qwen up

# vLLM（どちらか一方）
cd backends/vllm && docker compose -p dgx-gemma4 --profile gemma4 up
cd backends/vllm && docker compose -p dgx-qwen4 --profile qwen4 up

# NVIDIA NIM
cd backends/nim && docker compose up
```

### ヘルスチェック

```bash
curl http://localhost:8000/health
```

### API テスト

```bash
curl -X POST http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "<MODEL_NAME>", "messages": [{"role": "user", "content": "Hello"}]}'

# MODEL_NAME 例:
#   TRT-LLM:  nvidia/Qwen3-30B-A3B-FP4
#   vLLM:     google/gemma-4-26B-A4B-it, Qwen/Qwen4-35B-A3B-FP8
#   NIM:      Qwen/Qwen3-32B
```

### モデル取得とベンチマーク

```bash
# リポジトリルートで実行
uv run --locked hf version

# AIPerf によるベンチマーク（結果は artifacts/ に出力）
uv run --project tools/aiperf --locked scripts/benchmark.py --model <MODEL_NAME>
```

## バックエンド固有の注意事項

### TensorRT-LLM
- イメージ: `1.3.0rc4` (ARM64 対応)
- SM120 `cudaErrorIllegalInstruction`: 1.3.0rc3+ で解消済み。Qwen の `compile_backend: torch-cudagraph` は削除済み
- Thinking モード: デフォルトで有効。`/no_think` をシステムプロンプトに追加で無効化
- クライアント側で `<think>...</think>` タグの除去が必要

### vLLM
- Gemma 4 と Qwen4 はテキスト専用、最大 8,192 トークン、同時実行数 1。モデル単位の読み取り専用マウントを使う。
- Qwen4 は Rust フロントエンドと qwen4 parser を使用。ヘルスチェックに加えてチャットの応答を確認する。
- モデル取得と起動手順は `backends/vllm/README.md` を参照。

### NIM
- モデル: `qwen/qwen3-32b-dgx-spark:1.1.0-variant`
- モデルはコンテナイメージに含まれる（ホスト側マウント不要）
- NGC API キー認証が必要（`NGC_API_KEY` 環境変数）
- ワークスペースボリュームのマウントは不可（NIM 内部管理）

## 環境要件

- ターゲット: DGX Spark OEM (GB10 SoC, ARM64, 128 GiB 統合メモリ)
- NVIDIA GPU + nvidia-container-toolkit
- Docker + Docker Compose
- Python 3.13 + uv（ルートは hf 2 系、tools/aiperf はベンチマーク用）
- モデルウェイト: `~/model_weights/` に配置（NIM を除く）

## 関連ドキュメント

- `docs/thinking-mode.md`: Qwen3 Thinking モード
- `docs/tool-calling.md`: vLLM ツール呼び出しガイド
