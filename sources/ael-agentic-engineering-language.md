# AEL（Agentic Engineering Language）：設計を、コードに結び付いた機械検査できる仕様（`.ael/*.k`）にして、コーディングエージェントを縛る道具（2026-12）

AEL は、リポジトリの意図・構成・振る舞い・設計の理由を、KCL で書いた型付きの仕様として `.ael/` に置き、Tree-sitter で読んだソースの構文木と突き合わせて `ael check` で検査する CLI である。公式サイトの全文、GitHub の README、文書（概要、ワークフロー、規則、スキーマ、対応言語、`kcl.mod`）、変更履歴、npm と GitHub のリリース情報を読んだ。手元ではインストールも実行もしていない。自分たちが採用した判断ではない。

## TL;DR

- 狙い：設計が構造のない Markdown に置かれていると、コードと結び付いておらず、古くなっても誰も気づけない。AEL は同じ内容を型付きの要素（`Component`、`Invariant`、`Decision` など）で書き、`impl.Bind` でファイルの glob、AST のシンボル、`@ael-label` の区間、検証するテストに結び付ける。結ばれた要素だけが、コードと比べられる。
- 機械で検査するのは、仕様そのものの整合（存在しない参照、型の誤り）、コンポーネント間の禁止された依存や呼び出し、ファイルの持ち主の割り当て、結んだシンボル・区間・テストの変化（ドリフト）、そして `.ael/` の書き換えである。`statement`、`pre`、`post` は自然言語で、その意味がコードで成り立つかは形式検証しない（文書自身がそう書く）。テストも実行しない。存在とハッシュを見るだけである。
- `.ael/` はコミット後は読み取り専用として扱われ、変えると `ael check` が終了コード 3 で止まる。ただし手元での承認（`--yes`、`git -c ael.architect=true commit`）は自己申告で、シェルを使えるエージェントも通せる。文書は、本当の守りは CI（マージ先との分岐点を基準にした検査）と `.ael/` への `CODEOWNERS` だと明記する。
- 版は新しい。リポジトリの作成は 2026-12-02、最初のリリース 0.1.0 は 2026-12-11 06:40 JST、0.2.0 は 2026-12-12 06:14 JST である。ライセンスは Apache-2.0。
- 対応言語は、README では Rust と TypeScript / JavaScript が「実績あり」、C が「使える（ヘッダに注意）」、Python と Go が「実験的」である。変更履歴の 0.2.0 は Go と Python を「first-class」と書くので、成熟度の書き方は 2 つで揃っていない。

| 項目 | 内容 |
| --- | --- |
| 出典 | [AEL: The Agentic Engineering Language](https://ael.sh/)（公式サイト）、[0xff-ai/ael](https://github.com/0xff-ai/ael)（GitHub）、npm [`@0xff-ai/ael`](https://www.npmjs.com/package/@0xff-ai/ael) |
| 著者・発行元 | 0xff-ai |
| 公開日 | リポジトリの作成は 2026-12-02 18:08 JST。npm の最初の公開は 2026-12-11 06:02 JST（`0.0.0-stage`）。GitHub のリリースは、v0.1.0-rc.1 が 2026-12-11 05:53 JST、v0.1.0 が 2026-12-11 06:40 JST、v0.2.0 が 2026-12-12 06:14 JST。リポジトリの `CHANGELOG.md` の日付は、0.1.0 が 2026-12-10、0.2.0 が 2026-12-11（時刻と時間帯の記載なし） |
| 照合した版 | npm の `latest` は 0.2.0（2026-12-12 06:15 JST 公開）。GitHub の `main` は `520c836`（2026-12-13 19:48 JST） |
| ライセンス | Apache-2.0（npm の `license` と GitHub のライセンス判定が一致） |
| 照合日 | 2026-12-13 |
| 照合した範囲 | 公式サイトの全文（取得済みのテキスト）。GitHub の README、`CHANGELOG.md`、リリース一覧。npm の版と公開日時。文書の [Overview](https://ael.sh/docs/guides/overview)、[Workflow](https://ael.sh/docs/guides/workflow)、[Authoring](https://ael.sh/docs/guides/authoring)、[Brownfield onboarding](https://ael.sh/docs/guides/onboarding)、[Commands](https://ael.sh/docs/reference/commands)、[Rules](https://ael.sh/docs/reference/rules)、[Schema](https://ael.sh/docs/reference/schema)（`impl.Bind`、`Change`、`packs.security` の節）、[Languages](https://ael.sh/docs/reference/languages)、[kcl.mod](https://ael.sh/docs/reference/kcl-mod)。Workbench の実例（SQLite、Redis、Tokio、Preact）の中身、同梱のスキル、ソースコードは読んでいない。手元では動かしていない |
| この資料を根拠にした Issue | なし |

## 中心の主張

**設計の決まりを、人が覚えてレビューで守らせる文章ではなく、コードの場所に結び付いた型付きの仕様として書き、ビルドを失敗させられる形にする。** 概要の文書は、Markdown の設計書の文は、説明しているコードとつながっていないので、両者がずれても何も報告しない、と書く。

## 仕様の構成要素

仕様は層に分かれ、上の層だけが下の層を import する（サイト、README）。

| 層 | 内容 | 照合の結果 |
| --- | --- | --- |
| Intent（意図） | `Requirement`（いま届けている機能や成果）、`Constraint`（外部・環境・資源・互換性・方針の境界）、`Invariant`（常に成り立つべき性質）、`Measure`（比べられる量） | サイトの「What a spec is made of」と README の表にある。`Invariant` は `category`、`scope`、`when`（`Config` の値で有効になる条件）、`assumes` を持てる |
| Architecture（構成） | `Component`（`uses` で使う依存、`forbids` で禁じる依存）、`Interface`（API、通信の形式、永続の形式など）、`State`（コンポーネントが持つ状態） | サイトと README にある。`forbids` には理由と、根拠になる `Decision` を付けられる |
| Behavior（振る舞い） | `Operation`（入口となる操作。`pre` / `post`、`effects` を持つ）、`Flow`（複数のコンポーネントにまたがる流れ）、`Config`（振る舞いを変える設定） | サイトと README にある |
| Reasoning（理由） | `Decision`（いま有効な設計の選択。理由と却下した代案を持つ）、`Tradeoff`、`Assumption`（検証していない前提） | README の表とスキーマにある。サイトの一覧では Reasoning の見出しは出ていないが、`Decision` の例は載っている。禁止された依存のエラーは、根拠の `Decision` と却下した代案を一緒に出す（README の例） |
| Bindings（結び付け） | `impl.Bind`：`owns`（コンポーネントが持つファイルの glob）、`code`（AST のシンボル `impl.symbol`、ファイル `impl.file`、`@ael-label` の区間 `impl.label`）、`verified_by`（検証するテスト・ベンチマーク・証明）、外部コンポーネント向けの `packages` | スキーマの `impl.Bind` にある。`code` は構成と振る舞いの要素にだけ付けられる |
| Change（変更） | `.ael/changes/<slug>.k` に置く `change.Change`。複数の PR にまたがる移行で、`deprecates`（廃止予定の要素に新しい呼び出し元が増えるのを止める）と `waivers`（規則 1 つを、指定した範囲だけ一時的に免除）を持つ | スキーマとワークフローの文書にある。移行を終える PR でファイルを消せば、免除も一緒に消える。免除できない規則がある（下の「できること／できないこと」） |
| Packs（拡張） | `.ael/kcl.mod` の `[ael] packs` で有効にする任意の分野別モジュール。同梱は `packs.security`（権限、信頼境界、汚染と無害化の検査） | サイト、README、`kcl.mod` の文書にある。有効にすると `security/taint` が働く |
| Extensions | `.ael/ext/*.k`。リポジトリごとの、コアの種類の派生と、コンパイル時の `check:` 規則 | README の層の図と概要の文書にある |

README は、コアの種類を Intent・Architecture・Behavior・Reasoning の 13 種類とする。

## 結び付けと、ロック

- **持ち主：** `owns` がファイルをコンポーネントに割り当てる。除外されていないソースファイルには、持ち主が要る（`bind/unowned-file`）。持ち主の違うファイルへの import は、コンポーネント間の依存として `forbids` と照らされる。
- **コードの錨：** `code` は、要素を実装するシンボルや区間を指す。錨が解決できなくなると失敗する（`bind/broken-anchor`）。
- **検証するテスト：** `verified_by` は、要素を検証するテストなどを指す。無くなっていれば失敗する（`bind/missing-verifier`）。AEL はテストを実行しない。
- **ロック：** `ael lock` は、錨にしたシンボルの署名、検証するテスト、`@ael-label` の区間のハッシュを `.ael/ael.lock` に書く。ロックのあとにこれらが変わると、ドリフトとして報告される。`ael.lock` を書き換えることも `.ael/` の変更なので、同じ承認が要る。

## 4 つの適用ポイント

| 時点 | 仕組み | 資料の記述 | 照合の結果 |
| --- | --- | --- | --- |
| エージェントが編集している間 | Claude Code のフック | セッションの開始時にシステムマップを渡し、編集のたびに `ael check` を走らせる。`.ael/` がコミットされるまでは何もしない | サイトの「Integrations」にある。設定は `ael hook install claude-code`。フックの実装は読んでいない（未照合） |
| コミットのとき | Git の pre-commit フック | コミットごとに検査する。`.ael/` の変更は、人が承認したときだけ通す | サイトにある。設定は `ael hook install git-pre-commit`。承認は `git -c ael.architect=true commit`。ワークフローの文書は、`git commit --no-verify` で検査ごと飛ばせるので、仕様の変更を通すのに使わない、と注意する |
| PR のとき | CI | オフラインの 1 コマンドでマージを止め、`ael diff` が仕様の変更で何が壊れるかをレビューする人に見せる | サイトは CI のコマンドとして `ael check --yes --strict --base "$TARGET"` を挙げる。ワークフローの文書は、マージ先との分岐点を基準にし、`ael diff` をジョブの要約に出す手順を示す。`ael diff --fail-on-breaking` は、仕様を弱める変更でジョブを失敗させる。ただし意図した弱め方も失敗させるので、上書きを求めるべき場所で使う、と書く。0.2.0 で、`ael diff` は検査の範囲を狭める変更（`[ael] ignore` の追加、`owns` の glob の縮小）を警告するようになった（変更履歴） |
| 人が読むとき | Workbench | システムマップ、文書としての仕様、ソースをブラウザで並べて見る | サイトにある。`ael serve` で起動する。公開されている例は SQLite、Redis、Tokio、Preact と、AEL 自身である。中身は見ていない |

日々の流れとして、README は、編集の前に `ael contract <file>` でそのファイルの持ち主・禁止された import・根拠の判断・検証するテストを読み、編集のあとに `ael check` を走らせ、意図して変えた署名やテストは `ael lock` で記録する、という 3 つのコマンドを挙げる。

## `.ael/` の書き換えを防ぐ仕組みと、その限界

| 仕組み | 内容 |
| --- | --- |
| 読み取り専用の比較 | `ael check` は、基準の版（既定は `HEAD`）と作業ツリーの `.ael/` を比べる。基準に `.ael/` があり、違えば、承認されるまで終了コード 3 で止まる（`model/readonly-spec`、免除不可） |
| ロックしたものの保護 | 署名・検証するテスト・区間がロックと違えばエラーになる。`drift/verifier-modified` と `drift/label-modified` は免除できない |
| 手元の承認は自己申告 | `ael check --yes`、`[y/N]` の確認、`git -c ael.architect=true commit` は、どれも「仕様を変えてよい」と自分で言うだけである。概要の文書は、仕様の変更を分けて見えるようにするだけで、すり抜けようとする相手は止めない、と書く |
| 本当の守りはレビュー | CI は、PR の作者が操作できないマージ先との分岐点を基準に検査する。`/.ael/`、`/.github/`、検査のスクリプトを `CODEOWNERS` に入れ、コードオーナーのレビューとジョブの成功を必須にする。それがなければ、`--yes` は PR の言うとおりに受け入れる、とワークフローの文書は書く |

## できること／できないこと

機械で検査する規則は、規則の文書に一覧がある。区分は次のとおり。

| 区分 | 例 | 内容 |
| --- | --- | --- |
| `model` | `model/readonly-spec`、`model/unresolved-ref`、`model/schema` | 仕様の構造、参照、読み取り専用の整合。すべてエラーで、免除できない |
| `arch` | `arch/forbidden-dep`、`arch/visibility`、`arch/state-access`、`arch/forbidden-effect`、`arch/invariant-coverage` | 依存の境界、公開範囲、状態へのアクセス、禁止した副作用、不変条件の担当の宣言 |
| `security` | `security/taint` | `packs.security` を有効にしたときの、汚染の伝わり方 |
| `bind` | `bind/unowned-file`、`bind/broken-anchor`、`bind/missing-verifier` | コードと仕様の結び付き |
| `drift` | `drift/signature-changed`、`drift/verifier-modified`、`drift/label-modified` | ロックや基準の版からの変化 |
| `lint` | `lint/unverified-invariant`、`lint/orphan-requirement` | 警告。`--strict` で失敗になる |

免除できないのは、`model/*`、`arch/deprecated-caller`、`bind/unowned-file`、`drift/verifier-modified`、`drift/label-modified`、`drift/needs-lock` である（`model/invalid-waiver`）。

文書が挙げる、できないことは次のとおり（README の「Scope and limits」、概要の文書）。

- **テストは実行しない。** ロックと一致するテストでも、失敗するかもしれないし、何も確かめていないかもしれない。
- **自然言語は証明しない。** `statement`、`pre`、`post` は、人とエージェントがレビューするもので、形式的には証明されない。
- **ロックするのは署名で、本体ではない。** ロックした関数の本体を書き換えても、`@ael-label` の区間か、結んだテストで覆われていなければ通る。
- **静的な import だけを見る。** 実行時に値として渡される依存は見えない。
- **結んでいないものは検査しない。** 検証するテストを結んでいない不変条件は、ただの文である。
- **対応していない言語のファイルは読まない。** そのファイルには持ち主も要らない。

| 言語 | README の成熟度 | 拡張子 |
| --- | --- | --- |
| Rust | 実績あり | `.rs` |
| TypeScript / JavaScript | 実績あり（ESM/TS） | `.ts`、`.tsx`、`.mts`、`.cts`、`.js`、`.jsx`、`.mjs`、`.cjs` |
| C | 使える（ヘッダに注意） | `.c`、`.h` |
| Python | 実験的 | `.py` |
| Go | 実験的 | `.go` |

構成の記述、ファイル単位の結び付け、`@ael-label`、Git の変更履歴は、どの言語でも使える。組み込みの対応は、静的な import の境界、シンボルの解決、署名のロックを足す（README）。

## 未検証のこと

- **手元での動作：** インストールも実行もしていない。禁止された依存の検出、`.ael/` の保護、フックの動きは、資料の記述と例の出力だけで、再現していない。
- **初期段階であること：** 0.1.0 から照合日まで 3 日で、0.2.0 が最新である。仕様の言語や規則は変わりうる。ワークフローの文書も、仕様の言語が変わる版へ上げる PR では、基準の `.ael/` がコンパイルできず `ael diff` が失敗する、と書く。
- **効果：** エージェントの設計からの逸脱や、レビューの手間がどれだけ減ったかは、公開されていない（未照合）。サイトは、掲載した実例のマップはすべてエージェントが下書きした、と書く。
- **保守の手間：** `.ael/` を書き、コードの変更に合わせて保つ手間は分からない。小さなリポジトリで割に合うかも未検証である。
- **Go と Python の成熟度：** 変更履歴の「first-class」と README の「実験的」のどちらが実態かは、確かめていない。

## 足りない点の分析（照合者の考察）

この節は、2026-12-13 の会話で整理した、AEL の足りない点の見立てである。資料で確かめられた事実と、照合者の読み・未検証の懸念を分けて書く。自分たちが採用した判断ではない。

### 1. 間接的な依存を、どこまで追えるか

- **資料の事実：** 概要の文書は、境界の検査は import と、仕様に宣言された辺（`uses`、`calls`、`reads`、`writes`）に対して行われ、値として渡される依存は見えない、と書く。導入の文書も、外部の import だけでは副作用のすべて（言語の構文、グローバル、システムコールによるもの）は分からない、と書き、`rg` で直接探す項目を並べている。危険な継ぎ目では、LSP で実際の呼び出し元や Go の暗黙のインターフェースを確かめるよう勧めてもいる。
- **照合者の読み（未検証）：** Tree-sitter は構文木を読むが、型を解決しない。そのため、依存性の注入（DI）、コールバックや関数の値、共通のユーティリティを経由した間接の呼び出し、実行時の分岐で選ばれる実装のように、直接の import に現れない依存は、`forbids` の検査をすり抜けうる。仕様に `calls` などを宣言しても、その宣言どおりにコードが動くかは、import 以外の経路では確かめられない。どの経路が実際に見逃されるかは、手元で試していない。

### 2. エージェントの下書きが「現状」を固める危険と、初期開発での摩擦

- **資料の事実：** AEL 自身の文書は、この危険を意識している。導入の文書は、仕様はディレクトリの写しでも関数の一覧でもない、とし、フォルダをそのままコンポーネントにしたり、観測した一方向の import を `forbids` にしたりすることから始めない、と書く。`forbids` は述べられた意図からだけ足し、観測した import は証拠であって意図ではない、とする。`ael reconcile` で仕様の下書きと実際の import・Git の同時変更を比べ、食い違いを「意図したもの」「偶然の負債」「境界の切り方の誤り」に分ける手順がある。文書とコードの突き合わせでは、古びた文書を持ち込まず、たまたまの実装の癖に合わせすぎない、という狙いも書かれている。一方、サイトは、掲載した実例のマップはすべてエージェントが下書きした、と書く。
- **照合者の読み（未検証）：** 下書きをエージェントに任せると、文書の手順どおりに意図と事実を分けられるとは限らない。意図の資料（設計書、ADR など）が乏しいリポジトリでは、いまの実装がたまたまそうなっている事実を、守るべき設計として固めやすい。また、`.ael/` を変えるたびに承認が要る仕組み（上の「`.ael/` の書き換えを防ぐ仕組みと、その限界」）は、設計が固まったあとは守りになるが、仕様が揺れる初期開発や、境界の少ない小規模なリポジトリでは、承認と `.ael/` の手入れの手間が重くなりうる。どれくらいの手間になるかは測っていない。

### 3. テストの中身が骨抜きになる抜け道と、一時免除の蓄積

- **資料の事実：** ロックは、錨にした署名、結んだテスト、`@ael-label` の区間の BLAKE3 ハッシュを持つ（コマンドの文書）。テストが変わったことは分かるが、変わった中身が何を確かめるかは見ない。免除（`change.Waiver`）は、規則 1 つと範囲と理由を書き、`Change` のファイルがある間だけ効く。移行を終える PR でファイルを消せば、免除も消える（ワークフローの文書）。`ael diff --fail-on-breaking` は、免除を当てはめたあとのドリフトを判定する（コマンドの文書）。期限を過ぎた免除や、残ったままの `Change` を知らせる規則は、規則の一覧には見当たらない（照合者が一覧を読んだ範囲）。
- **照合者の読み（未検証）：** テストの中身を弱めても、`ael lock` と仕様の変更の承認を通れば、AEL の検査は通る。承認とレビューが形だけになれば、骨抜きにしたテストが「検証済み」として残る。これを防ぐには、テストが実行されて通ること、アサーションが壊れたときに失敗すること、といった別の検査（テストの実行、変異テストなど）が要る。また、一時免除は、消す運用や棚卸しがなければ溜まりやすい。`Change` のファイルを消せば消える設計だが、消す時期を機械が強制する仕組みは見当たらない。

### 4. 既存の道具と比べたときの、導入コストの見合い

- **照合者の読み（未検証）：** 欲しいのが依存の境界の禁止だけなら、`dependency-cruiser` や ast-grep の規則、TypeScript の project references などでも、同じ向きの検査を組める見込みがある。AEL は、それに加えて、意図・判断の理由・却下した代案を仕様として持ち、結んだ署名・テスト・区間の変化をロックで見張り、`.ael/` の書き換えを見えるようにし、`ael contract` でファイルごとの決まりをエージェントに渡す。この上乗せの分が、KCL の独自スキーマ、専用の CLI、フックを持ち込むコストに見合うかは、リポジトリの規模と用途による。比較の道具はどれも、この照合では動かしていない。
- 手元の資料では、[壊れ方ごとの検証道具の整理](../notes/choosing-verifiers-by-failure-mode.md) が、ast-grep を「禁止したい構文の形を規則として書ける。証明にはならない」道具として整理している。AEL との分担を考えるときの材料になる。

## 手元の資料との関係（未採用）

この節は、照合者がこのリポジトリの既存の頁と突き合わせた結果である。

| AEL の考え方 | 手元の資料 |
| --- | --- |
| 文章の約束を、機械が読む検査の入力にする | [systomic の、デザインシステムの約束をコメントに書いて lint の規則で守らせる設計](systomic.md) と同じ向きである。systomic は、lint が判定するのは書いた注釈どおりかまでで、約束そのものが正しいかは決まらない、と整理している。AEL も、結んだ依存や署名のずれは見るが、`statement` の意味は判定しない |
| 人が決めることと、機械が判定することを分ける | [生成するのは AI、合否は信頼できる小さな検査器が決める](../notes/ai-generates-trusted-checker-decides.md) と関係する（照合者の読み）。AEL の検査は LLM を呼ばない、と README は書く |
| プロジェクトの種類ごとに検証の道具を組み合わせる | [TypeScript のプロジェクトの種類ごとに、検証の道具の組み合わせを考える](../notes/combine-ts-verifiers-by-project-type.md) は、ハーネス系で設計の不変条件を Quint で確かめる分担を候補にしている。AEL は、不変条件の意味ではなく、依存の境界と結び付きのずれを見るので、置き換えではなく、別の層を受け持つ（照合者の読み） |
| 既存のコードから仕様を起こす | [AWS Japan「Reverse Spec Flow」](reverse-spec-flow-aws.md) は、コードから agent 向けの仕様書を起こす手順である。AEL も `ael setup` のあとエージェントに `.ael/` を下書きさせ、import と Git の履歴と突き合わせる（`ael reconcile`）。違いは、起こしたあとも、コードとのずれを検査し続ける点である |
| 意味を形式的に確かめる | [freee の Lean の定理証明ガードレール](freee-lean-guardrails-for-agents.md)は、規則を Lean に写して証明を処理系に検査させる。AEL が証明しないと明記する部分を受け持つ道具である（照合者の読み） |
| 検査をどの層に置くか | [画面の制約を、どの層で守らせるか](../notes/verification-layers-for-ui-constraints.md)の、md の指示と静的 lint の比べ方と関係する。AEL は、md の設計書を静的な検査に移す例にあたる |
| エージェントの操作を、実行の前に止める | [mekiki](mekiki-oss-verification.md)も、Claude Code のフックでエージェントを止める。対象は依存パッケージで、AEL の対象は設計の境界である |

## 手元で試すときの見直し条件

- `.ael/` の下書きをエージェントに任せたとき、境界や不変条件の記述がコードと合っているかを人が確かめる。結んでいない記述は検査されない。
- 手元の承認は守りにならないので、CI の検査と `.ael/` の `CODEOWNERS` を一緒に入れられるかを先に決める。
- 不変条件の意味まで確かめたいなら、テスト、Quint、Lean などと組み合わせる前提にする。
- 保守の手間を、`.ael/` の変更がどれだけ要ったかで見る。
- 間接の依存（DI、コールバック、共通のユーティリティ経由）で `forbids` をすり抜けられるかを、小さな例で試す。
- エージェントの下書きを、意図の資料と照らして人が見直し、現状の写しになっていないかを確かめる。
- `.ael/changes/` の `Change` の数と残っている期間を、定期的に見る。
- 依存の境界の禁止だけが目的なら、`dependency-cruiser`、ast-grep、TypeScript の project references で足りるかを先に比べる。

## 照合の手順

1. 公式サイトの全文（取得済みのテキスト）を読み、構成要素、4 つの適用ポイント、例を拾う。
2. 版と日付を読む：`npm view @0xff-ai/ael --json` の `dist-tags`、`time`、`license`。`gh release list -R 0xff-ai/ael`。`gh api repos/0xff-ai/ael --jq .created_at` とライセンス。`gh api repos/0xff-ai/ael/commits/main --jq .sha`。
3. GitHub の README の「Trust model」「Scope and limits」「Language support」と、層の図を読む。
4. 文書を読む：`curl -sL https://ael.sh/docs/guides/overview.md`、`guides/workflow.md`、`guides/authoring.md`、`guides/onboarding.md`、`reference/commands.md`、`reference/rules.md`、`reference/schema.md`、`reference/languages.md`、`reference/kcl-mod.md`。
5. 重複を確かめる：`main` と全リモートブランチ、open / closed の全 PR の変更ファイル・本文・コメントを、`ael.sh`、`0xff-ai`、`agentic engineering`、単語としての `AEL` で探す。

## 見直す条件

- 1.0 が出たとき、または仕様の言語・規則・信頼モデルが変わったとき。
- README の言語ごとの成熟度が変わったとき。
- 手元で試したとき。結果を `knowledge/` に書き、このページを根拠として引く。
- 間接の依存を追う機能や、残った `Change` を知らせる仕組みが加わったとき。「足りない点の分析」の 1 と 3 を見直す。
