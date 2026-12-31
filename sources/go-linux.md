# goccy/go-linux の、Go のプロセスの中で本物の Linux を動かし、ホストへの到達を Config でだけ許す設計（2026-12）

goccy/go-linux は、本物の Linux カーネルを Go のプロセスの中で動かすライブラリである。カーネルは unkernel（arm64 の CPU をエミュレートする Linux を WebAssembly にしたもの）で、それを goccy/wasm2go が Go に変換している。cgo、root、デーモン、KVM を使わず、macOS と Linux で動く。agent を閉じ込める環境と、Docker を使わない CI の候補として、README と THIRD-PARTY.md を読み、許可の既定値と Docker Engine API の動きはコードと手元の実行で確かめた。自分たちが採用した判断ではない。

## TL;DR

- `linux.Config` のゼロ値は、ホストのものには何も届かないマシンを作る。外に出る道は `Mounts`（ホストのディレクトリ）、`Network`（外への通信）、`Programs`（ホストの Go 関数をゲストのプロセスとして動かす）の 3 つだけで、どれも Go の側から渡した分だけ届く。手元で、ゼロ値では外への通信と名前解決ができず、マウントしたディレクトリの外を `..` やシンボリックリンクで読めないことを確かめた。
- **Docker Engine API を提供する `engine` は、既定では外への通信をすべて許す。** docker の既定のネットワークに合わせるためで、コードにもそう書いてある。ライブラリのゼロ値とは逆なので、閉じ込める用途で `golinux dockerd` を使うなら、`engine.Options.Network` を明示する必要がある。手元の `golinux dockerd` でも、既定のコンテナから外のサイトに届いた。
- 速さは、README が Apple M5 で測った 23 ms（起動から最初の結果まで）に対し、手元の Intel Xeon（linux/amd64）では 59〜75 ms だった。スナップショットからの復元も、README の 2〜3 ms に対し 8〜10 ms だった。計算の遅さ（README は 7〜38 倍）と JIT の効果は、測っていない。
- ゲストの CPU はエミュレートした arm64 なので、OCI イメージは linux/arm64 版が要る。カーネルは GPL-2.0-only なので、自分で動かす分には問題ないが、バイナリを配るときは注意が要る、と README が書く。

| 項目 | 内容 |
| --- | --- |
| 出典 | [goccy/go-linux](https://github.com/goccy/go-linux) |
| 著者・発行元 | goccy（LICENSE の著作権表示は Masaaki Goshima） |
| 公開日 | リポジトリの作成は 2026-11-30。最初の機能の PR（#1）と v0.1.0 は 2026-12-09 |
| 照合した版 | `main` の `90e8e0d`（2026-12-09 21:25 JST）。タグは v0.1.1 |
| 照合日 | 2026-12-10 |
| 照合した範囲 | README の全文、THIRD-PARTY.md、`go.mod`、`linux.go` の `Config`・`NetworkConfig`・`CPUConfig`・`SystemConfig`・`Limits`、`net/net.go`、`internal/netrule/`、`internal/egress/`、`internal/hostfs/dir.go`、`snapshot.go`、`engine/engine.go` と `engine/daemon.go`、`oci/` の `ErrPlatform`、`internal/jit/verify.go`、`cmd/golinux/`、`.github/workflows/ci.yml`。手元（linux/amd64、Go 1.27.3）で、最小のプログラムでの起動、ゼロ値と許可ありの通信、ホストのディレクトリのマウント、スナップショットの復元、OCI イメージでの起動、`golinux dockerd` を実行した。ネットワークの規則とマウントのテストを実行した |
| この資料を根拠にした Issue | なし |

| 略称 | 資料 | 種別 |
| --- | --- | --- |
| README | [README.md](https://github.com/goccy/go-linux/blob/90e8e0d7f21ad4b5a69553bed0dff5f93c4a5e42/README.md) | 全体の説明、docker との対応表、速さとライセンス |
| THIRD-PARTY | [THIRD-PARTY.md](https://github.com/goccy/go-linux/blob/90e8e0d7f21ad4b5a69553bed0dff5f93c4a5e42/THIRD-PARTY.md) | カーネルに含まれるもの、そのライセンス、対応するソースの場所 |
| Config | [linux.go](https://github.com/goccy/go-linux/blob/90e8e0d7f21ad4b5a69553bed0dff5f93c4a5e42/linux.go) | マシンに何を許すかの設定 |
| engine | [engine/engine.go](https://github.com/goccy/go-linux/blob/90e8e0d7f21ad4b5a69553bed0dff5f93c4a5e42/engine/engine.go) | Docker Engine API の実装と、その通信の既定値 |
| snapshot | [snapshot.go](https://github.com/goccy/go-linux/blob/90e8e0d7f21ad4b5a69553bed0dff5f93c4a5e42/snapshot.go) | 動いているマシンの保存と復元 |
| hostfs | [internal/hostfs/dir.go](https://github.com/goccy/go-linux/blob/90e8e0d7f21ad4b5a69553bed0dff5f93c4a5e42/internal/hostfs/dir.go) | ホストのディレクトリをゲストに見せる仕組み |
| jit | [internal/jit/verify.go](https://github.com/goccy/go-linux/blob/90e8e0d7f21ad4b5a69553bed0dff5f93c4a5e42/internal/jit/verify.go) | JIT が生成した機械語の検査 |

## 中心の主張

**Linux のマシンを、ライブラリの呼び出し 1 つで、何も入れていないホストの上に立てられる。そのマシンは、Go の側が `Config` で渡したもの以外、ホストに届かない。** README は、Docker、gVisor、Firecracker と比べる表で、ホストに要るもの（デーモン、root、KVM）、隔離の仕方、ゲストの CPU を並べる。go-linux は、ホストに何も要らない代わりに、ゲストの CPU をエミュレートするので計算が遅い、という位置づけである。

## 仕組み

- **カーネル：** unkernel が作った Linux（v7.3.8 にパッチを当てたもの）と、その initramfs の BusyBox を、wasm2go で Go に変換した `github.com/goccy/linuxwasm2go` v0.1.0 である。go-linux の依存は、この 1 つだけである（THIRD-PARTY、`go.mod`）。
- **ゲストの CPU：** unkernel のカーネルは、kwemu という、カーネルの中でエミュレートする 64 ビット ARM の CPU でゲストのプログラムを動かす。そのため、ホストが amd64 でも、ゲストは `Linux aarch64` と答える（README）。手元の linux/amd64 でもそうなった。
- **ホストの Go 関数をゲストのプロセスにする：** `linux.Program` は、ホストの Go 関数を、ゲストからは普通の実行ファイルに見せる。その関数はホストの速さで動く。README は、Go で書かれたインタプリタを、エミュレートした CPU を通さずにゲストで動かす使い方を挙げる。
- **スナップショット：** `vm.Snapshot` は、動いているマシンをプロセスごと保存し、`linux.Restore` は、それを新しいマシンで続ける。外にあるもの（イメージ、マウント）は保存されず、復元のときの `Config` で渡し直す。ネットワークは、保存したマシンがネットワークを持っていたときだけ、復元したマシンに許せる（snapshot）。

## 既定で何も許さない Config

`Config` のゼロ値は、自分の外で何もできないマシンである。フィールドごとに、1 つずつ渡す（README、Config）。

| フィールド | マシンが得るもの | 照合の結果 |
| --- | --- | --- |
| `Image` | ルートファイルシステム。配布イメージか OCI イメージ。無ければ基本のシステムで起動する | 手元で、無しと `alpine:3.22` の両方で起動した |
| `Mounts` | ホストのディレクトリ、または `io/fs` のファイルシステム。読み取り専用にもできる | 手元で、マウントの外のファイルを `..` でも、外を指すシンボリックリンクでも読めなかった。hostfs は、すべてのアクセスを `os.Root` に通し、シンボリックリンクはここではたどらない、と書く |
| `Network` | 届いてよい宛先。`net.Allow`、`net.Deny`、規則で決まらないものを判定する Go 関数 `Permit` | `NetworkConfig` のコメントは、既定で拒否し、合う `Deny` が常に勝ち、どの `Allow` にも合わないものは拒否する、と書く。手元で、ゼロ値ではゲストのネットワークインターフェースが `lo` だけで、IP への接続は「Network unreachable」、名前は「bad address」になった。`example.com:80` だけを許すと、`example.com` には応答があり、`example.org` は名前解決できなかった |
| `Programs` | ゲストのプロセスとして動くホストの Go 関数 | コードのコメントまで。動かしていない |
| `Process` | プログラムの環境変数、作業ディレクトリ、ユーザー | コメントは、ホストの環境変数は渡さない、と書く。手元で、ゲストの環境変数は 7 つ（`HOME`、`USER`、`PATH` など）で、ホストにも同名のものがある 6 つは、どれも値が違った。ホストにだけ置いた変数は、ゲストに現れなかった |
| `Limits` | メモリ、`Exec` の時間と出力量、同時に動くホストのプログラムの数 | コードのコメントまで |
| `CPU.JIT` | ゲストのよく使うコードを、ホストの機械語にコンパイルする。既定はオフ | コメントは、arm64 の Linux と macOS で効く、と書く。`internal/jit/exec_other.go` は、それ以外の環境では使えない、とする。手元の amd64 では使えない |
| `System.RandomizeAddresses` | ゲストのプロセスの ASLR。既定はオフ | コメントは、オフにすると起動と `Exec` が 4 分の 1 ほど速くなる代わりに、ゲストのプログラムの入力からの攻撃への守りが減る、と書く。sandbox としての守りは、どちらでも変わらない、とも書く |

名前解決について、`internal/egress` は、規則が許す名前だけをホストのリゾルバに問い合わせ、ゲストには、ホストが解決したアドレスを渡す、と書く。判定したときと接続するときで、名前の解決先が変わらないようにするためである。

## Docker との互換

- **OCI イメージ：** `oci.Pull`、`oci.Load` で読み、`golinux save`（`oci.Image.WriteTo`）で 1 ファイルにして、`//go:embed` と `oci.Read` でプログラムに埋め込める。README は、`CGO_ENABLED=0` でビルドすると、カーネルと 8.6 MB のイメージを含む 75 MB の 1 ファイルになる、と書く。手元でビルドした最小のプログラムは、イメージ無しで、strip 前が約 92 MB、strip 後が約 60 MB だった。条件が違うので、README の数字とは比べていない。
- **arm64 のみ：** イメージに linux/arm64 版が無ければ、`oci.ErrPlatform` で拒む（`oci/cache.go`、`oci/oci.go`）。手元で見た `golinux dockerd` の pull の応答も「(linux/arm64)」と書いていた。amd64 だけのイメージを拒むことは、試していない。
- **コマンドライン：** `golinux` は `run`、`pull`、`save`、`images`、`rmi`、`dockerd`、`console`、`version` を持つ。`run` は、`--allow` で宛先を挙げない限りネットワークを持たず、公開するポートは、指定が無ければ 127.0.0.1 で待ち受ける（README）。
- **Docker Engine API：** `engine` パッケージと `golinux dockerd` が、Docker Engine API を提供する。対応するのは、イメージ、コンテナ、exec、`docker cp`、名前で互いを見つけるネットワークで、イメージのビルド、ボリューム、イベントは「not found」を返す（README、engine）。手元で `golinux dockerd` を 127.0.0.1 で立て、`curl` で `_ping`、`version`、pull、コンテナの作成と起動、ログの取得を行い、alpine で `uname -sm` が `Linux aarch64` を返すことを確かめた。`/build` は 404 だった。`docker` コマンドと testcontainers-go は、手元に無いので試していない。
- **`engine` の通信の既定：** `engine.Options.Network` が nil なら、`net.AllowAll()` になる（`engine/engine.go` の `outside()`）。コメントは、docker の既定のネットワークのコンテナと同じだ、と書く。手元で、既定のまま起動したコンテナには `eth0` があり、`example.com` と `example.org` の両方に応答があった。

## 速さと JIT

README は、Apple M5（arm64）で測った値を載せる。

| 項目 | README（Apple M5） | 手元（Intel Xeon、linux/amd64、3 回） |
| --- | ---: | ---: |
| 基本のシステムで、起動から最初のプログラムの結果まで | 23 ms | 59〜75 ms |
| OCI イメージで、起動から最初のプログラムの結果まで | 50 ms | 115 ms（1 回、`alpine:3.22`） |
| スナップショットの復元から最初のプログラムの結果まで | 2〜3 ms | 復元そのものが 8〜10 ms、復元と `Exec` で 11〜13 ms |
| 1 回の `Exec` | 0.9 ms | 2 回目の `Exec` が 1.5〜3.0 ms |

手元の値は、README と CPU も測り方も違うので、README の数字の再現ではない。起動が速い、という向きは一致した。

- **計算の遅さ：** README は、ゲストの Perl のプログラムが、ホストの `Program` で動かした同じプログラムの 7〜38 倍かかった、と書く。測っていない。
- **JIT：** 既定はオフで、arm64 のホストでだけ効く。README は、シェルのループが 2.1 倍、`sort` が 1.7 倍、`sha256sum` が 6 倍速くなった、と書く。オフにする理由として、実行できるメモリをプロセスに割り当て、ゲストが選んだコードをコンパイルするからだ、と書く。生成した機械語は、実行する前に `internal/jit/verify.go` の `verify()` が検査する。コメントは、命令がコンパイラの出す形だけか、分岐がコードの中に収まるか、メモリのアクセスがゲストのメモリの中に収まるか、ループが必ず戻るか、を見る、と書く。検査が漏れなく守りになっているかは、確かめていない。効果も測っていない。

## ライセンス

- go-linux 自身は MIT である。
- 動かすカーネル（`linuxwasm2go`）は、Linux と BusyBox をもとにしているので、全体が GPL-2.0-only である。go-linux でビルドしたプログラムは、どれもこれを含む（README、THIRD-PARTY）。
- README は、自分で動かす分には条件がかからない（GPL-2.0 には、AGPL と違ってネットワーク越しの利用の条項が無い）、バイナリを配るときは対応するソースの提供を含む GPL-2.0 の条件がかかり、一緒にリンクした残りの部分にも及びうる、と書く。配る前にライセンスの助言を受けるよう勧め、これは法的な助言ではない、と書く。THIRD-PARTY は、対応するソースの場所を、ビルドした版ごとに挙げる。

## 自分たちへの示唆（未採用）

ここから先は資料の照合ではなく、手元の関心との照らし合わせである。検証した判断ではない。

- **「何も渡さない」から始める sandbox を、ライブラリ 1 つで作れる。** [oxc-factory](oxc-factory.md) は、エージェントが認証情報の無い sandbox で作業し、GitHub への書き込みは外の Workflow が行う設計を整理した。oxc-factory では、sandbox の中からトークンが見えないことは確かめていない。[Docker Sandboxes での検証](../knowledge/agent-in-docker-sandboxes.md) は、宛先ごとの許可と、ログインのトークンを VM の外に置くことを確かめた。[Anthropic のゼロトラストの手引き](zero-trust-for-ai-agents-anthropic.md) は、禁止は指示ではなく権限で行う、と書く。go-linux は、これらと同じ「既定で何も許さず、必要なものだけ足す」を、Go のプロセスの中で、ホストに何も入れずにできる形である。
- **ただし、入口によって既定が違う。** ライブラリの `linux.Config` は既定で何も許さないが、Docker Engine API の `engine` は既定ですべての宛先を許す。docker との互換のためにそうしているが、閉じ込める用途で Docker 互換の入口を使うと、許可を書き忘れると外に出られる。使うなら、`engine.Options.Network` を空の `NetworkConfig`（規則無し）にする、といった明示が要る。
- **Docker に頼るテストを、Docker の無い CI で動かせる。** testcontainers のように docker のデーモンに話すライブラリは、`engine.Listen` を自分のプロセスで立て、`DOCKER_HOST` を向ければ、デーモン無しで動く、と README は書く。ただし、testcontainers の後片付けのコンテナ（Ryuk）は docker 自身のソケットが要るので、無効にする必要がある、とも書く。イメージのビルドはできないので、`docker build` を使うテストは置き換えられない。手元では、Engine API を `curl` で叩いたところまでで、testcontainers-go は試していない。
- **TypeScript の private の TS プロジェクトから使うには、Go のプロセスを挟む。** go-linux は Go のライブラリなので、TypeScript から直接は呼べない。[emulate](emulate.md) の頁で見たように、private の TS プロジェクトは自作のハーネスである。挟む形は 2 つ考えられる。1 つは、`golinux dockerd` を立てて、Docker Engine API を TypeScript から叩く。もう 1 つは、`Config` を細かく渡せる小さな Go のサーバーを書く。前者は上の既定の違いに注意が要り、後者は作る手間がかかる。
- **代償：** 計算はエミュレートなので遅い。arm64 のイメージしか動かない。バイナリを配るなら GPL-2.0 の確認が要る。依存する `linuxwasm2go` のモジュールは大きく、手元のモジュールキャッシュでは約 480 MB あった。agent の sandbox として使うなら、agent がゲストの中で重い計算（ビルド、テスト）をする用途では、遅さが効くと考えられる。これは推測で、測っていない。

## 照合の結果

- **文書とコードが一致したもの：** `Config` のゼロ値ではホストに届かないこと、外に出る道が `Mounts`・`Network`・`Programs` の 3 つであること、ネットワークが既定で拒否であること、ホストのディレクトリを `..` やシンボリックリンクで出られないこと、ホストの環境変数を渡さないこと、OCI イメージが linux/arm64 に限られること、JIT が arm64 のホストに限られること、`engine` がイメージのビルドを持たないこと、カーネルが GPL-2.0-only であること。
- **手元で実行して確かめたもの：** 最小のプログラムでマシンが起動し、`uname -sm` が `Linux aarch64` を返すこと。ゼロ値で外への通信と名前解決ができないこと。許した宛先だけに届くこと。マウントしたディレクトリの外を読めないこと。OCI イメージ（`alpine:3.22`）での起動。スナップショットからの復元。`golinux dockerd` で Docker Engine API の一部（ping、version、pull、作成、起動、ログ）が動くこと。**`engine` の既定では、コンテナから外のサイトに届くこと。** ネットワークの規則とマウントのテスト（`TestMachineHasNoNetworkByDefault`、`TestNetworkPolicyDecidesWhatTheGuestReaches`、`TestHostDirMountKeepsTheGuestInsideTheDirectory` など）が通ること。
- **README と違ったもの：** 無し。速さの数字は、測った環境が違うので比べていない。
- **未照合：** README の速さの数字（23 ms、50 ms、2〜3 ms、0.9 ms、redis の約 160 ms、PostgreSQL の初回約 8 秒、スナップショットの復元から PostgreSQL が接続を受けるまでの 46 ms）。計算が 7〜38 倍遅いこと。JIT の効果（1.7〜6 倍）と、`verify()` の検査が正しいこと。イメージを埋め込んだ 1 ファイルが 75 MB であること。`docker` コマンドと testcontainers-go が、そのまま動くこと。amd64 だけのイメージを拒むこと。macOS での動き。ゲストのメモリが、ガードページつきの予約領域に閉じ込められること。`Programs` の動き。第三者による安全性の評価。

## 照合の手順

1. 版を固定する：`gh api repos/goccy/go-linux/commits/main --jq .sha`。`90e8e0d7f21ad4b5a69553bed0dff5f93c4a5e42` であることを確かめる。
2. リポジトリの作成日を読む：`gh api repos/goccy/go-linux --jq .created_at`
3. README の全文と THIRD-PARTY.md を読む。
4. 許可の既定を読む：`linux.go` の `Config`（37 行目〜）と `NetworkConfig`（106 行目〜）。ホストの環境変数を渡さないこと：`ProcessConfig`（147 行目〜）。
5. ホストのディレクトリの閉じ込めを読む：`internal/hostfs/dir.go` の冒頭のコメント。
6. `engine` の通信の既定を読む：`engine/engine.go` の `Options.Network`（50 行目〜）と `outside()`（264 行目〜）。
7. 復元のときの制限を読む：`snapshot.go` の `Restore`（125 行目〜）のコメント。
8. 実行する（Go 1.25.12 以降）：別のディレクトリで `go mod init` し、`go get github.com/goccy/go-linux@90e8e0d7f21ad4b5a69553bed0dff5f93c4a5e42`。README の Synopsis の最初の例（`linux.New(linux.Config{})` と `vm.Exec(ctx, "sh", "-c", "uname -sm && echo hello")`）を、`time.Now()` で挟んで動かす。
9. 通信を試す：ゼロ値のマシンで `ip addr`、`wget http://1.1.1.1/`、`wget http://example.com/`。次に `Network: linux.NetworkConfig{Allow: []*net.AllowPolicy{net.Allow("example.com").Port(80)}}` で、`example.com` と `example.org` を試す。
10. マウントを試す：ホストのディレクトリに、外を指すシンボリックリンクと、外のファイルを置く。`linux.OpenHostDir` で `Mounts` に渡し、ゲストから `../`、シンボリックリンク、`../../../../etc/hostname` を読む。
11. Docker Engine API を試す：`golinux dockerd -H tcp://127.0.0.1:23751` を立て、`curl` で `_ping`、`version`、`images/create`、`containers/create`、`start`、`logs`、`/build` を叩く。コンテナの中で `wget http://example.org/` を実行し、外に届くかを見る。
12. テストを実行する：`go test -count=1 -run 'Network|Mount|HostDir|Deny|Allow' .` と `go test ./internal/netrule/`

## 関連する頁

| 頁 | 関係 |
| --- | --- |
| [oxc-factory](oxc-factory.md) | エージェントに認証情報を持たせない sandbox の設計。go-linux は、その sandbox をライブラリで作る候補になる |
| [Docker Sandboxes で agent を動かす検証](../knowledge/agent-in-docker-sandboxes.md) | 宛先ごとの通信の許可と、トークンを VM の外に置くことを手元で確かめた頁。go-linux の「既定で何も許さない」と同じ向きである |
| [apple/container の通常の container で agent を動かす検証](../knowledge/agent-in-apple-container.md) | ホストで触れられるのをマウントした worktree だけにする検証。go-linux のホストのディレクトリのマウントも、マウントの外には出られない |
| [Anthropic「Zero Trust for AI agents」](zero-trust-for-ai-agents-anthropic.md) | 禁止は指示ではなく権限で行う、という原則。`Config` のゼロ値は、それを権限の側で作った形である |
| [vercel-labs/emulate](emulate.md) | 外部 API を手元に立てて、通信を止めた sandbox でテストする考え方。外に出さずに依存を用意する点で、go-linux と組み合わせられる |

## 見直す条件

- 1.0 が出たとき、または `Config` や `engine` の通信の既定が変わったとき。
- Windows ホストへの対応（PR #14）が入ったとき。
- TypeScript から使える入口（Docker Engine API 以外）ができたとき。
- 自分たちで、agent の sandbox や CI のテストに試したとき。
