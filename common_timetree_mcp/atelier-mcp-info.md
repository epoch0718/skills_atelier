# atelier-mcp 情報（Muse用）

## カレンダー
- EPOCH MAKING: 1023107491（テスト用）
- 仕事: 1023298809
- 12/1 の「タロ.AI」はテスト用予定です

## スプレッドシート（atelier-mcp）
書き込み先はサーバー側で固定です。ツール側で変更できません。
シート構成:
- TimeTree: メイン台帳。ヘッダー3行目、データ4行目〜、A:W列
- A:TimeTree名 B:教室日時 C:氏名 D:請求内訳 E:TODO F:請求額（税込） G:支払済額 H:画像表示 I:制作物 J:作業予定 K:予約状況 L:日付 M:時間 N:カルテID O:請求書要否 P:入金済 Q:TODO済 R:未重複日付 S:次回予定 T:講師メモ U:画像有無 V:画像URL W:TimeTreeID
- 全体集計: B2/B3=期間。関数で自動集計。氏名（C列）基準で統合
- 顧客別: B2=氏名 B3/B4=期間。6行目、12行目、16行目空行、17行目
- 事前準備: B2=表示開始年月日 B3=表示行数。予約済＋開始日以降を日時順に表示。列=教室日時/氏名/制作物/TODO/作業予定/予約状況/請求額（税込）/請求書要否（未収なら要）/請求書作成
- PDF出力: create_invoice が請求書を書くシート（無ければ自動作成）

## 請求書（create_invoice）
- 入力は time_tree_id（TimeTreeID）だけです
- 動作: TimeTree 行を読む → PDF出力シートに書き込み → PDF（A4）にし、このPCの invoices/ に保存 → GAS Web App を呼んで Drive の「atelier請求書」フォルダにも保存します
- GAS Web App の URL は start-bridge.ps1 の GAS_INVOICE_URL に設定済みです。Muse は直接呼ばず、create_invoice ツールを使ってください
- GAS プロジェクト: 新スプシにバインド済み（scriptId はリポの.clasp.json 参照）。コードは gas/Code.gs、push は gas_sync.ps1（旧リポのツールを流用）です。コード変更時は npx @google/clasp@2.4.2 version + deploy で新しい版をデプロイしてください
- サービスアカウントからは My Drive に作れないため、Drive 保存は GAS（本人実行）経由です

## 運用ルール
- billing_amount 入力は税抜き合計。サーバーが10%消費税を足して F列に税込で保存し、D列に 消費税/税込み の2行を自動付加します。billing_amount=0 は税行なし
- cancel_and_register_event は削除ではなく、タイトル先頭に [キャンセル] を付け、K列=キャンセル、F列=0（明細は税行除去）にします。入金（G列）は変更しません
- delete_and_register_event は完全に削除し、行をクリアします（行番号はずれません）
- set_aggregation_period は集計シートの期間セルだけを変更します

## ツール使い方（シート系）
- 予定を作る: create_and_register_event（start_at ミリ秒 + duration_minutes 既定120で作成＋シート登録を1回で）
- 予定を変更: update_and_register_event（event_uuid=TimeTreeID）
- シートだけ更新: upsert_timetree_sheet_row（time_tree_id で特定）
- 請求書作成: create_invoice（time_tree_id だけ）→ Drive リンクが返ります
- その他: list_calendars / get_events / get_current_user など全36ツール

## 今のテストデータ
- 2026/11/23 16:00 タロ２.AI 11,000円
- 2026/11/24 18:00 タロ.AI 12,100円（create_invoice 済み）
- 2026/11/25 19:00 タロ.AI 13,200円
- 2026/11/26 20:00 タロ.AI 14,300円
- 2026/11/27 21:00 タロ.AI 15,400円
- いずれも制作物=クリスマスツリー、TODO=①在庫確認 ②不足分購入
