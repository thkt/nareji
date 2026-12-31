# GitHub CLI の `gh event listen`：PR の変化を、繰り返し読まずに待つ（2026-12）

GitHub は 2026-11-18 に、GitHub CLI `gh` v2.105.0 で `gh event listen` を preview として出した。Pull Request の変化を Event Streams で受け取り、届くまで待つコマンドである。きっかけは、hiraoku（@2020_hira）が 2026-12-27 に、CI を待つときは `gh run watch` よりこちらを使う、と書いた投稿である。Changelog、マニュアル、リリースノート、Event Streams の文書、投稿の本文と添付画像を読んだ。`gh event listen` そのものは、手元で実行していない。自分たちが採用した判断ではない。

## TL;DR

- `gh` v2.105.0（2026-11-18）で入った。土台は GitHub Event Streams で、こちらも preview であり、使うアカウントは waitlist で有効化される必要がある。対象は `github.com` の Pull Request に限る。マニュアルは GitHub Enterprise Server と GHE.com を対象外と書く。
- `--resource` に PR の URL、`--event` に種類を渡す。既定では最初の 1 件で終わる。`--count`、`--follow`、`--timeout`（時間切れは終了状態 8）、`--jq` / `--template` がある。出来事は stdout に CloudEvent の JSON を 1 行ずつ出し、状態の文言は stderr に出す。
- 購読の操作は `gh event subscription create` / `list` / `view` / `delete`。Changelog は、`gh pr create`、`gh pr view`、`gh run view`、`gh run watch`、`gh api` が、繰り返し読む代わりにこのコマンドを勧める、と書く。
- CI を待つときは、1 本の workflow の実行ではなく、PR の head についている check suite ごとに完了の出来事が来る。全部終わったかは、出来事のあとに検査の状態を読み直して判断する。
- 投稿は、待っているあいだの API 消費がほぼゼロだと書く。公式の文書が書くのは、繰り返し読まずに待てる、までである。消費量は測っていない（未検証）。照合日は 2026-12-31。

| 項目 | 内容 |
| --- | --- |
| 出典 | [Wait for pull request events with GitHub CLI](https://blog.github.com/changelog/2026-11-18-wait-for-pull-request-events-with-github-cli/)（GitHub Changelog）、[gh event listen のマニュアル](https://cli.github.com/manual/gh_event_listen)、[gh v2.105.0 のリリース](https://github.com/cli/cli/releases/tag/v2.105.0)、きっかけの [hiraoku の投稿](https://x.com/2020_hira/status/2136985071739691429) |
| 著者・発行元 | Changelog とマニュアルとリリースは GitHub。投稿は hiraoku（@2020_hira） |
| 公開日 | Changelog と v2.105.0 は 2026-11-18。投稿は 2026-12-27 |
| 照合日 | 2026-12-31 |
| 照合した範囲 | Changelog の本文、`gh event` / `gh event listen` / `gh event subscription` のマニュアル、v2.105.0 のリリースノート、[Using GitHub Event Streams](https://docs.github.com/en/integrations/how-tos/using-github-event-streams)、v2.108.0 のリリースノート（コメントの出来事の追加）、`gh pr view` / `gh run view` / `gh run watch` のマニュアル。投稿は本文と添付画像。返信は読んでいない。コマンドは実行していない |
| この資料を根拠にした変更 | なし |

## 中心の主張

**PR の変化を待つときは、状態を何度も取りに行く代わりに、変化が起きた知らせを受け取って止まる。** Changelog は、エージェントが Pull Request を輪の中で読み続ける代わりに、1 つのコマンドで待てる、と書く。マニュアルは、繰り返し読む代わりに変化を待つ用途だと書く。

きっかけの投稿は、エージェントが CI を待つときに `gh run watch` が API の枠を使う、という問題を挙げ、`gh event listen` を勧める。同じ投稿は、待っているあいだの API 消費がほぼゼロだ、とも書く。

## 考え方と根拠

| 考え方 | 資料の記述 | 照合の結果 |
| --- | --- | --- |
| v2.105.0 で入った | Changelog とリリースノートが、`gh` v2.105.0 で `gh event` を出したと書く | リリースの公開時刻は 2026-11-18T00:18:35Z。Changelog の日付も 2026-11-18 |
| Event Streams の上に載る | Changelog は GitHub Event Streams への対応と書き、Event Streams は GitHub.com で preview、利用には waitlist への登録が要ると書く | Event Streams の文書も public preview で、waitlist でアカウントごとに有効化する、と書く。有効でないアカウントは 403 になると書く |
| 対象は github.com の PR | `gh event listen` のマニュアルは、出来事は `github.com` の Pull Request だけで、GitHub Enterprise Server と GHE.com では使えない、と書く | マニュアルの本文で確かめた。Event Streams の文書は、GitHub.com だけで、GHE.com ではまだ使えない、と書く。Enterprise Server の除外は、マニュアル側の記述である |
| 待ち方の指定 | `--resource` に PR の URL、`--event` に種類。種類はフラグの繰り返しでも、カンマ区切りでもよい | マニュアルの Options と例で確かめた |
| 出来事の種類 | マニュアルは次の 6 つを挙げる。`com.github.pull_request.review.submitted.v1`（レビューが提出された）、`com.github.pull_request.comment.created.v1`（PR にコメントが付いた。レビューコメントは含まない）、`com.github.pull_request.state.changed.v1`（マージ、クローズ、再オープン、レビュー待ちへの変更、下書きへの変更）、`com.github.pull_request.head.changed.v1`（head が変わった。例は push のあと）、`com.github.pull_request.merge_conflict.v1`（マージの衝突がある）、`com.github.pull_request.check_suite.status.changed.v1`（head の commit の check suite が完了した。例は CI の workflow） | 2026-12-31 のマニュアルで 6 つとも確かめた。コメントの種類は、2026-11-18 の Changelog と v2.105.0 のリリースノートには無い。v2.108.0（2026-12-16）のリリースノートが、この種類の追加を書く |
| 既定では 1 件で終わる | 最初の出来事のあとで終わる。`--count` で件数、`--follow` で止められるまで聞き続ける。`--timeout` で待ち時間の上限を置き、先に上限へ達したら終了状態 8 | Changelog、マニュアル、Event Streams の文書が同じ動きを書く。マニュアルの `--timeout` は、秒数か `30s` や `10m` のような長さを受ける |
| 出力の分け方 | 出来事は stdout に、CloudEvent の JSON を 1 行ずつ出す。状態の文言は stderr に出すので、stdout には出来事だけが残る。`--jq` と `--template` で各出来事を整形できる | マニュアルの本文と Options で確かめた。Event Streams の文書も、1 行の JSON だと書く |
| 購読を直接扱う | `gh event subscription create`、`list`、`view`、`delete` | Changelog と `gh event subscription` のマニュアルで確かめた。購読は 24 時間で期限切れになり、アカウントあたりの同時数に上限がある、とマニュアルが書く。Event Streams の文書は、その上限を 100 と書く |
| ほかのコマンドが勧める | Changelog は、エージェントが自分で見つけるように、`gh pr create`、`gh pr view`、`gh run view`、`gh run watch`、`gh api` が繰り返し読みの代わりに `gh event listen` を勧める、と書く | `gh pr view`、`gh run view`、`gh run watch` のマニュアルに、その案内があることを確かめた。`gh run watch` の案内は、PR の workflow の完了を待つなら check suite の出来事を使え、と書く。2026-12-31 に読んだ `gh pr create` と `gh api` のマニュアル本文には、同じ案内は見当たらなかった。Event Streams の文書は、`gh` がエージェントからの呼び出しだと判断したときに勧める、と書く |
| CI の待ちは check suite 単位 | 1 つの PR には check suite が複数あることが多く、それぞれが完了時に自分の出来事を出す。全部の検査を待つなら、出来事のあとに `gh pr checks` などで読み直す | マニュアルと Event Streams の文書が同じ注意を書く。Event Streams の文書は、全部の検査が終わったことを示す出来事は無い、と既知の制限に挙げる。`gh run watch` が見る 1 本の実行とは単位が違う |
| 待っているあいだの API 消費 | 投稿は、待っているあいだの消費がほぼゼロだと書く。添付画像は、変化が無ければリクエストを出さない、という説明を載せる | 公式の文書が書くのは、繰り返し読まずに待てる、出来事が届いたら REST API で今の状態を取る、である。消費量の数字は、Changelog にもマニュアルにも無い。投稿の主張は未検証 |

出来事の中身は薄い。マニュアルは、`data.api_url` が変わった対象（レビュー、PR、check suite など）を指すので、何が変わったかはそれを読んで知る、と書く。同じ出来事が二度届くこともある、とも書く。聞き始めより前の変化は届かないので、待ち受けが始まったあとで、今の状態を一度読む必要がある。

## 資料の間で食い違う点

- **コメントの出来事。** 2026-12-31 の `gh event listen` のマニュアルと、v2.108.0 のリリースノートは `com.github.pull_request.comment.created.v1` を挙げる。同じ日に読んだ Event Streams の文書は、出来事の種類の表にこの名前を載せず、会話欄のコメントはまだ出来事を出さない、と既知の制限に残している。どちらが今の動きかは、実行していないので分からない。
- **勧めるコマンドの範囲。** Changelog は 5 つのコマンドを挙げる。マニュアルで案内を確認できたのは `gh pr view`、`gh run view`、`gh run watch` である。

## 限界

- **preview である。** Changelog も Event Streams の文書も、preview のあいだに変わりうると書く。Event Streams の文書は、API、出来事の種類、上限を短い予告で変えうると書く。
- **waitlist が要る。** コマンドを入れただけでは足りず、アカウントが Event Streams に有効化されている必要がある。
- **github.com の PR に限る。** Enterprise Server と GHE.com は対象外である。
- **1 本の workflow の完了待ちには、そのままでは足りない。** 届くのは check suite ごとの完了である。
- **聞き逃しがある。** 待ち受けの前、切断中、購読を作った直後の短いあいだの変化は届かない。
- **手元では実行していない。** 待ち受け、終了状態、API の消費、waitlist の有無は、どれも試していない。

## このリポジトリでの位置づけ

エージェントが CI の完了を待つ輪では、今は状態を繰り返し読む待ちが残りうる。このコマンドは、その待ちを出来事で止める候補になる。たとえば、このリポジトリの利用者が使うハーネスが CI を待つ箇所である。置き換えられるか、API の消費がどれだけ減るか、check suite 単位の待ちで足りるかは、試していない。

## 関連する既存のページ

- [CI を 1 分以内にするプロンプトの実測](ci-under-one-minute-prompt.md)：CI の時間そのものを測る。待ち方の話とは層が違う。
- [Ramp が CI の時間を測り改善した手順](ramp-ci-3x-faster.md)：CI を速くする側の記録。
- [MCP Events で作業を始める](mcp-events-extension.md)：上流の出来事で agent を起こす別の仕組み。こちらは GitHub の PR に限る。

## 照合の結果

- **照合した主張：** v2.105.0 と 2026-11-18、Event Streams と waitlist、github.com の PR に限ること、マニュアルが挙げる出来事の種類、既定で 1 件で終わること、`--count` / `--follow` / `--timeout`（終了状態 8） / `--jq` / `--template`、stdout と stderr の分け方、購読の 4 コマンド、check suite ごとに出来事が来ること。
- **未検証：** 投稿が書く、待っているあいだの API 消費がほぼゼロであること。公式の文書は、繰り返し読まずに待てる、とだけ書く。
- **読んでいないもの：** 投稿の返信。Event Streams の waitlist フォームの先。`gh event listen` の実行結果。
- **範囲外：** Event Streams の REST API を、`gh` を使わずに直接呼ぶ手順。webhook との比較の全体。

## 照合の手順

1. Changelog を取得する：`https://blog.github.com/changelog/2026-11-18-wait-for-pull-request-events-with-github-cli/`。日付、版、preview、waitlist、勧めるコマンドを読む。
2. マニュアルを取得する：`https://cli.github.com/manual/gh_event_listen`。対象ホスト、出来事の種類、フラグ、終了状態 8、stdout と stderr を読む。
3. リリースを取得する：`https://github.com/cli/cli/releases/tag/v2.105.0`。公開日と、`gh event listen` を入れた変更を読む。コメントの種類は `https://github.com/cli/cli/releases/tag/v2.108.0` で確かめる。
4. Event Streams の文書を取得する：`https://docs.github.com/en/integrations/how-tos/using-github-event-streams`。preview、waitlist、github.com 限定、check suite の制限、コメントの制限を読む。
5. きっかけの投稿を取得する。x.com が本文を返さないときは、`https://api.fxtwitter.com/2020_hira/status/2136985071739691429` の JSON から本文と日時を読む。添付画像も読む。
6. 勧める案内を見る：`https://cli.github.com/manual/gh_pr_view`、`https://cli.github.com/manual/gh_run_view`、`https://cli.github.com/manual/gh_run_watch`。

## 見直す条件

- Event Streams か `gh event` が preview を抜けたとき。対象ホスト、出来事の種類、上限を読み直す。
- Event Streams の文書が、コメントの出来事を種類の表に載せたとき。マニュアルとの食い違いを消す。
- 手元で `gh event listen` を実行し、CI の待ちと API の消費を測ったとき。結果を `knowledge/` に書く。
- ハーネスの CI 待ちを、このコマンドに置き換えるかを決めたとき。
