# 引き継ぎ：服の写真を Cloudflare Images に移す（2026-12-25 時点）

年明けに作業を再開するときに読むメモ。仕様とプランだけでは足りない情報をまとめた。秘密の値は入れていない。

- 仕様：`docs/superpowers/specs/2026-11-22-clothing-images-cloudflare-design.md`
- プラン：`docs/superpowers/plans/2026-11-22-clothing-images-cloudflare.md`
- ブランチ：`feature/clothing-images-cloudflare`（main にはマージしない独立したブランチ。2026-12-25 に GitHub へ退避）

## 1. 現在地

- 仕様とプランの下書きだけがある。コードはまだ書いていない。
- Codex のレビューはまだ。
- 本番のサイトは 2026-12-25 から一時クローズ中。
  - Vercel は「All Deployments」の保護
  - Supabase は Paused
  - 再開の手順は `docs/project/TODO.md` の先頭

## 2. 決まったこと（仕様 13章の4点）

2026-11-22 に、ユーザーが4点ともおすすめどおりで承認した。仕様の本文には「判断待ち」と書いたままなので、決定として読む。最初の作業で仕様の 13章を「決定」に書き換える。

1. 下書きの写真は Supabase に残す。
2. 移行スクリプトは、ユーザーが自分の端末で流す。
3. Supabase の古い写真は、移行の7日後に消す。
4. 服の写真は、アップロードの上限に数えない。

## 3. 始める前の前提

- **サイトを再開してから始める。** プレビューも本番の DB につながるため、Supabase が Paused のままではプレビューで確かめられない。
- 再開の手順は TODO の順番どおりで、操作はユーザーが行う。
  1. Supabase で Resume project
  2. Healthy を確かめる
  3. Egress を確かめる
  4. 保護のままでログイン・写真・登録を確かめる
  5. Standard Protection に戻す
- Supabase は Free プラン。Egress が月 5GB を超えると、猶予なしで 402 になる。再開したら写真の移行を急ぐ。

## 4. Codex に見てほしいところ（レビュー依頼の中身）

レビューは設計とプランだけ（コードはまだない）。結果は Critical / Important / Minor で返してもらう。

1. 他人の写真をつなげない・署名できないか（仕様 6.2・6.3・12-1）。
   - `clothing_images.media_id` を列ごとの権限で直接書けなくし、RPC だけで入れる設計で足りるか。
2. 公開をやめたあとの URL の有効時間（仕様 8章・12-2）。
   - 期限を6時間の区切りにそろえると、最長約7時間見えうる。受け入れてよいか、区切りを短くすべきか。
3. 送り直しの安全性（仕様 7章）。
   - custom ID は署名付きと併用できない（Cloudflare の公式の説明）ので、ID はサーバーが Cloudflare に作らせる。
   - クライアントが決める `mediaId` と `attach_clothing_media` の冪等性で、まとめて登録の再開が今と同じ安全さになるか。
4. 台帳の漏れ（仕様 6.3・12-4）。
   - `detach`・`hard_delete_item`・`sweep_orphan_clothing_media`（1日より古く、どこにもつながっていない行）で足りるか。
   - 登録の取り消しなど、`clothing_items` を直接 delete する場合も掃除で拾う前提。
5. 移行スクリプトが途中で止まったときと、やり直し（仕様 10章）。
6. 切り替えの順番（仕様 11章、プラン Task 10・11）。
   - 025 をプレビューの確認より前に本番へ適用する順番でよいか。
   - 公開 RPC を、1つのトランザクションで drop → create するときの影響。
7. プランのタスクの切り方と、テストのケースの漏れ。

## 5. プランが参照する共通の約束（GitHub にない分の要点）

プランの「Global Constraints」が参照する `global-constraints.md` は、Git の対象外の作業フォルダにある。このプランに関係する要点を写しておく。

- SQL
  - 関数は `security definer` ＋ `set search_path = ''`。テーブルと関数は必ず `public.` などのスキーマ付きで書く。
  - migration は `begin;`〜`commit;` で包む。
  - 新しいトリガーは作らない。
- RPC は3種類。
  - ユーザー向け：ユーザーを `auth.uid()` から決める。`execute` は `authenticated` だけ。
  - サーバー専用：持ち主を保存済みの行から導く。行がまだないときだけ `p_user_id` を受け取る。`execute` は `service_role` だけ。
  - 内部用：どのロールにも許可しない。
- 新しい関数・テーブルは、同じトランザクションで `revoke all ... from public, anon, authenticated, service_role` してから、必要な分だけ `grant` する。
- 本番の `service_role` は、既存のテーブル（`clothing_items` など）に権限がない。サーバー専用の処理は RPC か、このプランで権限を付ける新しいテーブルだけを使う。
- DB のテストは Docker の Postgres 15（`supabase/tests/run-*.sh` と同じ仕組み）。本番の DB には絶対につながない。
  - テストのファイルはそれぞれ `begin;`〜`rollback;` で包む。
  - ユーザーの切り替えは `set local role ...` と `set_config('request.jwt.claim.sub', ..., true)`。postgres に戻るときは `reset role`。
  - 操作の前に、`current_user` と `auth.uid()` が意図したものかを assert する。
  - 失敗するはずの文は、`test.expect_error`・`test.expect_denied` の中で動かす。
  - 1つのトランザクションの中では `now()` が変わらない。時間が過ぎたことを確かめるときは、時刻の列を直接過去にする。
  - 同時実行のテストだけは、専用のユーザー C の commit 済みのデータで、ほかのテストのあとに動かす。
- 削除待ちの再試行の間隔：1分 → 10分 → 1時間 → 以降1日。10回失敗したら止める。
- TS のテストは `node --test`。
  - テストされる `lib/` のファイルは、型の除去で動く書き方だけにする（enum・namespace・コンストラクターの引数のプロパティは使わない）。
  - プランの `test("…")` や `-- ok: …` は、テストするケースの一覧。名前だけのテスト、assert のないテストは残さない。

## 6. 次にやること

1. ユーザーがサイトを再開する（3章）。
2. 仕様の 13章を「決定」に書き換えて、コミットする。
3. ユーザーに Codex でレビューしてもらう。
   - 依頼は4章の内容を `.superpowers/review-request.md` に書く。結果は `.superpowers/review-result.md` に入る。
4. 指摘を仕様とプランに入れる。
5. プランの Task 0（事前の確認。コードは書かない）から始める。
6. Task 1 以降は、Sonnet のサブエージェントが実装する。各タスクのあとに Codex のレビュー。

## 7. 止まって聞くこと

- push・PR・マージ
- 本番への書き込み
  - migration 025・026 は、ユーザーが SQL Editor で流す
  - 移行スクリプトの `--apply`
  - Cloudflare の設定の変更
  - Vercel・Supabase の設定
- ファイルの削除（Supabase の古い写真を含む）
- プランと違う判断
