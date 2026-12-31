# Blacksmith：GitHub Actions の runner を差し替えて CI を速くする選択肢（2026-12）

Blacksmith は、GitHub Actions の workflow の `runs-on` を書き換えるだけで使える、マネージドの runner である。CI を速くする選択肢の 1 つとして、公式サイトと料金ページを読んだ。速さと費用の数字はベンダーの主張で、手元のリポジトリでは測っていない。自分たちが採用した判断ではない。

## TL;DR

- 導入は `runs-on` の変更だけで、サイトは「drop-in replacement」と書く。トップの例は、`runs-on: ubuntu-latest` を `runs-on: blacksmith-4vcpu-ubuntu-2404` に替える形である。
- 「2 倍速いハードウェア」「キャッシュの取得が 4 倍速い」「Docker ビルドが 40 倍速い」「Ubuntu x64 で GitHub の runner より合計で最大 67% 安い」は、どれもベンダーの主張である（手元では未検証）。
- 料金（料金ページの初期表示）は、Ubuntu x64 `$0.004/min`、Ubuntu ARM `$0.0025/min`、Windows x64 `$0.008/min`、macOS M4 `$0.08/min`。毎月 3,000 分が無料で、クレジットカードは要らない。
- 料金ページの初期表示は、Ubuntu と Windows では 2 vCPU、macOS では 6 vCPU に当たる。macOS の選択肢は 6 と 12 vCPU だけである。
- agent が回す CI の待ち時間を縮める候補、Rust のビルド、Apple Silicon（macOS M4）の CI の候補になる。実際に速くなるか、安くなるかは、自分たちのリポジトリで並べて測るまで分からない。

| 項目 | 内容 |
| --- | --- |
| 出典 | [Blacksmith](https://www.blacksmith.sh/) と [Blacksmith の料金ページ](https://www.blacksmith.sh/pricing) |
| 著者・発行元 | Blacksmith Software Inc |
| 公開日 | 両ページに公開日の記載はない。上部の告知がリンクする Series C の記事は 2026-10-21 付け |
| 照合日 | 2026-12-12 |
| 照合した範囲 | トップページと料金ページの本文、料金ページの vCPU 切り替えに埋め込まれた価格。Series C の記事は日付と見出しだけを見た。ドキュメント、導入手順、顧客事例は読んでいない。runner は動かしていない |
| この資料を根拠にした Issue | なし |

## 概要

**GitHub Actions の runner を、`runs-on` の 1 行の変更で Blacksmith のマネージドの runner に替えるサービスである。** サイトの上部には「Announcing our Series C led by Sequoia at a $1B valuation.」という告知があり、リンク先の記事は 2026-10-21 付けである。

## 速さについてのベンダーの主張

次の数字は、すべて Blacksmith 自身の説明で、根拠となる測定はページに示されていない（未検証）。

| 主張 | ページの説明 |
| --- | --- |
| 2x faster hardware | シングルスレッド性能の高いベアメタルのゲーミング CPU で GitHub Actions を動かす。別の節では、microVM をすぐに用意するので「Waiting for a runner to pick up this job」を見なくて済む、と書く |
| 4x faster cache downloads | キャッシュの成果物を、ジョブが動くのと同じデータセンターに置く |
| 40x faster Docker Builds | Docker のレイヤーを、NVMe ドライブに実行をまたいで残す |
| 費用の削減 | 料金ページは「start saving up to 67%」と書く。内訳は、実行時間が半分（2 倍速い）になり、Ubuntu x64 の 1 分あたりの料金が GitHub より 33% 安い、というものである。トップページは「costs 60% less than GitHub runners」と書く |

「up to 67%」の注記は、GitHub の 1 分あたりの料金と、Blacksmith で 2 倍速く終わるという見積もりに基づく、と書く。プランごとの表示は、Ubuntu x64 が 67%、Ubuntu ARM が 75%、Windows x64 が 60%、macOS M4 が 35% である。

## CI の観測（Console）

サイトは、GitHub が埋めなかった部分として、CI で何かがおかしくなったときに何が起きているかをすぐ見られること、を挙げる。

- 失敗しているジョブと遅いジョブを見つける。設定の誤りや性能の退行を直すため、と書く。
- すべての CI ログを横断して検索する。flaky なテストやバグの調査のため、と書く。
- 失敗したテストのログを、PR への GitHub コメントとして表示する。

効果の測定は示されていない。

## 料金とプラン

料金ページの初期表示の価格である。

| プラン | 価格 | 合計の削減（ベンダー表示） | アドオン |
| --- | --- | --- | --- |
| Ubuntu x64 | `$0.004/min` | 67% | Docker layer caching（`+$0.50/GB/mo`）、Sticky disks（`+$0.50/GB/mo`）、Static IPs（`+$100/IP/mo`） |
| Ubuntu ARM | `$0.0025/min` | 75% | Docker layer caching（`+$0.50/GB/mo`）、Sticky disks（`+$0.50/GB/mo`）、Static IPs（`+$100/IP/mo`） |
| Windows x64 | `$0.008/min` | 60% | Static IPs（`+$100/IP/mo`） |
| macOS M4 | `$0.08/min` | 35% | 記載なし |

- どのプランにも「3,000 free min/mo.」とある。サイトは「No credit card required.」と書く。
- vCPU の切り替えは、Ubuntu と Windows が 2・4・8・16・32、macOS が 6・12 である。切り替えに埋め込まれた価格では、vCPU を倍にすると 1 分あたりの価格も倍になる（例：Ubuntu x64 は 4 vCPU で `$0.008`、8 vCPU で `$0.016`。macOS は 12 vCPU で `$0.16`）。
- Enterprise は、従量課金の機能に加えて、99.9% SLA、24/7 priority support、専用の Slack チャンネル、導入支援、CI の最適化支援、enterprise 向けの同時実行を挙げる。価格は書かれておらず、問い合わせになる。
- スタートアップ向けの割引と、OSS 向けの支援プログラムもある。条件はページに書かれている。

## 選択肢としての位置づけ

- **agent の開発での速いフィードバック：** agent がコードを書く量が増えると、CI の回数が増える。runner を替えるのは、workflow をほとんど変えずに 1 回の CI の時間を縮める手段の候補になる。ただし [OpenClaw が CI の計算資源を減らした記事](openclaw-ci-cost-reduction.md) は、速い runner を買うのは、要らない作業を消し、残りを選び、準備を使い回した後、最後に置く。
- **Rust のビルド：** コンパイルの待ちが長いビルドで、ハードウェアの差が効くかを見る候補になる。
- **Apple Silicon の CI：** macOS M4 の runner があるので、Apple Silicon 向けのビルドやテストの候補になる。
- **確かめること：** 実際の短縮と費用の削減は、自分たちのリポジトリで GitHub の runner と並べて測るまで分からない。測るなら、切り替えの前後で同じ workflow を走らせ、ジョブの時間、待ち時間、請求の分数を比べる。

## ナレッジとの関係

- [OpenClaw が CI の計算資源を減らした記事](openclaw-ci-cost-reduction.md)：OpenClaw の runner は Blacksmith と boat.dev がスポンサーとして提供しており、金額は Blacksmith の公開価格での見積もりである。その記事の順番では、速い runner は最後の手段である。
- [E2E の厚みとテストの選び方](e2e-thickness-and-test-selection.md)：Blacksmith の、CI ログの横断検索と、失敗したテストのログを PR にコメントする機能を挙げ、「未照合。ベンダーの機能説明」としている。
- [「CI を 1 分以内にする」agent 向けのプロンプト](ci-under-one-minute-prompt.md)：速くしても検査を弱めない、という決まりと、先に待ち、準備、実行に分けて測る進め方を書く。runner を替える前に測る物差しとして使える。
- [gh event listen で PR と CI の変化を待つ](gh-event-listen.md)：終わった知らせを受け取って CI の待ちを止める候補。手元では実行していない。

## 照合の結果

- **ページに書かれていることの確認：** drop-in replacement と `runs-on` の例、Series C の告知、速さの 3 つの主張、Console の 3 つの機能、各プランの価格、無料枠、アドオン、Enterprise の項目は、2026-12-12 に取得したページの本文で確かめた。
- **ベンダーの主張（未検証）：** 2 倍、4 倍、40 倍、削減率、顧客事例の数字。
- **照合していないもの：** ドキュメントの導入手順と runner のラベル一覧、Series C の記事の本文、セキュリティのページ、GitHub 側の料金との比較。

## 照合の手順

1. トップページを取得する：`curl -sL https://www.blacksmith.sh/ -A 'Mozilla/5.0'`。`<script>` と `<style>` を除いて文字にする。
2. 料金ページを取得する：`curl -sL https://www.blacksmith.sh/pricing -A 'Mozilla/5.0'`。
3. vCPU ごとの価格を見る：料金ページの HTML の `vcpu_switch` 要素の `data-u64`、`data-arm`、`data-win`、`data-mac` 属性と、その要素の表示する vCPU の数を読む。
4. Series C の日付を見る：告知のリンク先 `https://www.blacksmith.sh/blog/series-c` の日付を読む。

## 見直す条件

- 料金か無料枠が変わったとき。
- 自分たちのリポジトリで、GitHub の runner と並べて測ったとき。
