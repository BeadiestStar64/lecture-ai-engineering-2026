# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
- STEP 2 の [tool call]：
- STEP 3 の [tool call]：
- STEP 4 の [tool call]：
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

### 取り組んだレベル

基礎

### やったこと

MCPのツールに `get_lecture_summary` ツールが使用できるように変更

### 結果

```
> uv run python -m app.mcp_agent --list-tools
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
                 pydantic-ai v2.57.0 • Python 3.14.6
      / \
     /   \       agent: target • model: test:test • tools: 2 • capabilities: 0
   /___.___\
  /    |    \    observability: off — see every model and tool call live, with cost
/      |      \    set it up free with Logfire and a GitHub login: https://pydantic.dev/ai-setup.md
`---.._|_..---'    or use any OpenTelemetry backend: https://pydantic.dev/docs/ai/logfire/#otel

                 goes away once observability is on — or PYDANTIC_AI_NO_BANNER=1
モデルに見えているツール: 2 個

[glossary_search_glossary]
  講座の用語集から用語を検索し、定義と、どの回で扱うかを返す。

  AIエンジニアリングの用語や、この講座（AIE2026）に固有の言葉について
  答える前に使うこと。query には調べたい用語を1つだけ入れる（例: "LoRA"）。
  引数: {"query": {"title": "Query", "type": "string"}}

[glossary_get_lecture_summary]
  指定した回（1始まりの整数）の講義の要点を返す。

  「第3回では何を学ぶ？」のように、回の内容や関係を聞かれたときに使う。
  引数: {"lecture": {"title": "Lecture", "type": "integer"}}
```

ツールを確認すると、正常に `get_lecture_summary` ツールが登録されているのが確認できた。

```
> uv run python -m app.mcp_agent --trace "第2回では何を学びますか?"
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app\mcp_servers.json）
                 pydantic-ai v2.57.0 • Python 3.14.6
      / \
     /   \       agent: target • model: google:gemini-3.5-flash-lite • tools: 2 • capabilities: 0
   /___.___\
  /    |    \    observability: off — see every model and tool call live, with cost
/      |      \    set it up free with Logfire and a GitHub login: https://pydantic.dev/ai-setup.md
`---.._|_..---'    or use any OpenTelemetry backend: https://pydantic.dev/docs/ai/logfire/#otel

                 goes away once observability is on — or PYDANTIC_AI_NO_BANNER=1
第2回では「**ファインチューニングとLoRA**」を学びます。

具体的な要点は以下の通りです。

- **事前学習とファインチューニング**：事前学習とファインチューニングの違い、およびファインチューニングが向く場面・向かない場面（出力形式や口調の調整など）を理解します。
- **SFT（教師あり微調整）**：入力と望ましい出力のペアを用いて学習させる手法について学びます。
- **PEFTとLoRA**：全パラメータを更新するのではなく、小さな低ランク行列だけを学習させることでGPUメモリや保存容量を大幅に削減できるLoRA（Low-Rank Adaptation）の仕組みを学びます。
- **QLoRAとの関係や過学習への注意**：4bit量子化とLoRAを組み合わせるQLoRAの考え方や、過学習への注意点などを学びます。
- **演習**：Google Colab上で小さなモデルを対象に、LoRAを用いた学習を実際に体験します。

第2回

--- trace ---
[tool call]   glossary_get_lecture_summary({'lecture': 2})
[tool return] glossary_get_lecture_summary -> # 第2回 ファインチューニングとLoRA

## この回のねらい

- 事前学習とファインチューニングの違い、ファインチューニングが向く場面と向かない場面を理解する
- LoRAの考え方を理解し、Google Colab上で小さなモデルを…
[usage] 入力 1,264 tokens / 出力 244 tokens / モデル応答 2 回
```

Gemini 3.5 Flash Liteでも、登録したツールにアクセスして情報を得られたことを確認した。

### 気づき・疑問

MCPを使う事で、カットオフを超えた知識を得るためにWeb検索を行ったり、社内ドキュメントに従った動作などをすることができると分かった。
ただ、ツールを使う事でコンテキストが圧迫されるため、これに対処する方法がないのか気になった。
