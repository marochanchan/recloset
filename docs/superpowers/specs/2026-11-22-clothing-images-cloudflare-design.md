# 服の写真を Cloudflare Images に移す（設計）

作成：2026-11-22（Opus）。状態：**下書き。Codex のレビュー前、ユーザーの判断待ち4点あり（13章）。**

関連：着画の仕様 `docs/superpowers/specs/2026-10-24-chakuga-outfit-relations-design.md`、プラン `docs/superpowers/plans/2026-11-22-clothing-images-cloudflare.md`、TODO の「Supabase の利用量」。

---

## 1. 目的

- 服の写真（Supabase Storage の private バケット `clothing-images`）を、着画と同じ Cloudflare Images に移す。
- 理由：
  - Supabase の Egress の 99.9% は服の写真（11/3 の内訳）。Free（月 5GB、超えると猶予なしで 402）に戻したので、早く外したい。
  - 着画はすでに Cloudflare（Images & Stream Starter Bundle、月 $5、保存 10万枚・配信 50万枚/月）。置き場を1つにする。
- 終わった状態：
  - 新しい服の写真はすべて Cloudflare に入る。
  - 既存の服の写真もすべて Cloudflare にコピーし、画面は Cloudflare から出す。
  - Supabase の服の写真は消える（関所）。

## 2. 範囲

### 入れるもの（このプラン）
- 服の写真の保存・表示・削除を Cloudflare に替える：1着ずつの登録と編集、写真からまとめて登録、服の削除、一覧・詳細・Loop（公開）・コーデの線などの表示。
- 既存の写真の移行スクリプト（ためし実行つき）。
- 本番の切り替えの手順書、Supabase の古い写真の片づけ。

### 入れないもの
- **下書き（`clothing_item_drafts.image_paths`）の写真は Supabase に残す**（判断待ち 13-1。おすすめ）。理由は 9章。
- 着画のアップロード上限（一般公開の前の別タスク）。服の写真は今の決定どおり上限に数えない（判断待ち 13-4）。
- 写真の見た目の変更（トリミング・明るさ）、AI の解析の変更。AI はブラウザで縮小したバイト列を受け取っており、置き場に依存しない（`lib/clothing-image-analysis.ts`）。

## 3. 今の仕組み（調べた結果）

| 場面 | 今の処理 | 場所 |
|---|---|---|
| 1着の登録・編集 | ブラウザが `{userId}/{itemId}/{uuid}.jpg` を Storage に直接 upload → `clothing_images` に insert。編集で外した写真は行を delete → Storage を remove | `components/clothing-item-form.tsx` 510〜600行 |
| まとめて登録 | 写真ごとに服 ID とパスを先に決め（`PhotoItemTarget`）、同じパスで送り直す。結果が不明なときは `exists()` で確かめる | `lib/photo-batch-registration.ts` |
| 服の削除 | サーバーで `image_path` を集め → `hard_delete_item` RPC → Storage を remove | `app/(main)/protected/items/[id]/actions.ts` 290〜345行 |
| 表示（本人） | 行の `image_path` を、ログイン中のクライアントで `createSignedUrls`（1時間）。プロセス内で15分使い回す | `lib/supabase/signed-image-urls.ts`、`lib/signed-image-url-cache.ts`、呼び出しは約15ファイル |
| 表示（公開） | 公開 RPC（`list_public_clothing_items`・`get_public_clothing_item`）がパスを返し、anon で署名。Storage のポリシー `is_public_clothing_image` が公開中の服だけを許す | migration 008・016、`components/loop-feed.tsx`、`app/(main)/discover/[id]/page.tsx` |
| 画像の最適化 | `next/image` が Supabase の署名付き URL を Vercel で縮小（`remotePatterns`） | `next.config.ts` |
| 下書き | 写真を Storage に置き、再開時にブラウザで `download` して「新しく選んだ写真」に戻す | `lib/clothing-drafts.ts`、`components/use-clothing-draft.ts` |

着画（Cloudflare）はすでに次の部品がある：`MediaStore`（`lib/media/media-store.ts`）、API（`cloudflare-api.ts`）、署名（`cloudflare-signing.ts`）、削除待ち（`media_deletion_queue` と `processMediaDeletionQueue`、毎日の cron）、サーバー専用 RPC の型（`register_outfit_media` など、`service_role` だけ）。

## 4. 方針

1. **着画と同じ形にそろえる**：メディアの台帳 `clothing_media` を作り、Cloudflare の ID はサーバーだけが扱う。クライアントは自分で決めた `media_id`（UUID）だけを持つ。
2. **移行のあいだは両方読める**：`clothing_images` に `media_id` を足し、表示は `media_id` を優先、なければ従来の `image_path`。古い写真を全部移し終えるまで、アプリは止めずに切り替えられる。
3. **既存の写真はコピーしてから消す**：コピー → 本番で確認 → 数日おく → Supabase を消す（関所）。消すまでは、デプロイを戻すだけで元に戻せる。
4. **URL を使い回せるようにする**：Cloudflare の署名はサーバーの中の計算だけ（通信なし）。期限を区切りの時刻にそろえ、同じ写真は数時間同じ URL になるようにして、ブラウザのキャッシュを効かせる（配信の回数を減らす）。

## 5. Cloudflare 側の前提

- 署名付きで配る（`requireSignedURLs: true`）。**Cloudflare の公式の説明では、自分で決めた ID（custom ID）の画像は署名付きにできない**ため、ID は Cloudflare に作らせる。よって送り直しの安全性は、DB の `media_id` で担保する（6章）。
- バリアントは既存の `thumb`（長辺480）・`display`（長辺1600）を使う（`analysis` は服では使わない）。新しいバリアントは作らない。
- 服の写真はブラウザで長辺1600・JPEG 品質0.85 に縮小済み（`UPLOAD_IMAGE_OPTIONS`）。変えない。
- 配信の課金は「200 応答で 1KB より大きいもの」。ブラウザのキャッシュに当たれば数えられない。
- 保存の枠は 10万枚。今の服の写真は数百枚の見込み（Storage 約0.19GB。正確な枚数は移行のためし実行で出す）。

## 6. DB の変更（migration 025、すべて足すだけ）

### 6.1 新しいテーブル `public.clothing_media`

| 列 | 型 | 説明 |
|---|---|---|
| `id` | uuid PK | クライアントが決める（送り直しで同じ値を使う） |
| `user_id` | uuid not null | 持ち主 |
| `provider` | text not null | `'cf_images'` だけ（check） |
| `provider_asset_id` | text not null | Cloudflare の画像 ID |
| `status` | text not null | `'uploading'`・`'ready'`（check） |
| `upload_attempt` | integer not null default 1 | 送り直しの回数（着画と同じ考え方） |
| `upload_expires_at` | timestamptz | アップロード URL の期限 |
| `width`・`height` | integer | 分かれば入れる |
| `source` | text not null | `'upload'`・`'migration'`（check）。移行した写真の見分け |
| `created_at`・`updated_at` | timestamptz | |

- 制約：`unique (provider, provider_asset_id)`、`unique (id, user_id)`。
- RLS：有効。本人の行の SELECT だけ許す（`user_id = auth.uid()`）。INSERT・UPDATE・DELETE のポリシーはなし（書くのは RPC だけ）。
- 権限：`revoke all` のあと、`authenticated` に `select` だけ。`service_role` には RPC 経由で足りるので付けない（global-constraints の方針どおり）。

### 6.2 `public.clothing_images` の変更

- `media_id uuid null` を足す。外部キー `references public.clothing_media(id)`、`unique (media_id)`。
- `image_path` を `null` 可にする。check：`image_path is not null or media_id is not null`。
  - 移行した行は、片づけまで両方入っている。表示は `media_id` を優先。
- **`authenticated` は `media_id` を直接書けない**：テーブルの insert・update の権限を、列ごとの権限（`clothing_item_id`・`image_path`・`sort_order` だけ）に置き換える。`media_id` は下の RPC でだけ入る。
  - 理由：Cloudflare の ID は公開 URL に出る。`media_id` を直接書けると、他人の写真の台帳の行を自分の服につなぐ余地が出る。RPC で「服とメディアが同じ持ち主か」を確かめる。

### 6.3 RPC

サーバー専用（`service_role` だけ。持ち主は保存済みの行から導き、行がないときだけ `p_user_id`）：

| 関数 | 内容 |
|---|---|
| `register_clothing_media(p_user_id, p_media_id, p_asset_id, p_upload_expires_at)` | `uploading` で登録。同じ `id` があれば、その行を返す（同時の開始は `register_outfit_media` と同じ扱い） |
| `replace_clothing_media_asset(p_media_id, p_expected_attempt, p_asset_id, p_upload_expires_at)` | 送り直し。古い ID は削除待ちへ |
| `mark_clothing_media_ready(p_media_id, p_width, p_height)` | 実体が届いたら `ready` |
| `list_clothing_images_for_migration(p_after_id, p_limit)` | 移行用。`media_id` が null の行の `id`・`image_path`・持ち主 |
| `attach_migrated_clothing_media(p_image_id, p_media_id, p_asset_id)` | 移行用。台帳の行（`source='migration'`、`ready`）を作り、`media_id` が null のときだけつなぐ。もうつながっていれば `'already'` を返す |
| `sweep_orphan_clothing_media(p_older_than interval)` | どの `clothing_images` にもつながっていない台帳の行のうち、古いものを削除待ちへ入れて消す（cron から） |

ユーザー向け（`authenticated` だけ、`auth.uid()` から判断）：

| 関数 | 内容 |
|---|---|
| `attach_clothing_media(p_item_id, p_media_id, p_sort_order)` | 本人の服と本人の `ready` のメディアをつなぐ。同じ服に同じメディアがもうあれば成功として返す（送り直しで2枚にならない） |
| `detach_clothing_image(p_image_id)` | 写真の行を消す。`media_id` があれば台帳の行を消して削除待ちへ。`image_path` を返す（Supabase の古い写真の後始末のため） |

既存の関数の変更：
- `hard_delete_item`：服を消す前に、その服の写真の台帳の行を削除待ちへ入れて消す（服の削除で台帳が残らないように）。
- `list_public_clothing_items`・`get_public_clothing_item`：返す列に Cloudflare の ID（`cover_asset_id`・`asset_ids`）を足す。返す型が変わるので、同じトランザクションで `drop` → `create`。古いアプリが動いていても、列が増えるだけなので壊れない。
- 公開の判定は、Storage のポリシーではなく **公開 RPC が返したものだけをサーバーが署名する** ことで担保する（今の公開用の署名と同じ考え方）。

新しいトリガーは作らない（global-constraints）。直接の `delete`（登録の取り消しで服の行を消す、など）でつながりが切れた台帳の行は、`sweep_orphan_clothing_media` が拾う。

## 7. アップロードの流れ（新しい写真）

着画の `media-service.ts` と同じ3段階。服の写真用に `lib/clothing-media/service.ts` を作る（写真だけなので小さい）。

1. **開始**（Server Action `startClothingImageUpload({ mediaId })`）
   - ログイン中のユーザーを確かめる。`mediaId` は UUID の形か確かめる。
   - 台帳に行がなければ：Cloudflare の direct upload（署名付き、metadata は `userId`・`mediaId`・`kind: "clothing"`、期限30分）→ `register_clothing_media`。
   - 行があり `uploading`：送り直し（`replace_clothing_media_asset`）で新しい URL を返す。
   - 行があり `ready`：`uploadUrl: null` を返す（送らずに次へ）。
   - 他人の行・形の違う ID は失敗。Cloudflare の ID はクライアントに返さない。
2. **送る**（ブラウザ）：`uploadUrl` に `FormData` で POST（着画の `sendPhoto` と同じ）。
3. **完了**（Server Action `completeClothingImageUpload({ mediaId })`）：Cloudflare で実体を確かめ、`mark_clothing_media_ready`。
4. **つなぐ**（ブラウザ → RPC `attach_clothing_media`）。

送り直しの安全性：
- 1着の登録：写真ごとに `mediaId` を選んだ時点で決め、フォームの再試行でも変えない。
- まとめて登録：`PhotoItemTarget` を `{ itemId, mediaId }` に変える。今の「結果が不明なら確かめる」は、台帳の状態（`uploading`／`ready`）と `attach` の冪等性で置き換える。`storage.exists()` は使わなくなる。
- 登録の取り消し（1枚でも失敗したら服ごと消す）：服の行の削除で `clothing_images` は消える。台帳の行は掃除（`sweep`）で消える。

## 8. 表示の流れ

- 共通の部品を1つにする：`lib/clothing-images/urls.ts`
  - `CLOTHING_IMAGE_SELECT`：`clothing_images(image_path, sort_order, media:clothing_media(provider_asset_id))` のような select の断片。呼び出し側の文字列を1か所にまとめる。
  - `resolveClothingImageUrls(supabase, userId, refs, variant, label)`：`media` があれば Cloudflare で署名、なければ今の `getPrivateSignedImageUrls`。返すのは「行の鍵 → URL」。
  - 公開用 `resolvePublicClothingImageUrls(refs, variant, label)`：公開 RPC が返した ID だけを署名。
- バリアント：一覧・カード・コーデの線・選ぶ画面は `thumb`、詳細・拡大・AI 診断の画面は `display`。
- **URL の使い回し**：期限 `exp` を「今から1時間後より後の、最初の6時間の区切り（日本時間 0・6・12・18時）」にそろえる。同じ写真は最長約6時間、同じ URL になる。残りは常に1時間以上。着画の `signedImageUrl` にも同じそろえ方を使う（今は毎回 URL が変わるため）。
- `next/image`：Cloudflare の URL は `unoptimized` にする（バリアントで縮小済み。Vercel の画像の最適化の枠を使わない）。`remotePatterns` は Supabase の行が残るあいだ残す。
- 移行が終わり、片づけ（11章）が済んだら、Supabase 用の署名とキャッシュ（`signed-image-url-cache.ts`）は下書き以外で使わなくなる。消すのは片づけのとき。

## 9. 下書きを残す理由（判断待ち 13-1）

- 下書きの写真は、再開のときにブラウザで1回 `download` するだけで、Egress はわずか。
- Cloudflare に移すと、再開のときに Cloudflare から元の写真を取る仕組み（CORS の確認、署名付きの取得）が別に要り、範囲が倍近くになる。
- 下書きから登録するときは、写真を「新しく選んだ写真」として送り直すので、登録した服の写真は自動的に Cloudflare に入る。混ざらない。
- そのため、バケット `clothing-images` は下書き用として残る（中身は下書きの写真だけ）。下書きの移行は、必要になったら別のプランにする。

## 10. 既存の写真の移行

スクリプト `scripts/migrate-clothing-images-to-cloudflare.mts`。

- 起動：`node --env-file=.env.local scripts/migrate-clothing-images-to-cloudflare.mts [--apply] [--limit=N]`。**ユーザーが自分の端末で流す**（本番への書き込みのため。判断待ち 13-2）。Claude は `.env.local` を読まない。
- `--apply` なしは「ためし実行」：対象の枚数、持ち主の人数、合計の大きさ（Storage の一覧から）、つながっていない行の数を出すだけで、何も書かない。
- `--apply`：`list_clothing_images_for_migration` で `media_id` が null の行を100件ずつ取り、1枚ずつ：
  1. Supabase から元の写真を取る（secret key。1回だけの Egress、約0.19GB）。
  2. Cloudflare に送る（`POST /images/v1`、署名付き、metadata に `source: migration`・`imageId`・`userId`）。
  3. `attach_migrated_clothing_media`。`'already'` なら、今送った Cloudflare の画像を消す。
  - 失敗した行は飛ばして最後に一覧を出す。もう一度流せば、残りだけが進む（`media_id` が null の行だけが対象）。
- 2 と 3 の間で止まった場合、Cloudflare に台帳のない画像が残る。最後に Cloudflare の一覧（metadata の `source: migration`）と台帳を突き合わせ、台帳にないものを表示する（消すのは確認のあと）。
- Supabase の写真はこのスクリプトでは消さない。

## 11. 本番の切り替えと片づけ

| 段階 | 内容 | 誰が | 戻し方 |
|---|---|---|---|
| A | 025 を本番に適用（SQL Editor、手順書方式） | ユーザー | 足すだけなので、古いアプリはそのまま動く |
| B | アプリをデプロイ（プレビューで確認 → PR → マージ） | ユーザーの承認 | デプロイを戻す（B のあとに登録した写真は古いアプリでは出ない） |
| C | 移行スクリプト：ためし実行 → `--apply` | ユーザー | `media_id` を null に戻す SQL（手順書に入れる）。Supabase の写真は残っている |
| D | 確認：`media_id` が null の `clothing_images` が0件（下書きは対象外）、本番で一覧・詳細・Loop・線の写真が出る、Supabase の Egress が増えない | ユーザー＋Claude | — |
| E | 7日おく（判断待ち 13-3）→ Supabase の、移行した写真を消す（関所）→ migration 026：移行済みの行の `image_path` を null に、新しい `image_path` の書き込みを止める | ユーザーの承認 | E のあとは戻せない |

Vercel の環境変数は増えない（Cloudflare の値は着画で入っている）。

## 12. 安全性の確認点（レビューで見てほしいところ）

1. 他人の写真をつなげない：`media_id` の直接書き込みの禁止（列ごとの権限）、`attach_clothing_media` の持ち主の確認、`unique (media_id)`。
2. 公開解除・削除のあと、新しい署名付き URL が出ない：署名するのは RLS を通した本人の行と公開 RPC の結果だけ。出した URL は最長約7時間有効（そろえた期限のため。今の Supabase は最長1時間）。→ 公開解除のあと数時間見えうる。受け入れてよいか、レビューで判断してほしい。
3. 送り直しで写真が2枚にならない・消えない：`mediaId` を変えない、`attach` の冪等性、まとめて登録の再開。
4. 台帳が残らない：`detach`・`hard_delete_item`・掃除の3つで漏れがないか。掃除が `uploading` 中のものを消さない（`p_older_than` は1日）。
5. 移行の途中で止まっても、二重のコピー・消えた写真が出ない。

## 13. ユーザーの判断待ち（おすすめ付き）

1. **下書きの写真**：このプランでは Supabase に残す（**おすすめ**。理由は9章）／一緒に Cloudflare へ移す。
2. **移行スクリプトを流す人**：ユーザーが自分の端末で `!` を付けて流す（**おすすめ**。本番への書き込みで、`.env.local` の値を使うため）／Claude が承認をもらってから流す。
3. **Supabase の古い写真を消すまでの日数**：移行のあと7日（**おすすめ**。戻せる期間を残す。Supabase の Storage は枠内なので急がない）／すぐ。
4. **服の写真をアップロードの上限に数えるか**：数えない（**おすすめ**。10/27 の決定どおり。Cloudflare の保存は10万枚で、当面は足りる）／一般公開の前に数える。
