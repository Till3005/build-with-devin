# ガイド 22 — API で Devin を自動化する

**目標：** コードから Devin セッションを作成・操縦・観測する——最小権限の service user を発行し、v3 REST API を駆動し、組織ナレッジを管理し、定期セッションをスケジュールする。
**レベル：** 中級 · **所要時間：** 初めてのスクリプト化セッションまで約 40 分
**ソース：** [API reference](https://docs.devin.ai/api-reference/overview) + [Teams quick start](https://docs.devin.ai/api-reference/getting-started/teams-quickstart) + [Common flows](https://docs.devin.ai/api-reference/common-flows) · 公式ドキュメント確認 2026-11-30

> **エビデンス状態：** 公式ドキュメントに基づく運用ガイド。以下のエンドポイントはすべて v3 API リファレンスからの引用。実行コストはプランの通常セッション ACU。

## いつ使うか

呼び出し元が人ではなく*システム*のときに API を使う：

- **フリート自動化**——内蔵インテグレーションがカバーしないイベントでセッションを開くスケジューラやキュー（ガイド 6 は内蔵トリガー、API はその他すべてをカバー）。
- **外部オーケストレーション**——何を・いつ・どのプロンプトで実行するかを自前のツールが決め、Devin は実行レイヤーに徹する（V2EX の「Devin が 3 CLI を率いる」パターンの逆）。
- **リソース as コード**——ナレッジ・automation・シークレットを UI ポチポチではなくスクリプトで組織横断プロビジョニング。
- **セッション分析**——セッションの状態・メッセージ・添付を自前ダッシュボードに取り込む。

automation（ガイド 6）や Bot（ガイド 1–4）がそのトリガーをすでにカバーしているなら API は使わ**ない**——API は最終手段のレイヤーであり、開いたセッションは手動セッションと同じく課金される。

## メンタルモデル

```text
service user（API 向け identity、Member ロール）
        ↓
cog_ API キー  +  org id
        ↓
v3 REST 呼び出し  →  sessions / messages / knowledge / automations
        ↓
セッションは UI 起動と完全に同じ——同じ ACU、同じワークスペース
```

service user は API キーを持つ非人間の組織メンバー。作成したセッションは組織内で他メンバー同様に見える。実ユーザーとして開かない限り（Admin のみ）、帰属はデフォルトで service user。

## ステップ 1 — 最小権限 service user の発行

**Settings → Devin API → Service users** で：

1. **Provision service user**。用途が分かる名前に（`ci-pipeline`、`monitoring-bot`）。
2. ロールを選択——個別権限チェックはなく、ロールのみ：
   - **Member**——セッション作成・管理と大半の組織リソース（ナレッジ、シークレット）。*ほぼすべての用途でこれ。*
   - **Admin**——組織設定・メンバー管理・`ImpersonateOrgSessions` が加わる。設定管理や実ユーザーへの帰属が必要な場合のみ。
3. **Expiration** はデフォルト 30 日（7 / 90 / Never が選択肢、アカウント次第）。短いほど漏洩時の悪用期間を抑えられる——30 または 90 日にしてローテーションをカレンダーに登録。

`cog_…` キーは即コピー——一度しか表示されない。環境変数かシークレットマネージャに保管。リポジトリには絶対入れない。

## ステップ 2 — 最初のセッション

```bash
export DEVIN_API_KEY="cog_your_key_here"
export DEVIN_ORG_ID="your_org_id"   # Settings → Devin API ページ上部

curl -X POST "https://api.devin.ai/v3/organizations/$DEVIN_ORG_ID/sessions" \
  -H "Authorization: Bearer $DEVIN_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Create a simple Python script that prints Hello World"}'
```

レスポンスには `session_id` と Web アプリで開ける `url` が入る——実際に存在し、可視で、通常どおり課金されるセッション。

```bash
# 追加で操縦する
curl -X POST ".../sessions/$SESSION_ID/messages" \
  -H "Authorization: Bearer $DEVIN_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"message": "Please also add unit tests"}'
```

## ステップ 3 — ポーリングと成果物の回収

`GET .../sessions/$SESSION_ID` をポーリングし、`status` が `exit`、`error`、`suspended` のいずれかになるまで待つ。生成ファイルは `GET .../sessions/$SESSION_ID/attachments` で一覧し、各件を添付ダウンロードエンドポイント経由で取得——`307` で短命 URL にリダイレクトされる：

```bash
curl -L ".../organizations/$DEVIN_ORG_ID/attachments/$ATTACHMENT_ID/$ENCODED_NAME" \
  -H "Authorization: Bearer $DEVIN_API_KEY" -o "$ATTACHMENT_NAME"
```

添付一覧の `url` フィールドは *Web アプリ用* URL——ブラウザサインインが必要で API キーは通らない。スクリプト可能なのはダウンロードエンドポイント側。

## ステップ 4 — ナレッジとコンテキストをコード化

```bash
curl -X POST ".../organizations/$DEVIN_ORG_ID/knowledge/notes" \
  -H "Authorization: Bearer $DEVIN_API_KEY" -H "Content-Type: application/json" \
  -d '{"name": "Coding standards", "trigger": "When writing code",
       "body": "Use TypeScript strict mode. Run lint before committing."}'
```

ノートは list/get/update/delete 対応——インフラとして扱う：リポジトリでバージョン管理し、CI で適用。フリートの規約を各組織に手作業で同期しないための仕組み。

## ステップ 5 — automations で定期セッション

API での cron は **automations** エンドポイント。`schedule:recurring` トリガーに iCalendar `RRULE`（UTC 評価）を渡す：

```bash
# 平日 13:00 UTC ≈ 米東部夏時間 9 AM
'{"trigger": "schedule:recurring", "rrule": "FREQ=WEEKLY;BYDAY=MO,TU,WE,TH,FR;BYHOUR=13;BYMINUTE=0", ...}'
```

`ManageOrgAutomations` 権限が必要（Member にはない——Admin またはエンタープライズのカスタムロールが必要）。

## 非推奨面——その上に構築しない

| エンドポイント | 状態 | 代わりに |
| --- | --- | --- |
| `POST /playbooks` | 2026-10-24 以降作成で playbook なしのアカウントは `410`；書き込みは Skills に移行 | [Skills](skills-and-plugins.md) |
| `POST /schedules` | 2026-09-24 以降、移行済み組織で `403` | `/automations` + `schedule:recurring` |
| 添付の `url` フィールド | Web アプリサインイン必須 | `GET /attachments/{id}/{name}` ダウンロードエンドポイント |

## セッション帰属

API 作成セッションは service user のもの——自分のセッション一覧には出ない。実ユーザーとして実行するには作成ボディに `"create_as_user_id": "user_…"` を渡す。Admin ロールの `ImpersonateOrgSessions` 権限が必要。監査上の注意：成り代わりセッションも作成元の service user まで追跡可能。

## SDK という選択肢

TypeScript なら公式 **`@cognition-ai/sdk`**（beta）を優先：1 つの `createDevin` セッション API でクラウドとローカル CLI セッション両方を駆動し、型付き `devin.api` REST クライアントも付属——型とリトライ込み。Cloudflare Agents や AI SDK 向けのコンパニオンパッケージもある。本ガイドの REST レイヤーは SDK がラップしているもの。両方知っておく。

## 検証

- [ ] service user が **Member** ロール・有効期限 ≤90 日で存在
- [ ] `GET /v3/self` が service user の identity を返す
- [ ] スクリプト作成セッションが組織のセッション一覧に現れ `status` が取れる
- [ ] 後続の API メッセージが同じセッションに届く（Web アプリで確認）
- [ ] 添付が `url` フィールドではなく `307` エンドポイント経由でダウンロードできる
- [ ] `cog_` キーがリポジトリや CI ログではなくシークレットマネージャにある

## 落とし穴

- **デフォルトで Admin にする。** Member でセッション＋ナレッジ＋シークレットは足りる。Admin は組織設定と成り代わりを追加——漏洩時の被害半径が大きくなるだけ。
- **有効期限を無視。** キーはデフォルト 30 日で静かに死ぬ。ローテーションを管理しない本番 cron はいつかの火曜に止まる。
- **添付の `url` を使う。** API キーでは 401/ログインリダイレクト——ヘッドレスに動くのはダウンロードエンドポイントだけ。
- **`/playbooks` や `/schedules` の上に構築。** どちらも非推奨で、現代の組織では `410`/`403` を返す。
- **自分の一覧に出ると期待。** セッションは service user 帰属。人間が自分のものとして見る必要があるなら `create_as_user_id`（Admin）。
- **API を無料のオーケストレーションと思う。** 開くセッションはすべてプラン上の完全な Devin セッション——バグったリトライループは週間クォータを無人で燃やし尽くす。

## 知識チェック

1. なぜ CI の service user は Admin ではなく Member か？*（Member でセッション作成とリソース管理は可能——Admin は組織設定と成り代わりを追加し、CI に不要な分だけ漏洩時の危険を広げる。）*
2. cron が 1 ヶ月動いて突然全部 401。最初の容疑者は？*（service user キーの有効期限切れ——デフォルト 30 日。）*
3. API キーで `attachment.url` をダウンロードすると失敗するのはなぜ？*（その URL は Bearer 認証ではなく Web アプリセッションが必要——スクリプト用に `GET /attachments/{id}/{name}` があり、署名付き URL に 307 する。）*
4. API が間違った道具になるのはいつ？*（内蔵トリガーが存在するとき——スケジュール、Slack/GitHub/Linear イベント、継続的オーナーシップは automation と Bot がカバー済み。API はその他すべてのためのもの。）*

## ソース

- [Teams quick start](https://docs.devin.ai/api-reference/getting-started/teams-quickstart) — service user、ロール、最初のセッション
- [Common flows](https://docs.devin.ai/api-reference/common-flows) — auth → session → attachments → knowledge → automations、Python 付き
- [API overview](https://docs.devin.ai/api-reference/overview) — セッション帰属と `create_as_user_id`
- [Automations endpoint](https://docs.devin.ai/api-reference/v3/automations/post-organizations-automations) — `schedule:recurring` と RRULE セマンティクス
- [API release notes](https://docs.devin.ai/api-reference/release-notes) — `/schedules`、`/playbooks` の非推奨化日程
- [@cognition-ai/sdk](https://docs.devin.ai/sdk) — この面をラップする公式 TypeScript SDK（beta）

## 変更履歴

- 2026-11-30 — 公式 v3 API ドキュメントに基づく初版。独立再現エビデンスは未収録。curl パスはドキュメントからの逐語引用。
