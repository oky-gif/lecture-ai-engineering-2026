
# 第6回 解答

## 演習

- `--list-tools` で見えたツール名と、第3回（`--mcp` なし）との違い：
  MCPなしでは、search_glossary、get_lecture_summary、make_quizの3つが表示された。MCPありでは、最初はglossary_search_glossaryのみが表示された。MCP経由では、ツール名の先頭にサーバー名が付くことが確認できた。

- `--mcp --trace` で見えたツール呼び出し（ツール名と引数）と、`requests` の回数：
  MCPなしではsearch_glossary({'query': '3レベル'})、MCPありではglossary_search_glossary({'query': '3レベル'})が呼び出された。どちらもrequestsは2回、tool_callsは1回であり、回答内容にも大きな違いはなかった。

- MCP サーバーに公開したツールと、その説明文：
  get_lecture_summaryを追加した。説明文は「指定した回（1始まりの整数）の講義の要点を返す。」である。第2回の講義内容について質問したところ、glossary_get_lecture_summary({'lecture': 2})が呼び出された。

- fetch サーバーを足したときのツール呼び出し（ツール名と引数）：
  fetch_fetch({'url': 'https://modelcontextprotocol.io/'})とglossary_search_glossary({'query': 'MCP'})が呼び出された。requestsは3回、tool_callsは2回だった。設定ファイルを変更することで、Webページの内容を取得し、日本語で要約できた。

## 宿題

- 取り組んだレベル：基礎

- やったこと：
  stdio方式とStreamable HTTP方式でMCPサーバーを起動し、起動方法や通信方法、ツールの呼び出し方を比較した。また、search_glossaryのdocstringを変更し、一般的なAI用語についても必ずツールを使用するように指示した。変更前後でツール一覧とLoRAに関する質問への回答を比較した。

- 結果：
  stdio方式では、エージェントがMCPサーバーを子プロセスとして起動し、ポートの指定は必要なかった。一方、Streamable HTTP方式では、サーバーを別のプロセスとして起動し、ポート8000を使用して通信した。どちらの方式でも同じ用語集ツールを呼び出すことができた。
  docstringの変更後は、--list-toolsに変更した説明文が反映された。ただし、LoRAに関する質問では、変更前後ともにrequestsは2回、tool_callsは1回であり、ツールの呼び出し回数に違いはなかった。
  なお、一部のコマンド入力に文字列の重複があったため、厳密な比較には入力条件を統一する必要がある。最終テストでは15件すべてに合格した。

- 気づき・疑問：
  MCPを利用することで、エージェント側のコードを変更せずにツールを追加できることが分かった。また、通信方式が異なっていても同じツールを利用できることを確認した。docstringを変更することでモデルに提示する説明文を変更できたが、今回の実験ではツールの呼び出し方に違いは見られなかった。今後は質問や説明文の内容を変え、ツールの説明文がモデルの判断にどの程度影響するのかを検証したい。
