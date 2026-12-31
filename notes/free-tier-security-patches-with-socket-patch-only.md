# 依存の更新は Renovate / Dependabot、critical の脆弱性パッチは Socket Zero の無料枠（Patch only）で併用する方針（2026-12）

依存の更新と脆弱性の修正を、無料で使える範囲でどう分担させるかを整理した。通常の依存更新と鮮度の維持は Renovate / Dependabot に任せ、バージョンを据え置いたまま直せる critical の脆弱性には、Socket Zero の無料枠のパッチ PR を Patch only で併用する、という方針である。Socket Zero の仕様は、公式ブログとドキュメントで確かめた。併用そのものは試していないので、この頁は未検証の考察である。

## TL;DR

- 通常の依存更新と鮮度の維持は、Renovate / Dependabot（無料）に任せる（会話で決めた方針）。
- 緊急・critical で、バージョンを据え置いた修正が効く脆弱性には、Socket Zero の無料枠（無料で提供される critical パッチの自動 PR）を **Patch only** で併用する（会話で決めた方針）。
- Patch only なら Socket はバージョンを変えないので、Renovate / Dependabot のアップグレード PR と Socket のアップグレード PR が競合しない、と考える（推測）。パッチ PR はリポジトリごとに 1 本へ集約されるので、PR の数も増えにくい（ドキュメント）。
- 無料枠は critical パッチだけである。アップグレード PR は Team 以上、high 以下のパッチは Socket Patches アドオンが要る（ブログ、ドキュメント）。
- 実リポジトリで併用したときの lockfile やブランチの競合、ノイズの量、パッチの品質は未検証である。

| 項目 | 内容 |
| --- | --- |
| 出典 | [Socket 公式ブログ「Socket Zero Introduces Automated Remediation PRs」](https://socket.dev/blog/automated-remediation-prs)（2026-12-04）、[ドキュメント「Remediation PRs」](https://docs.socket.dev/docs/remediation-prs)（「9 days ago」に更新と表示）、[Socket の X の投稿](https://x.com/SocketSecurity/status/2128883388505641115)（2026-12-04 UTC、2026-12-05 JST） |
| 考察日 | 2026-12-13 |
| 確認日 | 2026-12-13 |
| 考察の材料 | 上のブログとドキュメント、会話で決めた方針 |
| 検証 | なし。Renovate / Dependabot と Socket のパッチ PR を、実リポジトリで併用していない |

## 方針

次は、会話で決めた方針である。試した結果ではない。

| 役割 | 担当 | 根拠の種類 |
| --- | --- | --- |
| 通常の依存更新、鮮度の維持 | Renovate / Dependabot（無料） | 会話で決めた方針 |
| critical の脆弱性で、バージョン据え置きの修正が効くもの | Socket Zero の無料枠のパッチ PR（Patch only） | 会話で決めた方針 |
| パッチが無い critical 以外の脆弱性、パッチの無い脆弱性 | 従来どおり Renovate / Dependabot の更新か、手作業で扱う | 推測。Patch only では、パッチの無い脆弱性は利用者に残される（ドキュメント） |

Socket Zero に一本化せず役割を分けるのは、Socket Zero が脆弱性の修正を主眼にしていて、脆弱性の無い定期更新までは受け持たないためである（会話での整理）。

## Socket Zero の方式と、Patch only を選ぶ理由

ドキュメントは、自動修正の方式を 3 つ挙げる。

| 方式 | 動き |
| --- | --- |
| Patch or upgrade（既定） | バージョンを保つパッチを優先し、使えるパッチが無い、またはプランに含まれないときはアップグレード PR を開く |
| Patch only | バージョンを変えない。パッチの無い脆弱性は、利用者が扱うものとして残す |
| Upgrade only | 脆弱性ごとに、脆弱でないバージョンへのアップグレード PR を開く |

Patch only を選ぶ理由は、次の 2 つである。

- Socket がアップグレード PR を開かないので、Renovate / Dependabot のアップグレード PR と同じ依存を別々に上げようとする競合を避けられる（推測。併用して確かめてはいない）。
- パッチは、リポジトリの既定のブランチごとに 1 本の PR にまとまり、新しいパッチが出ると同じ PR が更新される。脆弱性ごとに PR が増えない（ブログ、ドキュメント）。ブランチ名は `socket/patch/<既定のブランチ>` である。

ブログは、Patch or upgrade で開いたアップグレード PR が、あとから出たパッチで置き換わると自動で閉じられる、とも書く。Patch only なら、この動き自体が起きない。

## 押さえる仕様と注意点

次は、ブログとドキュメントの記述の要約である。原文は転載していない。

- **無料枠の範囲**：無料の利用者は、無料で提供される critical の脆弱性パッチの自動配信を使える。アップグレード PR は Team、Business、Enterprise で使える。有料のパッチは Socket Patches アドオンで使える（ブログ）。ドキュメントは、組織でパッチ PR が有効なら、critical の脆弱性の無料パッチを使える、と書く。
- **対象のリポジトリ**：Socket GitHub App で接続したリポジトリである。GitHub App に Contents と Pull requests の書き込み権限が要る。有効化のときは、Socket がリポジトリの一時的なクローンを保存することへの同意が要る。クローンは PR を開くか失敗した時点で削除される、とドキュメントは書く。
- **パッチ PR のエコシステム**：npm、PyPI、RubyGems、Go である。Maven、NuGet、Cargo はアップグレード PR だけに対応する。
- **パッチ PR への介入**：パッチ PR に自分で commit を push すると、Socket は自動更新を止め、その旨をコメントで 1 回知らせる。マージせずに閉じると、そのパッチの組み合わせは断られたものとして扱い、組み合わせが変わるまで新しいパッチ PR を開かない。
- **使えないリポジトリ**：`.socket/vendor` の下に Socket のパッチを commit しているリポジトリでは、パッチ PR を使えない。先に既定のブランチからそのファイルを消す必要がある。
- **絞り込み**：自動化は、対象のリポジトリ、エコシステム、Socket の優先度で絞れる。詳細設定で、重大度、到達可能性、EPSS の下限、CISA KEV への掲載だけ、も選べる。
- **デプロイ前の確認**：パッチをマージしてデプロイする前に、既存の CI とテストで確かめるのは利用者の側である（方針としての注意）。

## 未検証のこと

- 実リポジトリで Renovate / Dependabot と Socket のパッチ PR を併用したときの動き。lockfile の書き換えやブランチの競合が起きるか、Renovate / Dependabot がパッチ済みの依存をどう扱うかは、確かめていない。
- 併用したときの PR のノイズの量。
- Socket Certified Patches の品質と、テストで検証したという効果。ブログと製品ページは「厳格にテストしたパッチ」と書き、製品ページは、元の依存で脆弱性を再現し、パッチ後に同じ攻撃が失敗すること、回帰テストと差分テストを通すことを説明する。どれも Socket 側の説明で、自分たちでは確かめていない。
- 無料枠で届く critical パッチの範囲。対象のエコシステムで、critical の脆弱性のどれだけにパッチがあるかは確かめていない。

## 検証したら

- 1 つのリポジトリで、Renovate / Dependabot を動かしたまま Socket の無料枠を Patch only で有効にしたとき。開いた PR の数、競合の有無、CI の結果を `knowledge/` に書く。

## 関連

- 偽のパッケージや古い依存を、エージェントが入れる前に止める道具の整理は、[mekiki-oss-verification.md](../sources/mekiki-oss-verification.md)にある。入れる前の検査と、入ったあとの修正という点で役割が違う。
