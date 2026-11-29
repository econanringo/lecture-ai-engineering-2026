# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'}), glossary_search_glossary({'query': 'MCP'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview', 'topics': ['general']})
- 気づき・疑問：STEP 3 で MCP の公式ページの要約を頼むと、エージェントはページを取得するだけでなく、講座の用語集でも「MCP」を検索した。同じ URL で「ページ本文だけを使って要約して」と頼んだ場合も、用語集を呼ぶのか確かめたい。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：Codex CLI の公式ドキュメントを読み、演習の `app/mcp_servers.json` にある用語集（`glossary`）と AWS ドキュメント検索（`aws`）を例に、設定方法を比べた。
- 調べた日：2026年11月29日

### 結果

| 調べたこと | 演習のエージェント | Codex CLI |
|---|---|---|
| 設定を書く場所 | `app/mcp_servers.json` の `mcpServers` の中に、サーバー名ごとの設定を書く。 | ユーザー共通なら `~/.codex/config.toml`、プロジェクト専用ならプロジェクト直下の `.codex/config.toml` に書く。 |
| コマンドで起動する書き方 | `glossary` に `"command": "uv"` と `"args": ["run", "python", "-m", "app.mcp_server"]` を書く。 | `[mcp_servers.glossary]` の下に `command = "uv"` と `args = ["run", "python", "-m", "app.mcp_server"]` を1行ずつ書く。 |
| URL で接続する書き方 | `aws` に `"url": "https://knowledge-mcp.global.api.aws"` を書く。 | `[mcp_servers.aws]` の下に `url = "https://knowledge-mcp.global.api.aws"` を書く。 |
| 有効になる範囲 | `app/mcp_agent.py` が同じディレクトリの設定を読むので、このリポジトリの演習用エージェントに適用される。 | ユーザー設定は複数のプロジェクトで共通して使える。プロジェクト直下の設定は、そのプロジェクトを信頼したときに、その中で有効になる。 |

気づき・疑問：演習の JSON を Codex の TOML に書き換えても、用語集を起動するコマンドや AWS の接続先は同じだった。用語集はこのリポジトリの `app.mcp_server` を起動するので、Codex で使うならプロジェクト専用の設定に置くのが自然だと思った。

参照した公式ドキュメント：[Model Context Protocol（サーバーの登録方法）](https://learn.chatgpt.com/docs/extend/mcp?surface=cli)、[Config basics（設定ファイルの場所と適用範囲）](https://learn.chatgpt.com/docs/config-file/config-basic)
