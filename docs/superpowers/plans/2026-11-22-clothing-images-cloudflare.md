# 服の写真を Cloudflare Images に移す Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 服の写真の保存・表示・削除を Supabase Storage から Cloudflare Images に替え、既存の写真もコピーして、Supabase の Egress をほぼなくす。

**Architecture:** 着画と同じく、メディアの台帳 `clothing_media` と サーバー専用の RPC を置き、Cloudflare の ID はサーバーだけが扱う。`clothing_images` に `media_id` を足して、移行のあいだは `media_id` を優先・なければ `image_path` で表示する。既存の写真はスクリプトでコピーしてから、数日おいて Supabase から消す。

**Tech Stack:** Next.js 16（`cacheComponents: true`）、React 19、Supabase（Postgres 15、RLS、RPC）、Cloudflare Images（direct upload v2・署名付き配信）、`node --test`（型の除去）、Docker の Postgres 15（DB テスト）。新しい依存は足さない。

**Spec:** `docs/superpowers/specs/2026-11-22-clothing-images-cloudflare-design.md`。

**作業のフォルダ：** `.superpowers/sdd/2026-11-22-clothing-images-cloudflare/`（progress.md・handoff・prod-sql・レビューの控え）。ブランチ `feature/clothing-images-cloudflare`。

## このプランで決めたこと

- **下書きの写真は Supabase に残す**（仕様 9章、判断待ち 13-1 がおすすめどおりの場合）。下書きから登録した写真は「新しい写真」として Cloudflare に入る。
- **両方読める期間を作る**：表示は `media_id` を優先、なければ `image_path`。片づけ（Task 11）まで `image_path` は消さない。
- **Cloudflare の ID はクライアントに返さない**。クライアントが持つのは自分で決めた `mediaId`（UUID）だけ。custom ID は署名付きにできないので使わない。
- **URL の期限をそろえる**：6時間の区切り（日本時間 0・6・12・18時）のうち、今から1時間後より後の最初の時刻。着画の `signedImageUrl` も同じにする。
- **`next/image` は Cloudflare の URL で `unoptimized`**。
- **移行スクリプトはユーザーが流す**（判断待ち 13-2 がおすすめどおりの場合）。ためし実行が既定で、`--apply` で書く。

## Global Constraints

`.superpowers/sdd/2026-10-25-chakuga-plan1-foundation-thin-slice/global-constraints.md` をすべて守る。とくに：

- 新しいトリガーは作らない。関数は `security definer` ＋ `set search_path = ''`、スキーマ付き。migration は `begin;`〜`commit;`。
- 新しい関数・テーブルは、同じトランザクションで `revoke all ... from public, anon, authenticated, service_role` してから必要な分だけ `grant`。
- 本番の `service_role` は既存のテーブルに権限がない。サーバー専用の処理は RPC だけで行い、既存のテーブルを `service_role` で直接読まない。
- DB のテストは Docker の Postgres 15。本番の DB には絶対につながない。テストのファイルは `begin;`〜`rollback;`。
- TS のテストは `node --test`。テストされる `lib/` のファイルは型の除去で動く書き方だけ。`@/` の解決は `scripts/test-outfit-media-service.mts` と同じ `registerHooks`。名前だけのテスト・assert のないテストは残さない。

このプランで足すもの：

- 新しい TS のテストは `scripts/test-media-clothing-*.mts`（`npm run test:outfits` の対象になる名前）。`scripts/test-photo-batch-registration.mts` と `scripts/test-signed-image-url-cache.mts` は、変えた分を直し、`test:outfits` にも足す。
- アップロード URL の期限は30分、配信 URL は 8章のそろえ方（残りは常に1時間以上）。
- 服の写真の縮小は今のまま（長辺1600・JPEG 品質0.85、`processImageForUpload`）。
- `npm run dev` は使わない。`npm run build` は承認なしに流さない（Vercel のプレビューで確かめる）。`.env.local` は読まない。
- `git add` はファイルを指定する。未追跡の `AGENTS.md`・`CLAUDE.md`・`scripts/test-image-analysis.mts`・`docs/review1031/`・`photo/`・`.claude/` は触らない。
- 画面の言葉は今のアプリに合わせ、責めない言い方。コメントは日本語で、まわりのコードと同じくらい。
- 実装は Sonnet のサブエージェント（`model: "sonnet"`）。各タスクの差分は Codex（Astra xhigh）がレビューする。やりとりは `.superpowers/review-request.md` と `review-result.md`。

## Review Focus

1. 他人の写真をつなげない・署名できない（Task 1・4・5）。
2. 送り直し・二重送信・途中の失敗で、写真が2枚にならない・消えない（Task 3・6・7）。
3. 台帳の行と Cloudflare の画像が残らない（Task 1・8）。
4. 移行の途中で止まっても、やり直しで正しくそろう（Task 9）。
5. 移行のあいだ、古い写真も新しい写真も表示が欠けない（Task 5）。

---

## Task 0：事前の確認（コードは書かない）

- [ ] Cloudflare の `thumb`・`display` のバリアントの設定を、読み取りだけの API で確かめる（`fit`・長辺・`neverRequireSignedURLs` がないこと）。スクリプトは `scripts/setup-cloudflare.mts` の読み取りの部分を使う。値は画面に出さず、結果だけを progress.md に書く。
- [ ] 署名付きの配信の応答の `Cache-Control` を、着画1枚の `thumb` で確かめる（`curl -I`。URL は画面に出さない）。ブラウザのキャッシュが効く長さかを記録する。
- [ ] ユーザーの判断（仕様 13章の4点）を progress.md に記録する。違う判断なら、このプランを先に直す。

## Task 1：migration 025 と DB テスト

**Files:**
- Create: `supabase/migrations/025_clothing_media.sql`
- Create: `supabase/tests/025_clothing_media.test.sql`、`supabase/tests/run-025.sh`（`run-outfits.sh` と同じ仕組み。001〜024 を流してから 025）

- [ ] **Step 1：テストを先に書く**（失敗を確かめる）。ケース：
  - `-- ok: clothing_media は本人の行だけ SELECT できる（他人の行は0件）`
  - `-- ok: authenticated は clothing_media に insert・update・delete できない（42501）`
  - `-- ok: authenticated は clothing_images.media_id を insert でも update でも書けない（42501）`
  - `-- ok: 既存の image_path の insert（本人のフォルダ）は今までどおり通る、他人のフォルダは拒否（016 の回帰）`
  - `-- ok: register_clothing_media は service_role だけ。同じ id の2回目は同じ行を返し、asset は変わらない`
  - `-- ok: replace_clothing_media_asset は upload_attempt が合うときだけ、古い asset を削除待ちに入れる`
  - `-- ok: attach_clothing_media は本人の服＋本人の ready のメディアだけ。他人の服・他人のメディア・uploading は拒否`
  - `-- ok: attach_clothing_media を同じ引数で2回呼んでも行は1つ（2回目は成功として返る）`
  - `-- ok: 1つのメディアを2着につなげない（unique）`
  - `-- ok: detach_clothing_image は本人の行だけ。media があれば台帳を消し、削除待ちに1行入る。image_path を返す`
  - `-- ok: hard_delete_item で、その服の写真の台帳が消え、削除待ちに入る。着用記録・集計は今までどおり（022 のテストの回帰）`
  - `-- ok: sweep_orphan_clothing_media は、つながっていない＆古いものだけを削除待ちへ。新しいもの・つながっているものは残す`
  - `-- ok: list_clothing_images_for_migration は media_id が null の行だけを、id の順に、p_after_id のあとから返す`
  - `-- ok: attach_migrated_clothing_media は media_id が null のときだけつなぐ。2回目は 'already'、台帳の行は増えない`
  - `-- ok: 公開 RPC は公開中の服の cover_asset_id・asset_ids を返す。非公開・アーカイブの服は返さない。anon から呼べる`
  - `-- ok: check：image_path も media_id も null の行は作れない`
  - `-- ok: 新しい関数はすべて、決めたロール以外は execute できない`
- [ ] **Step 2：migration を書く**（仕様 6章）。
  - `clothing_images` の権限：`revoke insert, update on public.clothing_images from authenticated;` → `grant insert (clothing_item_id, image_path, sort_order), update (image_path, sort_order) on public.clothing_images to authenticated;`。今のコードが `update` するのは `sort_order` だけであることを Step 3 で確かめる。
  - 公開 RPC の2つは `drop function` → `create function` → `revoke`・`grant`（008 と同じロール）を1つのトランザクションで。
  - `hard_delete_item` は `create or replace`。022 の本文を写し、台帳の処理だけを足す。
- [ ] **Step 3：`run-025.sh` を流し、全部通るのを確かめる。** あわせて `run-outfits.sh`（020〜024 のテスト）と `run-016.sh` も流して回帰がないこと。
- [ ] **Step 4：本番用の確認 SQL** `supabase/sql/025_check.sql`（読み取りだけ）：テーブル・列・制約・権限・関数の有無、`clothing_images` の件数が変わらないこと。
- [ ] **Step 5：コミット → Codex のレビュー。**

## Task 2：Cloudflare の部品を足す

**Files:**
- Modify: `lib/media/cloudflare-api.ts`（`uploadImage`：`POST /images/v1`、`file`・`requireSignedURLs`・`metadata`。`listImages`：移行の突き合わせ用、ページ送り）
- Modify: `lib/media/cloudflare-signing.ts`（`alignedDeliveryExpiry(now)`）
- Modify: `lib/media/media-store.ts`（`signedImageUrl` が `alignedDeliveryExpiry` を使う。`createUpload` に `kind: "clothing"` の metadata を渡せるように）
- Modify: `lib/media/fake-media-store.ts`
- Test: `scripts/test-cloudflare-api.mts`、`scripts/test-cloudflare-signing.mts`

- [ ] **テスト：**
  - `test("uploadImage sends file, requireSignedURLs=true and metadata as multipart")`
  - `test("uploadImage error never includes the token")`
  - `test("listImages follows continuation_token until the end")`
  - `test("alignedDeliveryExpiry: 05:59 JST → 12:00 JST")`、`test("…05:00:00 ちょうど → 12:00")`、`test("…04:59 → 06:00")`（残りが1時間以上になる最初の6時間の区切り）
  - `test("signedImageUrl returns the same URL within the same window")`、`test("…changes after the window")`
- [ ] 実装 → `npm run test:outfits` → コミット → レビュー。

## Task 3：服の写真のアップロード（サーバー）

**Files:**
- Create: `lib/clothing-media/service.ts`（`startClothingImageUpload`・`completeClothingImageUpload`。依存は `{ db, store, now }`、着画の `media-service.ts` と同じ形）
- Create: `lib/clothing-media/db.ts`（admin クライアントで RPC を呼ぶ。`register`・`replace`・`markReady`・`getMedia`）
- Create: `app/(main)/protected/items/media-actions.ts`（Server Action 2つ。ログインの確認、UUID の形の確認、エラーは画面用の短い文に）
- Test: `scripts/test-media-clothing-service.mts`

- [ ] **テスト：**
  - `test("start: 新しい mediaId は Cloudflare の upload を作り、登録して uploadUrl を返す")`
  - `test("start: uploading の行があれば送り直しの URL を返し、古い ID は消す")`
  - `test("start: ready の行なら uploadUrl は null")`
  - `test("start: 登録に失敗したら、作った Cloudflare の画像を消してから投げる")`
  - `test("start: 同時の開始でもう一方が先に登録していたら、こちらの画像を消して conflict")`
  - `test("start: 他人の mediaId は not found と同じ扱い")`
  - `test("complete: 届いていれば ready、届いていなければ not uploaded")`
  - `test("返り値に Cloudflare の ID が入らない")`
- [ ] 実装 → テスト → コミット → レビュー。

## Task 4：署名の共通部品（表示）

**Files:**
- Create: `lib/clothing-images/urls.ts`（`CLOTHING_IMAGE_SELECT`、`pickCoverImage(rows)`、`resolveClothingImageUrls`、`resolvePublicClothingImageUrls`、`isCloudflareImageUrl`）
- Test: `scripts/test-media-clothing-urls.mts`

- [ ] **テスト：**
  - `test("media がある行は Cloudflare で署名し、Supabase は呼ばない")`
  - `test("media がない行は今の Supabase の署名を使う")`
  - `test("両方が混ざっても、行ごとに正しい URL を返す")`
  - `test("variant thumb / display を指定どおりに使う")`
  - `test("未ログインなら何も署名しない")`
  - `test("公開用は渡された ID だけを署名する（本人用の権限を使わない）")`
  - `test("pickCoverImage は sort_order が最小の行")`
- [ ] 実装 → テスト → コミット → レビュー。

## Task 5：表示の切り替え（呼び出し側 約15ファイル）

**Files（Modify）:** `app/(main)/today/page.tsx`、`app/(main)/discover/[id]/page.tsx`、`app/(main)/protected/items/page.tsx`・`[id]/page.tsx`・`[id]/edit/page.tsx`・`[id]/diagnosis/page.tsx`・`classify/page.tsx`・`drafts/page.tsx`・`new/page.tsx`、`app/(main)/protected/likes/page.tsx`、`looks/new/page.tsx`・`looks/[id]/page.tsx`・`looks/[id]/edit/page.tsx`、`review/[sessionId]/page.tsx`、`components/loop-feed.tsx`、`components/relation-lines.tsx`、`next/image` を使う部品（`clothing-image-thumbnail.tsx`・`clothing-item-card.tsx`・`image-lightbox.tsx`・`public-clothing-item-card.tsx` など）。

- [ ] 各ファイルの `clothing_images(image_path, sort_order)` を `CLOTHING_IMAGE_SELECT` に、署名を `resolveClothingImageUrls` に替える。一覧系は `thumb`、詳細・拡大は `display`。
- [ ] 編集画面で、既存の写真の識別子を `image_path` ではなく `clothing_images.id` にする（Task 6 の `detach` が id で消すため）。
- [ ] `next/image` は `isCloudflareImageUrl(src)` のとき `unoptimized`。
- [ ] `grep -rn "clothing_images(image_path" app components lib` が0件になることを確かめる（下書きの `image_paths` は対象外）。
- [ ] `npx tsc --noEmit`・`npm run lint`・`npm run test:outfits` → コミット → レビュー。

## Task 6：1着の登録・編集・削除

**Files:**
- Modify: `components/clothing-item-form.tsx`（3. 新しい写真：`mediaId` を写真を選んだ時点で決める → start → POST → complete → `attach_clothing_media`。4. 外した写真：`detach_clothing_image`。`image_path` が返ったら Supabase からも remove。取り消し：服の行を消すだけ、台帳は掃除に任せる）
- Modify: `components/use-clothing-images.ts`（新しい写真に `mediaId` を持たせる）
- Modify: `app/(main)/protected/items/[id]/actions.ts`（削除：`hard_delete_item` のあと `after()` で削除待ちを処理。Supabase の古い写真の remove は、`image_path` が残っている間だけ）
- Create: `lib/clothing-media/upload-client.ts`（ブラウザ側の start → POST → complete → attach を1つの関数に。テストできるよう依存を差し替えられる形）
- Test: `scripts/test-media-clothing-upload-client.mts`

- [ ] **テスト：**
  - `test("順番：start → POST → complete → attach")`
  - `test("uploadUrl が null なら POST せずに complete へ")`
  - `test("POST が失敗したら attach しない、同じ mediaId でやり直すと続きから")`
  - `test("attach が結果不明で失敗しても、やり直しで1枚だけ")`
- [ ] プレビューでの手の確認は Task 10 にまとめる。
- [ ] 実装 → テスト → コミット → レビュー。

## Task 7：写真からまとめて登録

**Files:**
- Modify: `lib/photo-batch-registration.ts`（`PhotoItemTarget` を `{ itemId, mediaId }` に。2. のアップロードと結果不明の確認を `upload-client` に置き換え。3. は `attach_clothing_media`。`discardIncompletePhotoItem` は「写真がつながっていない服」を消すだけで、台帳は掃除に任せる）
- Modify: `components/photo-batch-register-form.tsx`、`lib/photo-batch-state.ts`（必要なら）
- Test: `scripts/test-photo-batch-registration.mts`（今のケースを新しい流れに直す）

- [ ] **テスト（今あるものを直す＋足す）：**
  - `test("同じ target で2回呼んでも、服も写真も1つ")`
  - `test("服の行のあと、アップロードの途中で止まっても、同じ target で続きから")`
  - `test("attach の 23505 相当（もうつながっている）は成功として扱う")`
  - `test("他人の服の ID は使わない（conflict）")`
  - `test("isPhotoItemTargetForUser は mediaId が UUID の形かも確かめる")`
- [ ] 実装 → テスト → コミット → レビュー。

## Task 8：台帳の掃除

**Files:**
- Modify: `app/api/cron/media-deletions/route.ts`（先に `sweep_orphan_clothing_media('1 day')` を呼んでから、今の削除待ちの処理）
- Test: 既存の cron のテストがあれば足す。なければ `scripts/test-media-clothing-sweep.mts`（依存を差し替えて、呼ぶ順番と失敗時に削除待ちの処理を止めないこと）

- [ ] 実装 → テスト → コミット → レビュー。

## Task 9：移行スクリプト

**Files:**
- Create: `scripts/migrate-clothing-images-to-cloudflare.mts`（本体は `scripts/lib/migrate-clothing-images.ts` に分けてテストする）
- Test: `scripts/test-media-clothing-migration.mts`（Supabase・Cloudflare は偽物）

- [ ] **テスト：**
  - `test("ためし実行は何も書かず、枚数・人数・合計の大きさを出す")`
  - `test("--apply は media_id が null の行だけを、100件ずつ進める")`
  - `test("'already' のときは今送った Cloudflare の画像を消す")`
  - `test("1枚の失敗で止まらず、最後に失敗の一覧を出す")`
  - `test("やり直すと、残りだけが進む")`
  - `test("突き合わせ：metadata が migration で台帳にない Cloudflare の画像を一覧にする（消さない）")`
  - `test("ログに秘密の値・署名付き URL を出さない")`
- [ ] 実装 → テスト → コミット → レビュー。

## Task 10：プレビューでの確認と PR（関所）

- [ ] Docker の DB テスト（025・outfits・016）、`npm run test:outfits`、型・lint が通る。
- [ ] ブランチを push（**関所**）→ Vercel のプレビュー。プレビューは本番の DB につながるので、**025 の本番適用（Task 11 の A）を先に行う**。025 は足すだけで、今の本番のアプリに影響しない。
- [ ] プレビューで確かめる（ユーザー、デモ用ではないテストのアカウント）：
  1. 1着の登録（写真2枚）→ 一覧・詳細に出る
  2. 編集で1枚外す・1枚足す・並べ替え
  3. 写真からまとめて登録（5枚）。途中で通信を切ってやり直す
  4. 服の削除 → 次の日の cron のあと、Cloudflare の画像が消えている
  5. 古い写真（Supabase）の服も今までどおり出る
  6. Loop（公開）・公開の服の詳細・いいね一覧
  7. コーデの線・コーデの記録と編集の服の選択
  8. 下書きの保存 → 再開 → 登録（写真が Cloudflare に入る）
- [ ] PR を作る（**関所**）→ ユーザーの承認でマージ（**関所**）。

## Task 11：本番の切り替え（手順書方式）

手順書 `.superpowers/sdd/2026-11-22-clothing-images-cloudflare/prod-runbook.md` をこのタスクの最初に作る：SQL の本文のファイル（`prod-sql/`）、SHA-256、確認の SQL、期待値、戻し方。

- [ ] **A**：025 をユーザーが SQL Editor で流す → `025_check.sql` が期待値どおり。今の本番で一覧・登録・削除が動く。
- [ ] **B**：Task 10 のマージで本番にデプロイ。本番で1着登録して確認。
- [ ] **C**：ユーザーが移行スクリプトを流す：`! node --env-file=.env.local scripts/migrate-clothing-images-to-cloudflare.mts`（ためし実行）→ 数字を確認 → `--apply`。
- [ ] **D**：確認 SQL で `media_id` が null の `clothing_images` が0件。本番で古い服の写真が出る。突き合わせで台帳にない画像が0件。Supabase の Usage で Egress の増え方が止まったこと（翌日）。
- [ ] progress.md と TODO を更新。

## Task 12：片づけ（7日後、関所）

- [ ] Supabase の、移行した写真だけを消す（`clothing_images.image_path` に入っているもの。下書きのパスは消さない）。消す前に一覧と件数をユーザーに見せて承認をもらう。
- [ ] migration 026：移行済みの行の `image_path` を null に。`authenticated` の `image_path` の insert・update の権限を外す。`is_public_clothing_image` と Storage の公開用のポリシー（008）を外す（下書きの本人用のポリシー（003）は残す）。
- [ ] 使わなくなったコード（Supabase の署名のうち服の写真の分、`next.config.ts` の `remotePatterns`）を外す。下書きの読み込みは残す。
- [ ] TODO の「服の写真を Cloudflare Images に移す」を済みにする。
