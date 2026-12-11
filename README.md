# jobpalette-line-entry

Instagram広告 → LINE（LIFF）で、転職相談の申し込み（氏名・携帯番号・メール）を受け付けるページ。

- 公開URL（LIFFのエンドポイント）：https://openpath-jobpalette-dev.github.io/jobpalette-line-entry/
- 広告のリンク先：https://liff.line.me/2012122794-wPL40MGq?src=ig
- LIFFアプリ：LINEログインチャネル「【公式】候補者さま面談登録」（2012122794）／公式アカウント @085nwpxx
- 送信先：Supabase Edge Function `line-entry`（プロジェクト dehzsvvqcubwcmrlxoco）
  - HubSpotをメール→電話→LINEユーザーIDで検索し、なければ新規作成（lead_source = meta_line20261211、未コール）、あれば空欄を補完
  - LINEユーザーID・連携ステータスは ISシステムと同じ項目（line_user_id / line_link_status / line_friend_status）に入れる
  - 件数は Supabase の `line_entry_events`（open / submit / error）に記録。氏名・電話・メールは保存しない

このページには秘密情報（トークン等）を置かないこと。
