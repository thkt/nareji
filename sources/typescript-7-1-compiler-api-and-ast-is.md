# TypeScript 7.1 で分かれた Compiler API の入口と `typescript/ast/is`：AST の型ガードと、コード整理・リファクタでの使いどころ（2026-12）

TypeScript 7.1 の公式発表 [Announcing TypeScript 7.1](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1/)（2026-12-17）、npm の `typescript@7.1.2` の実物、`microsoft/TypeScript` のソース、Daniel Rosenwasser による開発期間のガイド [Using the TypeScript 7.1 Compiler API](https://github.com/DanielRosenwasser/ts7-api-tour/blob/main/typescript-7.1-compiler-api.md) を読んだ。きっかけは、`typescript/ast/is` を紹介する [X の投稿](https://x.com/nyaomaru_dev/status/2134349721154306324)（2026-12-20 03:06 JST）である。原文とコードは転載しない。TypeScript 7.1 では、以前の `import * as ts from "typescript"` のような一枚岩の Compiler API がなくなり、用途ごとのサブパスに分かれた。`typescript/ast/is` は、そのうち AST ノードの種類を判定する型ガードの入口である。自分たちが採用した判断ではなく、手元でスクリプトを書いて動かしてはいない。

## TL;DR

- TypeScript 7.1 の `typescript` パッケージでは、ルートの `"."` は `./lib/version.cjs` だけを指し、Compiler API を返さない。コンパイラは `typescript/sync`（同期）と `typescript/async`（Promise 版）のクライアントの向こうで動き、AST は `typescript/ast`（型と enum）、`typescript/ast/is`（型ガード）、`typescript/ast/factory`、`typescript/ast/visitor`、`typescript/ast/utils`、`typescript/ast/clone`、`typescript/ast/scanner` に分かれている（`7.1.2` の `exports` で確認）。
- `API`、program、snapshot などはリモート側の資源を持ち、`Symbol.dispose` を実装する。`using` で宣言して、スコープを抜けるときに解放する（公式発表とガイド）。AST ノードは読み取り専用で、書き換えるときは `factory` の `update*` 関数で新しいノードを作る（ガイド）。
- `typescript/ast/is` の中身は、自動生成の `is.generated.ts` にある 328 個の `is*` 関数（`isIdentifier`、`isIfStatement` など）と、それを再エクスポートする `is.ts` にある手書きの関数 65 個（`canHaveDecorators`、`isStatement`、`findAncestor` など、複数の種類をまとめて判定するものを含む）である（ソースと `7.1.2` の配布物で数えた）。どれも名前付き export である。
- コード整理では、禁止したい構文の形を見つけるだけなら ast-grep のような構文の道具で足りる。型の情報（その識別子が何を指すか、式の型は何か）が要る一括整理、codemod、自前のカスタムチェックでは、`typescript/sync` で program と checker を作り、`typescript/ast/is`・`visitor`・`factory` で AST をたどって書き換える、という組み合わせが候補になる（照合者の整理）。
- 手元では、TypeScript 7.1 の API を使うスクリプトの実行、tree-shaking やバンドルサイズの削減、実行速度を確かめていない（未検証）。照合日は 2026-12-21。2026-12-31 に、typescript-eslint v8.78.0 の TypeScript 7.1 対応を追記した。

| 項目 | 内容 |
| --- | --- |
| 出典 | [Announcing TypeScript 7.1](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1/)（TypeScript 公式ブログ） / [Announcing TypeScript 7.1 RC](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/)（同） / npm [`typescript`](https://www.npmjs.com/package/typescript) 7.1.2 の `exports` と配布物 / [`packages/typescript/src/ast/is.ts`](https://github.com/microsoft/TypeScript/blob/main/packages/typescript/src/ast/is.ts) と [`is.generated.ts`](https://github.com/microsoft/TypeScript/blob/main/packages/typescript/src/ast/is.generated.ts)（`microsoft/TypeScript` の `main`） / [Using the TypeScript 7.1 Compiler API](https://github.com/DanielRosenwasser/ts7-api-tour/blob/main/typescript-7.1-compiler-api.md)（Daniel Rosenwasser のガイド） / [X の投稿](https://x.com/nyaomaru_dev/status/2134349721154306324)（きっかけ） / typescript-eslint [v8.78.0](https://github.com/typescript-eslint/typescript-eslint/releases/tag/v8.78.0) と PR [#13462](https://github.com/typescript-eslint/typescript-eslint/pull/13462)、[#13393](https://github.com/typescript-eslint/typescript-eslint/pull/13393)、[#13292](https://github.com/typescript-eslint/typescript-eslint/pull/13292)、[#13486](https://github.com/typescript-eslint/typescript-eslint/pull/13486)（2026-12-31 追記） |
| 著者・発行元 | Microsoft（TypeScript チーム）。ガイドは Daniel Rosenwasser。投稿は X の @nyaomaru_dev。typescript-eslint のリリースは typescript-eslint プロジェクト |
| 公開日 | 公式発表は 2026-12-17（ページの公開日時 21:19 UTC、日本時間 2026-12-18 06:19）。RC の発表は 2026-12-04。npm の `7.1.2` の公開時刻は 2026-12-17 21:07 UTC（日本時間 2026-12-18 06:07）。ガイドの最初のコミットは 2026-09-30 05:58 UTC（日本時間 2026-09-30 14:58）で、開発版 `7.1.0-dev.20260929.1` を対象にしている。X の投稿は 2026-12-19 18:06 UTC（日本時間 2026-12-20 03:06）。typescript-eslint v8.78.0 は 2026-12-28 17:04 UTC（日本時間 2026-12-29 02:04） |
| 確認日 | 2026-12-21。typescript-eslint の追記は 2026-12-31 |
| 照合した範囲 | 公式発表と RC 発表の「TypeScript 7.1 API」の節、npm の `7.1.2`・`7.1.1-rc`・`7.1.0-beta` の `exports`、`7.1.2` の配布物の `dist/ast/`、`main` の `is.ts` と `is.generated.ts`、ガイドの冒頭と例 2・3、開発版との差分、資源の解放の一覧、X の投稿の本文。公式発表の snapshot より後の節、ガイドの例 1・4〜6、`ast/visitor`・`utils`・`clone`・`scanner` の中身、TypeScript 7.1 の API の文書一式は読んでいない。スクリプトの実行と計測はしていない。2026-12-31 の追記では、v8.78.0 のリリースノートと、TypeScript 7.1 対応・scope-manager の `es2026` lib・ネイティブ規則・先読み失敗時のフォールバック・新しい規則の PR 本文を読んだ。typescript-eslint の実行と計測はしていない |
| この資料を根拠にした Issue | なし |

## TypeScript 7.1 での Compiler API の分割

公式発表は、TypeScript 7.1 が構文と意味の解析を使ったツールを作るための新しい API を出す、と書く。一枚岩の API ではなく、目的ごとの入口に分かれている、というのが要点である。

| 入口 | 役割（公式発表と `7.1.2` の `exports`） |
| --- | --- |
| `.`（`typescript`） | `./lib/version.cjs` だけを指す。Compiler API は返さない |
| `typescript/sync` | 同期のコンパイラクライアント。コンパイラオプション、型チェッカー、program の API |
| `typescript/async` | `sync` の Promise 版 |
| `typescript/fs` | リクエスト単位の、全体のファイルシステムと重ね合わせたファイルシステム |
| `typescript/ast` | AST ノードの型と、`SyntaxKind`、`ScriptTarget` などの enum |
| `typescript/ast/is` | ノードの型ガード |
| `typescript/ast/factory` | `create*` と、変更しない形の `update*` の関数 |
| `typescript/ast/visitor` | ノードの子をたどる・置き換えるための visitor（配布物のファイル冒頭のコメントで確認。詳しい中身は読んでいない） |
| `typescript/ast/utils`、`typescript/ast/clone`、`typescript/ast/scanner` | AST の補助、複製、字句解析（中身は読んでいない） |
| `typescript/wasm` | 実験的な WebAssembly（wasip1）の入口 |

`exports` には、ほかに `./path`、`./proto`、`./vscode`、`./sync/transport`、`./async/transport`、スキーマの JSON がある。

### 資源の解放と読み取り専用の AST

- **`using` による解放**：公式発表は、`API` と program が Disposable なオブジェクトだと説明する。作るとコンパイラ側（Go のランタイム）にメモリと管理情報が確保されるので、使い終わったら `close()` や `dispose()` を明示的に呼ぶか、`using` で宣言してスコープを抜けたときに解放する。解放したあとの program は使えない。ガイドは、`API`、モジュールリゾルバや単独のソースファイルの lease、snapshot や program を `using` で宣言する順を一覧にしている。単独のソースファイルを作る `createSourceFile` も、解放が必要な lease を返す。
- **読み取り専用の AST**：ガイドは、TypeScript 6 までの wiki の例が関数の本体に `undefined` を代入して消していたのに対し、TypeScript 7 の AST ノードは読み取り専用で、`factory` の `update*` 関数で更新したノードを作り、`api.printer` で出力する、と説明する。
- **型の情報**：`7.1.2` の `typescript/sync` の型定義には、program から得る checker と、`getSymbolAtLocation`、`getTypeAtLocation`、`typeToString` がある（型定義の名前で確認。実際の返り値は確かめていない）。

### 開発期間の `typescript/unstable/*` と正式版の違い

ガイドは開発版 `7.1.0-dev.20260929.1` を対象にしていて、その時期は入口が `typescript/unstable/sync` や `typescript/unstable/ast/is` のように `unstable` 付きで公開されていた、と冒頭に書く。一方、npm の `7.1.0-beta`（2026-10-20）、`7.1.1-rc`（2026-12-04）、`7.1.2` の `exports` は、どれも `unstable` のない `./sync` や `./ast/is` である。したがって、`unstable` が外れたのは正式版の `7.1.2` ではなく、遅くとも beta の時点である（`exports` の照合による）。開発版の例をそのまま使うときは、入口の名前を読み替える必要がある。

## `typescript/ast/is` の中身

きっかけの投稿は、TypeScript 7.1 に AST の型ガード専用の入口 `typescript/ast/is` があることを挙げ、投稿者自身の型ガード合成ライブラリ is-kit を紹介している。is-kit の中身は確かめていない。

`main` のソースと `7.1.2` の配布物を見ると、`typescript/ast/is` は次の 2 つのファイルでできている。

| ファイル | 中身 |
| --- | --- |
| `is.generated.ts` | AST 生成スクリプトが作るファイル。`export function is*` が 328 個あり、ノードの種類ごとに 1 つの判定を持つ（`isToken`、`isIdentifier` など） |
| `is.ts` | 手書きのファイル。冒頭のコメントで手書きの型ガードだと示し、`is.generated.ts` を再エクスポートする。手書きの `export function` は 65 個で、`canHaveDecorators`、`canHaveModifiers`、`isStatement`、`isExpression`、`isTypeNode`、`isFunctionLike`、`findAncestor` など、複数の種類をまとめて判定するものや、祖先を探すものを含む |

- 以前は `ts.isIdentifier(...)` のように `typescript` の本体から使っていた判定が、この入口に移った形である（照合者の読み。TypeScript 6 までの API とは比べていない）。
- どちらも名前付き export なので、使う判定だけを名前で import できる。バンドラが使わない判定を落とせるか（tree-shaking）、それによってバンドルサイズがどれだけ減るかは、`package.json` に `sideEffects` の指定がなく、手元でも測っていない（未検証）。
- ガイドの例 2 は、単独のソースファイルを解析し、`isBinaryExpression` や `isIfStatement` で判定しながら `forEachChild` で子をたどる、小さな lint を示す。例 3 は、`isFunctionDeclaration` で宣言を探し、`updateFunctionDeclaration` で本体を外したノードを作って出力する。どちらも型の情報は使わない構文だけの例である。

## コード整理・リファクタでの使いどころ

次は、上の資料を読んだうえでの照合者の整理であり、資料の主張ではない。手元では試していない（未検証）。

| やりたいこと | 候補 |
| --- | --- |
| 禁止したい構文の形を見つける（境界で `as` を使う、など）、決まった形を置き換える | ast-grep のような構文の道具。コンパイラを起動せず、規則を書くだけで済む |
| 構文だけでは判断できない整理（ある識別子が特定の import を指すときだけ書き換える、式の型が特定の型のときだけ直す、使われていない export を型の情報で確かめる） | `typescript/sync` で program と checker を作り、`getSymbolAtLocation` や `getTypeAtLocation` で型や参照先を確かめる |
| 上のような整理で、対象のノードを見つける・たどる | `typescript/ast/is` の型ガードと `typescript/ast/visitor` |
| 見つけたノードを書き換える | `typescript/ast/factory` の `update*` で新しいノードを作り、printer で出力する（ノードは読み取り専用） |
| 構文の情報だけが要る、ファイル単位の小さな検査 | `createSourceFile` の lease と `typescript/ast/is`（ガイドの例 2 の形）。program は要らない |

判断の目安は、判定に型や参照先の情報が要るかどうかである。要らなければ構文の道具で済み、要るなら Compiler API を使う意味が出る。短いコマンドラインのツールなら同期の `typescript/sync` が扱いやすい、とガイドは書く。自前の codemod やカスタムチェックを TypeScript 7.1 の API で書いたときの手間、速さ、正確さは、手元では確かめていない（未検証）。

## 関連: typescript-eslint v8.78.0 の TS 7.1 対応（12/31 追記）

typescript-eslint の [v8.78.0](https://github.com/typescript-eslint/typescript-eslint/releases/tag/v8.78.0) は 2026-12-28 17:04 UTC（日本時間 2026-12-29 02:04）に公開された。照合日は 2026-12-31。リリースノートと下の PR 本文を読んだ。手元では lint を動かしていない。

- [#13462](https://github.com/typescript-eslint/typescript-eslint/pull/13462) で TypeScript 7.1 に対応した。ネイティブの backend は `7.1.2` を要求する。[#13393](https://github.com/typescript-eslint/typescript-eslint/pull/13393) は、scope-manager が TypeScript 7.1 の `es2026` lib を認識するようにした。
- [#13292](https://github.com/typescript-eslint/typescript-eslint/pull/13292) は、既存の `createRule.create` と並べて `createRule.createNative` を足した。tsgo の API を使い、`getTypeAtLocation` などの IPC を先読み・遅延する。著者は POC に近いと書く。名前を `native` にしたのは、tsgo や tsrs など、互換の API を持つ別のネイティブ backend でも同じ実装を共有できる、という想定である。
- 著者の計測は M5 Pro、TypeScript `7.1.1-rc`、classic との比較である。並列なしはほぼ同等から遅く、`recommended` の中央値は 8% 遅い。並列 4 の中央値は 8〜20% 速い。並列 8 の中央値は 25〜32% 速い。手元では再現していない（未検証）。続く [#13486](https://github.com/typescript-eslint/typescript-eslint/pull/13486) は、ネイティブの先読みが失敗したとき、規則が求めた型だけを取り直す。
- アップグレード後の整理に使えそうな新しい規則は、`no-unnecessary-type-annotations`、`prefer-at`、`no-unsafe-never`、`require-types-exports`、`no-misleading-return-type`、`restrict-comparison-operands` である。既存の `no-unnecessary-type-assertion` は、文脈で型が決まるリテラルへの余分な `as const` も報告する。
- 実務上の読みは、lint の道具が TypeScript 7.1 に追随したので、TypeScript 7.1 への移行を lint 側が止めなくなった、ということである。ネイティブの経路はまだ初期なので、頼る前に自分のプロジェクトで測る。この読みは照合者の整理である。

## 既存のページとの関係

- [TypeScript のプロジェクト別に検証手法を組み合わせる](../notes/combine-ts-verifiers-by-project-type.md)：ast-grep を、禁止したい構文の形を規則として書いて見つけるガードレールとして整理している。上の使い分けの、構文だけで済む側にあたる。
- [壊れ方から検証手法を選ぶ（Rust・TypeScript）](../notes/choosing-verifiers-by-failure-mode.md)：TypeScript の検証を ast-grep、型、fast-check、Quint の層で整理している。
- [tsrs-vs-bun-check-typecheck.md](../knowledge/tsrs-vs-bun-check-typecheck.md)：tsrs と Bun の型チェック・lint の計測と、TS 7.1 の `es2026` lib による組み込み関数への書き換えに触れる。TypeScript 7.1 を扱う点で近いが、Compiler API は扱っていない。

## 照合の結果

- **照合した事実**：`typescript@latest` が `7.1.2` であること。`"."` が `./lib/version.cjs` だけを指すこと。`sync`、`async`、`fs`、`ast`、`ast/is`、`ast/factory`、`ast/visitor`、`ast/utils`、`ast/clone`、`ast/scanner` などの入口があること。`is.generated.ts` の `is*` が 328 個、`is.ts` の手書きの関数が 65 個で、`is.ts` が生成分を再エクスポートすること。`7.1.0-beta` 以降の `exports` に `unstable` がないこと。公式発表の入口の一覧と、`using` による解放の説明。ガイドの、読み取り専用の AST と `update*` の説明。2026-12-31 の追記では、typescript-eslint v8.78.0 が TypeScript 7.1 に対応したこと（#13462）、scope-manager が `es2026` lib を扱うこと（#13393）、`createRule.createNative` が `createRule.create` と並ぶこと（#13292）、先読み失敗時に要求した型へ戻ること（#13486）、新しい規則の追加と `no-unnecessary-type-assertion` の `as const` 報告。
- **確かめた周辺情報**：公式発表と RC 発表、npm の公開時刻、ガイドのコミット日時、X の投稿の日時と本文。typescript-eslint v8.78.0 の公開日時と、#13292 の著者報告の計測条件（M5 Pro、TypeScript `7.1.1-rc`）。
- **未照合・未検証**：TypeScript 7.1 の API を使うスクリプトの動作。tree-shaking とバンドルサイズへの影響。自前の codemod やカスタムチェックの手間と速さ。`ast/visitor`・`utils`・`clone`・`scanner` の詳しい中身。TypeScript 6 までの `ts.is*` との対応。is-kit の中身。typescript-eslint v8.78.0 の実行と、著者報告のネイティブ経路の速さ。
- **重複の確認**：`main` の全 Markdown と `QUESTIONS.md`、open / closed を含む全 108 件の PR の題名・本文・変更差分・コメント、リモートの全ブランチと `main` の差分を、`typescript/ast`、`ast/is`、`typescript/sync`、`typescript/async`、`ts7-api-tour`、`Compiler API`、`コンパイラ API`、`is-kit` などで検索した。PR #103 に TypeScript 7.1 の `es2026` lib と tsrs の記録があったが、Compiler API の分割や `typescript/ast/is` を扱う記録は無かった（照合日 2026-12-21）。

## 照合の手順

1. X の投稿を X のツールで読み、日時を確かめる。
2. `npm view typescript@latest version`、`npm view typescript@7.1.2 exports --json`、`npm view typescript time --json` で、版、入口、公開時刻を確かめる。`7.1.0-beta` と `7.1.1-rc` の `exports` も見る。
3. `npm pack typescript@7.1.2` で配布物を取り出し、`dist/ast/` の中身と `dist/api/sync/api.d.ts` の型定義を見る。
4. `microsoft/TypeScript` の `main` から `is.ts` と `is.generated.ts` を取得し、`export function` の数を数える。
5. 公式発表と RC 発表の「TypeScript 7.1 API」の節と、ガイドの冒頭、例 2・3、開発版との差分、資源の解放の一覧を読む。
6. 重複を確かめる。`main`、全 PR、リモートの全ブランチを上の語で検索する。
7. 2026-12-31 の追記では、[v8.78.0 のリリース](https://github.com/typescript-eslint/typescript-eslint/releases/tag/v8.78.0)の公開日時と変更一覧を読み、#13462、#13393、#13292、#13486 と、新しい規則・`as const` 報告の PR 本文を照合する。

## 見直す条件

- 手元の TypeScript プロジェクトで、TypeScript 7.1 の `typescript/sync` と `typescript/ast/is` を使う整理やチェックのスクリプトを書いて動かしたとき。結果は `knowledge/` に書き、このページを根拠として引く。
- TypeScript 7.2 以降で入口の名前や構成が変わったとき。
- PR #103 がマージされたとき。「既存のページとの関係」のリンクを相対リンクに直す。
- 手元のプロジェクトで typescript-eslint v8.78.0 以降を TypeScript 7.1 とともに動かし、ネイティブ経路の速さを測ったとき。結果は `knowledge/` に書き、このページを根拠として引く。
- typescript-eslint がネイティブ規則の API や対応する TypeScript の版を変えたとき。
