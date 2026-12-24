# arbitre：GitHub Actions を検査・修正・ローカル実行・更新する道具（2026-12）

[jdx/arbitre](https://github.com/jdx/arbitre) は、GitHub Actions のワークフロー、composite actions、`dependabot.yml`、Actions lock file を対象に、静的検査、自動修正、コンテナ不要のローカル実行、Action の更新を 1 つのバイナリで行う Rust 製の道具である。`README.md` の全文と、GitHub API のリポジトリ情報・最新リリースを照合した。手元では未実行・未検証である。自分たちが採用した判断ではない。

## TL;DR

- 1 つのバイナリが、検査（`arbitre`）、自動修正（`arbitre --fix`）、ローカル実行（`arbitre run`）、Action の更新（`arbitre update`）を担う。`actionlint` のフォークから始まり、セキュリティの規則は `zizmor` 1.33.1 相当の監査に追従する。
- 検査は Correctness、Security、Policy の 3 系統である。既定はオフラインで、`--online` のときだけ GitHub に問い合わせる。
- `arbitre run` は各ステップを OS のサンドボックスで隔離し、チェックアウトのコピーと使い捨てホームの上で動かす。確かめる対象は、手元でどう動くかである。
- 手元ではインストールも、`arbitre` / `--fix` / `run` / `update` の実行もしていない（手元では未実行・未検証）。確認日は 2026-12-24。

| 項目 | 内容 |
| --- | --- |
| 出典 | [jdx/arbitre](https://github.com/jdx/arbitre)（公式ドキュメント: [arbitre.jdx.dev](https://arbitre.jdx.dev)） |
| 著者・発行元 | `jdx`（ライセンス: MIT、実装言語: Rust、v3 で Rust へ全面書き換え・旧名 `jactionlint`） |
| 確認時点の版 | `v3.1.0`（2026-12-18 UTC / 2026-12-19 JST リリース、リポジトリ最終更新 2026-12-24 UTC） |
| 確認日 | 2026-12-24 |
| 照合した範囲 | `jdx/arbitre` の `README.md` 全文と GitHub API のリポジトリ・最新リリース情報。 |
| 未照合の範囲 | 実機でのインストール・`arbitre` / `arbitre --fix` / `arbitre run` / `arbitre update` の実行結果、および [arbitre.jdx.dev](https://arbitre.jdx.dev) の個別ルール詳細・GitHub 本番との差分一覧。 |
| この資料を根拠にした Issue | なし |

## 概要

**GitHub Actions の定義を、検査し、直せるところは直し、手元で動かし、参照している Action を更新する。** README は、push する前にワークフローを lint し、直し、走らせる道具だと書く。対象はワークフローに加え、composite actions、`dependabot.yml`、Actions lock file である。引数なしではリポジトリ全体を検査し、ファイル名を渡せばそのファイルだけ、`-` なら標準入力を読む。`error` の指摘が残ると終了コード 1 になる。

由来は [rhysd](https://github.com/rhysd) の [actionlint](https://github.com/rhysd/actionlint) のフォークで、actionlint の検査を覆う。セキュリティの規則は [zizmor](https://github.com/zizmorcore/zizmor) の監査に追従する。v3 より前の名前は `jactionlint` で、v3 は Rust への全面書き換えである。公式サイトは `main` の文書を載せており、手元の版が何を受け付けるかは `arbitre --help` で見る、と README は書く。

## 4 つの主要コマンド

| コマンド | 役割 |
| --- | --- |
| `arbitre` | 検査。実行を失敗させる誤り、外部の人がコードを走らせたりトークンを盗んだりできる書き方、守りたい慣習を報告する |
| `arbitre --fix` / `--diff` | 機械的に直せる指摘を直す。`--diff` は先に差分を見せる |
| `arbitre run` | ワークフローのジョブを、ステップが使う Action ごと手元で走らせる。各ステップは OS が隔離する |
| `arbitre update` | クールダウンとタグのフィルタが許す範囲で、各 Action を新しいリリースへ進める。必要ならコミット SHA に固定する |

### `arbitre`（検査）

規則は 3 系統である。

| 系統 | README が挙げる対象 |
| --- | --- |
| Correctness | 未知のキーとイベント、`${{ }}` 式の型の誤り、Action と reusable workflow の入力の誤り、壊れた `needs:`、cron、glob。`run:` ステップのスクリプトは shellcheck と pyflakes が見る |
| Security | スクリプトインジェクション、過剰なトークン権限、`pull_request_target` のような危険なトリガー、キャッシュ汚染、チェックアウトに残る認証情報（`artipacked`）、外部から誘導され得る AI エージェント系の Action |
| Policy | コミットではなくタグで使う Action、`permissions:`、ジョブの時間切れ、concurrency グループが無いワークフロー |

検査は、頼まない限りネットワークを使わない。アーカイブ済みのリポジトリ、偽装されたコミット、公開されたアドバイザリを GitHub に尋ねるオンライン検査は、`--online` のときだけ走る。規則の ID を渡すと、何を見て、なぜ問題で、どう直すかを出す。

README の例では、トリガーの綴り誤り、スクリプトへの信頼できない入力、未定義の matrix の属性に加え、タグ指定の Action と、`permissions:`、時間切れ、concurrency の欠落が並ぶ。`--profile correctness` では、そのうち構文、テンプレート注入、未定義の属性だけが残る。残りの指摘は、何も設定しないときに効く default プロファイルの Security と Policy から来る。

### `arbitre --fix` / `--diff`（自動修正）

機械的に直せる指摘を直す。README の例では、`actions/checkout` がトークンを残さないように `persist-credentials: false` を足し、トークンを読み取り専用にし、信頼できない入力を環境変数経由にする。バージョンを進める仕事は `update` に分けてあり、検査の実行が参照を書き換えることはない。安全な修正とそうでない修正の区別、修正が無い理由は、公式サイトの修正の頁にあり、今回は読んでいない。

### `arbitre run`（ローカル実行）

push せずに、スクリプト、式、matrix、`needs:` のつなぎを手元で確かめるための実行である。README が書く動きは次のとおり。

- **コンテナエンジンは、ワークフローが container を求めるか、`--container` を付けたときだけ動く。** runner のイメージは取りに行かない。ホストの runner が持つ道具は、手元の機械にあるか、ステップが入れるときにだけ使える。
- **各ステップは OS が強制するサンドボックスで動く。** Linux は Landlock と seccomp、macOS は Seatbelt である。ステップはチェックアウトのコピーと使い捨てホームの上で働き、本物のホームは読めず、トークンなどの環境変数も届かない。`arbitre run --check-sandbox` で、その機械が何を強制できるかを試せる。
- **Action は実物を走らせる。** JavaScript、composite、Docker の Action と reusable workflow を、そのまま実行する。走らせることは他人のコードを走らせることなので、既定ではコミット SHA への固定が要る。`--trust-actions` でこの決まりを外せる。
- **`actions/cache` と `setup-*` 向けのローカルキャッシュを持つ。** 2 回目の実行は、1 回目が保存したものを戻す。
- **秘密は渡したときだけ入る。** `secrets.*` と `github.token` は、`--secret` で渡すまで空で、出力では伏せられる。
- **先に計画を見られる。** `--list` は走るジョブと matrix の組を出し、`--dry-run` は式を埋めたコマンドを出す。

README の実行例では、Linux 上で `ubuntu-latest` のジョブは走り、`macos-latest` のジョブは、この機械が Linux である理由とともに飛ばされる。飛ばした対象とその理由は実行が列挙する。残りの差は公式サイトの「Differences from GitHub」にあり、今回は読んでいない。

### `arbitre update`（Action 更新）

ワークフローが使う Action と reusable workflow を読み、方針が許す最新のリリースを GitHub に尋ねる。一覧を出し、`--diff` で下見し、`--apply` で書く。

- クールダウン（`--min-age`、または設定の `update.cooldown-days`）は、指定の日数が経つまでリリースを保留する。タグのフィルタは対象から外す。
- `--freeze` は、各参照をそのリリースのコミット SHA に固定し、版をコメントに残す。すでに SHA の参照は SHA のまま残る。
- `--check` は、更新がある参照が 1 つでもあれば終了コード 1 を返す。hook や CI 向けである。
- 方針が何であれ、参照が古い版へ戻ることはない。

## 段階導入と既存ツールからの移行

プロファイルは 3 段である。`--profile`、または `.github/arbitre.yaml` の `profile:` で選ぶ。

| プロファイル | 検査する範囲 |
| --- | --- |
| `correctness` | actionlint の検査と、arbitre の不具合検出 |
| `default` | `correctness` に、ビルドを落としてよい Security と Policy を足す。何も設定しないときに効く |
| `pedantic` | `default` に、より騒がしく、好みの入った規則を足す |

既存のリポジトリでは、default が初回から失敗しうる。README は、先に `correctness` が出す指摘を直すよう勧める。`correctness` の指摘は、実行を誤らせる誤りだからである。そのあと default が残す指摘を `--baseline-write` で記録し、`--baseline` で新しい指摘だけを落とす。受け入れる指摘は、その行の上に ignore のコメントを置いて黙らせる。設定の出発点は `--init-config` が書く。

- **actionlint から移る場合。** actionlint の設定ファイルを読む。`--profile correctness` で今ある検査を保ち、準備ができたら default で Security と Policy を足す。
- **zizmor から移る場合。** zizmor 1.33.1 の各監査に対応する規則があり、ID は 2 つを除いて同じである。`# zizmor: ignore[...]` のコメントはそのまま効く。
- **導入経路。** mise、Homebrew、PyPI（`uvx` と `pipx`）、Docker（`ghcr.io/jdx/arbitre`。shellcheck と pyflakes も入る）、Cargo、リリースアーカイブ。CI 用の Action は `jdx/arbitre` で、検査して PR に指摘を注釈する。Homebrew core など、`actionlint` という名前のパッケージは、元の actionlint を入れる。

## 限界

- **`arbitre run` は、手元でどう動くかを確かめる実行である。** GitHub 本番で必ず通るかは、この実行だけでは分からない。ホストの OS の上で動く。Linux では `macos-latest` のジョブが飛ばされ、ホストに無い道具は自動では入らない。対応は Linux と macOS で、Windows では WSL2 が要る。
- **手元では未実行・未検証である。** インストールも、検査、修正、ローカル実行、更新のどれも、実機では試していない。サンドボックスが実際に何を止めるか、指摘の取りこぼしと誤検知は、README の記述だけである。
- **`--online` と `update` は GitHub API に問い合わせる。** 既定の検査はオフラインだが、オンライン検査と Action の更新は外へ出る。
- **個別の規則と、GitHub 本番との差分一覧は読んでいない。** 公式サイトの規則の頁、修正の頁、ローカル実行と GitHub の差の一覧は、未照合である。サイトは `main` を文書化しており、確認したリリース `v3.1.0` との差もあり得る。

## 手元の資料との関係（未採用）

この節は、照合者が手元の資料と突き合わせた結果である。どの設定にも入れていない。リンク先のファイルは、`main` にあることを確かめた。

| arbitre の側 | 手元の資料 |
| --- | --- |
| CI の検査を、速くするために弱めない | [CI を1分以内にするプロンプトの実測](ci-under-one-minute-prompt.md) は、検査を減らさず、失敗を隠さない、という決まりを先に置く。arbitre のプロファイルと baseline は、既存の指摘を残したまま新しい違反だけを落とす導入の候補になる。手元では試していない |
| CI の時間を測ってから直す | [Ramp が CI の時間を測り改善した手順](ramp-ci-3x-faster.md) は、待ち、準備、実行に分けて測る。`arbitre run` は、そのうち手元でジョブの動きを見る手段の候補になる。CI の所要時間は、別の計測で見る |
| 信頼できない入力で動く agent の権限を絞る | [意図しない事故を防ぐ環境点検](ai-codebase-safety-audit-prompt.md) は、agent に広い権限を渡す前の点検を書く。arbitre の Security 規則は、ワークフロー側で同じ種類の穴（信頼できない入力、過剰なトークン、危険なトリガー）を静的に探す |
| 守りは、注意書きではなく権限と隔離で作る | [Anthropic の Zero Trust 手引き](zero-trust-for-ai-agents-anthropic.md) は、禁止を指示ではなく権限で行う、と書く。arbitre は `permissions:` の欠落を Policy で指摘し、ローカル実行ではトークンを既定で渡さない |
| 実行環境で、触れる範囲を縛る | [apple/container で agent を動かした検証](../knowledge/agent-in-apple-container.md) は、ホストで触れられる範囲をマウントした worktree に限った。arbitre のサンドボックスは、ワークフローのステップ向けに、コピーしたチェックアウトと使い捨てホームを使う、という README の設計である。手元では確かめていない |
| 通信とトークンを、実行環境の外に置く | [Docker Sandboxes で agent を動かした検証](../knowledge/agent-in-docker-sandboxes.md) は、通信先の制限と、ログインのトークンが VM に入らないことを測った。arbitre は、ローカル実行で本物のホームとトークン環境変数を渡さない、と README が書く。通信先をどこまで許すかは、今回読んでいない頁に残っている |

## 照合の結果

- **照合した記述：** 4 つのコマンドの役割、3 系統の規則、既定のオフライン動作と `--online`、`--fix` が直す種類の例、ローカル実行のサンドボックス・SHA 固定・コンテナ・キャッシュ・秘密の扱い、`update` のクールダウンと `--freeze` と `--check`、3 つのプロファイル、baseline、actionlint と zizmor からの移行、導入経路は、2026-12-24 に読んだ README の本文にある。
- **GitHub API で確かめたこと：** リポジトリは公開で、実装言語は Rust、ライセンスは MIT、homepage は `https://arbitre.jdx.dev`、最終更新は 2026-12-24 UTC。最新の正式リリースは `v3.1.0` で、公開は 2026-12-18 UTC（2026-12-19 JST）である。
- **未照合：** 実機でのインストールと、4 つのコマンドの実行結果。公式サイトの個別ルール、修正の安全・非安全の区別、GitHub 本番との差分一覧。ソースコード、CHANGELOG、playground。
- **動かしていないもの：** `arbitre`、`arbitre --fix`、`arbitre run`、`arbitre update`、CI 用の Action。

## 照合の手順

1. リポジトリ情報を取る：`gh api repos/jdx/arbitre`。`language`、`license.spdx_id`、`homepage`、`updated_at` を読む。
2. 最新リリースを取る：`gh api repos/jdx/arbitre/releases/latest`。`tag_name` と `published_at` を読む。
3. README を取る：`gh api repos/jdx/arbitre/contents/README.md` の本文、または `https://raw.githubusercontent.com/jdx/arbitre/main/README.md`。4 つのコマンド、3 系統の規則、ローカル実行、更新、プロファイル、移行の節を読む。原文のコード例と差分は、この頁には転載しない。
4. 手元の資料の有無を確かめる：`main` で、関係の節に挙げた 6 ファイルがあることを見る。

## 見直す条件

- 手元でインストールし、`arbitre`、`--fix`、`run`、`update` のいずれかを実行したとき。
- `v3.1.0` より後のリリースで、コマンドの役割、既定のプロファイル、サンドボックスの前提が変わったとき。
- 公式サイトの規則一覧か、ローカル実行と GitHub 本番との差分一覧を読んだとき。
- 自分たちのリポジトリのワークフローに、検査か CI 用の Action を入れるかを決めるとき。
