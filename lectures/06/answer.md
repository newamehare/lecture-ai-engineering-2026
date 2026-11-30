# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

[tool call]   glossary_get_lecture_summary({'lecture': 2})

- STEP 1 のツールの名前：
- STEP 2 の [tool call]：
- STEP 3 の [tool call]：
- STEP 4 の [tool call]：
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 
- やったこと：app/mcp_server.py に get_lecture_summary を追加し、--list-tools、--trace、pytest を実行した
- 結果：一覧に glossary_get_lecture_summary が表示され、質問時にツールが呼ばれて回答が得られ、uv run pytest -q も通過した
- 気づき・疑問：エージェント側のコードや設定を変えなくても、サーバー側で公開するだけで起動時にツール一覧へ反映された
