# TimeTreeを取り込む

## 対象

- TimeTreeの予定を、MCPで読むよ。
- 取り込みはもう要らないよ。理由は下の「取り込みが要らない理由」を見てね。
- シートのURLやIDは書かないよ。宛先はMCP側で決まっているよ。

## 決まった手順

- ひとさんが「取り込んで」「○月の予定を見せて」と言ったら、こうするよ。
- まず `list_calendars` を呼んで、`calendar_id` を取るよ。
  - カレンダーは2つあるよ。`EPOCH MAKING` は `1023107491`、`仕事` は `1023298809` だよ。
- 次に `get_events` で、その期間を読むよ。
- 読めたら、何件・いつの期間かを伝えるよ。

## 期間の指定の仕方

- 期間は日付の範囲で指定するよ。別々のアクションはないよ。
- `start_after` と `start_before` はUnixミリ秒だよ。
- 普段は直近1カ月分でいいよ。ひとさんが言えば、2カ月分・3カ月分・全期間も同じやり方で読むよ。
- 期間を言われなかったら、直近1カ月分を読むよ。
- `query` で名前や内容を絞れるよ。タイトル・メモ・場所で探すよ。
- `label_id` で色を絞れるよ。1〜10だよ。4は Pastel brown だよ。
- `since` は日付フィルターではないので、使わないよ。
- 繰り返し予定は、`start_before` を付けると1回ずつに展開されて返るよ。

## 変わったものだけ見たいとき

- `get_updated_events` を使うよ。
- `calendar_id` と `updated_after`（Unixミリ秒）が要るよ。
- 変わった予定だけが返るよ。消えた予定は `deleted: true` で返るよ。

## 取り込みが要らない理由

- 昔の取り込みは約7分かかっていたよ。今は `get_events` が約3秒で返るよ。
- 登録したものは、もうシートにあるよ。`create_and_register_event` と `update_and_register_event` は、予定とシートの行を1回で書くよ。だから、あとから取り込んでシートへ入れる必要がないよ。
- 取り込みでTODO・請求書・制作物が消えることも、もうないよ。`get_events` は読むだけで、シートを書き換えないよ。

## 呼び方

- 道具の一覧を見るよ。

```text
python3 ~/workspace/custom-connectors/custom.timetree/bin/client.py list-tools
```

- カレンダーを読むよ。

```text
printf '{}' > /tmp/empty.json
python3 ~/workspace/custom-connectors/custom.timetree/bin/client.py call-tool --name list_calendars --arguments-file /tmp/empty.json
```

- 予定を読むときは、引数をJSONファイルに書いてから呼ぶよ。引数にパスワードやトークンを入れないよ。

```text
python3 ~/workspace/custom-connectors/custom.timetree/bin/client.py call-tool --name get_events --arguments-file <引数のJSONファイル>
```

## 失敗したとき

- `list_calendars` が通らないときは、ブリッジが止まっているかもしれないよ。何度も叩かないで、PC側でブリッジを起動してもらうよ。

## 検証済みの例

- 2026-12-02に `get_events` が返ったよ。EPOCH MAKINGの11月分は23件で約3.5秒、12月分は23件で約3.2秒だったよ。
- 2026-12-02に最新週（11/30〜12/06）の9件を取ったよ。約4.0秒だったよ。
