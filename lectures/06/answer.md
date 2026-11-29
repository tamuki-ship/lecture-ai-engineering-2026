# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：[search_glossary][get_lecture_summary][make_quiz]
[glossary_search_glossary]
- STEP 2 の [tool call]：[tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
[tool return] fetch_fetch -> Contents of https://modelcontextprotocol.io/:
> ## Documentation Index
> Fetch the complete documentation index at: http…
- STEP 4 の [tool call]：[tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})
- 気づき・疑問：外部にあるMCPサーバに接続してツールを使用できるのは便利。ただし出所や使い方の確認は必須。


## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：実装
- やったこと：　make_quizをMCPで持ってこれるようにした。
　講義回が範囲外になった時のメッセージをわかりやすくした。
　returnとraiseで挙動を比較。
- 結果：
　raiseでは回答の中にエラー箇所が表示され、UnexpectedToolError: Error executing tool make_quiz と出た。そのあと範囲外でクイズを作成できない旨も回答された。
- 気づき・疑問：
resultは処理自体は継続、raiseはそこで処理を中断するのでしょうか。raiseはデバッグなどで使用するのには便利そうです。