# pithings/unkernel の、本物の Linux カーネルを WebAssembly にして 1 秒未満でシェルまで起動する設計（2026-12）

pithings/unkernel は、Linux 7.x のカーネルを 1 つの WebAssembly モジュールとしてビルドし、ブラウザ、Node の CLI、JavaScript の SDK から動かすプロジェクトである。カーネル（システムコール、スケジューラ、メモリ管理、ext4、TCP/IP）はエミュレートではなくコンパイルしたコードで動かし、エミュレートするのはゲストのユーザー空間のプログラム（無改変の aarch64 バイナリ）だけである。AI エージェントを閉じ込める軽量な sandbox と、Docker や VM を入れずに Linux を動かす環境の候補として、README を読んだ。手元では動かしていない。自分たちが採用した判断ではない。

## TL;DR

- 中心の主張は、カーネルを Wasm に直接コンパイルし、本物の MMU（ページテーブル）を持たせることで、無改変の Alpine や Debian のパッケージを、カーネル経路はネイティブ並みの速さで動かせる、というものである。ブラウザで Linux を動かす既存の方式（PC 全体のエミュレート、システムコールの作り直し、プログラムの Wasm へのビルド）との違いを表で示す。
- 速さはすべて README の公称値で、手元では再現していない。起動から \`/init\` まで約 70 ms、\`node\` の起動から Alpine のプロンプトまで約 0.3 秒、\`getppid\` 約 170 ns、fork + exit + wait 約 60 µs（図では 57 µs）。一方で、CPU を使う処理はネイティブよりかなり遅く、\`apk add python3\` は約 3.4 秒と書く。
- ネットワークは、SDK では \`net\` を渡さない限り無効である。宛先ごとに許す・拒む仕組み（\`policyBackend\`）もある。ただし、ゲストからの脱出や隔離の強さを第三者に評価させた結果は、README には無い。
- ライセンスは、プロジェクト全体は GPL-2.0-or-later、JavaScript の SDK とページは MIT である。npm パッケージはカーネルと BusyBox を含むので \`MIT AND GPL-2.0-only\` である。自分で動かす分には問題ないが、製品に組み込んで配るときはカーネルの GPL-2.0 の条件を確かめる必要がある。
- 照合したのは README の全文だけで、コード、デモサイト（unkernel.dev）、CLI と SDK の実行は照合していない。照合日は 2026-12-12。

| 項目 | 内容 |
| --- | --- |
| 出典 | [pithings/unkernel](https://github.com/pithings/unkernel) の README、デモサイト [unkernel.dev](https://unkernel.dev/) |
| 著者・発行元 | pithings（スポンサーとして Vercel のオープンソース支援プログラムが挙がる） |
| 公開日 | 2026-11-12（リポジトリの作成は 2026-11-12 22:06 UTC、2026-11-13 07:06 JST） |
| 照合した版 | \`main\` の \`60e46a0\`（2026-12-11 19:33 JST）。\`package.json\` の版は 0.3.0。最新の release は \`v0.3.0-261211-8c60aa6\` |
| 照合日 | 2026-12-12 |
| 照合した範囲 | README の全文（性能、機能、ブラウザでの利用、CLI、仕組み、ベンチマーク、既知の制限、JavaScript SDK、ソースからのビルド、ライセンス）。以前に取得した README が、照合日の \`main\` の README と同じであることを diff で確かめた。コード、\`docs/\`、THIRD-PARTY.md、デモサイトの中身は読んでいない。手元では実行していない |
| この資料を根拠にした Issue | なし |

## 中心の主張

**本物の Linux カーネルを Wasm として直接動かし、無改変の aarch64 のプログラムだけをカーネルの中のエミュレータで動かす。** README は、ブラウザで Linux を動かす方式を次の 4 つに分け、unkernel はそのどれとも違い、それぞれの良いところを取る、と位置づける。

| 方式 | カーネル | ユーザー空間 | MMU |
| --- | --- | --- | --- |
| PC 全体のエミュレート（v86、JSLinux、container2wasm、QEMU の Wasm ビルド） | Linux をエミュレートしたハードウェアで動かす | 無改変、エミュレート | エミュレート |
| システムコールのエミュレート（WebVM / CheerpX） | 無し。ランタイムがシステムコールを作り直す | 無改変、エミュレート | ランタイムのもの |
| Wasm 向けの POSIX ランタイム（Wasmer WASIX、WebContainers、BrowserPod） | 無し。ランタイムがシステムコールを提供する | Wasm 向けにビルドし直す、または JavaScript | 無し |
| MMU の無い Linux（linux-wasm、tombl/linux、WasmLinux (LKL)） | Linux、ネイティブの Wasm | Wasm 向けにビルドし直す | 無し |
| **unkernel** | **Linux、ネイティブの Wasm** | **無改変の aarch64、エミュレート** | **本物のページテーブル** |

## 仕組み

- **カーネル：** Linux 7.3.8 にパッチを当てたもので、\`arch/wasm\` は linux-wasm の移植をもとにしている。Sv48 のページテーブルを使う本物の MMU を持ち、\`fork\`、\`mmap\`、コピーオンライト、共有メモリ、スレッド、シグナルがハードウェアと同じように動く、と README は書く。NOMMU の移植のように \`vfork\` に限られない。
- **ゲストの CPU（kwemu）：** Zig で書かれた aarch64 の CPU エミュレータで、カーネルにリンクされる。カーネル自身のページテーブルをたどるので、メモリ管理は本物の Linux のコードが行う。プログラムがシステムコールを出すと kwemu はカーネルに戻り、カーネルがネイティブの Wasm として処理する。間に、エミュレートしたトラップやカーネルモードは無い。
- **タスクの切り替え：** JSPI（\`WebAssembly.Suspending\`）を使い、カーネルが中断と再開のできる本物のスタックを持つ。JSPI の無いブラウザでは動かない。
- **JIT：** kwemu は、ゲストのコードを一度だけデコードした命令で動かす（デコードした命令の無いものは参照用のインタプリタで動く）。よく使うユーザーのコードは、実行中に Wasm モジュールへコンパイルする JIT を通る。AES、PMULL、SHA の命令も含む。JIT の出力はインタプリタとビット単位で一致する、と README は書く。
- **デバイス：** ブロック、ネットワーク、表示・入力・音、カメラ、virtio-gpu、vsock、共有メモリ、シリアル、Bluetooth、USB の、JavaScript のホストと話す小さな準仮想化ドライバを持つ。
- **ファイルシステム：** ext4、overlayfs、tmpfs、loop、FUSE、9p。ルートは、読み取り専用の配布イメージの上に変更を重ねる overlay で、変更は永続の ext4 のディスクに書ける。
- **ゲストの命令セット：** ARMv8.0-A と FP、AdvSIMD に、AES、SHA、LSE などの拡張を加えたもの。x86-64 と i386 のバイナリも、Debian では box64、Alpine では qemu-user を通して動く。

## 使い方（README の説明）

### CLI

- \`npx unkernel\` で Alpine が起動し、ネットワークはホストのソケットを使う。終了は Ctrl-]。最初の実行で Alpine のイメージ（約 4 MB）を、その版の GitHub release からダウンロードし、\`~/.cache/unkernel\` に置く。
- 主なオプション：\`--distro debian\`（Debian 13、約 78 MB）、\`--distro none\`（配布イメージ無しの BusyBox）、\`--data\`（変更を残すディスク）、\`--display --sound\`、\`--mem\`、\`--no-net\`、\`--mount .:/work\`（\`:ro\` で読み取り専用）、\`--forward 8000:80\`、\`--timeout\` と \`--input\`（時間を決めて入力を打つスクリプト実行）。
- \`--data\` が無ければ、ルートの変更はメモリに置かれ、終了すると消える。
- 終了コード：0 電源断、1 停止または起動の失敗、2 再起動、124 タイムアウト、253 カーネルパニック、254 Wasm のトラップ、255 致命的な誤り。スクリプトでゲストの終わり方を判定できる。

### JavaScript SDK

- npm の \`unkernel\`。依存は無く、同じカーネルのファイルが Node と対応するブラウザで動く。\`import { createKernel, fetchDistro } from "unkernel"\` で、\`createKernel({ distro: await fetchDistro("alpine") })\` のように起動する。
- **ネットワーク：** \`net\` を渡さない限り無効。Node では \`directBackend()\`（ホストのソケット）、ブラウザなどでは \`wispBackend()\`（Wisp プロキシ）を使う。\`policyBackend(inner, policy)\` は、接続ごとに方針の関数を呼び、許す・拒む・別の宛先へ送る、を決められる。443 番と 80 番では、ゲストの TLS の SNI か HTTP の \`Host\` から名前を読む。
- **ゲストとのやり取り：** \`exec()\`（パイプでプログラムを動かす）、\`spawn()\`（pty で動かす）、コンソールの入出力、ホストのディレクトリやメモリ上のファイルシステムをゲストに見せるマウント（9p over vsock）、vsock のバイト列、\`vm.connect()\` と \`vm.fetch()\`（ネットワーク無しでゲストの中のサーバーに届く）、ホストとの共有メモリ。ゲストのプログラムからホストの JavaScript の関数をコマンドとして呼べる（host commands）。
- **保存と復元：** \`snapshot()\` で動いているマシンを保存し、\`restore\` で続けられる。ディスクは保存されないので、復元には同じディスクと同じデバイス、同じ CPU 数が要る。
- **配布イメージに無いランタイム：** \`node\`、\`bun\`、\`uv\`、\`claude\`、\`opencode\` などは、PATH の末尾の shim で、最初の呼び出しのときにダウンロードして入れる。ネットワークが要り、時間がかかり（Debian で \`node --version\` が 14 秒、2026-12-01）、データディスクが無ければ次の起動で消える。
- **複数の CPU：** \`cpus\` で最大 16。README は、サーバーでは \`cpus: 4\` で並列の処理が約 3 倍になり、8 や 16 ではあまり増えない、と書く。
- **ブラウザ：** Debian では、ゲストの Mesa がページの WebGL2 で、Vulkan が WebGPU で描き、動画は VA-API を通してブラウザのデコーダーで復号する。Web Serial、Web Bluetooth、WebUSB で、ページから実機のボードやデバイスをゲストに渡せる。

## ベンチマーク（README の公称値）

以下はすべて README に載っている値で、手元では測っていない。測った機械（CPU）は README に書かれていない。

| 項目 | unkernel | 比較 | 計測日・条件 |
| --- | --- | --- | --- |
| 起動から \`/init\` まで | 約 70 ms | — | 記載なし |
| \`node\` の起動から Alpine のプロンプトまで | 約 0.3 秒 | — | ゲストのメモリ 48 MiB、ページのダウンロード約 10 MB |
| \`getppid\` | 172 ns（本文は約 170 ns） | ネイティブ 110 ns、qemu-user 320 ns、qemu-system 1,662 ns | 2026-11-14、Node の上。プロジェクトが最初に使っていた riscv64 のユーザー空間での計測で、カーネルを通る経路は同じ、と書く |
| \`/dev/zero\` から 64 バイトの \`read\` | 172 ns | ネイティブ 161 ns、qemu-user 481 ns、qemu-system 2,247 ns | 同上 |
| パイプの書き込みと読み取り | 482 ns | ネイティブ 417 ns、qemu-user 1,032 ns、qemu-system 7,256 ns | 同上 |
| fork + exit + wait | 57 µs（本文は約 60 µs） | ネイティブ 73 µs、qemu-user 537 µs、qemu-system 1,178 µs | 同上。このテストではネイティブより速い、と書く |
| インタプリタの速さ | 整数のコードで毎秒約 2.5〜3 億のゲスト命令 | — | 2026-11-17、Node の上 |
| JIT の効果（インタプリタだけとの比） | ash のループ 2.5 秒 対 4.0 秒（1.6 倍）、\`seq 100000 \| sort -r\` 3.1 秒 対 7.1 秒（2.3 倍）、\`seq 250000 \| gzip \| gunzip\` 3.5 秒 対 6.5 秒 | ネイティブよりはかなり遅い、と書く | 2026-11-18 |
| ゲストの OpenSSL | AES-128-GCM 約 100 MB/s、SHA-256 約 160 MB/s | — | 記載なし |
| CPU を使う処理 | \`apk search\`（main の索引）約 0.8 秒、\`apk add python3\` 約 3.4 秒 | — | 記載なし |
| worker での起動 | \`worker: true\` で \`createKernel()\` が約 150 ms 遅く返る。\`exec()\` の往復は約 2.5 ms で、どちらのモードでも同じ | — | 2026-12-01、Node、Alpine |
| スナップショットの大きさ | 2 GiB のゲストの何もしていない基本のシェルで 46 MiB。符号化後の大きさは、ゲストのメモリ 512 MiB で 22 MiB、4 GiB で 76 MiB | — | 2026-11-30、2026-12-01 |

README の中で、fork の値が本文（約 60 µs）と図（57 µs）で少し違う。

## 制約と既知の制限（README の記述）

- **CPU：** SDK と CLI は既定で 1 つの CPU で起動する。ページは、できるところでは複数で起動する。複数の CPU のスナップショットは、同じ数の CPU でしか復元できない。
- **ネットワーク：** IPv6 は無い。ゲートウェイより先への ICMP は無い。ページでは、DHCP と DNS 以外の UDP は無い。外からゲストへの接続は、tailnet を使うとき以外は無い（ゲストのサーバーには vsock 経由の \`vm.connect()\`、\`vm.fetch()\`、\`--forward\` で届く）。
- **Wisp：** \`wispBackend()\` では、ゲストのハーフクローズがサーバーに届かないので、それを待つサーバーとの通信は止まる。名前は 198.18.0.0/15 の仮のアドレスに解決され、誤った名前は接続のときに失敗する。デモのページでは、ゲストの TCP は Wisp プロキシを通り、プロキシは宛先と、平文なら中身も見える。
- **JIT の届かないところ：** 数回しか動かないコード（\`npm\` のような大きなプログラムの起動）はインタプリタのまま。浮動小数点は、コンパイルしたコードの中でもインタプリタで動く。
- **デバッグ：** ハードウェアのブレークポイントとウォッチポイントは無い。
- **メモリ：** バルーンが無いので、ゲストが解放したメモリもホストのプロセスは持ち続ける（\`/tmp\` に 700 MiB 書いて消したゲストの後、Node のプロセスが止まるまで約 900 MiB のままだった、2026-12-01）。
- **ASLR：** ゲストの ASLR は既定で無効。速く、むらの少ない実行のためで、\`aslr: true\` で有効にできる。
- **その他：** カーネルで Wasm のトラップが起きるとセッションが終わる。\`stop()\` はゲストを正しく終了させないので、\`poweroff\` を勧める。worker のモードは実験的。マウントしたホストのファイルをホスト側で書き換えても、ゲストには最大 1 秒、古い大きさと内容が見える。
- **対応ブラウザ：** Chrome / Edge 137 以降、Firefox 153 以降、macOS の Safari 27 以降、iOS / iPadOS 27 のブラウザ。
- **ソースからのビルド：** Linux（x86-64 か arm64）、Zig 0.16、Node 24、wasm ターゲットの clang 21 以降が要り、最初のビルドは約 12 分、ディスクを 5 GiB 使う。

## ライセンス

- プロジェクトは、ファイルに別の記載が無ければ GPL-2.0-or-later。JavaScript の SDK とページ（\`js/\`、\`web/\`、SDK のテスト）は MIT。
- npm パッケージは、Linux カーネル（GPL-2.0）と小さな基本のシステム（Alpine の静的な BusyBox、GPL-2.0）を含むので、\`MIT AND GPL-2.0-only\`。ゲストの GL のレンダラーと Vulkan の変換器も含み、それぞれ第三者のライセンスと unkernel の GPL-2.0-or-later のつなぎが混ざる。詳細は THIRD-PARTY.md（読んでいない）。
- カーネルのパッチは GPL-2.0-only。
- SDK は MIT だが、SDK が読み込むカーネルは GPL-2.0 である。自分で動かす分と、製品に組み込んで配る分とで条件が違うと考えられる。go-linux の頁でも、GPL-2.0 のカーネルを含むバイナリを配るときは条件がかかりうる、と README が書くことを整理した。法的な判断はしていない。

## トレードオフ

| 得られるもの | 引き換えに失うもの・注意 |
| --- | --- |
| カーネル経路（システムコール、fork、起動）の速さ。1 秒未満でシェルまで起動する | ゲストのユーザー空間はエミュレートなので、CPU を使う処理はネイティブよりかなり遅い |
| 本物の Linux のカーネルと MMU なので、\`/proc\`、\`epoll\`、cgroups、overlayfs などが本物と同じに動く。systemd で Ubuntu 26.10 が起動する、と書く | ゲストは aarch64。x86-64 のバイナリは box64 か qemu-user を挟む |
| ブラウザ、Node、CLI で同じカーネルが動き、インストールもサーバーも要らない | JSPI が要る。ネットワークはブラウザでは Wisp プロキシを通り、IPv6 や外からの接続に制限がある |
| 依存の無い TypeScript の SDK から、マウント、vsock、スナップショット、宛先ごとの通信の方針を扱える | SDK は MIT でも、同梱のカーネルは GPL-2.0。配るときは確認が要る |
| ゲストの ASLR を既定で切って速くする | ゲストのプログラムの入力からの攻撃への守りが減る（go-linux の README は、同じ設定についてそう書く） |

## 自分たちへの示唆（未採用）

ここから先は資料の照合ではなく、手元の関心との照らし合わせである。検証した判断ではない。

- **AI エージェント用の超軽量な隔離 sandbox の候補。** 起動が 1 秒未満で、SDK ではネットワークが既定で無効、\`policyBackend\` で宛先ごとに許せる、という点は sandbox に向く。[go-linux の頁](go-linux.md) で整理した「既定で何も許さず、必要なものだけ足す」と同じ向きである。go-linux は、この unkernel のカーネルを Go に変換したものなので、Go のプロセスで動かすなら go-linux、TypeScript の private の TS プロジェクトから直接呼ぶなら unkernel の SDK、という使い分けが考えられる。ただし、unkernel の SDK の \`net\` 無しで外に出られないこと、\`policyBackend\` が名前を偽った接続を止められること、ゲストからホストへ抜けられないことは、確かめていない。
- **計算の遅さは、エージェントの作業の種類で効き方が変わる。** ビルドやテストのように CPU を使う作業では、エミュレートの遅さが効くと考えられる。これは推測で、測っていない。
- **ブラウザや Node だけで動く Linux 環境の選択肢。** Docker や VM を入れられない環境、ブラウザの中で Linux のツールを動かす用途、CLI の終了コードでスクリプトの結果を判定する用途に使える。デモのページは、変更をブラウザに保存する。
- **エージェントの CLI をゲストに入れる手間。** \`claude\` などの shim は、最初の呼び出しでダウンロードするので、ネットワークと時間（Debian で \`node --version\` が 14 秒）がかかる。sandbox を毎回新しく作る使い方では、これが起動の速さの利点を打ち消すかもしれない。スナップショットからの復元や、データディスクでの保持で避けられるかは、試していない。

## 照合の結果

- **確かめたもの：** リポジトリの作成日時、照合した版の commit、\`package.json\` の版とライセンス表記（\`MIT AND GPL-2.0-only\`）、以前に取得した README が照合日の \`main\` の README と同じであること。
- **README の記述だけで、確かめていないもの：** 上のベンチマークのすべて、起動の速さ、本物の MMU と Linux の機能が本物と同じに動くこと、systemd での Ubuntu の起動、JIT の出力がインタプリタと一致すること、CLI と SDK の動き、ネットワークの既定と \`policyBackend\` の動き、対応ブラウザ、既知の制限。
- **読んでいないもの：** コード、\`docs/\`、THIRD-PARTY.md、LICENSE と LICENSE-MIT の本文、デモサイト unkernel.dev の中身。
- **README の中の食い違い：** fork + exit + wait が、本文では約 60 µs、図では 57 µs。

## 照合の手順

1. 版を固定する：\`gh api repos/pithings/unkernel/commits/main --jq .sha\`。\`60e46a0ea1a9971d8fed50cc9666614ad649a1ab\` であることを確かめる。
2. リポジトリの作成日を読む：\`gh api repos/pithings/unkernel --jq .created_at\`
3. README を読む：\`gh api repos/pithings/unkernel/readme -H 'Accept: application/vnd.github.raw'\`
4. パッケージの版とライセンスを読む：\`gh api repos/pithings/unkernel/contents/package.json -H 'Accept: application/vnd.github.raw'\`
5. release を読む：\`gh api repos/pithings/unkernel/releases --jq '.[0].tag_name'\`

## 関連する頁

| 頁 | 関係 |
| --- | --- |
| [goccy/go-linux](go-linux.md) | unkernel のカーネルを Go に変換し、Go のプロセスの中で Linux を動かすライブラリ。許可の既定と、GPL-2.0 のカーネルを配るときの注意を整理した |
| [Apple Container で agent を動かす検証](../knowledge/agent-in-apple-container.md) | macOS の上で agent を container に閉じ込める検証 |
| [Docker Sandboxes で agent を動かす検証](../knowledge/agent-in-docker-sandboxes.md) | 宛先ごとの通信の許可と、トークンを VM の外に置くことの検証 |
| [Anthropic「Zero Trust for AI agents」](zero-trust-for-ai-agents-anthropic.md) | agent を動かす環境の守りの手引き |

## 見直す条件

- 1.0 が出たとき、またはベンチマークの数字や計測条件が README で更新されたとき。
- ライセンスの構成が変わったとき。
- 自分たちで、CLI か SDK を動かして起動の速さや隔離を確かめたとき。
