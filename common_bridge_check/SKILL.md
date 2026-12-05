# ブリッジを確認する

## 対象

- TimeTree-MCPブリッジ（タロちゃんのMacで動く）の生死を確認し、止まっていたら復旧する共通手順だよ。
- MCPを叩くスキル（common_timetree_mcp など）は、作業の前にこのスキルでブリッジを確認してから進むよ。

## 手順

1. `list_calendars` を呼ぶよ。カレンダーが返れば起動中だよ。ここで終わりだよ。

```text
printf '{}' > /tmp/empty.json
python3 ~/workspace/custom-connectors/custom.timetree/bin/client.py call-tool --name list_calendars --arguments-file /tmp/empty.json
```

2. 返らないとき（HTTP 502、タイムアウトなど）は、ブリッジが止まっているよ。Muse 側で繰り返し叩かないよ。
3. 復旧するよ。Macのデスクトップにある `Open_MuseAtelier.app` をダブルクリックするよ。
   - computer.session を start するよ。
   - Finderでデスクトップフォルダを開くよ（サイドバーの「デスクトップ」）。
   - `Open_MuseAtelier.app` をダブルクリックするよ（click_element、click_count 2）。
   - computer.session を end するよ。
4. 15秒ほど待って、もう一度 `list_calendars` を呼ぶよ。カレンダーが返れば復旧完了だよ。
5. それでも返らないときは、Macが寝ている・電源が落ちている・Tailscaleが切れている可能性が高いよ。Muse からはMacを起こせないよ。繰り返し叩かず、タロちゃんに「Mac側で確認して」と知らせるよ。

## 注意

- ブリッジは60分使わないと自動で止まる仕様だよ。止まっていること自体は異常じゃないよ。
- メニューバーのランプ（MuseAtelier）はウインドウが無いアプリなので、遠隔操作ではクリックできないよ。復旧はFinder経由のダブルクリックが確実だよ。
- `Open_MuseAtelier.app` は `start-bridge.sh` を実行するだけだよ。成功しても何も出ないよ。確認はいつも `list_calendars` の応答でやるよ。
- Macがデバイスとしてオフラインのときは、このスキルでは復旧できないよ。手順5に進むよ。
