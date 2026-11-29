# 第6回 解答

## 演習

- STEP 1 のツールの名前：直接登録する `app.agent` では `search_materials`、MCP 経由の `app.mcp_agent` では `glossary_search_glossary`。名前・説明文・引数が表示された。
- STEP 2 の [tool call]：

```text
[tool call]   glossary_search_glossary({'query': '3レベル'})
```

- STEP 3 の [tool call]：未実施（今回は宿題の基礎レベルと、その前提となる STEP 1・2 を実施）。
- STEP 4 の [tool call]：未実施。
- 気づき・疑問：直接登録する場合も MCP 経由の場合も、モデルにはツールの名前・説明文・引数が渡る。MCP のツール名には設定のサーバー名 `glossary_` が付き、別のサーバーのツールと区別できる。STEP 2 は用語集を取得してから回答し、モデル応答は2回だった。

## 宿題

- 取り組んだレベル：**基礎**
- やったこと：`app/mcp_server.py` の TODO の直下に、次の1行を追加して、既存の `get_lecture_summary` を MCP ツールとして公開した。

```python
server.tool()(tools.get_lecture_summary)
```

アプリケーションコードの変更はこの1行だけ。`app/mcp_agent.py`、`app/mcp_servers.json`、`app/tools.py` は変更していない。変更前後の SHA-256 が一致することも [metadata.json](results/codespaces-20261130/metadata.json) に記録した。

- 結果：GitHub Codespaces の `/workspaces/lec06`、ブランチ `lec06` で実行し、以下を確認した（2026年11月30日 JST）。

| 確認したこと | 実行結果 |
|---|---|
| 変更前の `--list-tools` | 1個：`glossary_search_glossary` |
| 変更後の `--list-tools` | 2個：上記に加えて `glossary_get_lecture_summary` が表示された |
| `--trace "第2回では何を学びますか？"` | 追加したツールが `lecture: 2` で呼ばれ、第2回の要点を取得した |
| 回答の内容 | 第2回はファインチューニングと LoRA。事前学習との違い、SFT、PEFT と LoRA、Colab での演習が説明された |
| `uv run pytest -q` | **21 passed in 3.99s**、終了コード0 |

質問時に実際に出力された行：

```text
[model] gemini-3.5-flash-lite
[tool call]   glossary_get_lecture_summary({'lecture': 2})
[usage] 入力 1,274 tokens / 出力 243 tokens / モデル応答 2 回
```

- 気づき・疑問：エージェントは起動時にサーバーからツール一覧を取得するので、サーバー側で公開するツールを増やすだけで使えるようになった。今回のクライアントには元から「回の内容を聞かれたら get_lecture_summary を使う」という指示があるため、クライアントの変更は不要だった。関数をファイルに定義するだけではなく、`server.tool()` で公開することが必要だと分かった。今回の確認は1回の質問による実測なので、どのような質問でも必ず同じツールを呼ぶことまで保証するものではない。

### 実行ログ

- [直接登録されたツール一覧](results/codespaces-20261130/01_direct_tools.txt)
- [MCP ツール一覧・変更前](results/codespaces-20261130/02_mcp_tools_before.txt)
- [用語集の呼び出し（演習 STEP 2）](results/codespaces-20261130/03_glossary_trace.txt)
- [コード追加直後の git status](results/codespaces-20261130/04_changed_files.txt)
- [MCP ツール一覧・変更後](results/codespaces-20261130/05_mcp_tools_after.txt)
- [第2回についての回答と trace](results/codespaces-20261130/06_lecture_summary_trace.txt)
- [pytest の結果](results/codespaces-20261130/07_pytest.txt)

### AI ツールの利用

Codex の支援でコードの変更、Codespaces 上での実行・確認、回答案の整理を行った。記載した結果はこの環境で実際に取得したログに基づく。提出前に本人がコード・ログ・考察を確認するための下書きであり、本人による確認は未実施。
