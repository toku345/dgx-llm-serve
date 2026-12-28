# Qwen4 のツール呼び出し

[vLLM の起動手順](../backends/vllm/README.md#qwen4-35b-a3b-fp8) に従い、
`qwen4` プロファイルを起動します。Rust フロントエンドと `--tool-call-parser qwen4` は設定済みです。

次の例は標準ライブラリだけで、モデルが要求した関数と引数を検査してから、固定の計算結果を返します。

```python
import json
from urllib.request import Request, urlopen

messages = [{"role": "user", "content": "必ずaddツールでa=17,b=25を計算して答えてください。"}]
tools = [{
    "type": "function",
    "function": {
        "name": "add",
        "description": "Add two integers",
        "parameters": {
            "type": "object",
            "properties": {"a": {"type": "integer"}, "b": {"type": "integer"}},
            "required": ["a", "b"],
        },
    },
}]


def chat():
    payload = {
        "model": "Qwen/Qwen4-35B-A3B-FP8",
        "messages": messages,
        "tools": tools,
        "tool_choice": "auto",
        "reasoning_effort": "none",
        "temperature": 0,
        "max_completion_tokens": 1024,
    }
    request = Request("http://127.0.0.1:8000/v1/chat/completions",
                      json.dumps(payload).encode(), {"Content-Type": "application/json"})
    with urlopen(request, timeout=180) as response:
        return json.load(response)["choices"][0]["message"]


assistant = chat()
call, = assistant["tool_calls"]
function = call["function"]
if function["name"] != "add" or json.loads(function["arguments"]) != {"a": 17, "b": 25}:
    raise ValueError("予期しないツール呼び出しです")

messages.append(assistant)
messages.append({"role": "tool", "tool_call_id": call["id"], "content": "42"})
print(chat()["content"])
```

最終回答に `42` が含まれることを確認します。実際のツールを接続するときも、
モデルが返す関数名や引数はクライアント側で検証してから実行してください。
