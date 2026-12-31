# T3 Code で ACP エージェントの返信にグラフを出すなら、テーマ変数だけで描いた HTML を html_render に渡す

## TL;DR

- T3 Code は、ACP エージェント（自作の private の TS プロジェクト）に自分の MCP サーバーを渡していた。その中に、HTML をスレッドに表示する `t3-code.html_render` があり、private の TS プロジェクトのモデルが呼ぶと成功した。
- 色と文字を T3 Code のテーマ変数（`var(--chart-1)`、`var(--foreground)`、`var(--font-sans)` など）だけで指定した図は、T3 Code のライトとダークの両方で T3 の配色に従った。日本語はゴシック体で出た。
- 先に試した「SVG を手元に書き、返信に `![](パス)` で載せる」形も表示はできた。ただし、PNG では日本語が「□」になり、SVG ではフォントの指定を書き換える必要があった。さらに、SVG の中の `prefers-color-scheme` は OS のテーマに従うと指摘されたので、採用しなかった。
- 見た目と正しさを安定させるため、モデルに HTML を自由に書かせず、用意した部品（棒グラフ、折れ線グラフ、数値カード、表）を選ばせる形を private の TS プロジェクトに実装する。この部品の形は、まだ検証していない。
- 確かめていないことは 3 つある。`/private/tmp` 以外のパスの HTML を `html_render` が表示するか、表示した後にファイルを消すとスレッドの図が消えるか、SVG の `prefers-color-scheme` が本当に OS に従うかである。検証日は 2026-11-22、モデルは `claude-opus-5-5`。

## 結論

T3 Code で ACP エージェントの返信にグラフを出すときは、色と文字を T3 Code のテーマ変数だけで指定した HTML 文書を作り、`html_render` で表示する。private の TS プロジェクトでは、部品（`bar_chart`、`line_chart`、`metric_cards`、`table`）を HTML に描くツールを足し、モデルがそのファイルのパスを `html_render` に渡す形にする（private の TS プロジェクトの Issue #286）。

## 読者の目的から表示を選ぶ

2026-11-25 の設計方針。A2UI のカタログには、使える部品や関数とともに、エージェントがそれらを使うときの指示を記述できる。private の TS プロジェクトでも部品を選ぶ目安を各ツールの説明に書く。これでモデルが適切な図を選べるかは未検証。[A2UI のカタログ仕様](https://a2ui.org/concepts/catalogs/)・private の TS プロジェクトの Issue #286

| 読者が知りたいこと | 返信で使う表現 |
| --- | --- |
| 複数モデルのどれが高得点だったか | 棒グラフで項目間の差を見せる |
| 同じモデルの得点が実行ごとにどう変わったか | 折れ線で順序のある推移を見せる |
| 今回の得点や前回との差はいくつか | 注目する少数の値を数値カードで示す |
| モデルと課題の組み合わせごとに正確な値を引きたい | 表で行と列をたどれるようにする |
| 実行が終わったかだけを知りたい | 文章で結果を伝える |

#286 の最初の実装対象は 4 部品。以後の候補は、実際の依頼で読者が何を判断したかったか、既存の表現では何が読み取りにくかったかを基に選ぶ。たとえばキャンセル要求と終了通知の前後関係が繰り返し問題になるなら、時系列の図を候補にできる。

### Issue artifact の読みやすさを確かめる

dotclaude で Issue artifact を作るときは、読者に答えてほしい問いを一つ決め、表示が崩れやすい条件でも答えを読み取れるか試す。たとえば feedback-loop #207 のタイムラインで知りたいのは、時間切れとキャンセル要求の前後関係だ。イベント名が長い場合、表示幅が狭い場合、二つのイベントの表示時刻が同じ場合でも、順序が分かるかを確かめる。記録から順序を特定できないときは、そのことも図から読み取れるようにする。blog の UI で同じ問題が起きたら、再現に使ったデータを Storybook のストーリーに残せる。[feedback-loop #207](https://github.com/thkt/feedback-loop/issues/207)・[Emil Kowalski の break-ui と learn-taste](https://github.com/emilkowalski/skills)

人が見た目を直したときは、その判断が役立つ条件と理由を一緒に残す。#207 の余白なら「時刻と説明は近くに置き、次のイベントとの間を空けると、一件ずつ順に追いやすい」と書ける。別の artifact を作るときにも、何をひとまとまりとして読ませたいかを基準に余白を決められる。

Issue の概要で結論が伝わるときは本文に書く。順序や修正前後の違いを目で確かめたいときに artifact を使い、判断してほしい問いは該当箇所の横に置く。#207 で試すなら、推奨するレイアウトに実際のイベントを入れ、時間切れとキャンセル要求の横で「どちらが先か読み取れるか」を聞く。別案を出すのは、同じ記録を見せても読み取りやすさに迷いが残るときでよい。[みのるん「認知負荷の減らし方」35〜37枚目](https://speakerdeck.com/minorun365/2026-11-lab-datsubotorunekku-ningen?slide=35)

### エージェントの作業を表示するときの参考資料

次の資料は、今後具体的な要望が出たときの比較候補として読む。以下は設計と検証の案で、private の TS プロジェクトでの動作は未検証。

| 確かめたいこと | 参考になる点 |
| --- | --- |
| 一つの応答の中で、計画、ツール実行、結果をどうたどるか | shadcn/ui の AI Elements は複数のステップを共通の `Trace` で表示する。#286 のグラフ・表を増やすかどうかとは別に、実行履歴の見せ方を検討するときに参照できる。[AI Elements](https://ui.shadcn.com/docs/ai-elements) |
| 承認待ちで画面を閉じた後、どこから再開できるか | ChatJS の会話復元とツール承認を手がかりに、ハーネス比較の課題を作れる。同じ操作を承認待ちにして再接続し、元の依頼と承認対象を識別できるか、承認後のツール実行が一回かを記録する。[ChatJS の設計ドキュメント](https://www.chatjs.dev/docs) |
| 別のエージェントが作業を引き継ぐのに何が必要か | Vercel Board は担当、経過、成果物を一つのスレッドに残す。Issue と T3 のスレッドだけでは追えなかった事例が出たとき、引き継ぎに何が欠けたかを比べる材料になる。[Vercel Board](https://vercel.com/blog/introducing-vercel-board) |
| 画面上で選択や入力が必要か | React でダイアログやコンボボックスを作る場合は、Base UI のフォーカス管理やキーボード操作を利用できる。読むことが中心のタイムラインや静的なグラフには導入する理由が薄い。[Base UI](https://base-ui.com/) |

### Eve の実装例と private の TS プロジェクトへの応用

Eve の Slack サンプルでは、モデルは文章で答えることも、表やグラフを組み合わせたカードを選ぶこともできる。カードを選ぶと、モデルは `card` ツールに部品とデータを渡す。その入力はセッションに残り、Slack ではカードとして、ターミナルでは通常のツール呼び出しとして表示される。[Eve のサンプル](https://github.com/vercel/eve/tree/d8837239348bd89de8c194292f10ede9a86bba04/examples/json-render-slack)

たとえば feedback-loop #207 で終了理由を知りたい人には「時間切れで終了した」の一文で足りる。どの処理に時間がかかったかを知りたい人には、タイムラインが役に立つ。private の TS プロジェクトにタイムラインを加える場合、モデルは時刻、出来事、終了理由を渡し、余白や折り返しは表示側で決める。同じ部品を別の返信でも使える。[feedback-loop #207](https://github.com/thkt/feedback-loop/issues/207)

Eve のツールはカードの内容を検証し、不備があれば修正箇所をモデルに返す。Slack レンダラーは生成途中のカードを更新し、呼び出しが失敗したり生成が途切れたりしたら途中の投稿を削除する。ツールが返す `{ posted: true }` は検証を通った時点の値なので、private の TS プロジェクトで表示の成否まで記録するなら、表示側の結果を使う。この例は公開コードを読んで確認した。Slack での実行は未検証。[カードツール](https://github.com/vercel/eve/blob/d8837239348bd89de8c194292f10ede9a86bba04/examples/json-render-slack/agent/tools/card.ts)・[Slack レンダラー](https://github.com/vercel/eve/blob/d8837239348bd89de8c194292f10ede9a86bba04/examples/json-render-slack/agent/lib/slack-card-renderer.ts)

## 採用した理由

| できるようになったこと | 仕組み |
| --- | --- |
| ACP エージェントの側を変えずに HTML を表示できる | T3 Code は、ACP の `session/new` で自分の MCP サーバーを渡す。private の TS プロジェクトの履歴の `tool_scope` では、送ったツール 95 個の中に `t3-code.html_render` と `t3-code.html_preview` があった |
| T3 Code のテーマに従う | `html_render` は、T3 Code のテーマ変数を `:root` に置いた枠で HTML を表示する。色をテーマ変数で指定すれば、アプリのテーマを切り替えたときに図の色も変わる |
| 日本語を出す | 文字の形は、`--font-sans` が指すアプリのフォントで描かれる。描画する側にフォントを持たせる必要がない |

部品を選ばせる形（Generative UI の分類でいう Static）は、thkt が選んだ実装の方針で、ここまでの検証には含まれない。安定するかは、private の TS プロジェクトの Issue #286 を実装した後に確かめる。分類は記事の整理（[Qiita](https://qiita.com/Takenoko4594/items/4387782ff8310427048e)、[Zenn](https://zenn.dev/peishim/articles/37ff4d894f8fbc)）に従った。

## 却下した案

| 案 | 却下した理由 |
| --- | --- |
| mpljs で SVG を書き、返信に `![](パス)` で載せる | T3 Code は表示した。ただし、PNG では日本語が「□」になった（`Glyph 25505 (採) missing from font(s) Inter`）。SVG は文字を `<text font-family="Inter">` で書くので、Inter が無い環境ではセリフ体になり、フォントの指定を書き換える必要があった。ライトとダークの切替は SVG の中の `prefers-color-scheme` に頼るしかなく、これは T3 Code ではなく OS のテーマに従うと指摘された。ファイルの置き場所と消すタイミングの管理も要る |
| mpljs の色を目印の色で塗り、後でテーマ変数に置き換えて `html_render` に渡す | 動いた。目印の色（`#010101` など）は SVG の中ですべて置き換わり、固定の色は残らなかった。ただし mpljs は npm に無く、git 依存で入れても `dist/` が作られないので、`node_modules/mpl/src/index.ts` をパスで import する必要がある。依存を増やさずに描ける部品の数に絞ったので、使わなかった |
| mpljs の公開デモ（`mpl.ivar.workers.dev`）の URL を書く | URL の `/v1/` の後ろは、定義の JSON を raw deflate で圧縮して base64url にした文字列である。2,502 文字の JSON が 1,188 文字になっていた。モデルには圧縮を計算できず、データも外部の Worker へ送られる |
| モデルに HTML を自由に書かせて `html_render` に渡す（Open-Ended） | ACP エージェントを変えずに使える。子スレッドで、手で書いた棒グラフの HTML を private の TS プロジェクトに `html_render` で渡させると、呼び出しは成功した。表示は目で確かめていない。thkt は、モデルが毎回書く HTML では見た目と目盛りの正しさがそろわないと判断し、部品を選ばせる形を選んだ。記事は Open-Ended の短所として、デザインのそろえにくさ、出力トークンの多さ、安全性を挙げる |
| json-render の画像の部品（`@json-render/image`、Satori） | 部品は Frame、Box、Row、Column、Heading、Text、Image、Divider、Spacer だけで、グラフが無い。Satori は文字をパスに変えるので、日本語フォントのファイルを渡す必要がある |

## 検証

| 項目 | 内容 |
| --- | --- |
| 検証日 | 2026-11-22 |
| モデル | `claude-opus-5-5`（HTML と SVG の作成、`html_preview`）。`html_render` を呼んだのは T3 Code に登録した private の TS プロジェクトで、モデルは記録していない |
| ツール | T3 Code（版は記録していない）、private の TS プロジェクト（commit は記録していない）、Bun 1.4.5、mpljs（`ivarvong/mpl` の commit `9d6e19e`）、Darwin 27.2.0（Apple silicon） |

### 再現手順

1. T3 Code に ACP エージェントを登録し、そのエージェントが受け取った MCP のツールの一覧に `html_render` があるかを確かめる。private の TS プロジェクトでは、ハーネスの設定ディレクトリの `run-history/` の最新の履歴の `tool_scope` に一覧がある。
2. 色と文字をテーマ変数だけで指定した SVG を、`<!doctype html>` で始まる HTML 文書に入れて保存する。`html` と `body` には背景色を付けない。
3. 自分のスレッドで `html_preview` に、その文書の絶対パスと `appearance: "dark"`、`appearance: "light"` を順に渡し、2 枚の画像を比べる。
4. 同じ文書から `<!doctype html>` を外した断片を `html_preview` の `path` に渡し、拒否されることを確かめる。
5. T3 Code の子スレッドで ACP エージェントに、その HTML を `html_render` で表示させる。
6. 比べるため、mpljs で日本語のタイトルを含む図を PNG と SVG で書き出し、SVG の絶対パスを `![説明](パス)` の1行で ACP エージェントに返させる。

### 結果

| 確かめたこと | 結果 |
| --- | --- |
| ACP エージェントへの `html_render` の受け渡し | private の TS プロジェクトが送ったツール 95 個の中に `t3-code.html_render` と `t3-code.html_preview` があった |
| ACP エージェントからの `html_render` | 呼び出しは成功し、private の TS プロジェクトは「表示しました」と返した。T3 Code はこの呼び出しを種類 read の操作として表示した。子スレッドの図は目で確かめていない |
| テーマ変数で描いた図 | ダークとライトのどちらでも、線、目盛り、文字の色が T3 Code の配色になった。日本語のタイトルと軸ラベルはゴシック体で出た |
| `path` で渡す HTML の形 | 断片は「`<!doctype html>` か `<html>` で始まる文書を渡すこと」として拒否された |
| Markdown の画像（比較） | `![採点の平均](/private/tmp/.../japanese.svg)` は画像として表示された。PNG の日本語は「□」、SVG の日本語は最初セリフ体だった |

## 見直す条件

- T3 Code が、ACP エージェントに MCP サーバーを渡さなくなったとき、または `html_render` の名前や引数が変わったとき。
- 部品の形を private の TS プロジェクトに実装し、T3 Code で表示を確かめたとき。この知見に結果を足す。
- ACP の仕様に、エージェントがクライアントに HTML や部品を渡す方法が入ったとき。
