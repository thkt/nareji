# Aiden Bai「Formally Verified TypeScript」の考え方と根拠（2026-12）

Aiden Bai が TLA-ts の紹介記事で述べた考え方を、公式サイト、GitHub の README、バグ一覧と照合した。TLA-ts は TypeScript / JavaScript を TLA+ に変換し、到達できる状態をたどる道具である。自分たちが採用した判断ではなく、手元では動かしていない。

## TL;DR

- TLA-ts は、TypeScript / JavaScript のファイルを TLA+ に変換し、到達できる状態をすべてたどる。変数が状態、状態を変える export 関数が遷移、同じファイルの真偽を返す export 関数が守る条件である。`npx tla <file>.ts` で、条件が壊れる手順を返す。モデル検査と証明を選べる。
- 実装とモデルを同じファイルに置く、と記事は書く。変換は普通のプログラムで、トークンを使わない。毎回コードから作り直すので、別の `.tla` 仕様がコードとずれる問題が無い、とする。README は、コードとは別の `[name].tla.ts` も受け付ける。
- 記事は、TLC と TLAPS を TypeScript で作り直し、ECMA-262 の意味論を TLA+ の `JS.tla` に書いた、と書く。README は TLC / TLAPM の TypeScript による作り直しと書く。Java が要らない、とは README に無い（未検証）。公式 docs の Introduction は Java 不要と書く。ブラウザの playground はある。手元では動かしていない。
- 記事は人気パッケージのバグ探しを報告する。照合日の一覧は 999 件で、件数と各件の中身は作者側の主張である（未検証）。例として、TypeScript 7 の JS API のパス正規化と、SolidJS の `createResource` でリトライ中も古いエラーを表示し続ける件を挙げる。後者は照合日の公開一覧に無い。
- 制約として、記事は研究プレビューであること、TypeScript をすべては理解できず誤訳や未対応があること、状態が多すぎて終わらない場合があること、通っても書いた条件が守られたというだけであることを書く。形式検証はテスト、E2E、DST、人の QA、可観測性を置き換えない、とも書く。

| 項目 | 内容 |
| --- | --- |
| 出典 | [Formally Verified TypeScript](https://tla-ts.com/blog)（TLA-ts のブログ）。導入と現状は [GitHub の README](https://github.com/aidenybai/tla-ts)。件数の一覧は [Bugs found](https://www.tla-ts.com/bugs) |
| 著者 | Aiden Bai |
| 公開日 | 2026-12-06（記事の日付。HTML の `time` も `2026-12-06`） |
| 照合日 | 2026-12-31 |
| 照合した範囲 | 記事本文。GitHub `aidenybai/tla-ts` の README（README を最後に変えた commit は `87e1585`、2026-12-29。リポジトリの main は `8706d97`、2026-12-30）。npm の `tla@0.0.37`。バグ一覧の見出しと `bugs.json`（999 件）。記事と README がリンクする公式 docs のうち、Introduction、Installation、How TLA-ts works、Limits、Proving、Quickstart。playground のページ。TypeScript のバグ詳細頁。TLA-ts 自体は実行していない |
| この記事を根拠にした Issue | なし |

## 中心の主張

**手元の TypeScript / JavaScript を TLA+ に変換し、到達できる状態をすべてたどれば、書いた条件が壊れる手順を、テストで思いつかなかった順序まで含めて返せる。** 記事は、エージェントがコードを書く速さに、人が確かめる速さが追いつかない、と書く。そのうえで、実装と検査を同じファイルに置き、形式検証を知らない人でもエージェントに実行させられる、とする。

## 考え方と根拠

| 考え方 | 記事が挙げる根拠 | 照合の結果 |
| --- | --- | --- |
| TypeScript / JavaScript を TLA+ に変換し、到達できる状態をすべてたどる。変数が状態、関数が遷移、守る条件は同じファイルの真偽を返す export 関数である。`npx tla <file>.ts` で、条件が壊れる手順を返す。モデル検査と証明を選べる | カウンタの例と、条件が壊れたときの手順の出力。迷路の例では、プログラムを状態と事象のグラフとして説明する | 記事に記述がある。README の「How it works」も、`npx tla [file].ts` で変換し、モデル検査して違反を見つける、と書く。CLI の節は、`npx tla tlapm` で TLA+ のモジュールか TypeScript ファイルの不変条件を証明できる、と書く。証明には手元の Z3 や Zenon などが要る、と README は書く。docs の Introduction は、状態・遷移・不変条件の対応を同じ向きで書く。出力が最短の手順かどうかは、記事のカウンタ例では手順が並ぶだけである。Solid の説明では最短の手順と書く。手元では実行していない |
| 実装とモデルが同じファイルなので、別の `.tla` 仕様がコードとずれる問題が無い。毎回コードから作り直す。変換は普通のプログラムで、トークンを使わない | 別ファイルの `Dashboard.tla` をコードと同期し続ける必要がある、という問題提起。変換はモデル呼び出しではない、という説明 | 記事に記述がある。docs の Introduction も、実行のたびに TypeScript から TLA+ を作り直し、同期すべき別仕様は無い、と書く。トークンを使わないことも docs にある。README は同じファイルでの検査を主に書く一方、コードとは別のモデルを `[name].tla.ts` に置くことも書く。別ファイルのモデルでは、ずれの問題は残る。docs の Limits は、別モデルでの合格は、モデルが呼んだ範囲のコードにしか及ばない、と書く |
| TLC と TLAPS を TypeScript で作り直し、ECMA-262 の意味論を TLA+ で書いている（`JS.tla`）。Java は要らない。ブラウザでも動く | 作者が TLC と TLAPS を TypeScript で作り直した、という説明。ECMA-262 の意味論（少なくとも test262 で動く範囲）を `JS.tla` として書いた、という説明。ブラウザで動かしたかった、という一文 | TLC / TLAPS の作り直しと `JS.tla` は記事にある。リポジトリには `packages/tla-ts/ecmascript/JS.tla` がある。docs の How TLA-ts works は、`JS.tla` を TLA+ で書いた JavaScript の解釈器と書く。test262 との一致率は公式トップが 95.88%（2026-12-07、51,538 / 53,755）と書く。この数字は公式の自己申告で、手元では測っていない。README は TLC / TLAPM の TypeScript による 1 対 1 の作り直しと書き、Java が要らないとは書いていない。README で確認できなかったので、Java 不要は未検証とする。公式 docs の Introduction は、TLC を TypeScript で作り直したので Java は要らない、と書く。docs の How TLA-ts works は、証明のどの段も JVM を起動しない、と書く。Installation は Node.js と npm が要ると書く。README のベンチマークは、比較対象の TLC 側の時間に JVM の起動を含む、と書く。ブラウザについては、記事は動かしたかったと書く。公式の [playground](https://tla-ts.com/playground) と `llms.txt` は、ブラウザでモデル検査できると書く。Installation は、ライブラリの `compile` は Node だけで動き、ブラウザでは playground を使う、と書く。playground では検査を実行していない |
| 作者がエージェントで人気パッケージを調べ、バグを見つけた。例は TypeScript 7 の JS API のパス正規化、SolidJS の `createResource` でリトライ中も古いエラーを表示し続ける件など。Solid ではモデルを書かず、本物のソースを動かすハーネスで、非同期の完了順をすべて試した | 記事が挙げる TypeScript、color-convert、Jotai、d3-format、semver の例。SolidJS の説明。多くのパッケージではエージェントが小さな `.tla.ts` を書き、Solid では本物のソースを動かすハーネスを書いた、という説明 | 人気パッケージを調べた、という記述は記事にある。記事本文は「約 1,000 件」とは書いていない。例を 5 件示したあと、「さらに 994 件」と一覧へ案内する。5 と 994 を足すと 999 である。照合日の [バグ一覧](https://www.tla-ts.com/bugs) の見出しは 999、`bugs.json` も 999 件、プロジェクトは 497 だった。件数は作者側の主張として扱う（未検証）。各件が本当のバグか、上流に報告され直ったかは確かめていない。一覧の発見者は 6 名で、大半は作者である。TypeScript の例は、一覧の先頭と [詳細頁](https://tla-ts.com/bugs/typescript) にあり、相対パスの正規化で親ディレクトリが落ちる、という内容だった。詳細頁は TypeScript の issue #63592 を挙げる。issue の本文は読んでいない。記事が挙げた color-convert、Jotai、d3-format、semver の要約は、`bugs.json` の該当件と一致した。SolidJS の `createResource` の件は記事にある。照合日の一覧と `bugs.json` に Solid のプロジェクトは無く、公開一覧では確認できなかった。ハーネスで完了順を試した、という手順も記事の記述だけで、再現していない |
| 検証がボトルネックになり、型・テスト・シミュレーション・証明・本番の信号を重ねる「検証の工学」に移る。形式検証はテストや E2E、DST、人の QA、可観測性を置き換えない | エージェントが人のレビューより速くコードを出せる、という見立て。各手法はプログラムの別の部分を見る、という説明 | 記事に記述がある。測定は無い。docs の Introduction も、モデル検査はテスト、E2E、可観測性を置き換えない、と書く。DST と人の QA は記事側の列挙である |
| 研究プレビューである。TypeScript をすべては理解できず、誤訳や未対応がある。状態が多すぎて終わらない場合がある。通っても、書いた条件が守られたというだけである | 記事の Limitations | 記事に記述がある。docs の Introduction と Limits も同じ制約を書く。Limits は加えて、型ごとの値が有限なので、範囲の外のバグは見つからない、と書く。合格は試した値の範囲に限る、という但し書きである。npm の最新は照合日時点で `0.0.37` だった |

## 手元の資料との関係

この節は、照合者が手元の資料と突き合わせて書いた関係である。TLA-ts は試していない。採否の判断でもない。

- [state-machine-check-in-app-language.md](../knowledge/state-machine-check-in-app-language.md) は、このマシンに Java が無く TLC を入れられなかったので、XState の全列挙で「悪い状態」と最短の手順を探した検証である。TLA-ts は、Java 無しで TLA+ 相当の検査ができる候補である。同じ通知の題材で比べる余地がある。まだ試していない。README では Java 不要を確認できていない。
- [formal-methods-playbook-mizchi.md](formal-methods-playbook-mizchi.md) は、実装から仕様を抜き出し、Z3 と TLA+ で反例を探す手順である。モデルとコードのずれは、操作ログをモデルに照らす trace-checking で詰める、と書く。TLA-ts は、検査対象のファイルから毎回モデルを作り直す、と記事と docs が書く。別の `.tla.ts` を置く使い方では、ずれの問題は残る。
- [ai-generates-trusted-checker-decides.md](../notes/ai-generates-trusted-checker-decides.md) は、AI が案を出し、合否は信頼できる小さな検査器が決める、という分担の考察である。fast-check は、実装がモデルや性質と同じように動くかを見る速い検査で、証明の代わりではない、と位置づけている。TLA-ts のモデル検査は、書いた条件について到達できる状態をたどる検査器の候補である。合格が意味するのは書いた条件までで、プログラム全体の正しさではない、と記事自身が書く。変換器と `JS.tla` と TypeScript で作り直した検査器のどこまでを信じるかは、まだ書いていない。

## 照合の結果

- **記事と一致したもの：** 同じファイルでの状態・遷移・条件、`npx tla` による検査と証明の選択、変換がトークンを使わないこと、モデルを毎回作り直すこと、TLC と TLAPS（README では TLAPM）の TypeScript での作り直し、`JS.tla`、研究プレビューであること、誤訳と状態爆発と合格の範囲、形式検証が他の検査を置き換えないこと。
- **README で確認できたもの：** `npx tla [file].ts` と `npm install tla` による導入。TypeScript / JavaScript から TLA+ への変換。`npx tla tlapm` による証明。別ファイルの `[name].tla.ts`。開発用ツールチェーンが Node 26 を要すること。ライセンスは MIT。
- **README で確認できなかったもの：** Java が要らないこと。ブラウザで動くこと。研究プレビューであること。バグの件数。
- **公式 docs で補ったもの：** Java 不要という記述（Introduction）。証明の段が JVM を起動しないという記述（How TLA-ts works）。playground（Installation と playground の頁）。合格は書いた条件と試した値の範囲に限る、という Limits。
- **件数：** 一覧の見出しと `bugs.json` は 999 件。記事は「さらに 994 件」と書く。約 1,000 件は、この公開件数の概数として扱い、各件の真偽は未検証である。
- **一覧に無かったもの：** 記事が詳しく書いた SolidJS の `createResource` の件。
- **動かしていないもの：** `npx tla`、playground、証明器、ベンチマーク、test262 の一致率。

## 照合の手順

1. 記事を取得する：`curl -fsSL https://tla-ts.com/blog`。日付は本文の `December 6, 2026` と `<time dateTime="2026-12-06">` を見る。
2. 記事の見出し「Trying it in real life」「Under the hood」「Limitations」を読む。件数は、例のあとに続く「さらに 994 件」の案内を見る。
3. README を取得する：`curl -fsSL https://raw.githubusercontent.com/aidenybai/tla-ts/main/README.md`。`Java` と `JVM` を探す。照合日の README では、`Java` は JavaScript の一部としてだけ現れ、`JVM` はベンチマークの説明に 1 回出る。
4. README の版を確かめる：`gh api 'repos/aidenybai/tla-ts/commits?path=README.md&per_page=1' --jq '.[0].sha'`
5. バグ件数を数える：`curl -fsSL https://www.tla-ts.com/bugs` の見出しと、`curl -fsSL https://tla-ts.com/bugs.json` の配列の長さ。
6. SolidJS の有無を見る：`bugs.json` で `Solid` と `createResource` を探す。照合日の版では 0 件である。
7. Java とブラウザの記述を docs で見る：`https://tla-ts.com/docs` と `https://tla-ts.com/docs/installation` と `https://tla-ts.com/docs/how-it-works`。
8. `JS.tla` の実在を見る：`gh api repos/aidenybai/tla-ts/contents/packages/tla-ts/ecmascript --jq '.[].name'`
9. npm の版を見る：`npm view tla version`

## 見直す条件

- 記事、README、バグ一覧の件数か、SolidJS の件の掲載が変わったとき。照合した README の commit は `87e1585`、npm は `0.0.37`、一覧は 999 件である。
- README が Java の要否を書いたとき。
- 手元で `npx tla` を動かし、[state-machine-check-in-app-language.md](../knowledge/state-machine-check-in-app-language.md) の題材と比べたとき。結果は `knowledge/` に書く。
- 公式が test262 の一致率か、対応する TypeScript の範囲を更新したとき。
