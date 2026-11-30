# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：演習に関しては基礎の方に書きました
- STEP 2 の [tool call]：
- STEP 3 の [tool call]：
- STEP 4 の [tool call]：
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：AntigravityのMCPの公式ドキュメントで、MCP サーバーの設定方法を調べて演習のapp/mcp_servers.json と比べ、違いを書く
- 結果：設定を書く場所に関してはAntigravityは<plugin-root>/mcp_config.jsonというところにあり、同じようにjson形式でtoolを保管するフォルダに置かれている。
コマンドで起動する書き方については本課題については"run","python","-m","app.mcp_server"とコマンドを保管しているのに対してAntigravityは実行コードのパス(例:"/usr/local/bin/sqlite-mcp-server.js")を保管している。
URL で接続する書き方に関しては本課題ではurlだけが保管されているのに対してAntigravityは"serverUrl": "https://api.example.com/mcp/"とAPIの入力が置かれていて実用向きになっている。
有効になる範囲についてはAntigravityは~/.gemini/config/mcp_config.jsonと<プロジェクトルート>/.agents/mcp_config.jsonとプロジェクト単位と常に有効な一般範囲で分けるような書き方になっている。
- 気づき・疑問：だいたい同じ書き方をしているがプロジェクト単位と一般範囲で分かれていたりAPIの入力が可能だったりと実用に寄った書き方をされていてより自由度が高くなっているように感じた。また、jsなどコード単位で保管してコマンドを保管する方式ではないがそちらはbashの処理が負荷がかかって大変なのではないかと疑問を持った。
