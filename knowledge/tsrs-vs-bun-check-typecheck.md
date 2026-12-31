# 型チェックと lint は Bun 1.5 の `bun check` と `bun lint` に寄せ、tsrs は入れない

## TL;DR

- tsrs 7.1.0-rc.5 を tack、rein、private の TS プロジェクトで測った。tack と rein は `bun check` より速くならず、tsc 7.0.2 を使う private のプロジェクトでは型チェックが約 2.8〜3.4 倍速くなった。ただし同じプロジェクトで、Bun 1.4.5 の `bun check` は tsrs `--fast` より速かった（91.5ms 対 121ms）。
- Bun 1.5 では `bun check` が TypeScript 7.1.1-rc を対象にし、差分チェック（`-i`）が入り、`bun lint` は `.oxlintrc.json` を読んで型を考慮したルールも動かせる（出典による。手元では未計測）。そのため Bun 1.5 が出たら型チェックと lint を Bun に寄せ、tsrs は入れないか、Bun を上げられない間のつなぎにとどめる。
- TS 7.1 で `es2026` の lib が正式になったので、上げた後に組み込み関数への書き換えでコードを整理できる。Bun で各関数が実際に動くか、`bun lint` と oxlint の結果が同じかは未検証。検証日は 2026-12-17。計測はコマンドの実行で、モデルの出力は判定に使っていない。

## 結論

Bun 1.5 が出たら、型チェックは `bun check`、lint は `bun lint --type-aware` に寄せる。tsrs は新しく入れない。Bun を上げられない期間があるなら、tsc を直接呼んでいるプロジェクトに限ってつなぎとして検討する。

## どの問いに使えるか

- 問い：tsrs を入れると型チェックや lint は速くなるか。tsrs と Bun 1.5 は組み合わせる意味があるか。TS 7.1 に上げるとコードの書き方を整理できるか。
- 対象：tack（06c8913、型チェックは `bun check`）、rein（524aff9、型チェックは `bun --check`、lint は oxlint と tsgolint）、private の TS プロジェクト（約190ファイル、約1.86MB。ac6d15d。型チェックは tsc 7.0.2、lint は oxlint 1.89.0 と oxlint-tsgolint）。
- 条件：box の 8 コア、Linux。手元での計測は Bun 1.4.5 までで、Bun 1.5 は計測していない。
- 関連する既存の記録：
  - [CI を1分以内にするプロンプトの実測](../sources/ci-under-one-minute-prompt.md)：2026-11-23 の時点で、`bun lint` は正式版 1.4.5 に無く canary にあること、canary の `bun lint` が oxlint より速かったことを記録している。
  - [Ramp が CI の時間を測り改善した手順](../sources/ramp-ci-3x-faster.md)：oxlint、`tsc`、Vitest を `bun lint`、`bun check`、`bun test` に替えた外部の事例。数字は記事の自己申告。
  - [OpenClaw の CI の計算資源削減](../sources/openclaw-ci-cost-reduction.md)：型検査を tsgo から tsrs に替えた外部の事例と、型認識の lint の backend を tsrs に替える PR への言及。
  - このページは、それらと違い、自分のリポジトリで tsrs と `bun check`、tsgolint と tsrs-lint を並べて測った結果と、それに基づく判断を書く。

## 採用した理由

- `bun check` をすでに使っている tack と rein では、tsrs に替えても速くならない。
- private のプロジェクトでは tsrs が tsc より速いが、Bun 1.4.5 の `bun check` のほうがさらに速い。Bun 1.5 は同じ TypeScript 7.1.1-rc を対象にし、差分チェックも持つので、tsrs を足す理由が薄い。
- `bun lint` が `.oxlintrc.json` と型を考慮したルールを扱えるなら、型チェックも lint も Bun だけで済み、tsrs と tsgolint を別に持たなくてよい。
- tsrs には、RC であること、型エラー時の終了コードが 2 であること、tsrs-lint で警告が増えたこと、という入れ替えの手間がある。

## 却下した案

| 案 | 却下した理由 |
| --- | --- |
| tsrs を tack と rein の型チェックに入れる | tack は `bun check` 112ms に対し tsrs 131ms、tsrs `--fast` 110ms。rein は 73ms に対し 114ms、111ms。速くならない |
| tsrs-lint を rein の lint に入れる | tsgolint 222ms、tsrs-lint 224ms、`TSRS_FAST=1` で 212ms。差は小さい |
| private のプロジェクトの型チェックを tsrs に置き換える | tsc より速いが、`bun check`（91.5ms）が tsrs `--fast`（121ms）より速い。Bun 1.5 を待つほうがよい |
| private のプロジェクトの lint を tsrs-lint に置き換える | 451ms から 196ms と速いが、`typescript(no-meaningless-void-operator)` の警告が 3 件増え、`--deny-warnings` で失敗する |
| tsrs で実行を速くする | tsrs がするのは型チェックと JS の出力で、bun は TS を直接実行する。置き換える実行の処理がない |

## 検証

| 項目 | 内容 |
| --- | --- |
| 検証日 | 2026-12-17 |
| モデル | 計測はコマンドの実行時間と出力の比較で、モデルの出力は判定に使っていない。記録をまとめた agent のモデル ID は残していない |
| ツール | tsrs 7.1.0-rc.5（対象 TypeScript 7.1.1-rc）、TypeScript 7.0.2、oxlint 1.89.0（private）・1.95.0（tack）・1.97.0（rein）、Bun 1.4.4 と 1.4.5、hyperfine |

### 再現手順

1. 対象のリポジトリを clone し、依存を入れる。tsrs 7.1.0-rc.5 は bunfig の `minimumReleaseAge`（3日）で入らないため、`--minimum-release-age 0` を付けて追加する。
2. hyperfine を `--warmup 2`、各 10 回で走らせる。型チェックは、今の typecheck スクリプト、tsc の直接実行、`tsrs --noEmit`、`tsrs --noEmit --fast`、`bun check` を比べる。
3. 型を考慮した lint は、oxlint を直接呼び、`OXLINT_TSGOLINT_PATH` に tsrs-lint を指定して、既定と `TSRS_FAST=0` で比べる。
4. 最大メモリは hyperfine が記録する最大常駐メモリで比べる。
5. 診断は、各 tsconfig で tsc と tsrs（既定と `--fast`）の出力を並べて比べる。わざと型エラーを入れた複製でも比べ、終了コードを記録する。

### 結果

#### tack と rein

| 対象 | 今 | tsrs | tsrs `--fast` |
| --- | ---: | ---: | ---: |
| tack typecheck（`bun check`） | 112ms | 131ms | 110ms |
| rein typecheck（`bun --check`） | 73ms | 114ms | 111ms |
| rein lint（tsgolint） | 222ms | 224ms（tsrs-lint） | 212ms（tsrs-lint、`TSRS_FAST=1`） |

- 診断は今の道具と同じで、`--fast` でも変わらなかった。
- 型チェックの最大メモリは、tack で約 131MiB から約 91〜94MiB、rein で約 107MiB から約 77〜83MiB に減った（約 23〜30% 減）。

#### private の TS プロジェクト

| 対象 | 今 | tsrs | tsrs `--fast` |
| --- | ---: | ---: | ---: |
| typecheck（`tsconfig.type-tests.json`、tsc） | 414ms | 148ms（約 2.8 倍） | 121ms（約 3.4 倍） |
| `tsconfig.json`（tsc） | 193ms | 97ms | 90ms |
| `test/tsconfig.json`（tsc） | 389ms | 139ms | 118ms |
| 型を考慮した lint（oxlint 直接、tsgolint） | 451ms | 196ms（tsrs-lint、約 2.3 倍） | 198ms（tsrs-lint、`TSRS_FAST=0`） |

- 参考：Bun 1.4.5 の `bun check --no-script -p tsconfig.type-tests.json` は 91.5ms で、tsrs `--fast` より速かった。
- typecheck の最大メモリは、tsc の約 250MiB から tsrs の約 88MiB に減った。`bun check` は約 118MiB。
- 診断は 3 つの tsconfig とも tsc と一致した。わざと型エラーを入れた複製でも一致し、記録時に改めて確かめても同じだった。割り当て順やチェッカー数を変えても、`--fast` で消えた診断はなかった。
- 型エラーがあるとき、tsc は終了コード 1、tsrs は 2 を返した。
- tsrs-lint では、`typescript(no-meaningless-void-operator)` の警告が 3 件増えた（テストファイル 1 か所、型テスト用ファイル 2 か所）。`--deny-warnings` が付いているため lint が失敗する。型テストで値を使ったことにするための書き方と見られるが、確かめていない。
- tsc を呼んでいるのは、package.json の typecheck、テスト準備のスクリプト、ミューテーションの worker の 3 か所。テスト準備のスクリプトには `bun` で型チェックする選択肢もある。
- このプロジェクトは `target` が `ES2023` で、`lib` は指定していない。

#### tsrs を使うときの注意

- まだ RC で、対象は TypeScript 7.1.1-rc。
- 型エラーのとき終了コードが 2 になる（tsc と `bun check` は 1）。
- bunfig の `minimumReleaseAge` があると新しい版がすぐには入らない。
- tsrs-lint を使うには `OXLINT_TSGOLINT_PATH` を指定するか、tsgolint を外す必要がある。
- rc.5 のリリースノートは、`--fast` が別のチェッカーの結果を再利用したときに他のファイルのエラーが消える問題は直したが、1 つのチェッカーの中でファイル順により結果が変わる別の問題が残ると書き、[#1371](https://github.com/oxc-project/tsrs/pull/1371) を参照している。ただし #1371 はその修正の PR で、2026-12-14（JST）にマージ済み。残っている問題を追う Issue が別に open かは確認できなかった。手元の計測では、この問題は再現していない。
- 出典：[tsrs 7.1.0-rc.5 のリリース](https://github.com/oxc-project/tsrs/releases/tag/v7.1.0-rc.5)（2026-12-16 JST 公開、2026-12-17 確認）。

## 外部の情報（出典付き、手元では未計測）

### Bun 1.5

- [`bun check` を TypeScript 7.1 にし、差分チェックを足す PR #46383](https://github.com/oven-sh/bun/pull/46383)（2026-12-12 マージ、2026-12-17 確認）：`bun check` の対象が TypeScript 7.1.1-rc になり、`-i`（`--incremental`）で、変更の影響を受けるファイルだけを確かめられるようになった。PR は、変更がなければ数十 ms で終わると示すが、Bun 側の計測なので未検証。`es2026` が `target` と `lib` に入り、既定の target になるとも書いている。
- [Bun 1.5 の破壊的変更をまとめる Issue #49571](https://github.com/oven-sh/bun/issues/49571)（2026-12-17 時点で open、確認日同日）：PR #46383 の説明では、7.0 に戻す切り替えはなく、これまで通っていたコードに 7.1 の新しいエラーが出ることがある。
- [`bun check` のドキュメント](https://bun.com/docs/runtime/check)（2026-12-17 確認）：エラーがあれば終了コード 1、なければ 0。
- [`bun lint` のドキュメント](https://bun.com/docs/lint)（2026-12-17 確認。以前の URL `/docs/runtime/lint` はここへ転送される）：`.oxlintrc.json` などの既存の設定を読める。`--type-aware` の型情報は `bun check` から取る。警告だけなら終了コードは 0 なので、警告でも失敗させたいなら `--max-warnings 0` を付ける。`--doctor` で、設定のルールのうちどれがネイティブに動くかを見られる。ドキュメントは、既存の oxlint の設定を読んだときに元の道具と同じものを報告すると書くが、手元では未検証。
- Bun 1.5 の正式リリースは、2026-12-17 時点でまだ出ていない（GitHub の最新リリースは 1.4.5）。太平洋時間の木曜に出るという話はユーザーから聞いたもので、未検証。
- private のプロジェクトは tsc を TypeScript 7.0.2 に固定して使っているので、Bun 1.5 の `bun check` に替えるなら、その固定も一緒に見直すことになる。

### TypeScript 7.1 の es2026 lib

出典：[Announcing TypeScript 7.1 RC](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/)（2026-12-04 公開、2026-12-17 確認）。`es2026` が正式な `--target` と `--lib` になり、宣言が追加された、または esnext から移された。

| 追加されたもの | 書き換えられそうな場所 |
| --- | --- |
| `Map`・`WeakMap` の `getOrInsert`、`getOrInsertComputed` | `get` して無ければ `set` するグループ分け、キャッシュ、メモ化 |
| `Uint8Array` の `toBase64`、`toHex`、`fromBase64`、`fromHex`、`setFromBase64`、`setFromHex` | `btoa` と文字列変換の組み合わせや、`Buffer` を経由した変換 |
| `Error.isError` | `instanceof Error` や `catch` の中の型ガード |
| `Array.fromAsync` | `for await` で配列に集めている処理 |
| `Iterator.concat` | 複数のイテレータを順につなぐ処理 |
| `Math.sumPrecise` | 浮動小数の誤差を抑えて合計する処理 |
| `JSON.rawJSON` と、元の文字列を扱う `JSON.parse` のオーバーロード | 大きな整数など、文字列のまま保ちたい JSON の値の扱い |

- TypeScript が足すのは型の宣言だけで、実際に動くかは実行環境による。Bun で各関数が使えるかは未検証。
- `lib` や `target` を `es2026` にしなければ型エラーになるので、tsconfig の見直しが要る。

## 判断

1. Bun 1.5 が出たら、型チェックは `bun check`、lint は `bun lint --type-aware` に寄せる。tsrs は入れないか、Bun を上げられない間のつなぎにとどめる。
2. 置き換える前に、`bun lint --doctor` でネイティブに動くルールを見て、`bun lint` と oxlint の結果の差を確かめる。警告で失敗させる今の運用に合わせるなら `--max-warnings 0` を付ける。
3. 上げた後で、`lib` と `target` を見直してから、es2026 の組み込み関数に書き換えてコードを整理する。書き換える前に、使う関数が Bun で動くことを確かめる。

## 見直す条件

- Bun 1.5 の正式版で、`bun check` や `bun lint` の結果が tsc や oxlint と違ったとき。
- tsrs が正式版になり、`bun check` より速い、または差分チェックを持つようになったとき。
- private のプロジェクトで Bun を上げられない事情が続き、tsc の型チェックの時間が問題になったとき。

## 採用後の記録

反映先はまだない。Bun 1.5 の正式リリース後に判断する。

| 見直し日 | 観測期間と対象件数 | 再発や新たな手戻りとその根拠 | 判断と理由 |
| --- | --- | --- | --- |
| 2026-12-17 | 未観測 | 未観測 | 保留。Bun 1.5 の正式版で `bun lint` と oxlint の差、es2026 の関数が Bun で動くかを確かめる |
