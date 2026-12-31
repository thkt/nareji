# AWS Project C2：agent が意図を割り出し、自動推論でまれな並発バグを見つける、という発表（2026-12）

Publickey の速報をきっかけに、AWS の公式発表を読んで照合した。Project Code Confidence（Project C2）は、agent と自動推論を組み合わせ、人が読むだけでは見つけにくい並発や分散のバグを探す手法・サービスの発表である。手元では動かしていない。自分たちが採用した判断ではない。

## TL;DR

- 公式の中心は、最先端のモデルだけに頼るレビューでは、起こりうる実行順を数え切れない、という観察である。agent がコードと文書から「本来どう動くべきか」を割り出し、自動推論（公式は Lean の定理証明器を例に挙げる）で実装とのずれを探す。
- ずれが出たとき、意図の理解が間違っている場合と、実装のバグである場合がある、と公式は書く。バグとみなす前に、実装に対する再現テストを書き、修正案を試し、修正の正しさを証明することもある、とする。
- Publickey がキーノートの発言として書く「Lean で仕様を書き、有界モデル検査（幅優先）でコードとの一致を証明する」は、読んだ公式の文章では同じ語では確認できなかった。公式は「すべての順序を試すのではなく、起こりうることを証明する」とも書く。有界検査と、範囲を超えた証明を同一視しない方がよい。
- AWS は、22 の広く使われるオープンソースで 800 件を超えるバグを見つけ、メンテナに修正を共有した、と自社で報告する。社内では Amazon Aurora、Amazon DynamoDB、Amazon EBS に適用している、と書く。Publickey の「Amazon EC2」と「過去 1 カ月で発見し修正」は、公式の文章と一致しない。照合日は 2026-12-03。

| 項目 | 内容 |
| --- | --- |
| 出典 | 照合の主対象は、[Project C2: new AWS technique spots the rare bugs the most advanced models miss](https://www.aboutamazon.com/news/aws/aws-project-c2-finds-bugs-ai-models-miss)（Amazon News、Marc Brooker と Soonho Kong、掲載日 2026-11-30）と、製品頁 [Find Hidden Bugs with Project C2](https://aws.amazon.com/ai/agentic-ai/c2/)。きっかけは [Publickey の速報](https://www.publickey1.jp/blog/26/awsproject_c2ailean.html)（掲載日 2026-12-01）。日本語訳の [AWS ブログ](https://aws.amazon.com/jp/blogs/news/aws-project-c2-finds-bugs-ai-models-miss/) は、Amazon News の翻訳である旨が書かれていることを確認し、突き合わせには使っていない |
| 著者・発行元 | 公式は AWS（Brooker、Kong）。速報は Publickey |
| 公開日 | Amazon News は 2026-11-30。Publickey は 2026-12-01。re:Invent 2026（ラスベガス、11 月 30 日から）のデベロッパーキーノートでの発表、と Publickey は書く |
| 照合日 | 2026-12-03 |
| 照合した範囲 | Amazon News の本文全部、製品頁の本文全部、Publickey の本文全部。キーノートの動画や公式の文字起こしは見ていない。サインアップ頁と、見つかったとするバグの再現一式は見ていない |
| この資料を根拠にした変更 | なし |

## 中心の主張

**モデルの判断や既知パターンの検査だけでは、まれな実行順のバグは取り切れない。意図を形式化し、自動推論で実装と突き合わせる。** Amazon News は、分散・並発・マルチスレッドはトランプの切れ目のように順序が多く、Paxos の 3 台だけの合意でも 1 ラウンドで 9 万通りを超える、と例える。最先端のモデルでも、変数と順序が多すぎて診断と修正ができない、という経験を書く。

## 考え方と根拠

| 考え方 | 資料の記述 | 照合の結果 |
| --- | --- | --- |
| 名前は Project Code Confidence（Project C2）である | Amazon News の takeaway と本文、製品頁、Publickey が一致する | 公式と速報で確認した |
| 手法の呼称は Neurosymbolic AI である | 製品頁は、複雑なコードベースの奥のバグを探すために AWS が作った Neurosymbolic AI だ、と書く。Publickey も同社の呼び方だとする。Amazon News の本文は、agentic AI と automated reasoning の組み合わせ、と書く | 製品頁と Publickey で確認した。Amazon News の本文はこの語を使わない |
| agent は、コード、文書の約束、この種の製品への期待から、本来の動きを割り出す | Amazon News は、コードと補助文書を読んで、システムが何をすべきかの理解を作る、と書く。Publickey はキーノートの発言として、コード自体、ドキュメントの約束、顧客の期待から割り出す、と書く | 公式で「コードと文書から意図を取る」までは確認した。「顧客の期待」は Publickey の引用にあり、公式文章では未確認（キーノートの映像は未照合） |
| 形式化に Lean を使う | Amazon News は、ニューラルモデルと、Lean の定理証明器のような数学的な道具を組み合わせる、と書く。Publickey は、なすべき挙動を Lean のプログラムとして書く、とキーノートを引用する | Lean を使う、という点は公式で確認した。生成物が「仕様のプログラム」なのか「証明」なのか、実装言語からどう対応付けるかは、公式に手順が無い（未照合） |
| 検査は有界モデル検査（幅優先）である | Publickey だけが、キーノートの発言として、bounded model checking を一種の breadth-first search だとし、Lean のプログラムと実際のコードが同じ挙動をするかの証明に使う、と書く | 読んだ公式 2 頁に、bounded model checking という語は無い。Amazon News は、すべての順序を試すのではなく、あらゆる順序で何が起きるかを示す、モデルが書いた証明を作る、と書く。一方で、何百万、何十億の場合を調べる、とも書く。製品頁は、何百万通りもの事象の順序を automatic reasoning が調べる、と書く。有界検査なのか、範囲を決めない証明なのかは、公式の文章だけでは切り分けられない（未照合）。有界検査が通っても、決めた範囲の外までは言えない、という整理は、[choosing-verifiers-by-failure-mode.md](../notes/choosing-verifiers-by-failure-mode.md) にある |
| ずれは、意図の誤りか、実装のバグである | Amazon News は、実装と意図の不一致は、意図が間違っていて立て直すか、本物のバグか、のどちらかだ、と書く。Publickey も、コードのバグだけでなく、仕様や agent の理解のバグがありうる、と書く | 公式と速報で向きが合う。検証が通っても、意図が正しいかは別問題だ、という整理は [formal-verification-intent-poteto.md](formal-verification-intent-poteto.md) と [lean-proofs-in-products.md](../knowledge/lean-proofs-in-products.md) にある。C2 自身が、意図側を疑ってループする、と書いている点が、その整理と重なる |
| バグとみなす前に、実装に対する再現テストを書く | Amazon News は、本物の実装でそのバグを起こすテストを作り、誤解ではないことを示す、と書く。その後、重大さを評価し、修正を作り、試し、修正の正しさを証明することもある、とする。製品頁は、すべてのバグに、自分で再現できるテストが付く、と書く。Publickey も、テストで存在を実証し、修正案を確かめる、とキーノートを引用する | 公式で確認した。仕様とコードをテストで機械的につなぐ、という向きは、[choosing-verifiers-by-failure-mode.md](../notes/choosing-verifiers-by-failure-mode.md) が「ずれへの対策」として書いたことと重なる。効果は、ここでも未検証である |
| いま対象にするのは、並発バグが中心である | 製品頁は、Today, Project C2 covers concurrency bugs in popular programming languages、これからはほかの種類と手法も足す、と書く。Amazon News も、分散と、単一マシンのマルチスレッド・並発の両方で見つけている、とし、今後数か月でバグ発見から回帰テストまで、自動推論の手法を増やす、と書く | 公式で確認した。対応言語の一覧は無い（未照合） |
| 22 のオープンソースで 800 件を超えるバグを見つけ、修正を共有した | Amazon News の takeaway と本文の数字である。競合状態からスレッドセーフの問題までを含む、とし、放置すれば数ビットの損失からシステム停止までありうる、と書く。広く使われるインメモリ DB の耐久書き込みの再試行と、Raft 上の分散キーバリューストアの lease 処理（TOCTOU）を、匿名の例として説明する。Rust コミュニティで使われる性能プロファイリング用ライブラリで、ローカルのスレッドセーフのバグを 9 件見つけた、とも書く。Publickey は、データベースやストレージ 22 件に適用し、再現可能な約 800 件、と書く | 「22」「800 を超える」「メンテナに修正を共有」は公式で確認した。Publickey が対象をデータベースやストレージに限っている点は、公式の「popular open source projects」および Rust のプロファイリングライブラリの例とずれる。件数も再現手順も、第三者の追試は示されていない（未照合） |
| 社内では Aurora、DynamoDB、EBS に適用している | Amazon News は、Amazon Aurora、Amazon DynamoDB、Amazon Elastic Block Store (Amazon EBS) に適用してレジリエンスを高めている、と書く | 公式で確認した。Publickey の「Amazon EC2」と「過去 1 カ月で発見し修正した」は、公式の文章と一致しない |
| 「バグが無いことも証明できる」 | Publickey が Brooker 氏の発言として書く | 公式は、修正の正しさを証明することもある、と書く。システム全体にバグが無いことの証明だ、とは書いていない。Publickey の言い方は、公式より広い（キーノートの前後は未照合） |
| 提供は、限られた顧客向けである | Amazon News は、限られた数の顧客に開き、オンボードが進むにつれて広げる、と書く。製品頁は gated preview への招待を求める、と書く。専門知識は不要で、単一ライブラリから分散システムまで見られる、とする | 公式で確認した |
| まれなバグは、障害や失敗を扱うコードに集まりやすい | Amazon News の観察である。分散システムが価値を出すのは、その経路が実際に使われるときだ、と書く | 公式の観察として記録する。測定の方法や割合は書かれていない（未照合） |

## 既存の頁との関係

この頁は発表の照合であり、道具を採る判断ではない。向きが重なる既存の頁は、次のとおりである。

- 意図への一致と、意図の正しさは別である：[formal-verification-intent-poteto.md](formal-verification-intent-poteto.md)、[lean-proofs-in-products.md](../knowledge/lean-proofs-in-products.md)
- モデルとコードのずれ、検査の言語が実装と違うこと：[pstack-formal-verification.md](pstack-formal-verification.md)、[formal-methods-playbook-mizchi.md](formal-methods-playbook-mizchi.md)、[state-machine-check-in-app-language.md](../knowledge/state-machine-check-in-app-language.md)
- 入力数を決めずに性質を示す話：[state-machine-proof-in-lean-veil.md](../knowledge/state-machine-proof-in-lean-veil.md)
- 形式手法を、agent が回す検証器の候補と見る考察：[formal-methods-dst-fuzzing-as-verifiers.md](../notes/formal-methods-dst-fuzzing-as-verifiers.md)
- 壊れ方ごとの道具、有界検査の上限、ずれをテストでつなぐ、という考察：[choosing-verifiers-by-failure-mode.md](../notes/choosing-verifiers-by-failure-mode.md)

C2 が公式に書く「再現テストを書いてからバグとみなす」は、ずれへの機械的なつなぎの一例になりうる。一方、意図そのものを agent がコードと文書から作るため、誤った意図を証明で固める危険は、既存頁が繰り返し書いている。AWS もその危険を認め、意図側を疑うループを置いている。効果は、手元では測っていない。

## 限界

- **数字は、提供元の自己報告である。** 800 件超の定義、重複の除き方、重大さの内訳、修正が取り込まれたかは、示されていない。
- **キーノートの映像は見ていない。** Publickey の引用（有界モデル検査、EC2、バグが無いことの証明）は、公式文章と突き合わせた結果だけを書いた。
- **有界検査と証明の関係が、公式では切り分けられていない。** 手順の再現はできない。
- **対象言語と、入力の形（仕様の書き方、文書の量）は書かれていない。**
- **サービスは、限られた顧客向けである。** 手元で試せる状態ではない。

## 照合の結果

- **照合した主張：** 名称、agent と自動推論の組み合わせ、Lean への言及、意図と実装のずれには 2 通りあること、再現テストを書いてから修正すること、22 件で 800 超、社内の適用先が Aurora / DynamoDB / EBS であること、いまの中心が並発バグであること、gated な提供は、公式で確認した。
- **公式と速報が食い違うもの：** 社内の適用先（公式は EBS、Publickey は EC2）。800 件の対象をデータベースやストレージに限る言い方。過去 1 カ月で発見し修正、という期間。
- **公式文章では確認できなかったもの：** bounded model checking という語、顧客の期待を入力に含めること、「バグが無いことも証明できる」という言い方。
- **確かめていないもの：** 件数の内訳、再現一式、キーノートの発言の原文、プレビューの実体。

## 照合の手順

1. Publickey の本文を取得する：https://www.publickey1.jp/blog/26/awsproject_c2ailean.html
2. Amazon News の発表を取得する：https://www.aboutamazon.com/news/aws/aws-project-c2-finds-bugs-ai-models-miss
3. 製品頁を取得する：https://aws.amazon.com/ai/agentic-ai/c2/
4. 主張ごとに、公式の文章と速報を突き合わせ、一致・相違・公式に無い語を分ける。

## 見直す条件

- 公式が、Lean の生成物と有界検査・証明の関係を手順として書いたとき。未照合を更新する。
- 800 件超の内訳や、オープンソースへの修正の取り込みが、第三者から追える形で出たとき。
- プレビューの対象言語や入力の条件が公開されたとき。
