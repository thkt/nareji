# AWS Continuum for agents：マルチクラウドで動く agent を発見し、権限の超過を示す、という発表（2026-12）

Publickey の速報をきっかけに、AWS の公式発表を読んで照合した。企業内の「野良」（未登録）の agent を自動で見つけ、権限や構成を棚卸しする機能の、gated preview である。手元では動かしていない。自分たちが採用した判断ではない。

## TL;DR

- AWS Continuum の一機能として、AWS・Microsoft Azure・Google Cloud 上の agent を発見し、意図した仕事を超えるアクセスを示す、と公式は書く。開発者側のタグ付けや登録、コード変更は不要だとする。
- 発見した各 agent について、identity、権限、モデル、ツールと、その根拠を示す。AWS 上のものは Agent Registry へ載せる、と書くが、公式どうしで対象の書きぶりが違う。
- Publickey が Continuum の機能として挙げる AWS Greenlight は、読んだ公式の Continuum 発表では確認できなかった。Greenlight は別発表として存在する。
- 検出の仕組みの詳細、対応する agent の種別、誤検知の割合は、公式にも書かれていない。照合日は 2026-12-03。

| 項目 | 内容 |
| --- | --- |
| 出典 | 照合の主対象は、[Introducing AWS Continuum for agents (Gated Preview)](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-continuum-for-agents-gated-preview/)（What's New）、[AWS Continuum now provides end-to-end security for AI agents and software at machine speed](https://www.aboutamazon.com/news/aws/aws-continuum-end-to-end-security-ai-agents)（Amazon News、Chet Kapoor）、[AWS is making a higher standard of security possible](https://aws.amazon.com/blogs/aws/aws-is-making-a-higher-standard-of-security-possible/)（AWS News Blog、Dr. Matt Wood）。きっかけは [Publickey の速報](https://www.publickey1.jp/blog/26/aiawsazuregoogle_cloudaiaws_continuum_for_agents.html) |
| 著者・発行元 | 公式は AWS / Amazon。速報は Publickey |
| 公開日 | What's New と Amazon News、AWS News Blog は 2026-12-01 と記す。Publickey の掲載日は 2026-12-03 |
| 照合日 | 2026-12-03 |
| 照合した範囲 | 上に挙げた公式 3 頁と Publickey の本文の全部。製品ページ https://aws.amazon.com/continuum/ は、gated preview の一文があることだけ確認し、全文は追っていない。サインアップ頁とプレビューの実画面は見ていない |
| この資料を根拠にした変更 | なし |

## 中心の主張

**企業内でどの agent が動いているか、何を想定し、実際に何へアクセスできるかを、セキュリティチームが把握できるようにする。** Amazon News は、開発者が数分で agent を置き、登録も審査もガードレールも経ない「shadow agents」が、既存のセキュリティツールから見えない、と問題を置く。答えたい問いは 3 つである。何が動いているか、それぞれは何をする想定か、実際に何ができるか。

## 考え方と根拠

| 考え方 | 資料の記述 | 照合の結果 |
| --- | --- | --- |
| マルチクラウドで、未登録の agent も含めて発見する | What's New は、AWS・Azure・Google Cloud で動き、誰も登録していない shadow agents も含めて見つける、と書く。News Blog も、AWS Agent Registry のような中央の登録に載っていないものを含む、と書く | 公式 3 頁で一致する。検出のアルゴリズムや対応フレームワークの一覧は、どの公式頁にも無い（未照合） |
| 開発者側のタグ付け、登録、コード変更は不要 | What's New の記述である | What's New で確認した。Amazon News と News Blog には、同じ一文は無い |
| 読み取り専用で、センサーのインストールは不要 | News Blog の記述である | News Blog で確認した。What's New と Amazon News には、この一文は無い |
| 発見の手がかりは、コード、仮想マシン、データソースである | Amazon News は、コードを読み、構築先の仮想マシンを検出し、つながっているデータソースを識別する、と書く | Amazon News で確認した。What's New と News Blog には、この内訳は無い。どのように agent と通常のアプリを切り分けるかは、書かれていない（未照合） |
| 各 agent の identity、権限、モデル、ツールと根拠を示す | What's New は、identity、permissions、models、tools と、それぞれの根拠を示す、と書く。News Blog は、model、framework、tools、identity を記録する、と書く。Amazon News は、使っているモデルとフレームワーク、会社データへの権限を分析する、と書く | 公式は揃って、構成と権限を見せる、と述べる。項目の列挙は頁ごとに少し違う。根拠（evidence）という言葉は What's New にある |
| 意図した範囲からのずれと、過剰な権限を示す | What's New は、intended job を超えるアクセスを flag する、と書く。Amazon News は、当初の範囲からずれているか、範囲が要する以上のアクセスを持っていないかを見られる、と書く | 公式 2 頁で確認した。「設計目的を分析する」という Publickey の言い方は、公式の「intended job / original scope」に近い。分析の基準や、人の確認なしに権限を削るかは、書かれていない（未照合） |
| AWS 上の agent は Agent Registry に載せる | What's New は、Amazon EKS 上の agent を、Amazon Bedrock AgentCore の機能である AWS Agent Registry に公開し、所有者が claim できるようにする、と書く。Amazon News は、AWS 上の agent を顧客の agent registry に自動で追加し、アクセスポリシー、prompt protection、AWS のガバナンスツールにつなぐ、と書く | 公式どうしで対象が違う。What's New は EKS に限定し、Amazon News は AWS 上と広く書く。registry 追加のあとのポリシーや prompt protection は、Amazon News だけである。Publickey の「Agent Registry への自動登録」「プロンプト保護（Prompt Protection）」「ガバナンスツールとの連携」は、Amazon News の記述と向きが合う |
| AWS Greenlight でポリシー作成を支援する | Publickey だけが、Continuum の機能として挙げる | 読んだ公式の Continuum 発表 3 頁には、Greenlight という名前は出ない。Amazon News の関連として、2026-12-01 に Greenlight の別記事があることは確認した。Continuum for agents の一部か、別製品かは、この照合では未照合 |
| 提供形態は gated preview で、リージョンは限られる | What's New は、US East (N. Virginia)、US West (Oregon)、Europe (Frankfurt)、Europe (Ireland) での gated preview だ、と書く。Amazon News は、新しい Continuum の機能は preview で利用できる、と書く | What's New でリージョンを確認した。Publickey は「プレビュー公開」とだけ書き、gated やリージョンは書いていない |
| Continuum には、agent 以外の機能も同時に発表された | Amazon News は、software supply chain（悪意ある OSS パッケージ、agent skills、MCP サーバーの検知と遮断）と、threats（本番への攻撃の発見・優先・対応）も発表した、と書く。News Blog も同趣旨である | 公式で確認した。この頁の対象は for agents に限る。supply chain と threats の数字や手順は、ここでは追っていない |

## 限界

- **著者は、機能の提供元である。** 発見率、誤検知、権限判定の精度を、第三者が測った結果は示されていない。
- **検出の中身が、ほとんど書かれていない。** どのフレームワークや実行形態を agent とみなすか、コンテナや serverless の通常アプリとどう区別するかは、公式にも無い。
- **公式どうしで、Registry の対象が一致しない。** EKS 限定か、AWS 上全般かは、この照合では決められない。
- **Publickey の Greenlight への言及は、公式の Continuum 発表では確認できなかった。**
- **プレビューの実体は見ていない。** サインアップ条件、画面、出力の例は未照合である。
- **private の TS プロジェクトや手元のハーネスとは、直接はつながらない。** 企業のセキュリティチーム向けの棚卸しであり、評価ハーネスの設計判断ではない。

## 照合の結果

- **照合した主張：** マルチクラウドでの発見、未登録（shadow）の対象、構成と権限の提示、過剰アクセスの指摘、gated preview、What's New の 4 リージョンは、公式で確認した。
- **公式どうしで食い違うもの：** Agent Registry へ載せる対象（EKS のみか、AWS 上か）。
- **Publickey にあって公式で確認できなかったもの：** AWS Greenlight を Continuum for agents の機能とする記述。
- **確かめていないもの：** 検出の実装、対応エージェントの種別、精度、プレビューの利用条件。

## 照合の手順

1. Publickey の本文を取得する：https://www.publickey1.jp/blog/26/aiawsazuregoogle_cloudaiaws_continuum_for_agents.html
2. 公式の What's New、Amazon News、AWS News Blog の当該頁を取得し、主張ごとに突き合わせる。
3. 製品ページ https://aws.amazon.com/continuum/ で、Continuum for agents が Gated Preview と書いてあることだけ確認する。

## 見直す条件

- プレビューが一般提供になったとき、または公式が検出対象や Registry の範囲を書き分けたとき。頁の対象範囲を更新する。
- Greenlight と Continuum の関係を、公式が一文で説明したとき。未照合を解消する。
