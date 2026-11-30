# 第6回 解答

## 演習

- STEP 1 のツールの名前：app.agent では search_materials、app.mcp_agent では glossary_search_glossary が表示された。
- STEP 2 の [tool call]：[tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：未実施。
- STEP 4 の [tool call]：未実施。
- 気づき・疑問：MCP 経由でも、モデルにはツールの名前・説明文・引数が渡っていた。ツール名には glossary_ が付き、どのサーバーのツールか区別できる。STEP 2 では用語集の結果を使って回答し、モデル応答は2回だった。

## 宿題

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.py の TODO の下に server.tool()(tools.get_lecture_summary) を1行追加した。app/mcp_agent.py と app/mcp_servers.json は変更していない。
- 結果：Codespaces 上で確認したところ、ツール一覧が1個から2個に増え、glossary_get_lecture_summary が表示された。「第2回では何を学びますか？」と質問すると、次の呼び出しが記録された。

[tool call]   glossary_get_lecture_summary({'lecture': 2})

第2回の要点が取得され、ファインチューニング、SFT、LoRA、Colab での演習について回答された。モデル応答は2回だった。uv run pytest -q の結果は 21 passed in 3.99s で、すべてのテストが通った。

- 気づき・疑問：エージェントは起動時にサーバーへツール一覧を問い合わせるため、サーバー側で公開するツールを増やすだけで利用できた。今回はエージェントに get_lecture_summary を使う指示が元からあり、設定やコードを追加する必要はなかった。関数を用意するだけでなく、server.tool() で公開する必要があることが分かった。
