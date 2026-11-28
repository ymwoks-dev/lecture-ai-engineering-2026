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

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.py に server.tool()(tools.get_lecture_summary) を追加し、MCPサーバーから新しいツールを公開した。
- 結果：--list-tools で glossary_get_lecture_summary が追加され、ツール数が8個になったことを確認した。「第2回では何を学びますか？」という質問に対して、glossary_get_lecture_summary({'lecture': 2}) が呼び出され、講義の要点を取得して回答できた。また、pytest は21件すべて成功した。
- 気づき・疑問： エージェント側のコードを変更せず、MCPサーバー側に1行追加するだけでツールを増やせることが分かった。ツールの追加と利用側の変更を分離できる点が便利だと感じた。
