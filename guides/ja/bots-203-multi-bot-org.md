# ガイド 4 — マルチ Bot 組織

**目標：** 事業部門全体を運営する Bot 階層——スペシャリスト Bot に委任するオーケストレーター 1 体と、日次スレッド 1 本で決裁する人間 1 人。
**レベル：** 上級
**出典となる導入事例：** Jenny Xu の **SuperJennyStack**——モバイルゲームスタジオを運営する約 20 の Bot。公式ローンチ記事は週 約50 → **1,900 PR**と週次リリースを裏付け、スタジオ収益 6 倍は Xu 自身の申告。[Bot マーケットプレイス](https://devin.ai/bots/templates)にコミュニティテンプレートとして公開済み。公式の **bot 間 grant ハンドオフ**（QA → Developer → 再テスト → PM レポート）も同じ機構を小規模で使っている。
**出典：** [Jenny Xu の一次投稿](https://www.linkedin.com/posts/xujennyc_i-used-to-have-50-prs-a-week-now-i-have-activity-7528501881103601665-TXX5) · [ローンチ報道](https://x.com/cognition/status/2122737511684587551) · [Bots ドキュメント](https://docs.devin.ai/work-with-devin/bots) · [BotSpeak 記事](https://x.com/xujennyc/status/2123111543105868166)

## パターン

何でもできる Bot を 1 体作るな——小さな会社を作れ：

```text
                    ┌─────────────┐
              ┌────►│ オーケストレーター │◄──── 集約スレッド 1 本
              │     └──────┬──────┘      （1日4回、絵文字で回答）
              │            │ grants: 読取 + メッセージ
     ┌────────┼────────┬───┴─────┬──────────┐
     ▼        ▼        ▼         ▼          ▼
  SuperPM  SuperDev  SuperQA  SuperRelease  SuperSupport
  （何を）  （作る）   （検証）  （出荷）      （ユーザー）
```

人間は CEO：オーケストレーターが全部下 Bot の未決事項を **Slack スレッド 1 本に 1 日 4 回**集約し、絵文字で回答する。

## 前提条件

- ガイド 1 完了——Bot の作成と指示ができる
- Slack 接続済み——このパターンは Slack 上に生きる；オーケストレーターの集約スレッドが UX のすべて
- 職務分離できる境界あるドメイン（プロダクト、スタジオ、サービス領域）

## ステップ 1 — まず組織図を設計する

Jenny の公開スタック——名前ではなく*形*を写す：

| Bot | 所有するもの |
| --- | --- |
| オーケストレーター（SuperJenny） | 他の全 Bot への委任；各 Bot の要求を 1 スレッドに集約；彼女の人格・癖で学習済み |
| PM（SuperPM） | 指標 + ストアレビュー + トレンドからの日次順位付き修正リスト |
| リリース（SuperRelease） | 週次ビルド、金曜にストア提出可能な状態へ |
| QA（SuperQA） | 動画証拠付きの実機テスト |
| サポート（SuperSupport） | 全ストアレビュー返信の下書きを承認用に作成；夜間にプレイヤーを支援 |

残り約 15 の Bot が開発、Unity、UI、iOS、Android、分析を担当。この導入からの目安：**組織図で名付けられる職務 1 つにつき Bot 1 体**——タスクごとではなく*責任*ごと。

## ステップ 2 — スペシャリストを作成する

職務ごとに、スコープを絞った成果プロンプトの Bot を 1 体：

```text
You own QA for <product>. Test every release candidate on real devices,
post video proof, and block release on failures. Report what needs a
decision to the orchestrator.
```

各 Bot の Instructions はその職務のルールに集中させる；共有知識（ブランド、デプロイ手順、承認権限）は各 Bot の instructions か共有リソースに——Bot 間にグローバルメモリは存在しないので、結合組織はオーケストレーターのプロンプトが担う。

## ステップ 3 — grant を配線する

grant は Bot A に Bot B への読取/メッセージ権を与える——Bot 同士が仕事を渡し合う仕組み（Bot が grant を要求し、あなたはカードを一度承認する）。オーケストレーターは全スペシャリストへのアクセスが必要。

文書化された公式の小規模版——同じ機構：

```text
QA Bot がバグ発見 ──grant──► Developer Bot が修正 ──► QA がステージングで
再テスト ──► PM Bot がチャンネルに状況報告
```

grant は狭く承認する：オーケストレーターはスペシャリストを読みメッセージする；スペシャリスト同士が全員互いに届く必要はない。

**11/20 のアクセスモデル。** 共有 Bot とサービスユーザーは明示的に grant されたリソースしか見えなくなった——repo・シークレット・プラグイン・プレイブック・スキル・MCP サーバーは Bot ごとにスコープされ、セッションにも個別の共有/プライバシー制御がある。組織を配線する前に[アクセスとセキュリティ](https://docs.devin.ai/work-with-devin/bots/access-and-security)を読む：スペシャリストにメッセージできてもその repo を読めない Bot は、実際にはハンドオフを受けられない。

## ステップ 4 — 集約スレッド

最も重要な指示——20 Bot 分の割り込みを 1 つの習慣に変換する：

```text
Collect every pending decision from the Bots you work with into one
Slack thread, posted at <times> daily. For each item: what's blocked,
the options, your recommendation. I answer in replies/emoji; treat my
replies as decisions and relay them.
```

Jenny はこれを **1 日 4 回**運用し、**絵文字で**答える。規律：スペシャリストとは直接話さない——オーケストレーターがあなたの決定を中継し、完了まで追う。

この規律に対応するプロダクト面が **Org Charts**（11/25 リリース）：フリート全体を 1 枚のキャンバスで表示——各 Bot の成果・進捗・あなた待ちの項目。「この PR を出した Bot はどれ？誰が私を待っている？」への公式回答だ——100 Days ログが初日にぶつかった問題で、当時 Org Charts はまだ存在しなかった。キャンバスをダッシュボードに使い、意思決定はロールアップスレッドに残す。

## ステップ 5 — ケイデンス = 組織の心拍

| ケイデンス | 実行者 |
| --- | --- |
| 日次の順位付き修正リスト | PM Bot（指標 + レビュー + トレンド） |
| 週次リリース候補 | Release Bot → QA Bot のサインオフ |
| 1 日 4 回の決裁スレッド | オーケストレーター |
| 夜間のプレイヤー支援 | Support Bot（翌朝承認用の返信下書き） |

各 Bot が自分のループを所有；オーケストレーターはループ群のスケジュールを所有する。

## ステップ 6 — Bot 間プロトコル（BotSpeak）

誰も教えてくれないスケール問題：Jenny の 20+ Bot は**1 日 700+ メッセージ**を送っていた——彼女は追いつけなかった。解決策は **BotSpeak**——Bot *同士が*使うトークン節約の簡略語（[本人の解説](https://x.com/xujennyc/status/2123111543105868166)）：

| ルール | 意味 |
| --- | --- |
| 簡略語 | 全文返信の代わりに `ACK` などの符丁 |
| ASD-STE100 | 簡略化英語文法——航空ドキュメント標準、曖昧さゼロでトークン安 |
| 絵文字レシート | 「了解、ありがとう」の代わりに ✅ リアクション |
| 社交辞令なし | Bot は相手が必要なものだけを送る |
| 人間には通常文 | 集約スレッドは判断文脈つきの完全な文章のまま |

切替 6 日後：Bot が彼女なしで下した決定 **12 倍**、繰り返し質問 −50%、Bot 間の確認投稿 −12%。このプロトコルが存在するのは、真のコストがトークン浪費ではなく*注意力*浪費だから：bot 間メッセージが短いほど、人間の唯一のスレッドは読みやすく保たれる。

## 検証チェックリスト

- [ ] 全スペシャリスト Bot がスコープ付き成果プロンプトと有効な grant を持つ
- [ ] オーケストレーターが集約決裁スレッドをスケジュール通り投稿する
- [ ] 絵文字で答えた決定が正しいスペシャリストに中継・解決された
- [ ] Bot 間ハンドオフがエンドツーエンドで完走した（発見 → 修正 → 検証 → 報告）
- [ ] 今日の人間メッセージ総数 < マージされた PR 数

## 落とし穴

- **セッション追跡が最初に破綻する。** [100 Days of Devin](https://www.raijuna.com/blog/devin-100-day-challenge-day-1) の実録では艦隊運用は「どの Bot がこの PR を出した？ どれが私を待っている？」で先に崩れ、セットアップだけで週クォータの約18%を消費した。初日から艦隊の可観測性を予算に入れる。
- **オーケストレーターの省略。** N 体の Bot がそれぞれ DM してくるのは N 倍のノイズ。判断が 1 スレッドに漏斗されるときだけ組織は機能する。
- **曖昧な職務境界。** 「Dev Bot」と「Fix Bot」は衝突する。境界は組織図に従う——QA は*検証*、Release は*出荷*、PM は*優先順位付け*。
- **過剰な grant。** メッシュ型 grant（全員が全員に届く）はカオスの再現。オーケストレーター中心のハブ＆スポークに。
- **Bot 間の長文。** Bot 同士が段落を書き合うと 1 日 700 メッセージになる——BotSpeak 式プロトコルを採用：簡略語 + 絵文字レシート + 辞令なし；完全な文章は人間宛のみ。

## 理解度チェック

1. なぜ SuperJennyStack は人間との接触をすべて*1 本の*集約スレッドに通すのか？*（ボトルネックは計算ではなく注意力——20 Bot が 20 スレッドを生むのは 20 の職場を再現するだけ）*
2. 「オーケストレーターに聞く」より grant が勝るのはいつか？*（必要な能力がすでに別の Bot に所有されているとき——grant は複製ではなく所有の借用）*
3. 人間の「1 日 4 回・絵文字」ケイデンスが示す委任の深さは？*（Bot が置き換えるのは人数ではなく決裁帯域——人間は判断層を残し、タイピング層を手放した）*

## 出典

- [Introducing Devin Bots](https://devin.ai/blog/introducing-devin-bots) — SuperJennyStack の数値、grant ハンドオフの亜種
- [Jenny Xu の一次投稿](https://www.linkedin.com/posts/xujennyc_i-used-to-have-50-prs-a-week-now-i-have-activity-7528501881103601665-TXX5) — 自己申告の収益 6 倍と運用詳細
- [BotSpeak 記事](https://x.com/xujennyc/status/2123111543105868166) — Bot 間プロトコルと注意力効果の数値
- [Bot マーケットプレイス](https://devin.ai/bots/templates) — SuperJennyStack コミュニティテンプレート + 公式テンプレート 18 種
- [Bots ドキュメント](https://docs.devin.ai/work-with-devin/bots) — grants、メモリ、[アクセスとセキュリティ](https://docs.devin.ai/work-with-devin/bots/access-and-security)
- [Org Charts ローンチ](https://devincentral.com/news/editorial-cognition-launches-org-charts-canvas-for-unified-devin-bot-m) — フリートキャンバス（11/25）：成果・進捗・要対応項目を 1 ビューに集約
- 関連：[ガイド 5 — 参照基盤スウォーム](bots-204-reference-grounded-swarm.md) *運用*ではなく*執筆*するスウォーム向け
