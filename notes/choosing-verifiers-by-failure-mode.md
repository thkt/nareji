# 壊れ方ごとに検証の道具を選ぶ、という整理と、Rust および TypeScript 向けの選択肢（2026-12）

@cu30rry_ の投稿をきっかけに、壊れ方と道具の対応、投稿への留保、TLC が重い場合の Rust 向けの選択肢と、TypeScript 向けの分担を整理した。手元では試していない。検証もしていない。

## TL;DR

- 投稿の整理は、順序の不具合は TLA+/TLC、入力の不具合は PBT または SMT、メモリや範囲外は実装のコードに対する Kani/CBMC、規模に依らず成り立つことは Lean/Coq、API の誤用は型と構造、最大の落とし穴はモデルとコードのずれ、という対応である。
- ただし、どれも検証範囲に上限がある。PBT は無作為の入力を試すだけで証明ではない。通るのは「書いた仕様どおりか」までで、仕様が誤っていればそのまま通る。ずれへの対策を投稿者の skill を毎日回すことに置くのは宣伝に寄り、仕様とコードを機械的につなぐ方が堅い。
- TLC（Java）が重いなら、実装のコードは Kani、並行の手順は stateright、という組み合わせが、Rust で閉じて試しやすい。Quint は TypeScript に近い書き方で、`quint run` によるシミュレーションの既定の実行エンジンは 2026-02 の v0.31.0 から Rust である。Apalache は TLA+ を記号的に解くが、JVM で動く。
- TypeScript では、構文の禁止は ast-grep、ありえない状態の排除は型、振る舞いの確認は fast-check、設計の検査は Quint、という4層に落とせる。UI やワークフローが状態機械なら、経路の列挙は公式では `@xstate/graph` ではなく `xstate/graph` を使う。Dafny から JavaScript を出すことはできるが、既存の TypeScript には向かない。実装のコードを直接検査する、Kani に相当する定番の有界検査器は見当たらなかった。
- この頁は未検証の考察である。定義やコマンドの基本事実は公式資料で確かめた。ハーネスへの採否は書いていない。
- 2026-12-31 の追記では、@uehaj の投稿が形式検証を4つに分ける整理と、Blood および Rattle の公式資料を足した。分類の骨格は既存頁と重なる。Blood の契約は実行時の確認であり、Rattle の証明は契約への適合までである。どちらも手元では回していない。

| 項目 | 内容 |
| --- | --- |
| 出典 | [@cu30rry_ の X の投稿](https://x.com/cu30rry_/status/2128100114942345285)（2026-12-02 21:13 JST。投稿 ID から算出）。追記の出典は、[@uehaj の X の投稿](https://x.com/uehaj/status/2136105715588813154)（2026-12-24 23:24 JST）と、それが引用する [同じ作者の投稿](https://x.com/uehaj/status/2136102907808510137)（2026-12-24 23:13 JST）、[anomalyco/blood](https://github.com/anomalyco/blood)、[Blood の精製型と契約の解説](https://useblood.dev/blog/blood-refined-types-contracts/)（2026-12-25）、[Rattle の紹介](https://docs.rattlefoundation.org/docs/what-is-rattle)、[anthropics/rattle](https://github.com/anthropics/rattle) |
| 考察日 | 2026-12-03（追記は 2026-12-31） |
| 考察の材料 | 上の投稿、このリポジトリの既存の頁、Kani・stateright・Quint・Apalache・TLC、および ast-grep・fast-check・xstate/graph・Dafny・TypeScript ハンドブックの公式資料または一次資料。追記では、上の2投稿、Blood の README・`pkg/verify`・`compiler/prove`、Rattle の紹介・README・案内・脅威モデル・skill |
| 検証 | なし。挙げた道具を、手元のハーネスや題材では回していない。追記の Blood と Rattle も回していない |

## 投稿の対応

投稿は、壊れ方ごとに道具を使い分ける、と整理する。原文は転載しない。対応は次のとおりである。根拠や測定は、投稿自体には無い。

| 壊れ方 | 投稿が勧める道具 | 投稿の位置づけ |
| --- | --- | --- |
| 順序の不具合 | TLA+/TLC | 実行順をすべて調べ、反例は最短の手順で出る |
| 入力の不具合 | PBT または SMT | 投稿は両者を並べて「数学的に証明」と書く |
| メモリや範囲外 | Kani / CBMC | 実装のコードに対して検査する |
| 規模に依らず成り立つこと | Lean / Coq | モデル検査の有限の範囲を超えて示す |
| API の誤用 | 型と、コンパイル時に強制されるコードの構造 | 実行前に防ぐ |
| 最大の落とし穴 | モデルとコードのずれ | コードが変わったのに検査が通り続ける方が、落ちる検査より危ない |

この対応の骨格は妥当だと見る。形式手法を、宣言した範囲のすべての場合を確かめる検証器として見る位置づけは、[formal-methods-dst-fuzzing-as-verifiers.md](formal-methods-dst-fuzzing-as-verifiers.md)と重なる。全入力のある一瞬の性質と、全順序にわたる性質の使い分けは、[formal-methods-playbook-mizchi.md](../sources/formal-methods-playbook-mizchi.md) が Z3 と TLA+ で照合している。入力の大きさを決めずに性質を示す話は、[state-machine-proof-in-lean-veil.md](../knowledge/state-machine-proof-in-lean-veil.md) と [lean-proofs-in-products.md](../knowledge/lean-proofs-in-products.md) にある。

## 投稿への留保

以下は投稿の文言ではなく、照合者の読みと公式資料に基づく。

### どれも検証範囲に上限がある

TLC が実行順をすべて調べるのは、プロセス数などを小さく固定したモデルの中だけである。Yu, Manolios, Lamport の [Model Checking TLA+ Specifications](https://lamport.azurewebsites.net/pubs/yuanyu-model-checking.pdf) も、状態数を抑えるためにモデルを選ぶ、と書く。Kani と CBMC は有界モデル検査であり、ループは決めた回数までしか展開しない。Kani の公式の [Soundness](https://model-checking.github.io/kani/soundness.html) は、展開が足りないと unwinding assertion が失敗し、その検査が全部通って初めて結果を信頼できる、と書く。

### PBT は証明ではない

プロパティベーステストは、無作為に選んだ入力を試す。宣言した範囲のすべてを示すのは SMT や、モデル検査・証明器の側である。投稿が両者を並べて「数学的に証明」と書くのは、誤解を招く（照合者の読み）。

### 通るのは「書いた仕様どおりか」までである

検査が示すのは、コード（またはそのモデル）が書いた仕様に合っていることまでである。仕様自体が間違っていれば、そのまま通る。[formal-verification-intent-poteto.md](../sources/formal-verification-intent-poteto.md) と [lean-proofs-in-products.md](../knowledge/lean-proofs-in-products.md) も、証明が通っても、定理が欲しい性質かは人が決める、と整理する。[lean-function-from-typescript.md](../knowledge/lean-function-from-typescript.md) は、証明が扱うのは渡した入力に対する判定までで、呼び出す側が誤った状態を渡すことは防げない、と手元で確認している。

「最も信頼できる成果物」という言い方は、この意味で言い過ぎである（照合者の読み）。

### ずれへの対策は、仕様とコードを機械的につなぐことである

投稿が挙げる最大の落とし穴、つまりモデルとコードのずれと、コードが変わっても検査が通り続けることは、重要である。ただし、投稿の対策は、作者の pstack の skill を毎日回すことになっている。pstack 自体の整理は [pstack-formal-verification.md](../sources/pstack-formal-verification.md) にある。LLM に定期的に仕様を見直させるのは補助に過ぎない（照合者の読み）。

より堅い対策は、仕様とコードを機械的につなぐことである。たとえば、実際の実行記録を仕様と照らし合わせる、仕様からテストを作る、といったやり方である。この頁では、それらの効果は確かめていない（未照合）。

### TLC の既定の探索は幅優先である

安全性質（不変条件の違反など）では、既定の幅優先探索のため、反例は最短の手順で出る。[Learn TLA+](https://www.learntla.com/topics/toolbox.html) は「Normally TLC does a breadth-first search」と書き、上に引いた Yu, Manolios, Lamport の論文は、誤りへ至る最小長のトレースを報告する、と書く。活性性質の反例が常に最短とは限らない、という留保がある（[PlusCal の教程](https://lamport.azurewebsites.net/tla/tutorial/session5.html) が、停止しない実行については最短にならないことがある、と書く）。

## 主張と根拠

| 主張 | 基づくもの | 内容 |
| --- | --- | --- |
| 壊れ方ごとに道具を使い分ける | 出典の発言 | 投稿の中心の整理である。根拠や測定は無い |
| 順序の不具合には TLA+/TLC が合う | 出典の発言と、手元の資料 | 投稿の対応である。既存頁でも、全順序の性質に TLA+ を当てる整理がある |
| 入力の不具合は PBT または SMT で示す | 出典の発言 | 投稿の対応である。両者を証明として並べる点は、下の留保を見る |
| メモリや範囲外は、実装のコードに対する Kani/CBMC で調べる | 出典の発言と、手元の資料 | 投稿の対応である。Kani の既定の検査項目は公式資料と一致する |
| 規模に依らず成り立つことは Lean/Coq で示す | 出典の発言と、手元の資料 | 投稿の対応である。クライアント数を決めずに示した例は、既存の Lean の頁にある |
| 最大の落とし穴は、モデルとコードのずれである | 出典の発言 | 投稿の指摘である。対策の置き方だけが、下の留保の対象である |
| どれも検証範囲に上限がある | 手元の資料 | TLC は固定したモデルの中、Kani/CBMC は決めた展開回数までである |
| PBT は証明ではなく、証明と言えるのは SMT などの側である | 推測 | 無作為の入力を試すことと、宣言した範囲のすべてを示すことを、投稿が一つの言い方にまとめている、という読みである |
| 通るのは「書いた仕様どおりか」までである | 手元の資料 | 既存頁が、証明が通っても定理が欲しい性質かは人が決める、と整理している |
| ずれへの対策は、仕様とコードを機械的につなぐことである。LLM による定期的な見直しは補助に過ぎない | 推測 | 投稿の対策（pstack の skill を毎日回す）は宣伝に寄る、という読みである。機械的なつなぎ方の効果は未照合 |
| TLC の既定は幅優先で、安全性質の反例は最短の手順で出る | 手元の資料 | Learn TLA+ と、Yu, Manolios, Lamport の論文の記述である。活性性質には留保がある |
| Rust で閉じるなら、実装のコードは Kani、並行の手順は stateright が試しやすい | 推測 | 公式の位置づけからの候補である。手元では回していない |
| TypeScript では、構文の禁止は ast-grep、ありえない状態の排除は型、振る舞いの確認は fast-check、設計の検査は Quint、と分担できる | 推測 | 公式の位置づけを並べた候補である。4層を組み合わせては回していない |
| ast-grep は、禁止したい構文の形を規則として書ける。証明にはならない | 手元の資料 | 公式は TypeScript を組み込み言語とし、`pattern` や `not` / `has` で構文の形を書ける、と説明する。特定の規則を手元で回してはいない |
| 判別共用体と `never` による網羅確認で、ありえない状態を型として書けなくできる | 手元の資料 | TypeScript 公式の Narrowing が、`switch` の `default` で値を `never` に代入すると未処理の場合を型エラーにする、と書く |
| fast-check の `commands` は、無作為の操作列でモデルと実装を比べられる。証明ではない | 手元の資料 | 公式の Model based testing の説明である。PBT が証明でないことは、上の留保と同じである |
| Quint の仕様から fast-check の `commands` を書き起こせば、仕様と実装のずれを拾える | 推測 | 公式の機能ではない。公式が勧めるつなぎ方は、`quint run --mbt` によるトレース再生である。Quint Connect の公式の案内は Rust 向けである |
| Quint の `quint verify` は、既定が Apalache、`--backend tlc` で TLC を選べる。活性性質は TLC 向きである | 手元の資料 | 公式の Model Checkers と FAQ の記述である。Apalache の活性性質の支持は部分的で、実験的である。デッドロックの既定の報告は未照合 |
| 状態機械の UI やワークフローの経路列挙は、`xstate/graph` を使う。`@xstate/graph` は非推奨である | 手元の資料 | 公式の Graph & Paths の記述である。全列挙は既存の知識頁で確かめている |
| Dafny は JavaScript に翻訳できるが、既存の TypeScript を直接検査する道具ではない | 手元の資料と推測 | 公式の参照マニュアルが JavaScript を翻訳先の一つとして挙げる。既存コードへの不向きは照合者の読みである |
| TypeScript の実装を直接検査する、Kani に相当する定番の有界検査器は見当たらない | 推測 | 2026-12-03 時点で公式の一次資料を探した所見である。無いことの証明ではない |

## Rust 向けの選択肢

手元では TLC（Java）が重いと感じている。Java を入れずに状態機械の「悪い状態」を調べる方法は、すでに [state-machine-check-in-app-language.md](../knowledge/state-machine-check-in-app-language.md) で、XState の全列挙として確かめている。Rust で閉じたい場合の候補は、次のとおりである。使い方の網羅は公式ドキュメントに任せる。手元では回していない。

### Kani

[Kani](https://model-checking.github.io/kani/) は、AWS が出している Rust 用の検証器である（[AWS の解説](https://aws.amazon.com/blogs/opensource/how-open-source-projects-are-using-kani-to-write-better-software-in-rust/)）。検査用の関数に `#[kani::proof]` を付け、`cargo kani` で回す。バックエンドは CBMC で、有界モデル検査である。既定で、パニック、整数のオーバーフロー、範囲外アクセス、`assert` の違反などを調べる（[Soundness](https://model-checking.github.io/kani/soundness.html)）。ループの展開回数は `#[kani::unwind(N)]` や `--default-unwind` で決める。CBMC 自体は C 向けの道具であり、投稿が Kani と並べているのは、実装のコードに対する有界モデル検査という位置づけである（照合者の読み）。

### stateright

[stateright](https://github.com/stateright/stateright) は、状態機械を Rust で書き、埋め込みのモデル検査器で調べるライブラリである。JVM は要らない。到達できる状態を幅優先または深さ優先で全探索でき、幅優先（単一スレッドの既定）なら発見までの手順は最短になる（[CheckerBuilder](https://docs.rs/stateright/latest/stateright/struct.CheckerBuilder.html)）。状態空間が大きいときは、シミュレーション（無作為の経路）も選べる。分散プロトコル向けの actor モデルも付いている。

### Quint

[Quint](https://quint.sh/docs/quint) は、TypeScript に近い書き方で、TLA+ と同じ考え方の仕様を書ける言語である。`quint run` でランダムな実行を試せる。シミュレーションの実行エンジンは Rust に移されており、[v0.31.0](https://github.com/informalsystems/quint/releases/tag/v0.31.0)（2026-02-27）で `quint run` と `quint test` の既定のバックエンドが Rust になった。手元の CLI の、今の既定値は確認していない（未照合）。取消の題材では、すでに Quint のモデルを書いている（[cancel.qnt](cancel.qnt)、[test-combination-for-run-cancel.md](test-combination-for-run-cancel.md)）。

### Apalache

[Apalache](https://apalache-mc.org/docs/apalache/installation/index.html) は、TLA+ を記号的に解くモデル検査器である。公式の導入は、配布物を JVM で動かす、と書く。TLC とは向き不向きが違うが、Java の重さは変わらない可能性がある（照合者の読み。手元では測っていない）。

### 試しやすい組み合わせ（推測）

Rust で閉じたいなら、実装のコードは Kani、並行の手順は stateright、という組み合わせが軽くて試しやすい、と考える。これは採否の判断ではなく、候補の整理である。

## TypeScript 向けの分担

同じ「壊れ方ごとに選ぶ」を TypeScript に落とすと、次の4層に分けられる。これは採否の判断ではなく、候補の整理である。使い方の網羅は公式ドキュメントに任せる。手元では、この4層を組み合わせては回していない。取消の題材では、すでに Quint のモデルを書いている（[cancel.qnt](cancel.qnt)、[test-combination-for-run-cancel.md](test-combination-for-run-cancel.md)）。

### ast-grep

[ast-grep](https://ast-grep.github.io/) は、抽象構文木の形を規則として書き、禁止したい書き方を機械的に見つける道具である。公式の[言語一覧](https://ast-grep.github.io/reference/languages)は TypeScript を組み込み言語として挙げ、[規則の書き方](https://ast-grep.github.io/guide/rule-config)は `pattern` や `not` / `has` で構文の形を書ける、と説明する。たとえば `$EXPR as any` のような型アサーションや、`switch` に `never` への代入による網羅確認が無い形を、構文のパターンとして禁止する、といった使い方が考えられる。証明にはならない。エージェントが書いたコードを、安くはじくポカヨケである（照合者の読み）。`as any` や網羅確認の欠落を探す規則を、手元で書いて回してはいない（未照合）。

### 型

判別共用体（discriminated unions）と、`never` を使った網羅確認で、ありえない状態を型として書けなくする。TypeScript 公式の [Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html#exhaustiveness-checking) は、`switch` の `default` で値を `never` に代入すると、未処理の場合が残ったときに型エラーになる、と書く。証明ではないが、実行前に防げる範囲としてはいちばん安上がりである（照合者の読み）。これは投稿が「API の誤用は型と構造」と置く位置づけと重なる。

### fast-check

[fast-check](https://fast-check.dev/) は、TypeScript 向けのプロパティベーステストのライブラリである。無作為の入力で性質を試すだけで、証明ではない（上の「PBT は証明ではない」を見る）。加えて公式の [Model based testing](https://fast-check.dev/docs/advanced/model-based-testing/) は、`commands` で操作の列を無作為に作り、`modelRun`（または非同期の `asyncModelRun`）で簡略化したモデルと実装を同じ操作列で走らせて比べる、と書く。モデルは実装の写しではなく、簡略化した表現であるべきだ、とも書く。

Quint の仕様から、操作に対応する `commands` を人手で書き起こせば、仕様と実装のずれを拾う手がかりになる、と考える。これは公式の機能ではなく、推測である。公式が勧める仕様とコードのつなぎ方は、[Model-based Testing](https://quint.sh/docs/model-based-testing) にある。`quint run --mbt` で仕様から実行記録（トレース）を出し、実装側のドライバで再生する。専用ライブラリの Quint Connect は、公式の案内では Rust 向けである。TypeScript 向けの接続ライブラリの有無と成熟度は、この頁では確かめていない（未照合）。

### Quint

[Quint](https://quint.sh/docs/quint) は、公式の [FAQ](https://quint.sh/faq) が、構文は TypeScript と関数型言語に着想した書き方であり、TypeScript が読めれば Quint の仕様も読める、と書く。生の TLA+ を直接書くより軽い、という位置づけである（照合者の読み。上の Quint の節も見る）。

設計の検査は `quint verify` で行う。公式の [Model Checkers](https://quint.sh/docs/model-checkers) と [CLI](https://quint.sh/docs/quint) によれば、既定のバックエンドは Apalache、`--backend tlc` で TLC を選べる。どちらも互換のある OpenJDK が要る。Apalache は有界の記号的検査で、`--max-steps`（既定は 10）までの実行を調べ、不変条件（安全性質）を見る。活性性質（liveness）の支持は部分的である。活性性質を見るなら、公式の [FAQ](https://quint.sh/faq) は `quint verify --backend=tlc` を使う、と書く。Apalache の活性性質の支持は実験的で、誤った結果を出すことがある、という警告も CLI にある。

「デッドロックと活性を、Apalache でも TLC でも同じように調べられる」とは書かない。行き止まり（デッドロック）を Quint の既定で報告するかは、公式資料では確認できなかった（未照合）。安全性質は不変条件、活性性質は時間論理の性質、という公式の分け方に従う。

### XState の経路列挙

UI やワークフローが状態機械なら、XState で書いて経路を列挙できる。公式の [Graph & Paths](https://stately.ai/docs/xstate/v5/graph) は、グラフのユーティリティは本体の `xstate` に含まれ、`xstate/graph` から import する、古い `@xstate/graph` は非推奨である、と書く。`getSimplePaths` は循環しない経路をすべて、`getShortestPaths` は各状態へ至る最短の経路を返す。すでに [state-machine-check-in-app-language.md](../knowledge/state-machine-check-in-app-language.md) で、TLA+ と TLC を入れずに全列挙できることを手元で確かめている。

### Dafny と、欠けているもの

本格的に証明してから実行ファイルを出したい場合、[Dafny の参照マニュアル](https://dafny.org/dafny/DafnyRef/DafnyRef) は JavaScript を翻訳先の一つとして挙げる。ただし検査するのは Dafny で書いたプログラムであり、既存の TypeScript を直接検査する道具ではない。既存の TypeScript コードには実用的でない、と考える（照合者の読み。手元では試していない）。

Rust における Kani のように、TypeScript の実装を直接検査する定番の有界モデル検査器は、2026-12-03 時点で公式の一次資料を探しても見当たらなかった。無いことの証明ではなく、探した範囲での所見である。

## 既存頁との関係

| 頁 | この頁との違い |
| --- | --- |
| [formal-methods-dst-fuzzing-as-verifiers.md](formal-methods-dst-fuzzing-as-verifiers.md) | 形式手法・DST・ファジングを、agent が回す検証器の候補として名前で押さえる。壊れ方ごとの対応や、Rust および TypeScript 向けの選択肢は書いていない |
| [formal-methods-playbook-mizchi.md](../sources/formal-methods-playbook-mizchi.md) | Z3 と TLA+ の使い分けを照合している。Kani や stateright は対象外である |
| [state-machine-check-in-app-language.md](../knowledge/state-machine-check-in-app-language.md) | TLA+ と TLC を入れず、アプリの言語（XState の `xstate/graph`）で全列挙できることを、手元で確かめた判断である。TypeScript 向けの分担では、UI やワークフローの経路列挙としてこの頁を引く |
| [state-machine-proof-in-lean-veil.md](../knowledge/state-machine-proof-in-lean-veil.md)、[lean-proofs-in-products.md](../knowledge/lean-proofs-in-products.md)、[lean-function-from-typescript.md](../knowledge/lean-function-from-typescript.md) | Lean で規模を決めずに示す、証明が通っても定理が欲しい性質かは人が決める、証明した関数を TypeScript から呼ぶ、という検証済みの記録である |
| [formal-verification-intent-poteto.md](../sources/formal-verification-intent-poteto.md) | 検証はある意図への一致を保証するが、その意図が正しいかは保証しない、と整理する |
| [pstack-formal-verification.md](../sources/pstack-formal-verification.md) | pstack の skill の照合である。ずれ対策として毎日回す、という投稿の置き方の一次資料側である |
| [test-combination-for-run-cancel.md](test-combination-for-run-cancel.md) | 取消の題材で Quint のモデルを書いた記録である。Kani や stateright、ast-grep、fast-check の組み合わせは書いていない |
| [vocabulary-for-asking-agents.md](vocabulary-for-asking-agents.md) の抽象解釈の節 | 抽象解釈の語（Galois connection、widening、octagon）の意味を一次資料と照合している。Blood のコンパイラ内部や、範囲外・桁あふれの選び方は書いていない |
| [tla-ts-formally-verified-typescript.md](../sources/tla-ts-formally-verified-typescript.md) | TypeScript を TLA+ に変換して検査する道具の照合である。この頁の、モデルとコードのずれへの対策と隣り合う |
| [combine-ts-verifiers-by-project-type.md](combine-ts-verifiers-by-project-type.md) | TypeScript のプロジェクトの種類ごとに、この頁の4層の厚みと継ぎ目を変える案である |
| [declare-proof-target-and-scope.md](declare-proof-target-and-scope.md) | どの道具が、何に対して、どこまで保証するかを分けて書く整理である |
| [verification-tools-usage-in-own-repos.md](verification-tools-usage-in-own-repos.md) | 手元のリポジトリで、検証の道具を実際にどう使っているかの棚卸しである |
| [aws-project-c2-lean-verification.md](../sources/aws-project-c2-lean-verification.md) | Lean を使う並行バグ探しの発表の照合である。有界検査と証明の切り分けが、この頁の留保と重なる |
| [lean-proved-sql-optimizer-post.md](../sources/lean-proved-sql-optimizer-post.md) | SQL 最適化を Lean の証明つきで進めた投稿の照合である |
| [freee-lean-guardrails-for-agents.md](../sources/freee-lean-guardrails-for-agents.md) | 業務ルールを Lean で守る仕組みの照合である |
| [code-proof-lean-skill.md](../sources/code-proof-lean-skill.md) | Lean で欠陥を探し、C では不在を証明する範囲の照合である |
| [agent-verification-loop-bholmes.md](../sources/agent-verification-loop-bholmes.md) | 性質テストと TLA+ を検証ループに置く考えの照合である |
| [regenerate-implementation-from-theorem-model.md](regenerate-implementation-from-theorem-model.md) | 定理モデルから実装を作り直す案である。証明の対象と実装の対応が、この頁のずれの話と隣り合う |
| [ai-generates-trusted-checker-decides.md](ai-generates-trusted-checker-decides.md) | 案を出すのは AI、合否を決めるのは小さな検査器だ、という考察である |
| [google-anneal.md](../sources/google-anneal.md) | Rust の検証範囲と仮定を残す方法の照合である |
| [anneal-clamp-counterexample.md](../knowledge/anneal-clamp-counterexample.md) | Anneal の証明失敗例で、Rust の返り値と仕様を比べた記録である |
| [scout-chunk-fits-anneal.md](../knowledge/scout-chunk-fits-anneal.md) | scout の受信上限を Kani で検証した記録である |

## 形式検証の4分類と、検証を組み込んだ新しい言語（12/31 追記）

[@uehaj の投稿](https://x.com/uehaj/status/2136105715588813154)（2026-12-24 23:24 JST）と、それが引用する [同じ作者の投稿](https://x.com/uehaj/status/2136102907808510137)（同日 23:13 JST）をきっかけに、形式検証を4つに分ける整理と、検証を言語側に組み込んだ Blood および Rattle を、公式資料と照らして残す。手元では、どちらの言語も回していない。検証もしていない。原文は転載しない。時刻は、投稿の UTC 表示を JST に換算した。

この頁の元の整理は、壊れ方ごとに道具を選ぶ、という対応である。追記の分類は、その道具が「すべての場合」をどこまで示すかで分け直す。採否の判断ではない。

### 仕様は、言葉の取り決めと、主語を空けた主張である

引用された投稿は、形式検証でいう仕様を二つに分ける。一方は語の意味を決める取り決めであり、真偽ではなく、意図に合っているかを人が見る。もう一方は主語を空けた主張であり、空欄のままでは真偽が決まらない。空欄に実装を入れると命題になり、真偽を問える。同じ仕様を、複数の実装が満たしうる。実装を速いものに作り替えても、仕様はそのままで、証明だけを作り直せばよい、と投稿は書く。役割は、人が仕様を書き、AI が実装と証明を作り、検査器が証明を確かめる、という分担である。形式検証そのものは、実装が仕様を満たすという命題が、すべての場合に成り立つことを示すことだ、とする。テストが示せるのは、試した範囲で破れなかったことまでだ、とも書く。

この分け方は、この頁の「通るのは書いた仕様どおりかまで」と同じ向きである。取り決めが意図とずれていれば、証明が通っても欲しい性質にはならない（照合者の読み）。人が仕様を書き、機械が合否を決める分担は、[ai-generates-trusted-checker-decides.md](ai-generates-trusted-checker-decides.md) とも隣り合う。

### 4つの方法

投稿は、主張がすべての場合に成り立つことを示す方法として、形式検証を次の4つに分ける。例の道具の位置づけは、下の Blood と Rattle の節で公式資料と照らす。

| 方法 | 投稿の位置づけ | 投稿が挙げる例 |
| --- | --- | --- |
| モデル検査 | 到達できる状態を全部調べる。並行処理や承認の流れの設計向き | TLA+、Quint、Blood の `pkg/verify` |
| 定理証明 | 命題を型、証明をその型の値とみなし、検査器が確かめる。無限の入力や複雑な性質向き | Lean、Rocq、Rattle |
| 演繹的検証 | コードに契約を付け、ソルバが自動で証明する。普通の関数の正しさ向き | Dafny、Verus |
| 抽象解釈 | 値の範囲を追う。配列の範囲外や桁あふれの防止向き | Astrée、Blood のコンパイラ内部 |

投稿が挙げる留保は、次のとおりである。モデル検査が示すのは、調べた範囲だけである。大きさを区切って調べる方法は、有界モデル検査と呼ばれる。4つの境目は重なる。たとえば Rattle は、契約を使う点で演繹的検証でもあり、証明を検査器で確かめる点で定理証明でもある。Blood にも契約はあるが、証明ではなく実行時の確認だ、と投稿は書く。型検査は、弱い主張を全コードについて自動で示すので、軽い形式検証と言える。普通のテストと、乱数で入力を作るプロパティテストは、すべての場合を示さないので、この4つには入らない。

選び方の目安は、設計の穴を早く見つけたいならモデル検査、コードが仕様どおりかをなるべく自動で示したいなら演繹的検証、自動では解けない特に重要な部分は定理証明、決まった種類のバグを大きなコード全体から除きたいなら抽象解釈、である。

この頁の元の対応と重ねると、PBT を証明の側に置かない点は、この頁の留保と一致する。抽象解釈を範囲外・桁あふれの層として足す点は、元の投稿が Kani/CBMC に置いていた層と隣り合う（照合者の読み）。全入力のある一瞬の性質と、全順序にわたる性質の使い分けは、[formal-methods-playbook-mizchi.md](../sources/formal-methods-playbook-mizchi.md) が Z3 と TLA+ で照合している。入力の大きさを決めずに性質を示す話は、[state-machine-proof-in-lean-veil.md](../knowledge/state-machine-proof-in-lean-veil.md) にある。抽象解釈の語の意味は、[vocabulary-for-asking-agents.md](vocabulary-for-asking-agents.md) の抽象解釈の節にある。

### Blood

[anomalyco/blood](https://github.com/anomalyco/blood) の README は、Blood を汎用のプログラミング言語とし、ネイティブコードと WebAssembly にコンパイルする、と書く。同じ README は、モデル検査を、有限のモデルで到達できるすべての状態について条件を調べることとし、[`verify`](https://github.com/anomalyco/blood/tree/dev/pkg/verify) ライブラリを使う、と書く。[`pkg/verify` の README](https://github.com/anomalyco/blood/blob/dev/pkg/verify/README.md) は、探索を幅優先とし、状態数や深さの上限で止まった結果を `Bounded` として証明ではない、無作為の試行が通った結果を `Sampled` として証拠であり証明ではない、と書く。投稿が Blood の `pkg/verify` をモデル検査の例に置くことは、この記述と一致する。

[`compiler/prove` の README](https://github.com/anomalyco/blood/blob/dev/compiler/prove/README.md) は、この部分を証明支援器ではなく証明書を検査する検証器とし、数値の抽象解釈で、証明できた範囲・桁あふれ・否定・除算・シフトのガードを外す、と書く。投稿が Blood のコンパイラ内部を抽象解釈の例に置くことは、この記述と一致する。証明できなかったガードは、実行時の検査として残る、とも README は書く。

[精製型と契約の解説](https://useblood.dev/blog/blood-refined-types-contracts/)（2026-12-25）は、`requires` と `ensures` を、自由関数に対する実行時の入口・出口の契約とする。失敗すると、呼び出し側または呼ばれた側の責任を示して止まる。自明に破れる符号なしのリテラルは、静的に拒否されることがある。精製型は、検査器が示せる場合は静的に示し、示せない場合は実行時に止まるか、`check` で `Option` を返す。投稿の「Blood の契約は証明ではなく実行時の確認」は、契約についてはこの解説と一致する。精製型には、検査器が静的に示す場合もある、という留保がある（照合者の読み）。同じ解説は、契約が実際に成り立つかの性質ベースの確認は `verify` パッケージ側だ、とも書く。Blood は早期の pre-alpha であり、1.0 まで後方互換は無い、と README は書く。手元では動かしていない。

### Rattle

[anthropics/rattle](https://github.com/anthropics/rattle) の README は、Rattle を Rust に似た依存型の言語とし、正しさの目標として、汎用のプログラムを実行ファイルのバイトまで検証できること、を挙げる。関数には `requires` と `ensures` の契約を付け、契約と証明は AnTT で書く。AnTT は、契約と証明を書く依存型理論であり証明支援器である。[案内](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md)は、クレートのビルドが検証も兼ね、Bazel のファイルが未証明と列挙したモジュールを除き、すべての証明が通らないとビルドは失敗する、と書く。`requires` は、検証された呼び出し側が証明する義務であり、実行時には何も検査しない、とも書く。

[紹介頁](https://docs.rattlefoundation.org/docs/what-is-rattle)は、関数が受け付けるすべての入力について保証を証明するか、証明が失敗した箇所を示す、と書く。同じ頁は、Rattle を Anthropic が作った早期の研究プレビューとし、この紹介はボランティアによる独立のプロジェクトであり、Anthropic は運営も推奨もしない、と書く。公式リポジトリの案内は Bazel のビルドで検証する。紹介頁は `cargo-rattle prove` を案内する。この頁では、公式リポジトリの記述を正とする。紹介頁と公式リポジトリの対応は、紹介頁の自己記述以上には確かめていない（未照合）。

証明が示す範囲について、公式資料は次のように書く。[脅威モデル](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md)は、証明を読まずにプログラムを信頼できる設計だとしつつ、契約と仕様、およびそれらが取り込む補題は人が読む必要がある、と書く。契約が見かけより少なくしか言っていない場合を、既知の穴として挙げる。[skill](https://github.com/anthropics/rattle/blob/main/skills/rattle/SKILL.md)は、契約が弱くても証明は通りうる、と書く。したがって、証明が示すのはコードが契約に合うことまでであり、契約が欲しい性質を十分に書いているかは別である。この頁の「通るのは書いた仕様どおりかまで」と同じ向きである。README は、研究プレビューであり保守せず貢献も受け付けない、セキュリティ監査もしていない、と書く。手元では動かしていない。

### この追記の主張と根拠

| 主張 | 基づくもの | 内容 |
| --- | --- | --- |
| 形式検証は、主張がすべての場合に成り立つことを示す方法である | 出典の発言 | 2つの投稿の中心の定義である。根拠や測定は、投稿自体には無い |
| 仕様は、言葉の取り決めと、主語を空けた主張に分かれる | 出典の発言 | 引用された投稿の整理である。取り決めは真偽ではなく、意図との一致を人が見る、とする |
| 形式検証は、モデル検査・定理証明・演繹的検証・抽象解釈の4つに分けられる | 出典の発言 | 投稿の分類である。境目が重なることも、投稿自身が書く |
| モデル検査が示すのは、調べた範囲だけである | 出典の発言と、手元の資料 | 投稿の留保である。この頁の元の留保、および Blood の `Bounded` の扱いと一致する |
| 普通のテストと PBT は、形式検証に入らない | 出典の発言と、手元の資料 | すべての場合を示さない、という理由である。この頁の「PBT は証明ではない」と一致する |
| Blood の `pkg/verify` は、有限モデルの到達状態を調べる | 手元の資料 | README と `pkg/verify` の記述である。手元では回していない |
| Blood のコンパイラ内部は、数値の抽象解釈で範囲と桁あふれのガードを外す | 手元の資料 | `compiler/prove` の README の記述である。証明支援器ではない、とも書く |
| Blood の `requires` / `ensures` は、実行時の確認である | 手元の資料 | 2026-12-25 の解説の記述である。自明なリテラル違反の静的拒否と、精製型の静的な証明は、留保として残す |
| Rattle は、ビルド時に契約を証明し、証明が通らないとビルドが失敗する | 手元の資料 | 公式の案内の記述である。紹介頁は別のコマンドを案内する |
| Rattle の証明は AnTT が検査する | 手元の資料 | README と案内の記述である |
| Rattle の証明は、コードが契約に合うことまでを示し、契約が十分かは示さない | 手元の資料 | 脅威モデルと skill の記述である。既存頁の「書いた仕様どおりかまで」と同じ向きである |
| 紹介頁は、Anthropic が運営も推奨もしない独立のプロジェクトだ、と書く | 手元の資料 | 紹介頁自身の記述である。公式リポジトリとの対応は、この頁ではそれ以上確かめていない（未照合） |

## 確かめていないこと

- Kani、stateright、Quint、Apalache を、手元の題材で回したときの時間や、見つけられる欠陥。
- 実装のコードは Kani、並行の手順は stateright、という組み合わせが、手元のハーネスに合うか。
- TypeScript 向けの4層（ast-grep、型、fast-check、Quint）を、手元の題材で組み合わせたときの効果。
- ast-grep で `as any` や、`switch` に `never` による網羅確認が無い形を禁止する規則を、手元で書いて回したときの結果。
- Quint の仕様から fast-check の `commands` を書き起こしたときの、ずれの見つけやすさ。
- `quint run --mbt` のトレースを TypeScript の実装で再生したときの効果。TypeScript 向けの Quint Connect 相当の成熟度。
- 行き止まり（デッドロック）を、Quint の `quint verify` が既定で報告するか。
- 仕様とコードを、実行記録の照合や仕様からのテスト生成で機械的につないだときの効果。
- 投稿が勧める「毎日 skill を回す」運用が、ずれをどの程度見つけるか。
- 今インストールできる Quint の CLI で、`quint run` の既定のバックエンドが今も Rust か。
- Blood の `pkg/verify`、コンパイラの抽象解釈、契約の実行時検査を、手元の題材で回したときの結果。
- Rattle で、契約を付けた関数をビルドし、証明の失敗と、弱い契約でも通る場合を、手元で確かめた結果。
- 紹介頁の `cargo-rattle prove` が、公式リポジトリの手順とどう対応するか。
- 4分類の選び方を、手元のハーネスの題材に当てたときの向き不向き。

## 見直す条件

- 挙げた道具のいずれかを、手元の題材で 1 回回したとき。結果は `knowledge/` に書く。
- [formal-methods-dst-fuzzing-as-verifiers.md](formal-methods-dst-fuzzing-as-verifiers.md) が改訂されたとき。
- Quint の既定のバックエンドや、Kani の既定の検査項目が変わったとき。
- TypeScript の実装を直接検査する、定番の有界モデル検査器が出たとき。
- Quint Connect が TypeScript 向けに公式サポートされたとき、または `xstate/graph` の案内が変わったとき。
- Blood の契約や `pkg/verify` の位置づけ、または Rattle のビルド時検証の案内が変わったとき。
- Blood か Rattle を、手元の題材で 1 回回したとき。結果は `knowledge/` に書く。
