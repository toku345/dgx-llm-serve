# vLLM Backend

vLLM を使用した LLM サービング環境。

## 対応モデル

| プロファイル | モデル | 特徴 |
|-------------|--------|------|
| qwen4 | Qwen4-35B-A3B-FP8 | テキスト専用、ツール呼び出し対応。[専用の起動手順](#qwen4-35b-a3b-fp8) |
| gemma4 | Gemma 4 26B A4B IT | BF16、テキスト専用。[専用の起動手順](#gemma-4-26b-a4b-itbf16) |

## Gemma 4 26B A4B IT（BF16）

`backends/vllm/` で実行します。ARM64 用の NGC 26.12（vLLM 0.35.0 ベース）を digest で固定しています。
事前にディスクの空き（重み約 51.6 GB とイメージの展開分）、GPU の空き、ポート 8000 の空きを確認してください。
モデル取得には Python 3.13 と uv を使います。ルートの [Hugging Face CLI](https://huggingface.co/docs/huggingface_hub/en/guides/cli) 2 系を使うため、ホストへの CLI の個別インストールは不要です。
以前の環境からは[移行手順](../../README.md#モデル取得とベンチマーク)に従って同期してください。以下は同じ Bash セッションで実行します。

```bash
uv run --locked hf version
model=google/gemma-4-26B-A4B-it
revision=4d7ae4984b7db7de8f8457170b3f1a419ee76d52
dir="$HOME/model_weights/$model"
```

**初回取得のみ**　空の一時ディレクトリを対象にして、保存先を作らずに取得予定を確認します。

```bash
preview=$(mktemp -d) && uv run --locked hf download "$model" --revision "$revision" --local-dir "$preview" --dry-run
```

プレビューが成功し、対象と容量を確認してから次を実行します。
保存先がすでに存在する場合は `mkdir` が失敗し、ダウンロードは実行されません。

```bash
mkdir -p "$HOME/model_weights/google" &&
  mkdir "$dir" &&
  uv run --locked hf download "$model" --revision "$revision" --local-dir "$dir"
```

**取得後・既存モデルの再利用時**　次の検証に成功した場合のみ起動します。
ファイルの欠損・追加・チェックサム不一致があれば起動を見合わせます。
`.git/` と `.cache/huggingface/` は検証対象外です。
中断や版違いで検証に失敗した場合は、既存ディレクトリを別名で退避してから初回取得に戻ってください。

```bash
uv run --locked hf cache verify "$model" --revision "$revision" --local-dir "$dir" \
  --fail-on-missing-files --fail-on-extra-files
```

他のプロファイルと区別するため、すべての操作で同じプロジェクト名を指定します。
コンテナはモデルを読み取り専用でマウントし、Hub への接続を無効にします。

```bash
docker compose -p dgx-gemma4 --profile gemma4 up -d
docker compose -p dgx-gemma4 --profile gemma4 logs --tail 30
curl -fsS http://127.0.0.1:8000/health
curl -fsS http://127.0.0.1:8000/v1/models
```

起動直後はモデルの読み込みとコンパイルに時間がかかります。
`/health` が HTTP 200 を返したら、次の例で `choices[0].message.content` が `42` になることを確認します。

```bash
curl -fsS http://127.0.0.1:8000/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "google/gemma-4-26B-A4B-it",
    "messages": [{"role": "user", "content": "print(6 * 7) の標準出力だけを答えてください"}],
    "chat_template_kwargs": {"enable_thinking": false},
    "temperature": 0, "top_p": 1, "top_k": -1, "max_completion_tokens": 128, "seed": 0
  }'
```

停止してコンテナを撤去するには次を実行します。モデルとイメージは残ります。
再作成する場合は上記の `up -d` から繰り返します。

```bash
docker compose -p dgx-gemma4 --profile gemma4 down
```

起動に失敗したら上記のログで原因を確認してください。マウントエラーなら
`$HOME/model_weights/google/gemma-4-26B-A4B-it` の存在と読み取り権限、
メモリ不足なら `free -h` と他の GPU 利用状況を確認します。
このプロファイルはテキスト専用、最大 8,192 トークン、同時実行数 1、GPU メモリ使用率 0.70 です。

思考を有効にするには `chat_template_kwargs.enable_thinking` を `true` にします。
`--reasoning-parser gemma4` が思考を回答本文から分離します。

## Qwen4-35B-A3B-FP8

`backends/vllm/` で実行します。Gemma 4 と同じポートと GPU を使うため、先に使用中のモデルを停止してください。
公式 FP8 版の重みなど約 60.2 GB とイメージの展開分の空きが必要です。
Python 3.13 と uv を用意し、以下を同じ Bash セッションで実行します。

```bash
model=Qwen/Qwen4-35B-A3B-FP8
revision=96ea0a8503cae69ab63ba4710bce595e50d2998e
dir="$HOME/model_weights/$model"
```

初回のみ、保存先が存在しないことを確認して取得します。

```bash
mkdir -p "$HOME/model_weights/Qwen" &&
  mkdir "$dir" &&
  uv run --locked hf download "$model" --revision "$revision" --local-dir "$dir"
```

取得済みの場合も次の照合を行い、失敗した場合や管理ファイル以外の追加ファイルがある場合は起動を見合わせてください。

```bash
uv run --locked hf cache verify "$model" --revision "$revision" --local-dir "$dir" \
  --fail-on-missing-files --fail-on-extra-files
```

```bash
docker compose -p dgx-qwen4 --profile qwen4 up -d
docker compose -p dgx-qwen4 --profile qwen4 logs --tail 30
curl -fsS http://127.0.0.1:8000/health
curl -fsS http://127.0.0.1:8000/v1/models
```

初回は起動に数分かかります。`/health` が HTTP 200 を返したら、次の応答の `choices[0].message.content` が `42` になることを確認します。

```bash
curl -fsS http://127.0.0.1:8000/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "Qwen/Qwen4-35B-A3B-FP8",
    "messages": [{"role": "user", "content": "print(6 * 7) の標準出力だけを答えてください"}],
    "reasoning_effort": "none", "temperature": 0, "max_completion_tokens": 1024
  }'
```

思考を有効にするには `reasoning_effort` を `low` に、ストリーミングには `stream` を `true` にします。
[ツール呼び出し](../../docs/tool-calling.md)には `tools` と `tool_choice: "auto"` を指定し、結果を同じ `tool_call_id` で返します。
Python フロントエンドではヘルスチェック成功後もチャットが HTTP 400 になったため、Rust フロントエンドを有効にしています。

停止時はモデルとイメージを残します。

```bash
docker compose -p dgx-qwen4 --profile qwen4 down
```

## Gemma 4 と Qwen4 の検証記録

2026-12-28 に GB10（ARM64、ドライバ 580.196.07）で各モデルを単独起動しました。
どちらもテキスト専用、最大 8,192 トークン、同時実行数 1 です。
モデルディレクトリだけを読み取り専用でマウントし、Hub 接続と vLLM 利用統計を無効にしています。

| プロファイル | イメージ | 起動時間（2回） | モデル読み込み時のログ値 |
|---|---|---|---|
| gemma4 | NGC 26.12-py3 | 100・101 秒 | 47.47 GiB |
| qwen4 | vllm-openai v0.36.0 | 181・156 秒 | 35.66 GiB |

ログ値はホストを含む総メモリ使用量ではありません。
両モデルでコンテナ再作成の前後に日本語要約・抽出、思考の有無、通常応答と SSE、20 回連続推論、推論後のヘルスを確認しました。
Qwen4 では模擬ツール `add(17, 25)` の引数と結果の反映も確認しました。

[#99](https://github.com/toku345/dgx-llm-serve/pull/99) の NGC 26.12 は CUDA Forward Compatibility が有効になり、Gemma 4 を実行できました。
Qwen4 の要求する `Qwen4MoeForConditionalGeneration` は同イメージの登録一覧にないため、対応を確認した upstream 版を使います。

復旧時は対象プロファイルを上記の `down` で停止します。Gemma 4 を旧版で使う場合は、
旧プロファイルも含む更新前のコミット `694bb4b` の Compose 定義を使って、同じプロジェクト名で起動します。

```bash
git show 694bb4b:backends/vllm/compose.yml |
  docker compose -f - -p dgx-gemma4 --profile gemma4 up -d
```

## 環境要件

- NVIDIA GPU + nvidia-container-toolkit
- モデルウェイト: `~/model_weights/` に配置
