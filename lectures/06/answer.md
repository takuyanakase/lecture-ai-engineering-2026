# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：search_materials
- STEP 2 の [tool call]：`[tool call]   glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]：
  - `[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
  - `[tool call]   glossary_search_glossary({'query': 'MCP'})`
- STEP 4 の [tool call]：
  - `[tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})`
  ```text
  [tool call]   aws_aws___search_documentation({'search_phrase': 'What is S3 Versioning Amazon Simple Storage Service'}
  )
  ```
- 気づき・疑問：質問の内容に応じて使われるツールが変わり、1回の質問で複数のツールが呼ばれることもあると分かった。MCPのツール名にはサーバー名が付いている。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` を追加し、`--list-tools` と「第2回では何を学びますか？」の `--trace` を実行した。
- 結果：ツール一覧に `glossary_get_lecture_summary` が追加され、質問時に `glossary_get_lecture_summary({'lecture': 2})` が呼ばれた。`uv run pytest -q` は 21 件すべて成功した。
- 気づき・疑問：MCPクライアントは接続時にサーバーが公開するツールを取得するため、サーバー側に登録するだけでエージェント側の変更なしに新しいツールを利用できる。
