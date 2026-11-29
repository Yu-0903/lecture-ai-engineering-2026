# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})
- 気づき・疑問：
設定ファイルに数行足すだけで、ほかの人が作ったサーバーのツールが使えるようになるのはとても便利だと感じたが、誰がどのような内容のツールを作っているのかしっかり確認する必要があると思った。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.pyにserver.tool()(tools.get_lecture_summary)を書き加え、uv run python -m app.mcp_agent --trace "第2回では何を学びますか？"というコマンドで質問した。
- 結果：以下のような出力が得られた
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
第2回では、「**ファインチューニングとLoRA**」をテーマに学びます。

具体的なねらいや要点は以下の通りです。

- **事前学習とファインチューニングの違い**: 事前学習で汎用的な能力を身につけたモデルに対し、目的に合うデータで追加学習させる仕組みや、向く場面・向かない場面を理解します。
- **SFT（教師あり微調整）**: 入力と望ましい出力のペアで学習させる方法や、データの質・形式の重要性を学びます。
- **PEFTとLoRA**: 全パラメータを更新するのではなく、小さな低ランク行列だけを学習させることでGPUメモリや保存容量を大幅に削減するLoRAの考え方を学びます。また、4bit量子化を組み合わせるQLoRAについても触れます。
- **演習**: Google Colab上で小さなモデル（Qwen3.5-0.8B）を架空FAQのデータでLoRA学習させ、学習前後での出力の変化や過学習への注意点などを体験します。

関連する回：第2回

--- trace ---
[tool call]   glossary_get_lecture_summary({'lecture': 2})
[tool return] glossary_get_lecture_summary -> # 第2回 ファインチューニングとLoRA

## この回のねらい

- 事前学習とファインチューニングの違い、ファインチューニングが向く場面と向かない場面を理解する
- LoRAの考え方を理解し、Google Colab上で小さなモデルを…
[usage] 入力 5,942 tokens / 出力 254 tokens / モデル応答 2 回
- 気づき・疑問：一般公開されているMCPを利用すると、自分が使いたいと思っている以外のツールも実装されており、必要トークンが増えるのではないかと思った。個人利用なら、使用トークンを考えると、ツールを自身で実装して使うのがよいのではないかと思った。
