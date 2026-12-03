# skills_atelier-mcp

Atelier（ガラス教室の業務システム）のスキル置き場だよ。MCP版だよ。
ひとさんがランチャー「あとりえ さくら」から使う6つのスキルが入っているよ。

## スキル（6つ）

| スキル | すること |
|---|---|
| 予約を入れる（`timetree_input`） | TimeTree-MCPで予約を入れるよ。予定とシートの行が1回でできるよ |
| TimeTreeを取り込む（`timetree_fetch`） | TimeTreeの予定をMCPで読むよ。取り込みはもう要らないよ |
| 請求書PDFを作る（`invoice_pdf_make`） | MCPの `create_invoice` で請求書PDFを1件ずつ作るよ |
| 当日の作業を確認する（`preparation_check`） | 事前準備シートを読んで、その日の作業を確認するよ |
| 全体集計を見る（`overall_summary_view`） | 全体集計シートを読んで、みんな合わせてどう・未収は誰かを答えるよ |
| 顧客別を見る（`customer_view`） | 顧客別シートを読んで、○○さんの月別の参加回数・請求額・制作物を答えるよ |

1つのスキルは `SKILL.md`（説明書）と `skill.yaml`（名前などの設定）の2ファイルだよ。

## 対象のシート

- スプレッドシートは atelier顧客データベース-mcp（ID `1g9UL6vf6kijWkax3-H2Tym425W77fxb6_4Q_9rMjAug`）だよ。

## 使い方

- ひとさんはランチャー「あとりえ さくら」から、やることを選んで言葉で頼むよ。アシスタント（Muse）がこのスキルを読んで動くよ。
- スキルを直したら、直したスキルだけここへ送るよ。送り方は下の「同期のしかた」を見てね。

## 同期のしかた

- 元のファイルは `~/workspace/custom-skills/` にあるよ。
- この環境からは git の pull/push はできないよ。GitHubコネクタの `push-files` で送るよ。

```sh
/opt/hatch/bin/github push-files --owner epoch0718 --repo skills_atelier-mcp --branch main --message "<メッセージ>" --source-dir ~/workspace/custom-skills --paths-file <NUL区切りのパス一覧>
```

- 全部じゃなく、一部だけ直したときは、そのファイルだけを送ればいいよ。

## 入っていないもの

- タロちゃん用のスキル（アプリを管理する、スキルを同期する）は、ここじゃなく `skills_atelier_ops_taro` にあるよ。
- 下書きや空フォルダは入れないよ。
- 外したスキル：カルテ編集して保存する（旧シートのもの。MCPが代わりにやるよ）、顧客マスタを見る（新シートでは顧客マスタを扱わないよ）、顧客別2を見る（不要だよ）。

## 履歴

- 2026-11-24に `skills_atelier` として作ったよ（9スキル）。
- 2026-12-03に TimeTree-MCP版に切り替えて、名前を `skills_atelier-mcp` に変えたよ。古い名前は新しい名前に転送されるよ。
