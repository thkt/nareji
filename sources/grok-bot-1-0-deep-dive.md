# swyx の動画「Deep Dive on Grok Bot 1.0」の考え方と根拠（2026-12）

swyx が X に投稿し、Latent Space の YouTube チャンネルでも公開した約63分の動画を整理する。収録は AI Engineer CODE で、話し手は Lauren Tan（poteto）と Matt Palmer（mattyp）である。チームの全員が bot を持つと何が起きるかを、製品のデモと、スキル・評価・ハーネスの作り方から見る。自分たちが採用した判断ではない。

このページの動画の中身（発言の要約と、公式の章の開始以外の時刻）は、2026-12-07 以前の視聴パスの要約に依る。この照合では、音声や画面と突き合わせていない。独立に確かめたのは、X の投稿、YouTube の題名・公開日・長さ・説明欄の章の一覧、Latent Space の番組ノートである。

## TL;DR

- ナレッジにまだ無い中心は4点である。スキルは呼ばれたときだけ読ませる。新しいスキルの評価は、別の系統のモデルに目隠しで判定させる。スキルには、バグ1件向けの応急ではなく、変わらない上位の原則を書く。今はハーネスがモデルを支えているが、モデルが賢くなれば作り込んだコーディングのスキルは要らなくなる、という見立てである（見立ては意見）。
- 自分の bot に、同僚の bot と Slack で詰めて PR を持ち帰らせる話は、図で示されただけで、実際の画面はなかった（視聴パス）。bot には、誰の言うことを優先するかという感覚がまだない、と述べる。
- `in-your-own-words` と「All code is slop」は、すでに [in-your-own-words-poteto.md](in-your-own-words-poteto.md) と [all-code-is-slop-poteto-talk.md](all-code-is-slop-poteto-talk.md) にある。
- PR の件数などの数字は講演者の自己申告で、測り方は示されない。事業の評価額や利用者数は、画面の数字が一部食い違っていたため、このページには書かない（視聴パス）。
- 動画の中身は視聴パスの要約に依り、この照合では音声と突き合わせていない。

| 項目 | 内容 |
| --- | --- |
| 出典 | [swyx の X の投稿](https://x.com/swyx/status/2128724609763877013)（動画つき）と、[Why AI Agents Are Turning Into Bots — Lauren Tan & Matt Palmer](https://www.youtube.com/watch?v=wyM8cSv85hk)（YouTube、チャンネルは Latent Space）。番組ノートは [Latent Space の頁](https://latent.space/p/deep_dive_on_grok_bot_1_0_lauren_tan_matt_palmer_spacexsi/) |
| 著者・発行元 | 投稿者は swyx。話し手は Lauren Tan（poteto）と Matt Palmer（mattyp）。収録は AI Engineer CODE |
| 公開日 | YouTube は 2026-12-03 20:28 PST（2026-12-04 13:28 JST）。X の投稿は 2026-12-04 05:34 UTC（2026-12-04 14:34 JST） |
| 長さ | YouTube は 3,758 秒（62分38秒）。X の動画は 3,760 秒。番組ノートは 63分と書く |
| いいね | 902（照合日の X API 取得時） |
| 照合日 | 2026-12-07 |
| 照合した範囲 | X の投稿の本文とメタデータ、YouTube の題名・公開日・長さ・説明欄の章の一覧、Latent Space の番組ノート。動画の中身は視聴パスの要約に依り、音声や画面とは突き合わせていない |
| この資料を根拠にした Issue | なし |

## 中心の主張

**スキルは既定では読ませず、評価は別系統のモデルに目隠しで任せ、スキルには変わらない上位の原則だけを書く。** 今はインフラ、権限、実行の効率といったハーネスがモデルを支えている。ただしモデルが良くなれば、ハーネスが担ってきた部分をモデルが飲み込み、作り込んだコーディングのスキルは要らなくなる、という見立てである。見立ては意見であり、測定は示されない。

製品側の話として、チームの全員が bot を持つと、自分の bot に同僚の bot と Slack で話させて、変更を詰めて PR を持ち帰らせられる、と述べる。視聴パスによれば、この流れは図で示されただけで、実際の画面はなかった。

## 考え方と根拠

「視聴パス」と書いた時刻と要約は、2026-12-07 以前の視聴の記録であり、この照合では音声と突き合わせていない。公式の章の開始時刻は、YouTube の説明欄で確かめた。リンクは YouTube のその位置を開く。

| 考え方 | 動画の記述（視聴パス） | 照合の結果 |
| --- | --- | --- |
| スキルは呼ばれたときだけ読ませる | スキルを一度に載せすぎると文脈からあふれ、途中がランダムに切れる。あるスキルがあるだけで別のスキルが壊れることがあり、これを「spooky action」と呼ぶ。そのため `disable-model-invocation: true` にし、呼ばれたときだけ読ませる（約22:58） | 動画の音声とは未照合。公式の章では、この時刻は [17:24 Making a skill restate the task](https://www.youtube.com/watch?v=wyM8cSv85hk&t=1044s) と [24:22 Optimizing skills with SkillOpt](https://www.youtube.com/watch?v=wyM8cSv85hk&t=1462s) のあいだである。`disable-model-invocation: true` 自体は、pstack の `in-your-own-words` にあり、[in-your-own-words-poteto.md](in-your-own-words-poteto.md) で確かめてある。ただし、チームのスキル全般の既定であることは、公開の skill の本文だけでは分からない。効果の測定は無い |
| 新しいスキルの評価は、別系統のモデルに目隠しで判定させる | モデルには、同じ系統が出した答えをひいきする癖がある。そのため、評価の判定は別の系統のモデルに、目隠しで行わせる（公式の章は [26:58 Blind comparisons and skill evals](https://www.youtube.com/watch?v=wyM8cSv85hk&t=1618s)） | 動画の音声とは未照合。章の題は説明欄と一致する。番組ノートも「Blind comparisons and rubrics for grading agent skills」と書く。ひいきの癖や、目隠しの手順の実物は、この照合では見ていない。測定も無い |
| バグ1件ごとに専用のスキルを書かない | スキルは、変わらない上位の原則を書く。1件のバグを塞ぐための、範囲の狭いスキルは書かない | 動画の音声とは未照合。同じ著者の講演 [all-code-is-slop-poteto-talk.md](all-code-is-slop-poteto-talk.md) は、訂正を rules の行ではなく決定論的な検査にすると述べる。向きは近い。測定は無い |
| 今はハーネスがモデルを支えている | ハーネス（インフラ、権限、実行の効率）が、今のモデルを支えている。モデルが賢くなればハーネスを飲み込み（eat the harness）、作り込んだコーディングのスキルは要らなくなる、という見立てである（視聴パスは約26:17） | 動画の音声とは未照合。見立ては意見である。公式の章 [31:34 What the harness owns](https://www.youtube.com/watch?v=wyM8cSv85hk&t=1894s) は、視聴パスの時刻より約5分後ろである。ずれの理由は、この照合では分からない。番組ノートは「What the harness still owns as the models get better」と書く |
| bot 同士で詰めて PR を持ち帰る | poteto が自分の bot に、同僚の bot と Slack で話して変更を詰め、PR を持って帰ってくるよう頼む（約37:29）。流れは図だけで、実際の画面はなかった。bot には、自分が誰か、Slack で誰の言うことを優先すべきか、という感覚がまだない、と述べる | 動画の音声・画面とは未照合。X の投稿本文に、同僚の bot と Slack で話して PR を持ち帰らせる、という要約がある。公式の章は [34:27 Two bots and one pull request](https://www.youtube.com/watch?v=wyM8cSv85hk&t=2067s)。番組ノートは、2つの bot の受け渡しには触れるが、図だけだったかどうかは書いていない |
| 不要な大がかりな仕組みを戒める | 必要でもないのに、1万語のプロンプトや agent の工場を作ることを「productivity theater」と呼んで戒める（約39:53） | 動画の音声とは未照合。公式の章では、この時刻は「Two bots and one pull request」の区間にある。同じ著者の講演は、自動化の前にコードベースを直すと述べ、説明欄の章題は「Foundations before software factories」である（[all-code-is-slop-poteto-talk.md](all-code-is-slop-poteto-talk.md)） |
| 領域の言葉で頼む | イージング曲線（easing curves）のように、領域の言葉を使って頼む（約18:48） | 動画の音声とは未照合。公式の章では、この時刻は「Making a skill restate the task」の区間にある。領域の言葉を集める考察は、[vocabulary-for-asking-agents.md](../notes/vocabulary-for-asking-agents.md) にある |

## 既存ページにある話

次の2つは、この動画でも触れられるが、すでにページがある。視聴パスの時刻を添える。

| 話 | 視聴パスの時刻 | 既存のページ |
| --- | --- | --- |
| 「All code is slop」 | 約15:29。公式の章 [15:29 11,000 pull requests and the revert rate](https://www.youtube.com/watch?v=wyM8cSv85hk&t=929s) の開始と重なる | [all-code-is-slop-poteto-talk.md](all-code-is-slop-poteto-talk.md)。YouTube の説明欄も、Lauren の CODE 講演として同じ動画（`O_zcc6Xl12g`）をリンクする |
| 目標を言い直させてから始める（`in-your-own-words`） | 約16:40。公式の章は [17:24 Making a skill restate the task](https://www.youtube.com/watch?v=wyM8cSv85hk&t=1044s) | [in-your-own-words-poteto.md](in-your-own-words-poteto.md)。原則の並べ方は [poteto-mode-principles.md](poteto-mode-principles.md)。同じ作者の製品紹介は [automate-anything-grok-bot.md](automate-anything-grok-bot.md) |

公式の章 [24:22 Optimizing skills with SkillOpt](https://www.youtube.com/watch?v=wyM8cSv85hk&t=1462s) と、後半のコンピュータ、Dune、フィードバックの各章は、視聴パスの要約に含まれておらず、このページでは扱わない。

## 講演が挙げる数字

数字はどれも講演者の自己申告で、測り方は示されない。視聴パスで聞き取った値であり、この照合では音声と突き合わせていない。事業の評価額や利用者数は、視聴パスによれば画面の数字が一部食い違っていたため、書かない。

| 項目 | 数字 | 照合の結果 |
| --- | --- | --- |
| チームが10月にマージした PR | 約11,000件。新機能は2割未満 | 未照合（測り方は分からない）。番組ノートは「about 11,000 PRs in October」「less than a fifth went toward new features」と書く。同じ 11,000件は、月は書かずに [all-code-is-slop-poteto-talk.md](all-code-is-slop-poteto-talk.md) にもある |
| poteto が先月出した PR | 約3,000件 | 未照合。同じ 3,000件は、[all-code-is-slop-poteto-talk.md](all-code-is-slop-poteto-talk.md) に「講演者が1か月に本番へ出した PR」としてある |
| 個人の bot の数 | 10〜15 | 未照合。番組ノートと既存ページには無い |

## 手元の資料との関係（未採用）

この節は、照合者が既存のページと突き合わせた結果である。どの設定も変えていない。

| 動画の考え方 | 手元の資料 |
| --- | --- |
| 呼ばれたときだけスキルを読ませる | [fold-subagents-into-main-loop.md](fold-subagents-into-main-loop.md) は、スキルの説明だけを先に見せ、必要なときに中身を読み込ませる（段階的な開示）と書く。向きは近いが、仕組みは違う。記事は、説明を先に見せてモデルが中身を取る形である。動画は `disable-model-invocation: true` で、人が呼ぶまで読ませない形である（視聴パス） |
| 別系統のモデルに目隠しで判定させる | [skill-evals-makarevych.md](skill-evals-makarevych.md) は、skill ごとに adherence と effect を自分の環境で測ると書く。測る対象の分け方であり、判定者の系統や目隠しには踏み込まない。[eval-driven-development-makarevych.md](eval-driven-development-makarevych.md) は、同じ系統の書き方を好む偏りを避けるため、別の系統で採点するよう勧める。動画の理由付けと近い。同じ著者の「文章をコードに置き換える」プロンプト（[codebase-sweep-prompts.md](codebase-sweep-prompts.md)）は、残す文章を決める目隠し比較で、別の判定モデルに差分と成果物だけを渡し、枝の名前を外すと書く |
| バグ1件ごとに専用のスキルを書かない | [all-code-is-slop-poteto-talk.md](all-code-is-slop-poteto-talk.md) の、訂正を rules の行ではなく検査にする、という話と同じ向きである。[codebase-sweep-prompts.md](codebase-sweep-prompts.md) の @poteto のプロンプトは、エージェント向けの文章をコード、型、lint、テストに移し、繰り返す失敗は文章ではなく検査にすると書く |
| モデルがハーネスを飲み込む、という見立て | [fold-subagents-into-main-loop.md](fold-subagents-into-main-loop.md) は、モデルが良くなるほど、ハーネスが担っていた判断をモデルに移せると書く。同じ向きの見立てである。どちらも測定は無い |

## 限界

- **動画の中身は、この照合では確かめていない。** 発言の要約と、公式の章以外の時刻は視聴パスに依る。ハーネスの話の時刻（視聴パス約26:17と、公式の章 31:34）のように、ずれがある箇所もある。
- **話し手は当事者である。** poteto と mattyp は、例に挙げる製品のチームの一員である。結びは製品の案内である。
- **数字の測り方が分からない。** PR の粒度、新機能の定義、個人の bot の数え方は示されない（視聴パス）。
- **bot 同士のデモは、図だけである。** 実際に Slack で詰めて PR が開いた画面は、視聴パスでは確認できていない。
- **ハーネスを飲み込む、という話は意見である。** いつ、どの範囲で起きるかの根拠は示されない。

## 照合の結果

- **独立に確かめたもの：** X の投稿の存在、本文の題名「Deep Dive on Grok Bot 1.0」、話し手（poteto、mattyp）、収録が AI Engineer CODE であること、公開日時、長さ。YouTube の題名、公開日時、長さ、説明欄の章の一覧。Latent Space の番組ノートの章と、10月の約11,000件・新機能は5分の1未満、という記述。既存ページとの対応。
- **視聴パスに依り、音声とは未照合のもの：** 「考え方と根拠」の要約、公式の章以外の時刻、bot 同士のデモが図だけだったこと、productivity theater、easing curves、`disable-model-invocation: true` をチームの既定にしていること、poteto の約3,000件、個人の bot 10〜15。
- **書いていないもの：** 視聴パスによれば画面の数字が一部食い違っていたため省略した、事業の評価額や利用者数。SkillOpt、専用のコンピュータ、Dune、フィードバックの各章の中身。

## 照合の手順

1. X の投稿を取得する。投稿 ID は `2128724609763877013`。本文、作成時刻、公開指標、動画の長さを読む。
2. YouTube の題名を取得する：`https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=wyM8cSv85hk&format=json`。
3. YouTube の頁の HTML から、`publishDate`、`uploadDate`、`lengthSeconds`、説明欄の章の一覧を読む。
4. 番組ノートを読む：`https://latent.space/p/deep_dive_on_grok_bot_1_0_lauren_tan_matt_palmer_spacexsi/`。
5. 既存のページ（`in-your-own-words-poteto.md`、`all-code-is-slop-poteto-talk.md`、`skill-evals-makarevych.md`、`eval-driven-development-makarevych.md`、`fold-subagents-into-main-loop.md`、`poteto-mode-principles.md`、`automate-anything-grok-bot.md`）と突き合わせる。PR #61 の本文も見る。
6. 動画の中身は再視聴せず、視聴パスの要約と、独立に確かめた章の一覧・番組ノートとを分けて書く。

## 見直す条件

- 動画の音声や画面と、視聴パスの要約・時刻を突き合わせたとき。
- チームが、PR の件数や新機能の割合の測り方を公開したとき。
- pstack または Grok Bot の、スキルを読む既定の設定が文書として公開されたとき。
- bot 同士で PR を持ち帰る流れが、図ではなく実際の操作として公開されたとき。
- [codebase-sweep-prompts.md](codebase-sweep-prompts.md) の @poteto のプロンプトの整理が改訂されたとき。
