# 検証の道具を、自分のリポジトリでどう使い分けているかの棚卸し（2026-12）

@cannorin_pub の「Lean でバグを見つけた、という話の多くは、Lean の中のソルバーや PBT 系のタクティクを呼んでいるだけだ」という投稿をきっかけに、検証の道具ごとの得意分野を整理し、自分のリポジトリ（[thkt/tack](https://github.com/thkt/tack)、[thkt/rein](https://github.com/thkt/rein)、[thkt/scout](https://github.com/thkt/scout)、[thkt/recall](https://github.com/thkt/recall)）で実際にどれを使っているかを棚卸しした。リポジトリを clone し、依存、テスト、CI の設定、スキルと文書を読んだだけである。証明やテストは実行していない。

## TL;DR

- 投稿から読み取った使い分けは、反例を探すなら PBT やソルバー、反例がないことを示すなら Lean、という分担である（投稿の要旨と、それに対する読み）。
- 4 つのリポジトリは、どれも検証の道具を実際に使っていた。tack と rein は fast-check・Lean・ミューテーションテスト、rein はさらに Quint、scout は Kani・Lean・Stateright、recall は Lean・Kani・Verus・Stateright を使っている。
- 使い分けはおおむね道具の得意分野に合っていた。fast-check は判定や選択のロジック、Kani は数やバイト列を扱う小さな関数、Stateright はイベントの順序、Quint は依存記録の状態遷移、Lean は判定や状態遷移のモデルの証明に当てている。
- ずれや不足もある。Lean のモデルと実装の対応を機械的に照合しているのは tack だけで、rein は手作業、scout と recall では照合の仕組みが見つからなかった。rein の Quint は `quint run` のシミュレーションで、網羅的な検査ではない。ファジングは 5 つのリポジトリのどれにもなく、scout と recall には PBT もない。
- 追加の候補は、scout に `cargo-fuzz`、recall に `proptest` と Kani の CI 化、rein に `quint verify` である。tack はほぼ足さなくてよい、と見た。効果の大きさは推測で、未検証である。
- CI の設定はファイルを読んだだけで、実際に通っているかは確認していない。

| 項目 | 内容 |
| --- | --- |
| 出典 | [@cannorin_pub の X の投稿](https://x.com/cannorin_pub/status/2133271817603461433)（公開 2026-12-17 03:43 JST）、自分の公開リポジトリの棚卸し |
| 考察日 | 2026-12-17 |
| 考察の材料 | 上の投稿、各リポジトリを clone して読んだ依存・テスト・CI 設定・スキル・文書（対象のコミットは「自分のリポジトリでの現状」の表）、このリポジトリの既存の頁 |
| 検証 | なし。ファイルを読んで使い分けを評価しただけで、道具の追加や実行はしていない |

## きっかけの投稿

投稿の要旨は次のとおりである（原文は転載しない）。「Lean でバグを見つけた」と紹介される例の多くは、Lean の内部の SAT/SMT ソルバーや、property-based testing（PBT）のようにランダムな入力で反例を探すタクティクを呼んでいるだけである。それなら、z3 や Alloy、PBT のライブラリを単体で使えば足りる。

この読みから、バグを見つけたい（反例を探す）なら PBT とソルバー、正しさを保証したい（反例がないことを示す）ときだけ Lean、という使い分けを考えた。

## 道具ごとの得意分野

| 道具 | 得意分野 |
| --- | --- |
| PBT（proptest / fast-check） | 純粋関数、パーサー、シリアライズの往復、不変条件について、ランダムな入力で反例を探す |
| ファジング（cargo-fuzz など） | 外部からの入力を受けるパーサーのクラッシュを探す |
| Kani | 範囲を区切った入力で、panic やオーバーフローが起きないことを網羅的に確かめる |
| loom / shuttle | Rust の並行処理で、スレッドの実行順を総当たりやランダムで試す |
| Stateright | Rust で書いた状態機械のモデルを、到達できる状態を総当たりして検査する |
| TLA+ / Quint | 実装の前に、状態遷移の設計を検査する。Quint は `quint run` のシミュレーションと、`quint verify` の網羅的な検査を持つ |
| Alloy | データ構造や関係の構造を検査する |
| Z3 | 制約を満たす値や、記号的な反例を探す |
| Lean / Verus | 正しさを証明する。反例を探すだけなら過剰になりやすい |
| ミューテーションテスト | 実装をわざと壊し、今あるテストがその壊し方を検出できるかを測る |

## 自分のリポジトリでの現状

確認日は 2026-12-17。

| リポジトリ | 確認したコミット | 使っているもの | 見つからなかったもの |
| --- | --- | --- | --- |
| [thkt/tack](https://github.com/thkt/tack)（TypeScript） | `0676f42`（2026-12-17 02:05 JST） | fast-check、Lean 4.36.0、ミューテーションテスト（rein 経由の `@mizchi/mutator`） | PBT の他のライブラリ、ファジング、Kani、loom、z3、Alloy、TLA+/Quint、Verus |
| [thkt/rein](https://github.com/thkt/rein)（TypeScript） | `524aff9`（2026-12-16 16:59 JST） | fast-check、Quint、Lean、ミューテーションテスト（rein 自身が提供する機能） | ファジング、z3、Alloy、TLA+/TLC、Verus |
| [thkt/scout](https://github.com/thkt/scout)（Rust） | `00cab29`（2026-12-14 03:36 JST） | Kani 0.68.0、Lean、Stateright | proptest、ファジング、loom、Verus、z3 |
| [thkt/recall](https://github.com/thkt/recall)（Rust） | `e0f7465`（2026-12-14 03:35 JST） | Lean、Kani、Verus、Stateright | PBT（proptest など）、ファジング、loom |

rein は独立したリポジトリで、tack からはサブモジュールとして取り込まれている。参考に見た [thkt/dotclaude](https://github.com/thkt/dotclaude)（`d147acb`、2026-12-10 00:31 JST）には、検証ツールの依存や実行は見つからなかった。

### tack

- fast-check は `package.json` の開発依存にある。使っている場所は、シェルのコメント解析（`hooks/tests/rm-to-trash.test.ts`）、差分・検査履歴・usage・撮影番号（`skills/implement/tests/launch-invariants.test.ts`）、通知の順序（`skills/implement/tests/launch-common.test.ts`）、CI の状態（`skills/implement/tests/launch-ready.test.ts`）、プロセスの親子関係（`skills/implement/tests/claude-child.test.ts`）、holders の照合（`proofs/verify-launch.ts`）である。`skills/implement/tests/fixture-copy.test.ts` は `fc.sample` でランダムなバイト列を作る用途で使っている。
- Lean は `proofs/Boundaries.lean`、`proofs/Launch.lean`、`proofs/Review.lean` にある。CI の `proofs` ジョブが `bun run check:proofs` を実行する設定になっている。
- `proofs/verify-launch.ts` は、Lean が出す表と TypeScript の実装を総当たりで照合する。`proofs/README.md` の表によると、resume は 32,768 通り、review は 57,600 件などを照合している。
- ミューテーションテストは `bun run mutation` で実行する。`skills/implement/scripts/compare-tests.ts` が `verifyMutation` を呼んでいる。`proofs/README.md` には、`scope.ts` の変異 204 件のうち 200 件をテストが検出した記録がある。

### rein

- fast-check は、テストの選択 `selectQuality` を 30,000 回と、全件確認の記録をイベント列で確かめる `tests/selection-properties.test.ts` と、版の比較 `versionAtLeast` を確かめる `tests/standalone.test.ts` で使っている。
- Quint は `models/records.qnt` にある。依存記録の規則をモデル化し、`tests/records-model.test.ts` から `quint run --backend=typescript` で、計 20,000 通りのシミュレーションを実行している。誤った規則 4 種が、それぞれ不変条件を 1 つずつ破ることも確かめている。`quint verify` による網羅的な検査は使っていない。
- Lean は `proofs/` に 8 ファイルあり、CI で検査する設定になっている。README は、Quint と Lean のどちらのモデルも TypeScript 実装との対応は手作業で確認する、と書いている。

### scout

- Kani の検証用コードは `verification/body_chunk.rs`、`dial_budget.rs`、`image_signature.rs`、`ip_policy.rs`、`retry_delay.rs` の 5 本である。
- Lean は `verification/` に 10 ファイルある。
- `.github/workflows/contracts.yml` は Lean と Kani の両方を実行する設定だが、`verification/` や対象のソースなど、関係するパスが変わったときだけ動く。
- Stateright は `src/fetch/cdp/connection/command_model.rs` にある。CDP のコマンドの応答と、リクエストの一時停止や確認の応答が届く順序を、幅優先で総当たりしている。モデルの遷移の中で、実装の関数を直接呼んでいる。
- `unsafe_code = "forbid"` を指定している。

### recall

- Lean は `verification/` に 17 ファイルあり、CI で実行する設定になっている。
- Kani の検証用コードは `verification/batch.rs`、`day_cutoff.rs`、`doctor.rs` である。
- Verus は `src/batch.rs` に仕様の注釈があり、`verification/batch_verus.rs` と合わせて証明する。
- README は、CI では Lean とテストを実行し、Kani と Verus は手元で実行する、と書いている。
- Stateright は `src/embedder/tests/embedded_states.rs` と `src/indexer/tests/chunk_states.rs` にある。前者は実際の DB の状態と照合している。ただし、到達できる状態はそれぞれ 9 個と 4 個で、確かめる性質も「sometimes」（その状態に届くこと）だけである。

## 使い分けの評価

### 合っている点

- fast-check の対象は、どれも純粋な判定、選択のロジック、イベント列、シェルの解析で、PBT の得意分野に当たる。
- Kani の対象は、scout の SSRF 対策の IP 判定、画像の署名判定、受信上限の計算、リトライの待ち時間や、recall の日付の境界、バッチの分割で、数やバイト列を扱う小さな関数である。
- scout の Stateright は、CDP のイベントの順序を扱っていて、モデル検査の得意分野に当たる。
- rein の Quint は、依存記録の規則という状態遷移の設計を扱っている。
- Lean は、判定や状態遷移のモデルについて、反例がないことを証明するのに使われている。きっかけの投稿から読み取った使い分けと合っている。
- tack と rein のミューテーションテストは、テストが壊し方を検出できるかを確かめる用途で使われている。

### ずれている点・注意点

- Lean は抽象化したモデルを証明するので、モデルが実装と一致しているかは別に確かめる必要がある。tack は照合用のコードで自動的に確かめている。rein は README のとおり手作業である。scout と recall では、モデルと実装を機械的に照合する仕組みは見つからなかった。
- rein の Quint はランダムなシミュレーションで、網羅的な検査ではない。モデルの状態の範囲は小さい（ファイル 3、テスト 2、値 3）ので、網羅的に確かめられる余地がある（推測。実行してはいない）。
- recall の Stateright は到達できる状態が少なく、実質は小さな状態遷移のテストに近い。
- recall の Kani と Verus は CI で動かない。実装が変わっても、証明が崩れたことに気づけない可能性がある。

### 足りない点

- ファジングは、tack・rein・scout・recall・dotclaude のどれにも見つからなかった。
- scout と recall には PBT がない。

### エージェントへの指示

- tack の `global/AGENTS.md` には「新しいテストは対象をわざと壊して検出力を確かめる」という指示があり、ミューテーションの考え方は入っている。
- 「PBT を使え」「ファジングせよ」のように、特定の検証ツールを名指しする指示は、tack・rein・dotclaude のスキルやルールには見つからなかった。

## 追加するなら一番効果が大きい候補

どれも、まだ試していない案である。

| リポジトリ | 候補 | 対象 | 理由 |
| --- | --- | --- | --- |
| scout | `cargo-fuzz` | `src/fetch/converter/html.rs`（HTML から Markdown への変換）、`src/charset.rs`、`src/fetch/ssrf/ip.rs` | 外部の Web から受け取った内容を直接解析する部分で、クラッシュ探しというファジングの得意分野に合う。SSRF の IP 判定は Kani で網羅しているので、優先度は変換処理の方が上と見た（推測） |
| recall | `proptest` と、Kani の CI 化 | `src/fts_query.rs`（`fts_quote`、`segment_script_boundaries`、`parse`）、`src/parser/mod.rs` の `scan_jsonl_reader` | 検索語の解釈と JSONL の解析は、ランダムな入力で反例を探すのに向いている（推測） |
| rein | Quint の `verify`（Apalache） | `models/records.qnt` の不変条件 3 つ | 今のシミュレーションを置き換えず、網羅的な検査を足す案 |
| tack | ほぼ不要 | 入れるなら `skills/implement/scripts/quote.ts` への fast-check | fast-check、Lean と実装の照合、ミューテーションテストがすでに揃っている。`quote.ts` に PBT がないことは確かめたが、足す効果は推測 |
| dotclaude | 不要 | — | 設定と文書が中心で、検証ツールを足す対象は薄いと判断した |

## 棚卸しの手順についての教訓

- この棚卸しの前に GitHub のコード検索 API で調べたときは、PBT や Kani などの使用が見つからず、検索回数の上限にもかかった。検索 API だけで判断すると、「使っていない」と誤って判定しやすい。
- 今回は clone して `rg` と `git grep` で調べ、上の表のとおり多くの使用が見つかった。道具の使用状況を棚卸しするときは、clone して手元で検索する。
- 検索語の偶然の一致にも注意する。dotclaude の `bun.lock` にある `z3` はハッシュ値の一部で、`loom` は「Bloom filter」の一部だった。`fuzz` は「fuzzy finder」、`verus` は別の語の一部だった。ヒットしたら、本当にその検証ツールを指しているかを確かめる。

## 確かめていないこと

- 各リポジトリの証明、テスト、CI は実行していない。CI が実際に通っているかも確認していない。
- 追加候補の効果の大きさは推測で、追加した後にどれだけ不具合が見つかるかは測っていない。
- rein の Quint モデルを `quint verify` で網羅的に検査できるか、どれだけ時間がかかるかは確かめていない。
- 仕事用など、公開していないリポジトリや、その場限りの検証で使った道具は対象にしていない。

## 見直す条件

- 各リポジトリにファジングや PBT を足したとき、または recall の Kani を CI に入れたとき。
- Lean のモデルと実装の照合を、rein・scout・recall で機械化したとき。

## 関連

- [壊れ方から検証手法を選ぶ（Rust・TypeScript）](choosing-verifiers-by-failure-mode.md)：壊れ方ごとに道具を対応させる整理と、Rust 向けの Kani・stateright・Quint、TypeScript 向けの fast-check・Quint の分担。今回の使い分け表と重なるが、あちらは道具の選び方の考察で、この頁は自分のリポジトリでの実際の使用状況の棚卸しである。
- [TypeScript のプロジェクト別に検証手法を組み合わせる](combine-ts-verifiers-by-project-type.md)：rein の README にある「モデルと実装の対応は手作業」を挙げ、そこを機械化する案を書いている。
- [形式手法・決定論的シミュレーション・ファジングの使い分け](formal-methods-dst-fuzzing-as-verifiers.md)：形式手法・DST・ファジングを、検証器の候補として整理している。
- [証明の対象と保証の範囲を書く](declare-proof-target-and-scope.md)：Verus・Lean・Kani が、それぞれ何に対してどこまで保証するかを分けて書く考察。recall の `batch` の検証と同じ題材を扱っている。
- [scout の受信上限を Kani で検証し、Anneal で取り込む](../knowledge/scout-chunk-fits-anneal.md)：scout の `chunk_fits` を Kani で検証した記録。
- [実装を壊して既存テストの検出力を測る](../knowledge/measure-tests-before-adding-practices.md)：ミューテーションテストで、今あるテストの検出力を先に測る判断。
- [mizchi の Z3・TLA+ 実践手順](../sources/formal-methods-playbook-mizchi.md)：Z3 と TLA+ の使い分けの照合。
