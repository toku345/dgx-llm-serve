# TRT-LLM Backend

TensorRT-LLM (`1.3.0rc4`) を使用した LLM サービング環境。

## 対応モデル

| プロファイル | モデル | 量子化 |
|-------------|--------|--------|
| qwen | Qwen3-30B-A3B-FP4 | FP4 |

手元の Qwen3-FP4 の重み（`.safetensors`）は合計約 16.9 GiB です。実行時には KV キャッシュなどのメモリも必要です。

## 起動

`backends/trtllm/` で実行します。`qwen.yaml` でバッチサイズを制限し、FlashInfer のバッファ不足を回避しています。

```bash
docker compose --profile qwen up --wait
curl -fsS http://127.0.0.1:8000/health
curl -fsS http://127.0.0.1:8000/v1/models
```

`up --wait` は起動確認後もバックグラウンドで動作します。
別のバックエンドに切り替える前に、同じディレクトリで停止してポート 8000 を解放してください。

```bash
docker compose --profile qwen down
```

### 過去の起動エラー

TensorRT-LLM 1.3.0rc2 以前では、Qwen3-FP4 の CUTLASS MoE カーネルで
`cudaErrorIllegalInstruction` が発生していました。1.3.0rc3 以降では解消したため、
`qwen.yaml` に回避策の `compile_backend: torch-cudagraph` は指定していません。

## Thinking モード

Qwen3 はデフォルトで **thinking モード（有効）** で動作します。レスポンスに `<think>` タグで思考プロセスが含まれます。

### Non-thinking モードへの切り替え

システムプロンプトに `/no_think` を追加すると、思考プロセスを出力せずに回答のみを返します。

```bash
curl -X POST http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "nvidia/Qwen3-30B-A3B-FP4",
    "messages": [
      {"role": "system", "content": "/no_think"},
      {"role": "user", "content": "Hello"}
    ],
    "max_tokens": 128
  }'
```

thinking モード使用時は、クライアント側でレスポンスから `<think>...</think>` タグを除去する必要があります。

## 環境要件

- NVIDIA GPU + nvidia-container-toolkit
- モデルウェイト: `~/model_weights/` に配置
