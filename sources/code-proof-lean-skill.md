# facebookresearch/code-proof：Lean 4 で実コードの欠陥を探し、C では欠陥の不在を証明するスキル（2026-12）

[facebookresearch/code-proof](https://github.com/facebookresearch/code-proof) は、Lean 4 を使うエージェント向けスキルである。README、スキル本体、3 つの lane の手順書、flight の意味論の説明、前提の一覧、証明例の目録を読み、書いてある範囲と対象外を照合した。スキルの実行と Lean のビルドはしていない。このページは資料の照合であり、採用した判断の記録とは分けて置く。

## TL;DR

- スキルは breeze、flight、cert の 3 つの lane に分かれる。breeze と flight は欠陥を探す側で、cert は C について CompCert の形式意味論 `Csem` 上で未定義動作の不在や事後条件を証明する。
- 報告には、使った lane、定理の範囲、確かめ残したことを書く。範囲を付けずに「検証済み」「保証」と書かない、と README は求める。
- flight が同梱する 15 言語の意味論は出発点であり、使う構成は必要に応じて拡張する。TypeScript は最初のスライスで、文字列、オブジェクト、モジュールなどは対象外である。Rust は意味論の表で最も未完成とされ、整数演算、README、`FEATURES.md`、差分テストの道具がまだ無い。
- 手元ではスキルも Lean も動かしていない。所要時間、反例の再現、証明の成否は、リポジトリの記述だけによる。確認日は 2026-12-28。

| 項目 | 内容 |
| --- | --- |
| 出典 | [facebookresearch/code-proof](https://github.com/facebookresearch/code-proof)（GitHub リポジトリ） |
| 著者・発行元 | facebookresearch。公開されている commit の作者は Martin Trojer。README は、Tony Hoare が導入したプログラムの公理的基礎の上に立つ、と書く |
| 公開日 | リポジトリ作成は 2026-12-10 00:05 JST（GitHub API の `created_at` は 2026-12-09 15:05:31 UTC）。最終 push は 2026-12-18 23:59 JST（`pushed_at` は 2026-12-18 14:59:25 UTC） |
| 照合した版 | `main` の `a9855841611852b50c570ee90a2f27e60556946c`（2026-12-18 14:59:22 UTC）。Lean の toolchain は `leanprover/lean4:v4.35.0` |
| 照合日 | 2026-12-28 |
| 照合した範囲 | `README.md`、`skills/code-proof/SKILL.md`、`breeze/BREEZE.md`、`flight/FLIGHT.md`、`cert/CERT.md`、`semantics/README.md`、`prerequisites.json`、`docs/proof-examples/README.md`。TypeScript と Rust の対応範囲を補うため、`Languages/TypeScript/README.md`、同 `Frontend/FEATURES.md` の冒頭、同 `DIVERGENCES.md` の冒頭、`Languages/Rust/DIVERGENCES.md`、`Languages/Rust/oracle.toml`、`Languages/Rust/Frontend/rs2lhl.py` の説明、`semantics/ci/check.sh` の Rust の段、`PINS.toml`、`LICENSE` と `proofcert/NOTICE`、`install.sh` の冒頭、`breeze/references/report-template.md` の結果表も読んだ |
| 動かしていないもの | スキルの導入、preflight、breeze / flight / cert の実行、Lean のビルド、証明例の再検査 |
| この資料を根拠にした Issue | なし |

## 3 つの lane

lane は、立てたい主張の種類で選ぶ、と `SKILL.md` は書く。

| lane | 目的 | 仕組み | 対象言語 | 所要時間の目安 | 人の関与 |
| --- | --- | --- | --- | --- | --- |
| breeze | 少数の関数の欠陥を探す | 関数を小さな命令型の Lean モデルに写し、近似を `LEDGER.md` に残し、仕様を証明するか反駁する。反例は元のコードで再現する | 任意 | 分単位 | 少ない。ほぼ自律で進む。意味論（逐次か並行か）の選択は人に止める |
| flight | 複数関数、共有状態、プロトコルにまたがる性質を調べる | コードを機械的に Lean の意味論へ翻訳し、その意味論を言語の処理系と突き合わせ、関数と Lean モデルの一致を証明し、その上で性質を証明するか反駁する。論理の名前は Leanified Hoare Logic（LHL） | 任意。同梱は 15 言語の出発点で、必要に応じて拡張する | 数日から数週間 | 性質の承認と、意味論の拡張の判断で止まる |
| cert | 欠陥の不在を証明する | C を CompCert の `Csem` に取り出し、未定義動作の不在、事後条件、任意の呼び出し側に対するライブラリ契約を Lean で証明する | C のみ。Linux x86_64 | 数日から数週間 | 仮定と、証明の穴で止まる |

### 定理が保証する範囲と対象外

breeze と flight の主目的は欠陥の発見である。元のコードで再現できた反例は実在の欠陥を示す。証明が届く範囲は、符号化が実コードと一致する範囲（breeze）、または検査した意味論が実コードと一致する範囲（flight）までである。符号化や翻訳と実コードの対応は、台帳、差分比較、処理系との突き合わせで支える。

cert の定理は、取り出した C ファイルについて、`Csem` 上の未定義動作の不在と、書いた仕様を示す。信頼する部分は、`Csem` の Lean 移植、libc の仕様、C のフロントエンド、定理の文、および SafeC の書き換えである。対象外は、符号付き整数の溢れ（`Csem` では巻き戻る）、停止性、スタック溢れ、モデル化していない並行、gcc や clang が作るバイナリの正しさである。

`SKILL.md` は、元の欠陥の確定には、元のコードでの再現が要る、と書く。

## breeze

breeze は、エージェントが書いた符号化に対して仕様を確かめる。符号化とソースの対応は、台帳と元の実行との比較で支える。

### 近似の記録（LEDGER）

符号化の途中で、自明でない構成ごとに行を足す。分類は `exact`、`over`、`under`、`divergent` である。幅、変換、溢れが関係する算術も行にする。戻り値を不定値として扱う場合は、触る状態の範囲の根拠が要る。根拠が無ければ、非決定の効果をモデル化するか、欠けを書く。

凍結のあと、符号化と仕様の領域は、根拠のある誤りを直すとき以外は変えない。証明を通すために主張を弱めない。

### 元コードでの差分比較と反例の再現

仕様を書いたあと、凍結の前に、隔離した手元の実行環境で元のコードと符号化を比べる。境界値と、事前条件の内側の乱択入力を使う。比較の結果は、一致、不一致、実行できなかった、を分けて数える。実行できなかった回は、失敗として残す。

反例は、合法な入力で、改変していないソース上に、観測できる形で出たときに欠陥の確認になる。逐次の再現は `replay.py`、`replay.c`、`replay.rs` を使う。並行は `replay_sc` を使う。再現用の補助スクリプト自体は、ネットワークやファイルの隔離をしない。

無人の探索では、コピー上の再現だけでは「欠陥の疑い」に留まる。元のプロジェクトのビルドと入口で再現できたときに「欠陥を確認」とする。対象ごとの時間制限はおよそ 10 分、偵察は 5 分である。制限に達したら、調べたこと、結果、残りを返して止める。利用者が頼んだときだけ延ばす。

Lean のコンパイル回数にも上限がある。1 つの意味論あたり 25 回で、判定が出なければ打ち切る。時間切れやメモリ不足で止まった検査は、証明の証拠にしない。

### 逐次の `wp` と並行の `sc`

| キー | 対象 | 反駁 | 証明 |
| --- | --- | --- | --- |
| `wp` | 逐次のコード。ライブラリは `LHL` | 参照インタプリタで実行し、`decide` や `rfl` で閉じる | 最弱事前条件 |
| `sc` | スレッドが状態を共有するコード。ライブラリは `LHLConc`。メモリモデルは逐次一貫性 | 1 つの実行順を明示の到達導出として書く | rely-guarantee、または不変条件 |

`wp` と `sc` は歴史的な識別子である。`wp` は証明手法の最弱事前条件から取った名前で、反駁は参照インタプリタの実行で行う。`sc` はメモリモデルの逐次一貫性から取った名前である。

並行の反例は、書いた 1 つの実行順の到達導出で示す。自動の探索は無い。予算内に反駁も証明も閉じなければ、「反例は見つからなかった（探索はしていない）」と報告する。この結果は、調べた範囲で反例を書いていない、という記録である。

弱いメモリは扱わない。緩和順序や acquire/release の原子操作は、逐次一貫性の実行だけを残して符号化し、台帳では `under` とし、弱いメモリの結果は見ていないと報告する。

`LHL.Holds` が示すのは、許した入口状態から始まり、停止した符号化上の実行について、欠陥が無く事後条件が成り立つことである。`LHL.Conc.CHolds` は、全スレッドが終わった逐次一貫性の実行順まで広げる。どちらも停止性は示さない。欠陥の無いデッドロックは、並行の事後条件の義務を破らない。

## flight

flight は、ソースを機械的に翻訳し、共有の意味論で解釈し、関数ごとの証明向けモデルを書き、翻訳がそのモデルを計算することを証明し、人が承認した性質をモデル上で証明して積み上げる。翻訳の道具は、理想的にはコンパイラ自身の構文木を使い、言語モデルに推測させない。規則の無い構成は拒否する。

人が持つものは、性質とその読み、固定した文、抽象モデル、方針の判断、コードの所有者への連絡である。エージェントは下書きを出す。

翻訳が必要な関数を拒否し、意味論の拡張が承認されていないときは、そこで止まる。選択肢は、必要な部分集合の意味論を作る（日単位）、今すぐ breeze を走らせる、保留する、の 3 つである。

### 15 言語の意味論は出発点である

同梱の言語は、C、C++、C#、Erlang、Go、Hack、Java、JavaScript、Kotlin、OCaml、PTX、Python、Rust、Swift、TypeScript である。`semantics/README.md` は、これらを起動用の例として置き、エージェントが対象コードに合わせて拡張する前提だと書く。各規則は、固定した参照実装と、適合用および生成したプログラムで一致しなければならない。足りない構成や言語は、エージェントが `semantics/` を拡張し、固定した処理系と突き合わせる。プロジェクト固有の API は `.code-proof/flight/Overlay/` に置く。

C は C17 のスライスで、比較的厚い。C++ は C++20 のスライスで、C と同程度に関数テンプレートを足した、と `FLIGHT.md` は書く。Hack の固定ビルドは、手元で持つ HHVM に固定し直す必要がある。PTX の CI は GPU 無しの門だけである。

flight の定理が言うのは、固定した commit の意味論が実行する翻訳についてである。対象外として `FLIGHT.md` が挙げるのは、活性、翻訳が忠実であることの証明（テストで支える）、意味論の commit が変わったあとの結論、環境モデルの正しさ、意味論が無い境界で仮定した並行の保証、安全性の同伴定理が無いときの安全性、性質そのものが正しいかどうか、である。

### TypeScript

リポジトリ内の記述で分かる範囲は次のとおりである。

- 位置づけは最初のスライスである。固定した tsc 7.0.2 が `--strict` で受理し、出力した JavaScript が JavaScript スライスに入り、引数の型が `number`、`boolean`、`null`、`undefined`、配列、タプルでできたプログラムを対象にする。それ以外はフロントエンドが理由付きで拒否する。
- 実行時の意味論は JavaScript 側にある。tsc が型を消し、出力した JavaScript を JavaScript のフロントエンドが翻訳する。参照実装は tsc 7.0.2 と Node 24.21.0 である。CI の表では TypeScript は「yes」である。
- 数値は安全な整数に限る。16 進、区切り、指数、小数のリテラルは拒否する。乗算、除算、剰余、べき乗、ビット演算は拒否する。再帰は拒否する。
- 最初のスライスに無いものとして README が挙げるのは、文字列、オブジェクトとインターフェース、クラス、enum、namespace、モジュール、ジェネリクス、関数型、クロージャとアロー関数、`try`/`catch`、`for-of`、`switch`、`??` と `?.`、省略可能または rest のタプル要素、`readonly`、`unknown`、空のタプル型、既定引数、真偽値や `typeof` による絞り込み、要素の算術、および JavaScript スライスが欠くものである。生成器、変異、信頼するテスト一式もまだ無い。
- 型は引数の種類の判定にだけ使う。要素の型や絞り込みは JavaScript 側の種類検査がやり直す。

このスライスで手元の TypeScript が翻訳まで届くかは、実行していないので未検証である。

### Rust

リポジトリ内の記述で分かる範囲は次のとおりである。

- `semantics/README.md` の言語表は、Rust を最も未完成とする。整数演算、README、`FEATURES.md`、差分テストの道具がまだ無い。CI は単体テストだけである。
- `ci/check.sh` の Rust の段は、単体テストをビルドしたあと、rustc のコーパスも差分のドライバもまだ無く、翻訳結果は使う側だけが試す、と書く。
- `Languages/Rust/` に README と `FEATURES.md` は無い。`DIVERGENCES.md` は見出しだけで、記録されたずれは無い。`Frontend/rs2lhl.py` はある。`Semantics.lean` は根のモジュールで、下位モジュールは足され次第 import する、と書く。
- 参照の固定は rustc 1.98.1、edition 2024、最適化あり、debug assertion なしである。注記は、release では整数溢れが巻き戻る、と書く。
- 翻訳器の説明では、入力は Charon の構造化 LLBC である。標準ライブラリ呼び出しはライブラリ呼び出しにし、それ以外は位置付きで拒否する。参照は値として扱う。整数の `as` は巻き戻す。整数演算は当面拒否する。

Rust の関数が翻訳や証明まで進むかは、実行していないので未検証である。記述上は、整数演算を含むコードは翻訳の時点で止まる見込みである。

## cert

cert は Linux x86_64 の C だけを対象にする。macOS や C 以外では、flight か breeze を勧め、支えられない cert の門は試さない。

元の C は書き換えない。`Csem` が求める書き換えは `<project>/safec/` のコピーに入れ、理由を `C_MODIFICATIONS.md` に書く。コピー上の修正は、元のコードについての発見として扱い、黙って当てた修正にはしない。

見出しになる主張には、同じ事前条件の安全性、呼び出しに到達して戻る証人、信頼する定義域を覆う証人の 3 つが要る。並行については、共有オブジェクトと API の境界で最も弱い保証を仮定し、その仮定は証明しない。仮定した境界の外側の競合は、候補の発見として扱う。

## 共通の決まり

- **証明を通すために主張を変えない。** breeze は非形式な仕様の読みを記録する。flight と cert は人の承認と固定が要る。仕様の変更は停止点である。
- **対象のコードを変えない。** 検査したコードは、利用者が修正を頼むまでそのままにする。修正案は作業用のコピーで試し、未適用で証明の範囲外と明記する。連絡、レビュー依頼、Issue、マージは、その行為への明示の許可が要る。
- **範囲を限って報告する。** モジュールや証明対象、ビルドの割合は、調べた関数と性質の範囲として書く。通った性質と、条件付きまたは未着手のものを分けて書く。

## 導入、道具、出力、ライセンス、実行環境

導入の経路は、Claude Code のプラグイン、`npx skills add facebookresearch/code-proof`、`gh skill install facebookresearch/code-proof code-proof`、clone または展開した木での `bash install.sh` である。`install.sh` は `skills/code-proof` を `~/.agents/skills/code-proof` と `~/.claude/skills/code-proof` にコピーする。どの経路でも同じフォルダが入る、と README は書く。導入後の動作は試していない。

必要な道具は `prerequisites.json` と README にある。

| 範囲 | 道具 |
| --- | --- |
| 全 lane | bash、python3 3.11 以上、git、jq、elan 経由の Lean。toolchain は `skills/code-proof/semantics/lean-toolchain` の v4.35.0 |
| breeze と、lane 未指定の preflight | python3 3.11 以上。標準ライブラリだけで、オフラインで検査と再現を走らせる |
| flight | 初回の Lake が取る Mathlib と FloatLib のためのネットワーク。言語ごとの固定した参照実装。文を固定する道具のための Go |
| cert | Linux x86_64、gcc（前処理）、rustc（C の取り出し器のビルド） |

`prerequisites.json` では clang、gcc、go、rustc は任意と書いてある。README は cert に gcc と rustc が要ると書く。cert を使うときは README の条件を見る。

出力先は、対象の checkout の中である。元のソースは触らない。

| lane | 出力 |
| --- | --- |
| breeze | `.code-proof/breeze/<name>/`。`REPORT.md`、`LEDGER.md`、`Verify.lean`、差分比較と再現のスクリプト |
| flight | `.code-proof/flight/`。翻訳、モデル、証明、`STATUS.md`、`TRUST.md` |
| cert | `.code-proof/cert/`。取り出した Lean、信頼する仕様、証明、証人、`C_MODIFICATIONS.md`、`./check.sh` |

Lean のビルドキャッシュは、入れたスキルのディレクトリと `~/.cache/` に置かれる。

ライセンスは、リポジトリ本体が Apache License 2.0 である。`skills/code-proof/proofcert/` は別の `LICENSE` と `NOTICE` を持つ。CompCert 3.17 の LGPL との二重ライセンスファイルから移した部分（`compcert-port/` と C の取り出し器を含む）は、GNU Lesser General Public License 2.1 以降である。残りは Apache-2.0 である。CompCert の非商用ライセンスだけが覆うファイルは含めていない、と README は書く。`NOTICE` は、検証器側でも LGPL の文と証明を移した 6 モジュールを名指しし、それらも LGPL-2.1 以降だけ、と書く。`LICENSE` の冒頭には、このコードベースを機械学習モデルの学習、微調整、蒸留、評価、その他の開発に使わない、という一文がある。

スキル自身のサンドボックスは無い。Lean はコンパイル中にコードを走らせうる。breeze の再現と flight の突き合わせは、小さな手元のドライバで対象コードをコンパイルして走らせる。README は、エージェントのハーネスの Bash 許可に頼り、信頼できないコードは使い捨ての worktree かコンテナで扱うよう書く。`SKILL.md` は、ネイティブ実行の前に隔離を確かめるよう書く。flight の再現は、外向きの接続が無いネットワーク名前空間を求める。macOS 向けの隔離の実装は同梱されていない。そのため、flight に付く breeze の偵察の再現は、人が隔離を用意しない限り「再現していない」のままになる。

メモリについて、`memguard.sh` の枠は入場の制限である。硬い上限は、動く systemd の scope があるときに掛かる。macOS や systemd が無いホストでは、重い作業に、試したプロセス木のメモリ監視が別に要る。`SKILL.md`、`references/gate.md`、`references/new-language.md` が同じ注意を書く。preflight が上限付きの systemd を確かめられないと、重い作業は止まる。時間切れやメモリで止まった検査は、未完了の検査として記録する。

## 証明例の種類

`docs/proof-examples/README.md` が挙げる実例は次のとおりである。中の証明ファイルは読んでいない。例が今の skill で再検査できるかは未検証である。

| 種類 | 例 |
| --- | --- |
| ライブラリ全体の C 証明 | FastLZ 圧縮ライブラリについて、取り出した C の意味論上の安全性と機能の証明 |
| 修正版の証明と、脆弱な版での反駁 | Apache httpd の URI 正規化、ワイルドカード照合、HTTP/2 の出力フィルタ、サブリクエストの扱い。修正版では安全性と事後条件を示し、同じ仕様を脆弱な版で反駁する |
| 並行の欠陥と、修正後の安全性 | Linux の L2TP bind の競合、dedupe ioctl の二重読み、端末のロック競合。欠陥のある実行順と、修正後の安全性の証明 |
| 意味論とフロントエンドの欠陥 | 修正済みの 5 件。それぞれ最小のプログラムと回帰テストがある |
| breeze のモデルの限界 | IEEE 浮動小数の溢れを、標準の breeze 符号化では表せない例。ソフトウェアの浮動小数演算を持つ第 2 のモデルでは、その溢れを具体的に示す。もう 1 つは、3 版を持つ永続配列の利用側で、凍結した 2 版の breeze モデルの外にある振る舞い |
| アルゴリズムの C 証明 | ヒープソート、ダイクストラ法、Karatsuba 乗算。修正したプログラムと、任意の呼び出し側について、安全性と機能の事後条件 |

breeze の限界を示す 2 例は、符号化が表せない現象と、凍結したモデルの外にある振る舞いを、別々に置いている。標準の符号化で証明が通っても、その符号化が対象の現象を持たないことがある、という読みになる。例の中身は README の一文以外は見ていない。

## 既存ページとの関係

このページは資料の照合である。main にある関連ページは次のとおりである。

- 証明の対象と保証の範囲を分けて書く考察：[declare-proof-target-and-scope.md](../notes/declare-proof-target-and-scope.md)
- 製品の関数を Lean で証明した手元の記録：[lean-proofs-in-products.md](../knowledge/lean-proofs-in-products.md)
- 同じ通知モデルを Lean の Veil で証明した記録：[state-machine-proof-in-lean-veil.md](../knowledge/state-machine-proof-in-lean-veil.md)
- Rust の実装と仕様の照合、検証記録に残る仮定：[google-anneal.md](google-anneal.md)
- モデル検査の範囲と、モデルを疑って実コードで再現する考え方：[pstack-formal-verification.md](pstack-formal-verification.md)
- 意図の形式化と自動推論で並発の欠陥を探す、という発表の照合：[aws-project-c2-lean-verification.md](aws-project-c2-lean-verification.md)
- 独立モデルと実装を同じ履歴で比べる TypeScript の検証：[tanstack-oracles.md](tanstack-oracles.md)
- 壊れ方ごとに検証の道具を選ぶ考察：[choosing-verifiers-by-failure-mode.md](../notes/choosing-verifiers-by-failure-mode.md)
- 形式検証は意図への一致を示し、意図の正しさは示さない、という発言：[formal-verification-intent-poteto.md](formal-verification-intent-poteto.md)
- TypeScript から Lean の CLI を呼ぶ手元の記録：[lean-function-from-typescript.md](../knowledge/lean-function-from-typescript.md)

Anneal は Lean で Rust の中間表現を扱う。code-proof の flight は、言語ごとの意味論へソースを翻訳する。cert の対象は C である。3 つは、何に対する定理かを分けて読む。

## 手元向けの当てはめ（未採用・未検証）

利用者は TypeScript と Rust を使い、Mac で開発している。以下は照合者が資料から組み立てた案であり、どの設定にも入れていない。効果は未検証である。

- 最初に試すなら breeze が近い。任意の言語で、分単位、元のコードは触らない。TypeScript と Rust の小さな関数について、コメントやテストにある約束を符号化し、台帳と差分比較を残す、という使い方になる。
- flight の TypeScript は、数値、真偽、null、配列、タプルの最初のスライスである。文字列やオブジェクトを使う手元のコードは、翻訳の前に拒否される見込みである。拒否されたら、意味論を足すか、breeze に留めるかを人が選ぶ。
- flight の Rust は、記述上いちばん薄い。整数演算が拒否される、と翻訳器の説明にある。手元の Rust を flight に載せる前に、翻訳がどこで止まるかを見る必要がある。その確認はまだしていない。
- cert の対象は C かつ Linux x86_64 である。Mac 上の TypeScript と Rust では、breeze か flight を見る。
- Mac では、メモリの硬い上限に systemd の scope が無い。重い Lean のビルドを走らせるなら、プロセス木の監視を別に用意する、と資料は求める。flight の再現用の隔離も、macOS 向けは同梱されていない。
- サンドボックスが無いので、信頼できないコードを breeze の再現に渡すなら、使い捨ての worktree かコンテナが要る。手元の [apple/container の実験](../knowledge/agent-in-apple-container.md) は、その隔離の候補になる。code-proof と組み合わせた動作は未検証である。

## 限界

- **スキルも Lean も実行していない。** 導入、preflight、3 つの lane、証明例の再検査、所要時間の目安は、文書の記述である。
- **TypeScript と Rust の対応は、リポジトリ内の説明の範囲である。** 手元の関数が翻訳を通るかは見ていない。
- **証明例のディレクトリの中身は読んでいない。** 種類の分類は目録の README による。
- **`proofcert` の証明手順書と、flight の参照文書の全文は読んでいない。** cert の抽出と証明の細部、並行の分類器の実装は未照合である。
- **所要時間と、見つかる欠陥の件数の測定は、読んだ文書には無い。**
- **GitHub の説明文は、実コードの欠陥探しと、C での不在の証明を並べて書く。** README の表は cert を C に限る。lane ごとの対象言語は README の表で確かめる。

## 照合の手順

1. 版を固定する：`git clone https://github.com/facebookresearch/code-proof.git` のあと、`git rev-parse HEAD` が `a9855841611852b50c570ee90a2f27e60556946c` であることを確かめる。
2. 作成日時と最終 push を確かめる：GitHub API の `created_at` と `pushed_at` を JST に直す。
3. 指定の 8 ファイルを読む。lane の表、定理の範囲、LEDGER、`wp` と `sc`、時間制限、15 言語が出発点であること、共通の決まり、導入、道具、出力先、ライセンス、サンドボックス、macOS のメモリ監視を拾う。
4. TypeScript と Rust は、`semantics/README.md` の表に加え、各言語の README、`FEATURES.md`、`DIVERGENCES.md`、`oracle.toml`、`ci/check.sh` の該当段を読む。無いファイルは、無いこと自体を記録する。
5. 証明例は `docs/proof-examples/README.md` の目録で種類を分ける。breeze の限界を示す 2 例の README を読む。
6. ライセンスは、ルートの `LICENSE` と `skills/code-proof/proofcert/NOTICE` を読む。

## 見直す条件

- `main` が `a9855841611852b50c570ee90a2f27e60556946c` から進み、lane の範囲、TypeScript のスライス、Rust の意味論が変わったとき。
- Rust に README、`FEATURES.md`、整数演算、差分テストが足されたとき。
- TypeScript のスライスに文字列やモジュールが入ったとき。
- 手元で breeze を TypeScript か Rust の関数に試し、翻訳や再現が資料どおりかを見たとき。
- macOS 向けの隔離か、メモリ監視の手順がリポジトリに足されたとき。
