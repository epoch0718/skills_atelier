# 予約を入れる

## 対象

- TimeTree-MCPで予約を入れるよ。予定とシートの行が1回でできるよ。
- 新規登録は `create_and_register_event` だけ使うよ。直接の `create_event` は使わないよ。
- シートのURLやIDは書かないよ。宛先はMCP側で決まってるよ。
- パスワードやトークンは書かないよ。聞かないよ。

## 決まった手順

ひとさんが「○月○日 ○時〜○時 名前 内容」と言ったら、こうするよ。

1. `list_calendars` で `calendar_id` を取るよ。授業は `EPOCH MAKING`（1023107491）だよ。`仕事`（1023298809）は別だよ。
2. `get_events` で同日・同名の予定を確認するよ。もうあったら重複して作らないよ。
3. 書き込む前に、タロちゃんに確認するよ。
4. `create_and_register_event` を1回呼ぶだけだよ。約3〜5秒で終わるよ。

## 呼ぶときの引数

| 引数 | 入れるもの | 例 |
|---|---|---|
| `calendar_id` | カレンダーのID | `1023107491` |
| `title` | 名前 | タロ.AI |
| `start_at` | 開始時刻（Unixミリ秒） | 1796119200000 |
| `start_timezone` | `Asia/Tokyo` | `Asia/Tokyo` |
| `duration_minutes` | 終了時刻があるときだけ、開始から終了までの分 | 60 |
| `label_id` | 4（Pastel brown） | 4 |
| `work` | 内容（制作物） | クリスマスツリー |

- 開始だけのときは `duration_minutes` は省略するよ。既定で120分（2時間）になるよ。
- 終了時刻があるときは、開始から終了までの分数を計算して `duration_minutes` に入れるよ。

## 聞くこと

- 日付・名前・開始時刻・終了時刻・内容の5つが要るよ。
- 開始時刻が無いと入れられないよ。日付だけではできないから、開始時刻だけは必ず聞くよ。
- 終了時刻が無ければ、開始だけでも入れるよ。2時間になるよ。
- 日付や名前が多少間違っていても、「この人で合ってる？」と確認してから入れるよ。
- 内容が決まってないときは、内容だけ聞くよ。
- TODOと請求書は、あれば一緒に聞くよ。無ければ聞かないよ。TODOは3つまで、請求書は内容と金額のセットで4つまでだよ。

## 予約と一緒にTODO・請求書を入れるとき

- ひとさんが予約と一緒にTODOや請求書を言ってきたら、同じ `create_and_register_event` の引数に入れるよ。あとから別の手順に回さないよ。
- `todo` は改行区切りで入れるよ。
- `billing_breakdown` は明細行のみ改行区切りで入れるよ。
- `billing_amount` は税抜き合計だよ。消費税・税込み行や税込み合計は計算しないよ。サーバーが10%足して、税込みで保存するよ。
- `paid_amount` は未入金なら `0` を入れるよ。
- TODOと請求書が無いときは、予約だけで終わりだよ。

## 画像

- 画像があるときは、まずJPEGに小さくしてから送るよ。quality 70、約12KB目安だよ。PNGのままだと失敗することがあるよ。
- `add_event_comment` で投稿してから、`upsert_timetree_sheet_row` で `image_url` を出すよ。
- GoogleドライブのURLをTimeTreeの画像として直接添付はできないよ。
- 画像が無いときは、画像なしでいいよ。

## 画像が添付されなかったとき

- お願い文に「添付画像：○○.png」と書いてあるのに、チャットにその名前の画像が添付されていなかったら、すぐに入れないよ。まず「画像を添付しますか？」と聞くよ。
- 前に届いた同じ名前のファイルを勝手に使い回さないよ。タロちゃんが「同じファイルでいい」と言ったら、そのファイルを使うよ。
- 画像が添付されたかは、`~/workspace/user/media_library/image/` にその名前のファイルが今回のメッセージで新しく届いているかで確認するよ。よく分からなかったら、聞くよ。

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

- ほかの道具を呼ぶときは、引数をJSONファイルに書いてから呼ぶよ。引数にパスワードやトークンを入れないよ。

```text
python3 ~/workspace/custom-connectors/custom.timetree/bin/client.py call-tool --name <道具の名前> --arguments-file <引数のJSONファイル>
```

## 登録できたかの確認

- `create_and_register_event` の返答で、予定とシートの行ができたことを伝えるよ。
- 失敗したりタイムアウトしたりしたら、すぐ呼び直さないよ。まず `get_events` で、もう入っていないか確かめるよ。

## 検証済みの例

- 2026-12-02に `create_and_register_event` で試したよ。1回で約4.3〜4.9秒で、予定とシート書き込みが一度に済んだよ。
- 2026-12-02に12/1 19:00 タロ.AI「クリスマスツリー」を作るのに約3秒だったよ。色ラベルは4で Pastel brown になったよ。
- 画像はPNGのまま送ると失敗したよ。小さいJPEG（quality 70、約12KB）に圧縮してから送ると成功したよ。
