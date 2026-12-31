# azukiazusa「独立モデルとミューテーション検証で仕様を守る TanStack Oracles 入門」の考え方と根拠（2026-12）

azukiazusa の技術ブログの記事を、公式ブログと GitHub の一次資料、手元での実行結果と照合した。記事は TypeScript と Vitest の上で `@tanstack/oracles@0.0.1` を動かし、オラクルテストの書き方と、テスト側の甘さを疑う仕組みを説明する。自分たちが採用した判断ではない。rein への取り込みについての考えは、末尾の「自分たちへの示唆」に分けて書く。

## TL;DR

- TanStack Oracles は、守る約束を `law` として書き、同じ操作履歴を独立した単純モデルと本番コードの両方に流し、各時点の観測を突き合わせる検証フレームワークである。
- 記事の中心は、fast-check のモデルベーステストに、到達確認（constructed histories）、`check` の自己検査（calibration）、ミューテーションによるギャップ検出（`oracle-gaps`）を足す、という点である。
- TanStack DB の数字（15パッケージ、211のオラクルテストファイル、約42万行、378ケース中26ケースが落ちた話）は、公式ブログの本文と一致した。リポジトリ側で数え直してはいない。「100以上のリポジトリで、いずれもバグを見つけた」の中身は未照合である。
- 公式が対応すると書くテストランナーは Vitest 4.1 以降である。Bun テストで同じ例を流すと、生成キャンペーンが Vitest 固有の API で落ちた。ライセンスは MIT である。
- 手元では記事の例を `@tanstack/oracles@0.0.1` で動かした。`oracleProperty` と calibration は、記事どおり 11 件が通った。意図的なバグも検出した。`oracle-gaps` も動いたが、ギャップ数は記事の 17 ではなく 18 だった。

| 項目 | 内容 |
| --- | --- |
| 出典 | [独立モデルとミューテーション検証で仕様を守る TanStack Oracles 入門](https://azukiazusa.dev/blog/tanstack-oracles/)（azukiazusa のテックブログ2） |
| 著者 | azukiazusa |
| 公開日 | 2026-12-04 04:56 UTC（2026-12-04 13:56 JST）。RSS の `pubDate` |
| 記事が依った版 | 2026-12-04 時点の `@tanstack/oracles@0.0.1`（early preview。API は変わりうると記事も書く） |
| 照合日 | 2026-12-05 |
| 照合した範囲 | 記事の全文。公式ブログ2本（[Introducing TanStack Oracles](https://tanstack.com/blog/introducing-tanstack-oracles)、[TanStack DB 1.0 RC1: Going All In on Oracles](https://tanstack.com/blog/tanstack-db-1.0-rc1-going-all-in-on-oracles)）。GitHub [TanStack/oracles](https://github.com/TanStack/oracles) の LICENSE、ルートと `packages/oracles` の `package.json`、README、[Oracle checklist](https://github.com/TanStack/oracles/blob/main/packages/oracles/docs/oracle-checklist.md) の ORC-001〜016、[Roadmap](https://github.com/TanStack/oracles/blob/main/packages/oracles/docs/project/roadmap.md)、同梱の Agent Skills 5つ。npm の `@tanstack/oracles@0.0.1`。記事の例の手元実行 |
| 一次資料の版 | npm の `0.0.1`（公開は 2026-12-03 19:02 UTC、2026-12-04 04:02 JST）。GitHub の本文は main の `345938c`（2026-12-04 20:41 UTC、2026-12-05 05:41 JST）。タグ `@tanstack/oracles@0.0.1` は `a1323afa`。Skills の構成はタグ時点でも同じ5つだった |
| この資料を根拠にした Issue | なし |

## 中心の主張

**オラクルテストは、任意の操作履歴に対する正しい期待値を、本番コードから独立した単純モデルで計算し、同じ履歴を本番に流した結果と各時点で厳密に比べる。さらに、テスト側がバグのある状態に到達していないことと、到達しても見逃すことの両方を、フレームワークの仕組みで疑う。**

記事は、例示テストは想定済みのケースしか見られず、プロパティベーステストは状態が連続して変わる処理で期待値の計算と検査の甘さが残ると書く。TanStack Oracles は、プロパティベーステスト、モデルベーステスト、ファジング、ミューテーションテストを一つの枠にまとめ、実装とオラクルの両方を検証する、とする。

## 考え方と根拠

右の列の「記事に記述がある」は、記事の本文にその記述があることを指す。一次資料との突き合わせと、手元の実行は「照合の結果」に書く。

| 考え方 | 記事の記述 | 記事が挙げる根拠と照合の結果 |
| --- | --- | --- |
| 同じ操作履歴に、独立モデルと本番の2つの答えを突き合わせる。モデルは効率を捨てて単純に書き、本番のヘルパーを再利用しない | 公式ブログの「One history, two answers」を引き、タスク一覧の例では毎回 `filter` / `sort` / `slice` で上位3件を再計算すると書く | 公式の導入記事に、同じ見出しと、モデルが本番の照会保守コードを再利用すると同じバグを再生産しうる、という注意がある。記事の要約と一致する |
| 約束は `law` に、根拠（`authority`）と保証しない範囲（`limits`）と一緒に書く。本番の現在の挙動は証拠にはなっても根拠にはしない | `oracleProperty` の5要素の一つとして説明する | チェックリストの ORC-001 と一致する。`law.statement`、`law.authority`、`law.limits` は必須で、本番の出力は証拠であり根拠にはならない、とある |
| 登録は `law`、`histories`、`model`、`driver`、`check` に分ける。違反を報告できるのは `check` だけである | 5要素の責務として書く。`driver` は `observe` で公開観測だけを残し、合否は判定しない | ORC-003 と一致する。フレームワークはこれらを別の引数として受け、違反を報告できるのは check だけだとする |
| 1回の `oracleProperty` 登録で、固定シード、ランダムシード、固定履歴、calibration、決定性テストが自動で登録される。失敗時は違反した `law` と最小反例、再現用の Replay コマンドが出る | Vitest で 11 件が登録されると書き、出力例を載せる | ORC-007 は、固定シードと種なしのキャンペーンを走らせ、失敗時に再現手順を出すことを、フレームワークが強制すると書く。11 という件数自体はチェックリストには無い。手元の実行では 11 件が登録され、内訳も記事の一覧と同じだった |
| ランダムでは出にくい境界は、constructed histories と `states` で到達を強制する。到達しなければテスト自体が落ちる | `tie at limit boundary` の例を書く | ORC-015 と一致する。`states` の各状態は constructed history が入り、キャンペーンでその状態に入らなければ失敗する。既定では constructed history を 5 つの base で走らせる、とある。手元でも、constructed 側の到達回数は 5、生成側はシード次第で 0 または 1 だった |
| `check` が誤答を弾けるかは calibration で確かめる。本番は変えず、観測トレースだけを改ざんして渡す | 同優先度の並びを入れ替えて `top-tasks-order` が拒否するかを見る例を書く | ORC-006 と一致する。calibration は誤ったトレースか変異した `driver` を名付け、指定した law が拒否しなければ失敗する。手元では `calibration: swapped order for equal-priority tasks` が通った |
| `oracle-gaps` は `owns` に書いた本番コードへ小さな変異を入れ、オラクルが拒否できるかを見る。例外で落ちただけでは kill と認めず、再現性の無い検出もギャップにする | 55 個のミュータントのうち 38 が kill、17 がギャップだったと書く。内訳は crashed 6、extra-work 5、not-infected 3、not-observed 2、not-distinguished 1。例外を観測して law 違反にし、`work: { ratio: 1.0 }` を足すと 49 kill、6 ギャップになったとする | 仕組みの説明は、リポジトリの README と `oracle-gaps` の出力凡例と一致する。件数は、同じ例を手元で回すと 55 ミュータント、37 kill、18 ギャップだった。分類の種類は記事と同じだが、crashed が 7 で、記事より 1 件多い。記事の改善を入れたあとの再実行はしていない |
| フレームワークは、作者の Kyle Mathews が TanStack DB を 1.0 RC1 に仕上げる過程から生まれた。DB では 15 パッケージにわたり 211 のオラクルテストファイル（約 42 万行）がある | [TanStack DB 1.0 RC1: Going All In on Oracles](https://tanstack.com/blog/tanstack-db-1.0-rc1-going-all-in-on-oracles) によると書く | 公式ブログ（2026-10-29）の本文に、同じ数字がある。「211 oracle test files across 15 packages」「roughly 420,000 lines of tests」。リポジトリ側で数え直してはいない |
| テスト側のサブスクライバーが `insert` と `update` をどちらも `Map.set` で処理していたため、存在しない行への `update` を見逃した。判定を厳しくすると、履歴を足さずに既存の 378 ケース中 26 ケースが落ち、本番のバグが露呈した | 公式ブログの教訓として紹介する | 同じ公式ブログに、同じ経緯と「Without adding any histories, 26 of the existing 378 cases failed」がある。修正の PR として [TanStack/db#1995](https://github.com/TanStack/db/pull/1995) を挙げる。PR の中身と、378 件を手元で再実行したかは未照合 |
| 作者が npm の人気パッケージを含む 100 以上のリポジトリへ適用し、すべてのリポジトリからバグを発見した | 公式の導入記事の報告として書く | 導入記事（2026-12-03）に「more than 100 repositories」「it found bugs in every one」とある。例として node-lru-cache、Immer、react-headroom、react-spinkit への Issue や PR のリンクがある。件数の集計と、各リポジトリの「バグ」の中身は未照合 |
| パッケージ同梱の Agent Skills に従うと、エージェントはまず公開 API を `probe` して事実を集め、候補の `law` を提案し、人が承認してからオラクルを書く | `oracles-explore`、`oracles-design`、`oracles-review`、`oracles-setup` を挙げ、導入記事と同じプロンプトを載せる | リポジトリには、記事が挙げる4つに加え `oracles-evaluate-review` がある（0.0.1 のタグ時点でも5つ）。`oracles-explore` は、最新版を入れ、挙動を probe し、potential laws を提案して人の承認を待ってからファイルを書く、という順である。記事の要約と一致する。スキルをエージェントに渡して回してはいない |
| JavaScript / TypeScript 以外の言語へツールキットを移植することが、Roadmap の最優先の一つである。モデルの強化に TLA+ や Lean を使う方向にも触れる | 導入記事と Roadmap を引く | Roadmap は「A top priority: other languages」と書く。Lean と TLA+/TLC でモデルを強化し、本番コードの検査につなげることは、研究の方向として挙がっている。導入記事も、形式手法でモデルを強くする探索に触れる。いずれも予定日のある約束ではない、と Roadmap は断っている |

## 手元で動かした結果

記事のコード例を、新しいディレクトリに書き写し、`@tanstack/oracles@0.0.1`、`fast-check@4.11.0`（指定は `^4.10.2`）、`vitest@4.1.12`、`typescript@5.9.3`、Node.js v24.22.1 で実行した。日付は 2026-12-05 である。

動かした範囲は次のとおり。

- **`oracleProperty` と calibration、決定性テスト。** `npm test`（Vitest 4.1.12）は、1ファイル、11件が合格した。内訳は、固定シードの constructed と generated、ランダムシードの constructed と generated、固定履歴、calibration、決定性テスト5件で、記事の一覧と同じだった。constructed の到達回数は、記事と同じく `tie at limit boundary` が 5 だった。生成履歴の到達回数は、固定シードで 1、ランダムシードでも 1 だった。記事の出力例ではランダムシード側が 0 である。乱数シードが違うため、ここは一致しなくてよい。
- **意図的なバグ。** 記事と同じく、`affectsTop` で完了・削除を先に早期リターンするよう入れ替えると、11件中4件が失敗した。失敗は `OracleViolation` で、違反した `law`、最小化された履歴、Replay 用の環境変数が出た。記事の反例は、固定シード `20261204` の generated で、`upsert` のあと `remove` する2手だった。手元ではランダムシード側も落ち、shrink 後の履歴は同じ型（追加した要素を直後に除く）だったが、ID とシードは記事と異なる。検出の仕組みは再現できた。記事と同一の Replay コマンドまでは再現していない。
- **`oracle-gaps`。** 修正を戻したあと、記事と同じ `oracle-gaps --package . --source src/top-tasks.ts` を実行した。ベースラインは 11 件合格、55 ミュータントを約 1.4 秒で判定し、37 が kill、18 がギャップだった。記事は 38 kill、17 ギャップである。分類の種類（crashed、extra-work、not-infected、not-observed、not-distinguished）は同じで、記事が注目する `compareTasks` の `not-infected` と、`cachedTop.some(...)` を `true` にした `extra-work`、`tasks.values()` を `undefined` にした `crashed` も出た。crashed は記事の 6 に対して 7 だった。記事が次に示す、例外を観測して `work: { ratio: 1.0 }` を足した版の再実行はしていない。
- **Bun テスト。** 公式は Bun テストを対応ランナーとして書いていない。確認のため、同じファイルを bun 1.4.4 の `bun test` で流した。11件は登録されるが、生成キャンペーン4件が `@tanstack/oracles` 内部の `task.suite`（Vitest のタスク情報）を参照して `TypeError` で落ちた。固定履歴、calibration、決定性テストの7件は通った。Bun テストを公式の実行経路としては使えない。

動かしていないものは、「限界」に書く。

## テストランナーとライセンス

- **ライセンスは MIT である。** リポジトリ根の LICENSE は "MIT License"、著作権表示は "Copyright (c) 2026-present Tanner Linsley"。`packages/oracles/package.json` の `license` も MIT で、npm の `0.0.1` も同じだった。
- **公式が peer として書くテストランナーは Vitest だけである。** `packages/oracles/package.json` の `peerDependencies` は `vitest` が `^4.1.0 || ^5.0.0`、`fast-check` が `^4.0.0`。`engines` は `node: ">=20"`。キーワードにも vitest はあるが、Bun は無い。
- **`oracles-setup` も、フレームワークは Vitest 4.1 以降と fast-check 4 の上で動く、と書く。** リポジトリの既存ランナーが別なら、オラクル用に Vitest の設定を横に置き、既存スイートは変えない、とある。共存を想定して名前が挙がるランナーは Vitest、Jest、Mocha、`node:test`、AVA、uvu などで、Bun テストは列に無い。
- したがって、Bun をランタイムやパッケージマネージャとして使うことと、`bun test` をオラクルの実行器にすることは別である。後者は、公式の文書にも、手元の実行にも、対応しているとは言えない。

## 自分たちへの示唆

ここから先は記事の照合ではなく、自分たちの考えである。検証した判断ではない。

このツールの読みは、fast-check のモデルベーステスト（`fc.commands`、`fc.modelRun`）に、テスト自体が甘くないかを確かめる仕組み（constructed histories、calibration、`oracle-gaps`）を足したもの、でよいと思う。`law` に保証しない範囲を書く点は、[declare-proof-target-and-scope.md](../notes/declare-proof-target-and-scope.md) と同じ発想である。モデルと TypeScript 実装をつなぐ層としては、[combine-ts-verifiers-by-project-type.md](../notes/combine-ts-verifiers-by-project-type.md) が fast-check に置いた役割と重なる。

公開している [thkt/rein](https://github.com/thkt/rein)（JavaScript / TypeScript のリポジトリへ、静的検査と quality テストの反復コマンドを入れる CLI とプラグイン。対象は npm、pnpm、Bun と Vitest、Bun テスト。`@mizchi/mutator` を使う `mutation` と `improve-tests` スキルを持つ）への取り込みは、今は保留でよい。判断は、今回の調査では変わらない。理由は次の3つである。

1. `@tanstack/oracles` は 0.0.1 の early preview で、記事も API が変わりうると書く。rein は依存を固定バージョンで入れるため、追従の負担が大きい。
2. rein が入れるのは検査コマンドである。オラクルの中身（`law`、独立モデル、履歴、観測）はリポジトリごとに人が決めるもので、自動導入できる部分は少ない。
3. `oracle-gaps` は、rein の `mutation` と役割が重なる。

Bun テストへの非対応は、この保留を強める材料ではあっても、覆す材料ではない。rein が Bun テストのリポジトリを対象にするなら、オラクルのためだけに Vitest を横置きすることになり、導入の前提がさらに増える。

取り込む価値があるのは、パッケージそのものより考え方である。特に、calibration と到達確認は、ミューテーションとは別に効く。rein の `improve-tests` の手順へ、「状態を持つモジュールでは、単純なモデルと突き合わせるテストを書き、テスト側が誤答を弾けるかも確かめる」と足すのが、入りやすい。この手順の変更は、まだ書いていない。

## 限界

- **early preview である。** 記事も公式の導入記事も、early preview だと書く。API は変わりうる。
- **オラクルの実行は Vitest 前提である。** Jest や Mocha、Bun テストのリポジトリでは、別の Vitest 設定が要る。Bun テストで公式どおりに回せることは、文書にも手元の実行にも無い。
- **数字の中身の再集計はしていない。** 15パッケージ、211ファイル、約42万行、378件中26件は公式ブログの記述と一致しただけである。「100以上のリポジトリで、いずれもバグを見つけた」は、導入記事の文言の確認にとどまる。
- **モデルと本番の独立性は、フレームワークが強制しない。** ORC-002 は、モデルが本番の意味的な仕組みを再利用していないことの確認はレビューの責務だとする。
- **記事のギャップ改善（例外の観測と `work` 上限）の再実行、Agent Skills をエージェントに渡しての探索、TanStack DB 本体のオラクルの実行はしていない。**

## 照合の結果

- **一次資料と一致したもの：** 「1つの履歴、2つの答え」とモデルの独立性。`law` の必須項目と、本番出力を根拠にしないこと（ORC-001）。5要素の分離（ORC-003）。固定シードとランダム、Replay（ORC-007）。到達の強制（ORC-015）。calibration（ORC-006）。TanStack DB の 15パッケージ、211ファイル、約42万行、378件中26件。MIT ライセンス。Skills の進め方（probe、承認、それからファイルを書く）。Roadmap の他言語移植と、Lean / TLA+ は研究の方向であること。
- **一部だけ一致したもの：** `oracle-gaps` の仕組みと分類名。件数は記事の 38 kill / 17 ギャップに対し、手元では 37 kill / 18 ギャップだった。意図的なバグの検出と Replay の形式。shrink 後の具体的な履歴とシードは記事と異なる。
- **記述はあるが中身は未照合なもの：** 100以上のリポジトリで必ずバグを見つけたこと。378件を厳格化して26件が落ちた再現と、[TanStack/db#1995](https://github.com/TanStack/db/pull/1995) の中身。
- **動かしていないもの：** 記事後半のギャップ解消パッチの再実行。Agent Skills を使った探索。TanStack DB のオラクル群。

## 照合の手順

1. 記事の全文を取得する。`https://azukiazusa.dev/blog/tanstack-oracles/` を読み、公開日は `https://azukiazusa.dev/rss.xml` の `pubDate` で確かめる。
2. 公式ブログを取得する。`https://tanstack.com/blog/introducing-tanstack-oracles` と `https://tanstack.com/blog/tanstack-db-1.0-rc1-going-all-in-on-oracles`。15、211、420,000、378、26、100 の数字を本文で探す。
3. GitHub の一次資料を取得する。`TanStack/oracles` の LICENSE、`package.json`（ルートと `packages/oracles`）、README、`packages/oracles/docs/oracle-checklist.md`、`packages/oracles/docs/project/roadmap.md`、`packages/oracles/skills/*/SKILL.md`。main の tip とタグ `@tanstack/oracles@0.0.1`（`a1323afa`）の両方を見る。
4. npm で版とライセンス、peer を確かめる。`npm view @tanstack/oracles version license peerDependencies engines time`。
5. 記事の例を新しいディレクトリに書き、`npm install` して `npm test` を実行する。同じ変更を `affectsTop` に入れて失敗を見る。戻して `oracle-gaps --package . --source src/top-tasks.ts` を実行する。同じファイルを `bun test` でも流し、公式が書いていない経路の可否を見る。

## 関連する頁

| 頁 | 関係 |
| --- | --- |
| [declare-proof-target-and-scope.md](../notes/declare-proof-target-and-scope.md) | どの道具が、何に対して、どこまで保証するかを分けて書く、という整理である。`law.limits` と同じ発想である |
| [combine-ts-verifiers-by-project-type.md](../notes/combine-ts-verifiers-by-project-type.md) | TypeScript のプロジェクトの種類ごとに、fast-check でモデルと実装をつなぐ層を置く案である |
| [choosing-verifiers-by-failure-mode.md](../notes/choosing-verifiers-by-failure-mode.md) | 壊れ方ごとに道具を選ぶ整理である。この頁のツールは、そのうちモデルと実装の突き合わせと、検査の感度を見る側に当たる |
| [check-design-coupling-with-mutations.md](../knowledge/check-design-coupling-with-mutations.md) | コードを一箇所ずつ変えて、どの要件に影響するかを見る。calibration やミューテーションと隣接する |
| [state-machine-check-in-app-language.md](../knowledge/state-machine-check-in-app-language.md) | 状態機械の検査を、アプリの言語での全列挙で書く話である |
| [lean-proofs-in-products.md](../knowledge/lean-proofs-in-products.md) | モデル側の性質を Lean で証明する話である。導入記事と Roadmap が挙げる強化の方向と隣接する |
| [pstack-formal-verification.md](pstack-formal-verification.md) | 失敗を見たことのない検査は信じない、とする。calibration と同じ問題意識である |
| [formal-methods-playbook-mizchi.md](formal-methods-playbook-mizchi.md) | わざと壊した実装で、検査が赤になることを確かめる、と書く |

## 見直す条件

- `@tanstack/oracles` が early preview を離れ、API が固まったとき。または Bun テストなど、Vitest 以外の実行器が公式に対応したとき。
- [choosing-verifiers-by-failure-mode.md](../notes/choosing-verifiers-by-failure-mode.md)、[declare-proof-target-and-scope.md](../notes/declare-proof-target-and-scope.md)、[combine-ts-verifiers-by-project-type.md](../notes/combine-ts-verifiers-by-project-type.md) が改訂されたとき。
- rein の `improve-tests` に、モデルとの突き合わせと誤答の拒否を足すかを決めたとき。
