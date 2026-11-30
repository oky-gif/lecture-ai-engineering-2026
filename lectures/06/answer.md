# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：[tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：[tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview'})
- 気づき・疑問：
  MCPを利用することで、エージェント側のコードを変更せず、設定ファイルを変更するだけで外部のツールを利用できることが分かりました。また、ローカルで起動するサーバーと、URLを指定して接続する外部サーバーの両方を利用できることを確認しました。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：
  app/mcp_server.pyにserver.tool()(tools.get_lecture_summary)を追加し、新しいツールをMCPサーバーに公開しました。その後、ツール一覧の表示、質問による動作確認、pytestによるテストを行いました。
- 結果：
  ツール一覧にglossary_get_lecture_summaryが追加され、ツールの総数が8個になりました。「第2回では何を学びますか？」と質問したところ、以下のツールが呼び出されました。

  [tool call]   glossary_get_lecture_summary({'lecture': 2})

  第2回のファインチューニングとLoRAに関する回答が得られました。また、pytestを実行した結果、21件すべてのテストが成功しました（21 passed in 4.36s）。
- 気づき・疑問：
  MCPサーバー側にコードを1行追加するだけで、エージェント側のコードを変更せずに新しい機能を利用できることが分かりました。複数のエージェントで同じツールを利用する場合、MCPを活用することで、開発や保守の効率化につながると感じました。

