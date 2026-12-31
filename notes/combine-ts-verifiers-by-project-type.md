# TypeScript のプロジェクトの種類ごとに、検証の道具の組み合わせを考える（2026-12）

TypeScript のプロジェクトで、検証の道具をどう組み合わせるかを、種類別に整理した。手元では、この組み合わせを一通り回していない。検証もしていない。

## TL;DR

- 同じ TypeScript でも、ハーネス系とアプリケーションでは、当てる道具と、いちばん効く継ぎ目が違う、と考える。
- ハーネス系では、設計の不変条件は Quint、判定ロジックの性質は Lean、TypeScript 実装が同じように動くかは fast-check、という分担が候補になる。fast-check は、モデルと実装をつなぐ担当である。
- 公開している [rein](https://github.com/thkt/rein) の README は、Quint のモデルも Lean のモデルも、TypeScript 実装との対応は手作業で確認する、と書く。そこを機械化できると、いちばん効く（照合者の読み）。
- アプリケーションでは、土台は TypeScript の `strict` と Zod である。状態遷移は Quint の代わりに XState を本番コードへ置きやすく、経路の列挙は公式では `xstate/graph` を使う。Quint は、並行性や順序の問題がある箇所に絞る。ast-grep は、境界の抜けを機械的にはじくガードレールである。
- この頁は未検証の考察である。道具の基本的な位置づけは公式資料と既存の頁、rein の公開 README で確かめた。ハーネスやアプリへの採否は書いていない。

| 項目 | 内容 |
| --- | --- |
| 出典 | 手元で整理した、プロジェクトの種類ごとの組み合わせの案。公開している [rein の README](https://github.com/thkt/rein/blob/main/README.md) を材料の一つにした |
| 考察日 | 2026-12-05 |
| 考察の材料 | 上の案、rein の README と `models/`・`proofs/` の置き場所、このリポジトリの既存の頁、TypeScript・Zod・XState・fast-check の公式資料 |
| 検証 | なし。この組み合わせを、手元のハーネスやアプリで一通り回してはいない |

## 種類ごとに組み合わせを変える

[choosing-verifiers-by-failure-mode.md](choosing-verifiers-by-failure-mode.md)は、壊れ方ごとに道具を選び、TypeScript では ast-grep、型、fast-check、Quint の4層に落とせる、と整理する。この頁は、その4層を否定せず、プロジェクトの種類によって層の厚みと、継ぎ目の置き方を変える、という案である。

保証を書くときは、どの道具が、何に対して、どこまで保証するかを分ける。[declare-proof-target-and-scope.md](declare-proof-target-and-scope.md)の整理に従う。

ここでいうハーネス系は、CLI やエージェントのハーネスである。例は、公開している [rein](https://github.com/thkt/rein) である。アプリケーションは、画面やフォーム、外部 API、同期や決済などを持つ TypeScript の製品側を指す。境界は厳密ではない（照合者の読み）。

## ハーネス系

候補の分担は、次のとおりである。採否の判断ではない。

- Quint は、依存記録や hook の規則のような、設計の不変条件を確かめる。
- Lean は、判定ロジックの性質を証明する。
- fast-check は、TypeScript の実装が、上の2つと同じように動くかを確かめる。モデルと実装をつなぐ担当になる。

rein では、この分担の一部がすでに置いてある。README によれば、CI は `proofs/*.lean` のモデルを検証し、`bun run check` は `models/records.qnt` を実行して、依存記録の規則が 3 つの不変条件を破らないことを確かめる。README は続けて、どちらのモデルも TypeScript 実装との対応は手作業で確認する、と書く。`models/` にあるのは、確認した範囲では依存記録の Quint モデルである。hook の規則まで Quint で書いているかは、この頁では追っていない。

手作業の対応を機械化できると、いちばん効く、と考える（照合者の読み）。やり方の候補は、次の2つである。公式の機能としてつながっているわけではない。

- Quint の状態遷移は、fast-check の公式が説明する [Model based testing](https://fast-check.dev/docs/advanced/model-based-testing/) の `commands` と `modelRun`（非同期なら `asyncModelRun`）で、モデルベーステストとして書ける。無作為の操作列で、簡略化したモデルと実装を比べる。証明ではない。[choosing-verifiers-by-failure-mode.md](choosing-verifiers-by-failure-mode.md) も同じ公式資料を引いている。公式の Quint 側が勧めるつなぎ方は、[Model-based Testing](https://quint.sh/docs/model-based-testing) の `quint run --mbt` によるトレース再生である。
- Lean で証明した性質は、同じプロパティとして fast-check で TypeScript 側にも書ける。Lean の証明が任意の入力で成り立つことを示しても、TypeScript 側の対応は別に確かめる必要がある。既存の [lean-proofs-in-products.md](../knowledge/lean-proofs-in-products.md) と [lean-function-from-typescript.md](../knowledge/lean-function-from-typescript.md) も、検証は Lean 内までで、別言語側の根拠は別に要る、と整理している。fast-check はその根拠の候補であり、証明の代わりではない。

取消の題材で Quint のモデルを書いた記録は、[test-combination-for-run-cancel.md](test-combination-for-run-cancel.md) にある。そこでも、モデルが保証するのはモデル内の規則までで、TypeScript 実装は別に確かめている。

## アプリケーション

候補の分担は、次のとおりである。採否の判断ではない。

### `strict` と Zod を土台にする

[TypeScript の `strict`](https://www.typescriptlang.org/tsconfig/strict) は、コンパイル時の型検査をまとめて厳しくする設定である。Zod は、公式の [Intro](https://zod.dev/) によれば、TypeScript 向けのスキーマ検証のライブラリである。API、フォーム、外部データといった境界で、実行時に入力を検証する。公式は、スキーマから `z.infer` で型を取り出せると書き、`tsconfig.json` で `strict` を有効にすることを要求する。スキーマを正本にして型を導けば、実行時の検証とコンパイル時の型がずれにくい（照合者の読み）。

### 状態遷移は、XState を本番コードに置きやすい

アプリケーションでは、状態遷移の設計検査に Quint を置くより、[XState](https://stately.ai/docs) の状態機械を本番コードへ置く方がずれにくい、と考える（照合者の読み）。実行できるモデルが実装側に残るためである。

経路の列挙は、公式の [Graph & Paths](https://stately.ai/docs/xstate/v5/graph) によれば、本体の `xstate` に含まれ、`xstate/graph` から import する。古い `@xstate/graph` は非推奨である。`getShortestPaths` は各状態へ至る最短の経路、`getSimplePaths` は循環しない経路をすべて返す。列挙した経路をテストにできる。すでに [state-machine-check-in-app-language.md](../knowledge/state-machine-check-in-app-language.md) で、TLA+ と TLC を入れずに全列挙できることを手元で確かめている。同じ頁は、許された遷移をすべて通っても、拒否すべき操作を実装が受け付ける不具合は見逃せることと、「いつか必ず起こる」性質は対象外であることも書く。XState は Quint の完全な代替ではない。

### fast-check は、純粋なロジックと、XState のマシンに使う

純粋な関数の性質は、fast-check のプロパティベーステストで試せる。XState のマシンに対しては、`commands` と `modelRun` によるモデルベーステストが候補になる。公式の Model based testing の説明に沿う使い方である。証明ではない。XState の経路列挙（有限の経路を全部、または最短でたどる）と、fast-check の無作為の操作列は、役割が違う（照合者の読み）。

### Quint は、並行性や順序の問題がある箇所に絞る

アプリケーションの設計すべてを Quint で書くのは重い、と考える（照合者の読み。測ってはいない）。オフライン同期、再送、楽観的更新、決済のように、複数の主体や到着順で壊れやすい箇所に絞る。そこでは、XState の全列挙では足りない順序の問題を、モデル検査で見る候補になる。既存の [test-combination-for-run-cancel.md](test-combination-for-run-cancel.md) も、今のテストを通っても残る問いが出たときに手法を足す、と整理する。

### ast-grep は、機械的なガードレールにする

[ast-grep](https://ast-grep.github.io/) は、禁止したい構文の形を規則として書いて見つける道具である。たとえば、境界で Zod を通さずに `as` で型を付ける書き方をはじく、といった使い方が考えられる。証明にはならない。エージェントが書いたコードを、安くはじくポカヨケである（照合者の読み）。この規則を手元で書いて回してはいない（未照合）。[choosing-verifiers-by-failure-mode.md](choosing-verifiers-by-failure-mode.md) も、`as any` や網羅確認の欠落を構文で禁止する案を書いており、同じく未実行である。

## 主張と根拠

| 主張 | 基づくもの | 内容 |
| --- | --- | --- |
| ハーネス系とアプリケーションでは、組み合わせを変える | 照合者の読み | 種類ごとの案である。測った結果ではない |
| ハーネス系では、Quint が設計の不変条件、Lean が判定の性質、fast-check が実装とのつなぎである | 照合者の読み | 案である。rein はその一部を置いている |
| rein は、モデルと TypeScript 実装の対応を手作業で確認している | 手元の資料 | 公開 README の「開発」の節の記述である |
| その手作業の対応を機械化できると、いちばん効く | 照合者の読み | README の記述からの読みである。効果は測っていない |
| Quint の遷移は `commands` と `modelRun` で、Lean の性質は同じプロパティとして、fast-check に書ける | 手元の資料と推測 | 書き方は公式の Model based testing と既存の Lean の頁に沿う。rein でこのつなぎを回してはいない |
| アプリの土台は `strict` と Zod で、スキーマから型を導く | 手元の資料と照合者の読み | `strict` と `z.infer` は公式の説明である。ずれにくさは読みである |
| アプリの状態遷移は、XState を本番コードに置く方がずれにくい | 照合者の読み | 実行できるモデルが実装に残る、という整理である。完全な代替ではない |
| 経路の列挙は `xstate/graph` を使う。`@xstate/graph` は使わない | 手元の資料 | 公式の Graph & Paths の記述である。全列挙は既存の知識頁で確かめている |
| アプリでは Quint を、並行性や順序の問題がある箇所に絞る | 照合者の読み | 案である。重さは測っていない |
| ast-grep で、境界の `as` をはじける | 推測 | 構文の禁止という公式の位置づけからの候補である。規則は回していない |

## 既存の頁との関係

| 頁 | 関係 |
| --- | --- |
| [choosing-verifiers-by-failure-mode.md](choosing-verifiers-by-failure-mode.md) | 壊れ方ごとの道具の選び方と、TypeScript の4層である。この頁は、種類ごとに組み合わせと継ぎ目を変える案である。4層の基本事実（`xstate/graph`、`commands` / `modelRun`、Quint のつなぎ方）はあちらに合わせた |
| [declare-proof-target-and-scope.md](declare-proof-target-and-scope.md) | どの道具が、何に対して、どこまで保証するかを分けて書く、という整理である。この頁の継ぎ目の書き方の前提になる |
| [test-combination-for-run-cancel.md](test-combination-for-run-cancel.md) | ハーネスの取消の題材で、Quint のモデルと TypeScript 実装を別々に確かめた記録である |
| [lean-proofs-in-products.md](../knowledge/lean-proofs-in-products.md)、[lean-function-from-typescript.md](../knowledge/lean-function-from-typescript.md)、[state-machine-proof-in-lean-veil.md](../knowledge/state-machine-proof-in-lean-veil.md) | Lean の証明範囲と、別言語側に残る確認の、検証済みの記録である |
| [state-machine-check-in-app-language.md](../knowledge/state-machine-check-in-app-language.md) | XState の `xstate/graph` で全列挙できることを、手元で確かめた判断である。XState では拾えない欠けも書いている |
| [formal-verification-intent-poteto.md](../sources/formal-verification-intent-poteto.md) | 検証はある意図への一致を保証するが、モデルと実行時の動きが合っているか、意図が正しいかは保証しない、と整理する |

## 確かめていないこと

- ハーネス系の3つの分担（Quint、Lean、fast-check）を、rein やほかのハーネスで一通りつないだときの効果。
- Quint の仕様から `commands` を書き起こしたとき、または `quint run --mbt` のトレースを再生したときに、手作業の確認よりずれを見つけやすいか。
- Lean で証明した性質を、同じプロパティとして fast-check に書いたときの、ずれの見つけやすさ。
- アプリケーション側の組み合わせ（`strict`、Zod、XState、fast-check、必要な箇所だけの Quint、ast-grep）を、手元のアプリで回したときの効果。
- 境界で Zod を通さずに `as` で型を付ける書き方を、ast-grep の規則で安定して見つけられるか。
- オフライン同期や決済のような箇所に Quint を絞ったとき、XState の全列挙だけでは拾えない欠陥を実際に拾えるか。
- hook の規則を、rein が Quint のモデルとして置いているか。

## 見直す条件

- この組み合わせのいずれかを、手元のハーネスやアプリで 1 回回したとき。結果は `knowledge/` に書く。
- [choosing-verifiers-by-failure-mode.md](choosing-verifiers-by-failure-mode.md) または [declare-proof-target-and-scope.md](declare-proof-target-and-scope.md) が改訂されたとき。
- rein の README が、モデルと TypeScript 実装の対応の確認方法を変えたとき。
- `xstate/graph` の案内や、fast-check の `commands` / `modelRun`、Zod の `z.infer` の公式の書き方が変わったとき。
- Quint Connect が TypeScript 向けに公式サポートされたとき。
