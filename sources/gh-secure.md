# gh-secure：リポジトリのセキュリティ設定を gh から有効にするコマンド（2026-12）

[GitHubSecurityLab/gh-secure](https://github.com/GitHubSecurityLab/gh-secure) は、GitHub CLI の拡張である。対象リポジトリのセキュリティ設定を、対話かフラグでまとめて有効にする。手元ではコマンドを記録するために README とリリースを照合した。設定の書き換えはしていない。自分たちが採用した判断ではない。

## TL;DR

- 導入は `gh extension install GitHubSecurityLab/gh-secure`。`gh` が認証済みで、対象リポジトリに admin または maintain が要る。
- 状態確認は `gh secure status`。適用前の確認は `gh secure --yes --dry-run`。機能を絞るときは `branch-protection` / `bp` などの名前を渡す。
- 照合日の最新リリースはプレリリース `v2.0.0-rc.2`（2026-12-22）。`/releases/latest` は 404 で、安定版の latest は無い。同じ API で見えるもう一つのタグは `v0.1.0`（2026-09-16、こちらもプレリリース）。
- README の Development は、`1.x.x` の配布物をルートの Bash スクリプト、`2.0.0` 以降を Go 実装と書く。ルートの Bash は `VERSION="1.0.0"` で、`immutable-releases`（`ir`）と `provenance` は持たない。
- `provenance` は README では Go の開発ビルド `./bin/gh-secure` で示されている。照合日に `gh extension install` した拡張は Bash で、`gh secure provenance` は未知の引数になった。
- 関連ブログは [6 security settings every GitHub maintainer should enable this week](https://github.blog/security/6-security-settings-every-github-maintainer-should-enable-this-week/)（Joseph Katsioloudes、2026-07-01、更新 2026-07-28）。ブログ側の 6 項目は `SECURITY.md`、private vulnerability reporting、secret scanning と push protection、Dependabot と dependency review、code scanning、default branch の branch protection である。

| 項目 | 内容 |
| --- | --- |
| 出典 | [GitHubSecurityLab/gh-secure](https://github.com/GitHubSecurityLab/gh-secure)。関連ブログは [6 security settings every GitHub maintainer should enable this week](https://github.blog/security/6-security-settings-every-github-maintainer-should-enable-this-week/) |
| 著者・発行元 | GitHub Security Lab。LICENSE は MIT（Copyright GitHub, Inc.） |
| 公開日 | 最新リリースはプレリリース `v2.0.0-rc.2`（2026-12-22 01:42 UTC）。その前は `v0.1.0`（2026-09-16 21:02 UTC）。安定版 `v2.0.0` は未公開。リポジトリ作成は 2026-06-30 |
| 照合した版 | README は `main` の `56c5224`（2026-12-25）とタグ `v2.0.0-rc.2`。配布の実態は、照合日に install した Bash `1.0.0` と、リリース資産の Linux amd64 バイナリ |
| 照合日 | 2026-12-31 |
| 照合した範囲 | README（`main` と `v2.0.0-rc.2` と `v0.1.0`）、LICENSE.txt、releases ページと Releases API、タグ一覧、`docs/release.md`、`docs/spec.md` の provenance のコマンド行、ルートの Bash `gh-secure` の usage と機能一覧、関連ブログの見出しと 6 項目。手元では `gh extension install`（既定と `--pin v2.0.0-rc.2`）、`gh secure --version` / `--help`、リリースバイナリの `--help` まで。リポジトリ設定の変更はしていない |
| この資料を根拠にした Issue | なし |

## 導入

```bash
gh extension install GitHubSecurityLab/gh-secure
```

前提は次の 2 つである（README Prerequisites）。

- GitHub CLI（`gh`）が入っていて、認証済みであること
- 対象リポジトリで admin または maintain が報告されていること

組織のリポジトリで 403 になったときは、README の Troubleshooting が `gh auth refresh -s admin:org` を案内する。

Go の候補を明示して入れる手順は、`docs/release.md` にある。照合した文書の例は `--pin v2.0.0-rc.1` である。

```bash
gh extension install GitHubSecurityLab/gh-secure --pin v2.0.0-rc.2
```

## コマンド早見

README の Usage にある形を、そのまま記録する。機能名を省略すると、その実装が持つ全機能が対象になる。

```bash
gh secure                                  # 対話。全機能
gh secure --yes                            # 確認なしで全機能を有効化
gh secure --yes --dry-run                  # 何が有効になるかを見るだけ
gh secure status                           # 現在の状態（読み取り専用）
gh secure status --repo owner/repo         # 別リポジトリの状態
gh secure --repo owner/repo code-scanning  # 指定リポジトリで CodeQL
gh secure branch-protection dependabot     # この 2 機能だけ
gh secure bp ss cs -y                      # 短縮名で 3 機能、確認なし
```

## フラグ

| フラグ | 意味 |
| --- | --- |
| `-r`, `--repo <owner/repo>` | 対象リポジトリ。省略時は今いるリポジトリ |
| `-y`, `--yes` | 確認なしで、選んだ機能を有効にする |
| `-n`, `--dry-run` | 変更を加えずに模擬する |
| `-v`, `--version` | 版を表示する |
| `-h`, `--help` | ヘルプを表示する |

## 機能名と短縮名

機能名を 1 つ以上渡すと、その機能だけを扱う。何も渡さないと、その実装が持つ全機能が対象になる。

| 機能 | 短縮名 | メモ |
| --- | --- | --- |
| `branch-protection` | `bp` | 既定ブランチ向け。README は legacy branch protection として扱う |
| `vulnerability-reporting` | `vr` | private vulnerability reporting。公開リポジトリ向け |
| `secret-scanning` | `ss` | 有効にするのは push protection |
| `dependabot` | `dep` | Dependabot |
| `code-scanning` | `cs` | CodeQL の default setup |
| `immutable-releases` | `ir` | Go 実装（README は version `2.0.0` 以降）。`1.x` の Bash 拡張には無い |

## provenance（Go）

ビルド provenance の attestation が workflow に書かれているかを見るコマンドである。README の見出しは「Go development binary」で、例は開発ビルドを直接呼ぶ。

```bash
./bin/gh-secure provenance --repo owner/repo
./bin/gh-secure provenance assist --workflow .github/workflows/release.yml --job publish --consent
```

- `provenance --repo owner/repo` は読み取り専用である。default branch の workflow を読み、公開ジョブのうち attestation が無いものを列挙する。ファイルは変えない。公開済み成果物の検証は `gh attestation verify` の側である。
- `provenance assist --workflow <path> --job <key> --consent` は、対応する Docker の公開ジョブについて Copilot にパッチ案を出させる。Copilot のクレジットを使い、選んだ workflow ファイル全体を送る。ファイルは書き換えない。利用者がパッチを見て、自分で適用する。
- `--workflow` はリポジトリ根からのパス、`--job` は同じファイルの `jobs:` 以下のキーである。`--consent` が無いと Copilot には送らない、と README が書く。
- 開発ビルドの作り方は `make build` で、成果物は `bin/gh-secure` である。README は、checkout を `gh extension install .` するとルートの Bash が動き、Go バイナリは動かない、と書く。

リリース済みの拡張で使えるか、README とリリースノートから言えることは次のとおりである。

- README の provenance の節は開発ビルド向けで、例も `./bin/gh-secure` である。Usage の `gh secure ...` 一覧には `provenance` が無い。
- README の Development は、`2.0.0` 以降の Go 実装が status、機能の有効化、workflow の attestation 確認を担う、と書く。
- `v2.0.0-rc.2` のリリースノートは Go 移植と immutable releases を挙げる。`provenance` という語は無い。
- `docs/release.md` は、安定版 `v2.0.0` を公開したときに `gh extension install` / `upgrade` が Bash から Go バイナリへ切り替わる、と書く。照合日に安定版は無い。
- `docs/spec.md` は、Go 側の呼び出しを `gh secure provenance` と `gh secure provenance assist --workflow PATH --job ID --consent` と書く。

## 注意

- **secret scanning が有効にするのは push protection だけである。** base の secret scanning は、Bash も Go も有効にしない。private / internal で push protection を書くには、既存の secret scanning が要る。
- **private / internal では製品の前提が変わる。** secret scanning と push protection には GitHub Secret Protection、CodeQL の default setup には GitHub Code Security が要ることがある。private vulnerability reporting は公開リポジトリだけである。
- **branch protection は legacy の保護規則である。** すでに ruleset があるリポジトリでは、`gh secure` が警告する。ruleset があるなら legacy の保護は不要な場合がある、と Troubleshooting が書く。
- **403 のときは権限とスコープを見る。** admin または maintain が要る。組織リポジトリでは `gh auth refresh -s admin:org` が案内されている。組織やエンタープライズが強制する security configuration や、製品の権利不足でも書き込みは止まる。

## 使い方のメモ

- 先に `gh secure status` を実行する。読み取り専用で、今の設定を見る。
- 次に `gh secure --yes --dry-run` で、何が変わるかを見る。
- **照合者の判断：** すでに ruleset を使っている場合や、PR の承認を自動の検査に任せている場合は、機能名を明示して選ぶ。`--yes` で全機能を入れると `bp` も対象になり、既存の ruleset や、検査でマージする運用と重なることがある。この選び方は、この頁を置く側の判断として記す。ruleset があるときの警告自体は README にある。

## 照合の結果

- README の Usage、Flags、Feature Names にあるコマンドとフラグは、`main` の README と `v2.0.0-rc.2` の README で一致した。`v0.1.0` の README には `immutable-releases` が無く、機能は 5 つだった。
- ルートの Bash スクリプトの usage も、同じフラグ、短縮名、例を持つ。機能一覧に `ir` は無い。手元で `gh secure ir --dry-run` を試すと `Unknown argument: ir` になった。
- 照合日の `gh extension install GitHubSecurityLab/gh-secure` は、リポジトリを clone して Bash `1.0.0` を入れた。`gh secure --version` は `gh-secure 1.0.0`。`gh secure provenance --help` は `Unknown argument: provenance` だった。
- `gh extension remove` のあと `gh extension install GitHubSecurityLab/gh-secure --pin v2.0.0-rc.2` でも、入ったのは同じ Bash スクリプトで、表示は commit `8409f279` だった。このタグのリリース資産にある Go バイナリは、install 経路では使われなかった。
- リリース資産 `gh-secure_v2.0.0-rc.2_linux-amd64` を直接実行すると、`--version` は `gh-secure v2.0.0-rc.2` で、`--help` に `provenance` と `immutable-releases`（`ir`）があった。install した拡張とは別の実行である。
- `/repos/GitHubSecurityLab/gh-secure/releases/latest` は 404。releases 一覧では `v2.0.0-rc.2` と `v0.1.0` がどちらも `prerelease: true` だった。
- 関連ブログの 6 項目のうち、`SECURITY.md` の追加と dependency review は、gh-secure の機能一覧には無い。ブログは guided flow の Protect Your Project を案内し、CLI 拡張のコマンドは書いていない。

## 照合の手順

1. リモートの全ブランチで `gh-secure` と `gh secure` を探す。
2. README を読む：`gh api repos/GitHubSecurityLab/gh-secure/contents/README.md`。Usage、Flags、Feature Names、provenance、Troubleshooting を見る。
3. リリースを読む：`gh api repos/GitHubSecurityLab/gh-secure/releases` と releases ページ。`releases/latest` が 404 なら、プレリリースだけかを確かめる。
4. ライセンスを読む：`LICENSE.txt`。
5. 配布の切り替えを読む：`docs/release.md` の cutover。
6. 手元で拡張の実体を見る：`gh extension install GitHubSecurityLab/gh-secure` のあと `gh secure --version` と `gh secure --help`。確認が終わったら `gh extension remove gh-secure`。
7. リリースバイナリを見る：`gh release download v2.0.0-rc.2 -R GitHubSecurityLab/gh-secure` で対象 OS の資産を取り、`--help` を読む。
8. 関連ブログの見出しを読む。

## 見直す条件

- 安定版 `v2.0.0` が公開され、`gh extension install` が Go バイナリを入れるようになったとき。
- README の Usage に `gh secure provenance` が載ったとき。
- Bash のルートスクリプトが退役したとき。
- 機能名やフラグが README で変わったとき。
