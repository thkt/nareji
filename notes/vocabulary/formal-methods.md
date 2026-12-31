# 形式手法、オートマトン、コンパイラの言葉

依頼とレビューの用語集のうち、形式手法、オートマトン、コンパイラのカードを置く。使い方とカードの型は [用語集の入口](../vocabulary-for-asking-agents.md) にある。カード本文は分割前の頁から移した。

## 形式手法・オートマトン・コンパイラなどの言葉（@infinterenders の一覧）

@infinterenders の投稿が、@poteto の 12 語の投稿を引用して挙げた語である。形式手法、オートマトン、コンパイラ、言語理論、抽象解釈、並行性の 6 つの分類に、29 語が並ぶ。投稿は語を列挙するだけで、定義は書いていない。結びの要旨は、エージェントへの指示の出し方はその人の考え方と基準を映す、こういう知識は役に立たないと思われがちだが計算機科学では最低限のものだ、というものである。原文は転載しない。

29 語のうち、上の @poteto の一覧と重なるのは linearizability だけである。カードは既存のものを使い、この節では繰り返さない。残り 28 語は、同じカードの型で書く。使う場面が今すぐ思い浮かばなくても、使う前に効果を断定はできない、という方針で、29 語すべてを残す。

各語の意味は、論文、公式資料、Wikipedia などの一次資料と照合してから平易な日本語で書いた。参照の欄にリンクを付ける。当てはめに自信が無いところは、断定せず未確認と書く。指示に入れたときの効果は未検証である。使ってみて、効き目や誤用をこの頁に追記する。確かめ方の案は、同じ依頼を、その語を入れた文と入れない文でエージェントに投げ、出力を比べることである。手元の private の TS プロジェクトの評価用リポジトリなどで比べられる。まだ試していない。

下の意味は一次資料に基づく照合者の説明である。身近な例と指示の例は照合者の説明であり、効果は測っていない。

| 語 | 意味（1行） |
| --- | --- |
| coinductive reasoning | 無限に続くものや「ずっと成り立つ」性質を、観察してよい形が閉じていることで示す考え方 |
| rely-guarantee reasoning | 並行する相手への仮定（rely）と、自分が相手へ約束する干渉（guarantee）を分けて書く方法 |
| logical relations | 二つの値が同じ型で関連するかを、型の組み立てに沿って定義する証明技法 |
| proof-carrying code | コードの作り手ではなく、一緒に届く証明を受け手が自分で確かめるやり方 |
| counterexample-guided abstraction refinement | 粗い模型の偽物の反例を手がかりに、模型だけを必要なだけ細かくする反復 |
| Büchi automata | 終わりのない実行を、「ある印が無限回現れるか」で受け入れるオートマトン |
| parity games | 無限に続く手番の勝敗を、いちばん大きい優先度の偶奇で決めるゲーム |
| modal mu-calculus | 「いつか」と「ずっと」を、不動点の最小と最大として重ねられる様相論理 |
| Myhill-Nerode equivalence | 続きの受け入れ方が同じ入力は、同じ状態にまとめてよい、という同値 |
| stuttering simulation | 見かけが変わらない有限の足踏みを許して、模型と実装の対応を見る関係 |
| sea-of-nodes IR | 計算の依存を先にグラフにし、命令をどのブロックに置くかは後で決める中間表現 |
| equality saturation | 同じだと分かった式を捨てずに溜め、あとからいちばん良い形を選ぶ最適化 |
| translation validation | 変換器のすべてを証明する代わりに、その回の変換結果が正しいことを確かめること |
| partial redundancy elimination | 一部の道でだけ重複している計算を、どの道でも高々1回になるよう移す最適化 |
| defunctionalization | 渡していた関数を、種類を表すデータと、それを実行する一つの関数に置き換えること |
| full abstraction | 観測で区別できることと、意味が違うことが、過不足なく一致すること |
| normalization by evaluation | 正規形を、構文の書き換えではなく、評価してから構文へ戻して得ること |
| algebraic effects | 効果の「何をするか」と「どう実現するか」を、演算とハンドラに分ける考え方 |
| Reynolds abstraction theorem | 型だけが分かっていれば、実装を見なくても成り立つ等式がある、という定理 |
| game semantics | プログラムの意味を、環境とのやり取りの遊びとして書く意味論 |
| Galois connections | 粗い側で安全なら元の側でも安全である、という対応を写像の組で固定すること |
| widening operators | 終わらない近似の列を、意図的に粗く飛ばして、有限回で止める演算 |
| octagon domains | 二つの変数の和や差の上限だけを追う、重さと精度の中間の抽象領域 |
| size-change termination | どの呼び出しの無限列でも、どれかの値が無限に小さくなるなら止まると見る原理 |
| linearizability | 並行に走る操作でも、ある1つの順番で原子的に起きたように見えること（既存のカードを参照） |
| hazard pointers | 今使っている番地を先に公開し、そこに載っているものは回収しない仕組み |
| dynamic partial-order reduction | 結果が変わらない順序の入れ替えを、実行を見ながら省いて調べる技法 |
| quorum intersection | どの二つの多数派（定足数）も、必ず一つは重なる、という条件 |
| FLP impossibility | 非同期で一つでも故障し得るなら、必ず決まる合意は決定的な手順では保証できない、という不可能性 |

### 形式手法

#### coinductive reasoning

- **場面：** 無限に続く列や、「これから先ずっと壊れない」といった性質は、小さいものから積み上げる普通の帰納法では捉えにくい。観測の側から「今の観察と、その先も同じ形で続くこと」で定義し、証明する考え方である。
- **言葉：** coinductive reasoning
- **要点：** **無限に続くものや「ずっと成り立つ」性質は、終わりから積み上げず、観察してよい形が閉じていることで示す。**
- **身近な例：**
  - 終わりのない配信が、どの時点でも「今の音と、その先の配信」に分けられること
  - 「この道はいつまでも行き止まりにならない」を、今いる場所の先も道が続いていることの繰り返しで言うこと
  - 流れ続けるログが、先頭の1行と残りの流れに分けられること
- **指示の例：** 「停止しない実行や無限の列についての性質は、余帰納法（coinductive reasoning）で書いてください。有限の入力だけを仮定した帰納法になっていないかを見てください。」
- **関連する頁：** liveness の節。[formal-methods-playbook-mizchi.md](../../sources/formal-methods-playbook-mizchi.md) は、「いつか必ず」の性質を扱う。Lean で余帰納法がどれだけ書きやすいかは、この頁では確かめていない（未確認）。
- **参照：** [Wikipedia の Coinduction の項](https://en.wikipedia.org/wiki/Coinduction)。証明原理の定式化は、そこで引用されている Pierce の『Types and Programming Languages』と、[Kozen と Silva の Practical Coinduction](https://doi.org/10.1017/S0960129515000493) に詳しい。

#### rely-guarantee reasoning

- **場面：** 並行に動く処理は、自分以外が共有状態をどう変えるかで正しさが変わる。自分は環境の干渉についてどこまで仮定してよいか（rely）と、自分は環境へどんな干渉しかしないか（guarantee）を分けて書く方法である。
- **言葉：** rely-guarantee reasoning
- **要点：** **並行する相手への仮定と、自分が相手へ約束する干渉を、別々に書いて組み立てる。**
- **身近な例：**
  - 共同編集で、「他人は自分の段落を消さない」と仮定し、「自分も他人の段落を消さない」と約束すること
  - 交差点で、対向が右折しないという前提と、自分は直進するという約束を分けて進むこと
  - 共用の棚で、他人は自分の箱を動かさないと仮定し、自分も他人の箱を動かさないと約束すること
- **指示の例：** 「この並行処理の仕様に、rely（環境がしてよい干渉）と guarantee（自分がしてよい干渉）を書いてください。片方の guarantee が、もう片方の rely を満たすことを確かめてください。」
- **関連する頁：** linearizability と deadlock freedom の節。[formal-methods-playbook-mizchi.md](../../sources/formal-methods-playbook-mizchi.md)
- **参照：** [Jones の 1983 年の論文（ACM TOPLAS）](https://dl.acm.org/doi/10.1145/69575.69577)。rely 条件と guarantee 条件を、干渉するプログラムの仕様に足す方法を提案している。

#### logical relations

- **場面：** 二つのプログラムや、モデルと実装が「同じ型の同じ意味か」を示すとき、型の構造に沿って「関連している」ことを定義する技法である。型が組なら両方の成分が関連し、関数なら関連する引数を渡せば結果も関連する、という具合に組み立てる。
- **言葉：** logical relations
- **要点：** **二つの値が同じ型で関連するかは、その型の組み立てに沿って定義する。**
- **身近な例：**
  - 二つの翻訳が正しいかを、文の構造に沿って成分ごとに比べること
  - 同じ型の容器に入れた中身が、同じ規則で対応しているかを見ること
  - 部品の組み立て図に沿って、二つの製品が同じ型として対応するかを確認すること
- **指示の例：** 「モデルと TypeScript 実装が同じ型の同じ振る舞いをするかは、logical relations で関係を書いて示してください。関係は型の構造に沿って定義し、関数なら関連する入力に対して出力も関連することを確かめてください。」
- **関連する頁：** [declare-proof-target-and-scope.md](../declare-proof-target-and-scope.md) は、モデルと本番コードの対応を誰が保証するかを問う。[combine-ts-verifiers-by-project-type.md](../combine-ts-verifiers-by-project-type.md) は、ハーネス系で Quint や Lean と TypeScript 実装のつなぎを扱う。[lean-function-from-typescript.md](../../knowledge/lean-function-from-typescript.md) は、証明が保証するのは渡した状態に対する判定までだ、と書く。モデルと実装の対応にこの技法を使う、というのは照合者の当てはめで、手元では試していない。
- **参照：** [Wikipedia の Logical relations の項](https://en.wikipedia.org/wiki/Logical_relations)

#### proof-carrying code

- **場面：** コードの作り手を信頼しなくても、コードと一緒に届く証明を検証器が検査すれば、安全方針を満たすと分かる、という考え方である。証明を探すのは難しくても、届いた証明を確かめるのは簡単である、という分業に基づく。
- **言葉：** proof-carrying code
- **要点：** **コードの作り手ではなく、一緒に届く証明を、受け手が自分で確かめる。**
- **身近な例：**
  - 食品に付いた検査証を、売り手ではなく自分で確かめること
  - 計算結果だけでなく、検算の手順も一緒に渡すこと
  - 鍵ではなく、錠が仕様どおりであることの証明書だけを確かめて部屋を使うこと
- **指示の例：** 今の日常の依頼にそのまま使う場面は、まだ思い浮かばない。エージェントが生成したコードに Lean や Verus の証明を添付し、受け手は証明の検査だけを行う、という使い方は考えられる。ただし、元の proof-carrying code は、信頼できない機械語と安全方針の証明の組であり、この当てはめが同じものかは未確認である。
- **関連する頁：** [lean-proofs-in-products.md](../../knowledge/lean-proofs-in-products.md) は、定理に本番で呼ぶ関数と入力と結果の条件を書く、と整理する。証明をコードと一緒に渡す発想とは隣り合うが、proof-carrying code という語は使っていない。
- **参照：** [Necula の POPL 1997 の論文](https://dl.acm.org/doi/10.1145/263699.263712)、[Wikipedia の Proof-carrying code の項](https://en.wikipedia.org/wiki/Proof-carrying_code)

#### counterexample-guided abstraction refinement

- **場面：** 状態が多すぎて全部は調べられないとき、粗い抽象で調べ、反例が出たらそれが本物かを見る。抽象の中にだけ現れる道（偽物の反例）なら、その道が消えるまで抽象を細かくしてやり直す。
- **言葉：** counterexample-guided abstraction refinement
- **要点：** **粗い模型の偽物の反例を手がかりに、模型だけを必要なだけ細かくする。**
- **身近な例：**
  - 地図が粗くて「通れない道」が見えたとき、その付近だけ詳細な地図に切り替えること
  - 試験の点だけ見て不合格と判断し、内訳を見たら集計違いだったので、集計を直して再判定すること
  - 縮小した見取り図で衝突に見えた配線を、その箇所だけ実寸で描き直すこと
- **指示の例：** 「モデル検査の反例が出たら、実装やより詳しいモデルでも再現するか先に確かめてください。再現しない反例（spurious counterexample）なら、counterexample-guided abstraction refinement（CEGAR）のように、その反例が消えるまで抽象を細かくしてやり直してください。」
- **関連する頁：** [choosing-verifiers-by-failure-mode.md](../choosing-verifiers-by-failure-mode.md) は、壊れ方に合わせて検証の道具を選ぶ考察である。[formal-methods-playbook-mizchi.md](../../sources/formal-methods-playbook-mizchi.md)
- **参照：** [Clarke らの CAV 2000 の論文](https://doi.org/10.1007/10722167_15)（[著者による PDF](https://www.cs.cmu.edu/~emc/papers/Conference%20Papers/Counterexample-guided%20Abstraction%20Refinement.pdf)）、[Wikipedia の CEGAR の項](https://en.wikipedia.org/wiki/Counterexample-guided_abstraction_refinement)

### オートマトン

#### Büchi automata

- **場面：** 終わりのない実行（サーバが動き続ける、要求が何度でも届く）について、「ある状態が無限回訪れる」といった条件で受理するオートマトンである。時相論理の検査でよく使う。
- **言葉：** Büchi automata
- **要点：** **終わりのない実行を、「ある印が無限回現れるか」で受け入れる。**
- **身近な例：**
  - 心拍が、これから先も無限回打たれることを「生きている」と見ること
  - 定期便が、運休が続いて終わりにならないこと
  - 監視灯が、消えたままにならず、何度でも点くこと
- **指示の例：** 「停止しない実行についての活性性質は、Büchi automata が受理する無限語として書いてください。『良い状態が無限回訪れる』と『悪い状態が有限回で終わる』のどちらを受理条件にしているかを明示してください。」
- **関連する頁：** liveness の節。[formal-methods-playbook-mizchi.md](../../sources/formal-methods-playbook-mizchi.md) は、「いつか必ず」の検査を扱う。
- **参照：** [Wikipedia の Büchi automaton の項](https://en.wikipedia.org/wiki/B%C3%BCchi_automaton)

#### parity games

- **場面：** 盤の頂点に優先度の数が付いていて、二人のプレイヤーが駒を動かす。無限に続く遊びで、無限回現れる優先度のうち最大のものが偶数か奇数かで勝敗が決まる。様相ミュー計算のモデル検査と、同じ難しさであることが知られている。
- **言葉：** parity games
- **要点：** **無限に続く手番の勝敗を、いちばん大きい優先度の偶奇で決める。**
- **身近な例：**
  - 繰り返す議事で、無限に現れる議題のうち、いちばん重い優先度の種別で決着がつくこと
  - 交代で石を置く遊びで、最も大きい番号の石の色が、無限回の後に勝敗を決めること
  - 警報の段のうち、これから先ずっとで最も高い段の偶奇だけを見ることにした規則
- **指示の例：** 今の手元の作業にすぐ当てはまる依頼は、思い浮かばない。様相ミュー計算の性質を検査する話が出たときに使う語である。
- **関連する頁：** なし。modal mu-calculus の節。
- **参照：** [Wikipedia の Parity game の項](https://en.wikipedia.org/wiki/Parity_game)

#### modal mu-calculus

- **場面：** 「可能である」「必ずそうなる」といった様相に、最小と最大の不動点（いつか起きる、ずっと成り立つ、の繰り返し）を足した論理である。多くの時相論理より表現力が高く、その検査はパリティゲームと対応する。
- **言葉：** modal mu-calculus
- **要点：** **「いつか」と「ずっと」を、不動点の最小と最大として何度でも重ねられる論理である。**
- **身近な例：**
  - 「いつか、そのあとはずっと静かになる」のように、いつかとずっとを入れ子にして言うこと
  - 「何度でも、そのたびにいつかは返信が来る」を、同じ形の繰り返しで書くこと
  - 信号が「赤のあとはいつか青になり、そのあとはまた同じ規則に戻る」と書けること
- **指示の例：** 今の Quint や TLA+ 寄りの作業に、この論理そのものを書く場面は、まだ思い浮かばない。より強い時相の入れ子が要ると分かったときに、表現できるかを問う語である。
- **関連する頁：** liveness の節。parity games の節。
- **参照：** [Wikipedia の Modal μ-calculus の項](https://en.wikipedia.org/wiki/Modal_%CE%BC-calculus)、[Kozen の 1983 年の論文](https://doi.org/10.1016/0304-3975(83)90114-7)

#### Myhill-Nerode equivalence

- **場面：** 二つの入力の「これから先の続き」が、受け入れるかどうかで同じなら、同じ状態と見てよい。この同値が有限個のグループにしか分かれないことと、その言語が正規言語であることは同じである。最小の決定性オートマトンの状態は、このグループに対応する。
- **言葉：** Myhill-Nerode equivalence
- **要点：** **続きの受け入れ方が同じ入力は、同じ状態にまとめてよい。**
- **身近な例：**
  - 案内の分岐で、これから先の案内が同じなら、今いる看板は一つにまとめられること
  - 二つの申込番号が、そのあとできる手続きが全く同じなら、同じ扱いにできること
  - メニューの途中まで違う注文でも、これから先の選択肢が同じなら、同じ待ち行列に載せること
- **指示の例：** 「この状態機械で、続きの受け入れ方が同じ状態が分かれていないか、Myhill-Nerode equivalence の観点で見てください。同じなら状態をまとめて、最小の機械になるか示してください。」
- **関連する頁：** [state-machine-check-in-app-language.md](../../knowledge/state-machine-check-in-app-language.md) は、XState の状態機械の検査を扱う。最小化そのものは書いていない。
- **参照：** [Wikipedia の Myhill–Nerode theorem の項](https://en.wikipedia.org/wiki/Myhill%E2%80%93Nerode_theorem)

#### stuttering simulation

- **場面：** 模型と実装を比べるとき、実装だけが「見かけの状態が変わらない段」を余分に踏むことがある。一歩ずつ長さを揃えるシミュレーションでは、その余分な段の分だけずれて対応できない。足踏み（stutter）を有限回挟んでもよいとすると、見える変化の列だけを比べられる。シミュレーションは一方向の関係であり、双方が互いに真似できる同値（stuttering equivalence）とは区別する。
- **言葉：** stuttering simulation
- **要点：** **見かけが変わらない有限の足踏みは、模型と実装の対応から外してよい。**
- **身近な例：**
  - 料理のレシピに無い「待つ」だけが実装に入っていても、出来上がりの段は同じこと
  - 話の要点は同じで、片方だけ相槌が入ること
  - 切符の改札で、片方だけ「待ち」の表示が一瞬出ても、通れる・通れないの結果は同じこと
- **指示の例：** 「Quint や Lean のモデルと TypeScript 実装の対応は、1ステップずつ長さが同じである必要はありません。見かけの状態が変わらない遷移（stutter）を有限回挟んでもよい stuttering simulation で書いてください。足踏みが無限に続かないことも示してください。」
- **関連する頁：** [declare-proof-target-and-scope.md](../declare-proof-target-and-scope.md) と、[combine-ts-verifiers-by-project-type.md](../combine-ts-verifiers-by-project-type.md) は、モデルと TypeScript 実装の対応を扱う。rein の公開 README は、Lean と Quint のモデルと TypeScript 実装の対応は手作業で確認する、と書く。
- **参照：** 経路の足踏み同値は [Wikipedia の Stuttering equivalence の項](https://en.wikipedia.org/wiki/Stuttering_equivalence)。一方向の stuttering simulation の定義は、[Namjoshi と Zuck の SAS 2013 の論文](https://kedar-namjoshi.github.io/papers/Namjoshi-Zuck-SAS-2013.pdf)（足踏みが有限で終わるための順位関数を含む）を見た。

### コンパイラ

#### sea-of-nodes IR

- **場面：** コンパイラの中間表現で、値の計算を基本ブロックの列に急いで固定せず、データ依存と制御依存を同じグラフの辺で表す。命令をどのブロックに置くか（スケジュール）は後回しにできる。
- **言葉：** sea-of-nodes IR
- **要点：** **計算の依存を先にグラフにし、命令をどのブロックに置くかは後で決める。**
- **身近な例：**
  - 料理の材料の依存（これが無いとあれが作れない）だけを先に書き、どの鍋でいつやるかは後で決めること
  - 仕事の前後関係だけを図にし、カレンダーへの配置は後にすること
  - 配線の接続を先に決め、部品をどの区画に置くかは後で決めること
- **指示の例：** 今の手元の TypeScript やハーネスの作業に、この中間表現を指定する場面は思い浮かばない。コンパイラの中間表現を扱う依頼が出たときに使う語である。
- **関連する頁：** なし。
- **参照：** [Click と Paleczny の 1995 年の論文](https://dl.acm.org/doi/10.1145/202530.202534)（[Oracle による PDF](https://www.oracle.com/technetwork/java/javase/tech/c2-ir95-150110.pdf)）

#### equality saturation

- **場面：** 式を書き換えてよくするとき、一つの形に書き換えて進むと、別の良い書き換えを逃すことがある。同じだといえる式をグラフに全部残し、規則を繰り返し適用してから、その中でいちばん良い形を取り出す。
- **言葉：** equality saturation
- **要点：** **同じだと分かった式を捨てずに溜め、あとからいちばん良い形を選ぶ。**
- **身近な例：**
  - 料理の途中で、味が同じ別レシピをメモしておき、最後にいちばん簡単な手順を選ぶこと
  - 同じ金額になる支払い方をいくつか残して、手数料がいちばん少ないものを選ぶこと
  - 同じ意味の言い換えを消さずに集め、いちばん短い文を残すこと
- **指示の例：** 最適化や式の書き換えを扱う依頼なら使える。今の日常のハーネス作業にすぐ当てはまる場面は限られる。「書き換え規則を equality saturation（e-graph）で飽和させ、目的の指標がいちばん良い式を取り出してください」は、最適化器を書くとき向けである。
- **関連する頁：** [lean-proved-sql-optimizer-post.md](../../sources/lean-proved-sql-optimizer-post.md) は、Lean で証明した SQL の最適化を扱う。equality saturation という語を使っているかは、この追記では再確認していない（未確認）。
- **参照：** [Tate らの POPL 2009 の論文](https://dl.acm.org/doi/10.1145/1480881.1480915)、[Wikipedia の E-graph の項](https://en.wikipedia.org/wiki/E-graph)

#### translation validation

- **場面：** コンパイラや生成器が常に正しいことを証明するのは重い。その代わり、毎回の入力と出力の組について、「この変換は意味を保っている」ことを確かめる。変換器全体の証明が無くても、その回の出力は信頼できる。
- **言葉：** translation validation
- **要点：** **変換器のすべてを証明する代わりに、その回の変換結果が正しいことを確かめる。**
- **身近な例：**
  - 翻訳者の実力を証明する代わりに、今回の訳文を原文と照合すること
  - 計算機の設計を証明する代わりに、今回の計算だけ検算すること
  - 工場の全工程を認証する代わりに、そのロットの製品を検査すること
- **指示の例：** 「生成器や変換器の全体を証明する必要はありません。毎回の入力と出力の組について、意味が保たれていること（translation validation）を検査してください。検査が失敗したら、その組を残してください。」
- **関連する頁：** [declare-proof-target-and-scope.md](../declare-proof-target-and-scope.md) は、モデルと本番の継ぎ目を誰が保証するかを問う。rein の公開 README は、Lean と Quint のモデルと TypeScript 実装の対応は手作業で確認する、と書く。変換のたびの検査は、その手作業を機械化する向きである（照合者の読み）。
- **参照：** [Pnueli、Siegel、Singerman の TACAS 1998 の論文](https://doi.org/10.1007/BFb0054170)、[Wikipedia の Compiler correctness の項](https://en.wikipedia.org/wiki/Compiler_correctness)（translation validation の説明を含む）

#### partial redundancy elimination

- **場面：** ある計算が、そこに至る一部の道ですでに済んでおり、別の道ではまだ、という状態を部分的な冗長という。済んでいない道にだけ計算を足し、済んでいる道では繰り返さないように配置を変える。
- **言葉：** partial redundancy elimination
- **要点：** **一部の道でだけ重複している計算を、どの道でも高々1回になるよう移す。**
- **身近な例：**
  - 二つの道の合流手前で、片方だけ済ませていた準備を、合流前の共通の場所に移すこと
  - 一部の客だけが会計前に袋を渡されているとき、袋が要る客だけに、一度だけ渡す位置を決めること
  - 分岐のあとで同じ計算が重複しないよう、必要な枝にだけ計算を置くこと
- **指示の例：** 今の手元の作業に、コンパイラ最適化としてこの語を指定する場面は思い浮かばない。
- **関連する頁：** なし。
- **参照：** [Wikipedia の Partial redundancy elimination の項](https://en.wikipedia.org/wiki/Partial_redundancy_elimination)、[Morel と Renvoise の 1979 年の論文](https://dl.acm.org/doi/10.1145/359060.359069)

#### defunctionalization

- **場面：** 高階関数（関数を値として渡すこと）を、関数の種類を表すデータと、それを受け取って本体を実行する一つの適用関数に置き換える。高階のプログラムを一階のプログラムへ移す定石である。
- **言葉：** defunctionalization
- **要点：** **渡していた関数を、種類を表すデータと、それを実行する一つの関数に置き換える。**
- **身近な例：**
  - 配達員に「このやり方で届けて」と口で渡す代わりに、届け方の番号だけ渡して、倉庫の手順書で実行すること
  - 料理の工程を人に任せる代わりに、工程の札と、札を見て作る一つの手順に分けること
  - リモコンの各ボタンに別々の装置を渡す代わりに、ボタンの種類と、それを見て動く一つの装置にすること
- **指示の例：** コールバックの多い TypeScript を、タグ付きデータと一つの実行関数に直す依頼では使える。今すぐ必要になる場面は多くない。「高階関数を defunctionalization して、関数値をデータにしてください」は、一階のモデルや検査に載せるとき向けである。
- **関連する頁：** なし。
- **参照：** [Wikipedia の Defunctionalization の項](https://en.wikipedia.org/wiki/Defunctionalization)。起源は Reynolds の 1972 年の定義的インタプリタの論文（1998 年の再掲がある）である。

### 言語理論

#### full abstraction

- **場面：** 意味論（プログラムを数学的な対象に写すやり方）が、観測で区別できるものと、写した先で等しいものを、過不足なく同じにすることである。観測では同じなのに意味が違う（区別しすぎ）、あるいは観測では違うのに意味が同じ（粗すぎ）だと、完全抽象ではない。
- **言葉：** full abstraction
- **要点：** **観測で区別できることと、意味が違うことが、過不足なく一致する。**
- **身近な例：**
  - 外見では区別できない二つの時計が、分解図の上でも同じであること
  - 試食では同じ味なのに、レシピの表記だけが違うこと（区別しすぎ）
  - 試食では違う味なのに、レシピ上は同じと書かれていること（粗すぎ）
- **指示の例：** 「Quint や Lean のモデルが、TypeScript 実装を観測して区別できる範囲とちょうど同じか（full abstraction に近いか）を議論してください。モデルだけが区別する対や、実装だけが区別する対があれば、それを例として残してください。」元の語は、表示的意味論と観測同値の一致を指す。モデルと実装の対応への当てはめは照合者の読みであり、同じ定理を述べているわけではない（未確認）。
- **関連する頁：** [declare-proof-target-and-scope.md](../declare-proof-target-and-scope.md) と [combine-ts-verifiers-by-project-type.md](../combine-ts-verifiers-by-project-type.md)。stuttering simulation の節。
- **参照：** [Plotkin の 1977 年の論文](https://doi.org/10.1016/0304-3975(77)90044-5)、[Stanford Encyclopedia of Philosophy の Games, Full Abstraction and Full Completeness の項](https://plato.stanford.edu/entries/games-abstraction/)

#### normalization by evaluation

- **場面：** 式を構文の書き換えだけで正規形にする代わりに、いったん意味の世界で評価し、その値から構文の正規形を書き戻す。型検査や部分評価で使う。
- **言葉：** normalization by evaluation
- **要点：** **正規形は、書き換えの手順ではなく、評価してから構文へ戻して得る。**
- **身近な例：**
  - 分数の約分を、規則の列ではなく、一度値に直してから一番簡単な分数で書き戻すこと
  - 住所の表記ゆれを、地図上の地点に直してから、標準の書き方で書き戻すこと
  - 同じ時刻の「午後3時」と「15:00」を、一度時刻に直してから標準表記に戻すこと
- **指示の例：** 今の手元の作業にすぐ当てはまる依頼は、思い浮かばない。型検査器やエラボレータを書く話が出たときに使う語である。
- **関連する頁：** なし。
- **参照：** [Wikipedia の Normalisation by evaluation の項](https://en.wikipedia.org/wiki/Normalisation_by_evaluation)

#### algebraic effects

- **場面：** 例外、非同期、状態など、計算の効果を、演算の集まり（代数）とその解釈（ハンドラ）に分ける考え方である。何をするかはプログラム側の演算、どう実現するかはハンドラ側に置く。
- **言葉：** algebraic effects
- **要点：** **効果の「何をするか」と「どう実現するか」を、演算とハンドラに分ける。**
- **身近な例：**
  - 「名前を聞いて」という指示と、実際に口で聞くか画面で聞くかの実現を分けること
  - 「支払いを取る」という指示と、現金かカードかの処理を分けること
  - 「記録を残して」という指示と、紙に書くかファイルに書くかを分けること
- **指示の例：** 「副作用は algebraic effects のように、演算（何をするか）とハンドラ（どう実現するか）に分けてください。TypeScript では Effect の Effect と Handler に近い形で書いてください。どの演算がどこで処理されるかを、型か型に近い仕組みで辿れるようにしてください。」TypeScript の Effect が、論文の algebraic effects と同じ体系かは未確認である。近い、という照合者の読みである。
- **関連する頁：** 副作用の節。
- **参照：** [Pretnar の 2015 年の入門論文](https://doi.org/10.1016/j.entcs.2015.12.003)、[Wikipedia の Effect system の項](https://en.wikipedia.org/wiki/Effect_system)（algebraic effects とハンドラの説明を含む）

#### Reynolds abstraction theorem

- **場面：** 型変数を持つプログラムは、その型の中身の表現に依存できない、という定理である。関連する（同じ構造の）入力を渡せば、結果も関連する。これを使うと、実装の細部を知らなくても「この型なら、こういう等式が成り立つ」と結論できる。
- **言葉：** Reynolds abstraction theorem
- **要点：** **型だけが分かっていれば、実装を見なくても成り立つ等式がある。**
- **身近な例：**
  - 箱の中身の作り方を知らなくても、「箱を並び替えても中身の個数は変わらない」と言えること
  - 封筒の中を見なくても、「封筒を2通に分けても、手紙の総数は変わらない」と言えること
  - 中身の型だけが分かっていれば、写す操作が個数を変えないと先に言えること
- **指示の例：** 「この総称関数について、Reynolds の abstraction theorem（parametricity）から言える等式を書いてください。型引数の中身に依存していないこと、例えば配列を写す関数が長さを変えないこと、を性質として残してください。」
- **関連する頁：** なし。logical relations の節。
- **参照：** [Wikipedia の Parametricity の項](https://en.wikipedia.org/wiki/Parametricity)。定理の起源は Reynolds の 1983 年の論文 "Types, Abstraction and Parametric Polymorphism" である。分かりやすい再提示は [Wadler の Theorems for Free](https://doi.org/10.1145/99370.99404) にある。

#### game semantics

- **場面：** プログラムの意味を、プログラム（Proponent）と環境（Opponent）が交互に手を出すゲームとして表す。観測できるやり取りが、そのプログラムの意味になる。完全抽象の結果を示すために使われてきた。
- **言葉：** game semantics
- **要点：** **プログラムの意味を、環境とのやり取りの遊びとして書く。**
- **身近な例：**
  - 店と客が交互に尋ね、答え、そのやり取りだけが「その店の意味」になること
  - 質問と応答の記録だけを見て、中の計算を見ないこと
  - 対戦の棋譜が、その対局の意味であり、思考の途中は棋譜に出ないこと
- **指示の例：** 今の手元の作業にすぐ当てはまる依頼は、思い浮かばない。意味論の完全抽象を扱うとき使う語である。
- **関連する頁：** full abstraction の節。
- **参照：** [Wikipedia の Game semantics の項](https://en.wikipedia.org/wiki/Game_semantics)、[Stanford Encyclopedia of Philosophy の Games, Full Abstraction and Full Completeness の項](https://plato.stanford.edu/entries/games-abstraction/)

### 抽象解釈

#### Galois connections

- **場面：** 具体の世界と粗い抽象の世界を、抽象化と具体化の二つの単調な写像でつなぐ。一方で成り立つ比較が、他方の比較と同じになる、という随伴の関係である。抽象解釈の健全性（抽象で安全なら具体でも安全）の土台になる。
- **言葉：** Galois connections
- **要点：** **粗い側で安全なら、元の側でも安全である、という対応を写像の組で固定する。**
- **身近な例：**
  - 詳細な地図と簡略図で、「簡略図でこの道が無いなら、詳細でも無い」と言える対応
  - 精密な体重と、範囲だけの表示で、「範囲表示が上限以下なら、精密な値も上限以下」と言えること
  - 詳細な予定と、午前・午後だけのカレンダーで、粗い側の空きが、詳しい側の空きを保証すること
- **指示の例：** 「この静的解析や抽象化が健全であることを、Galois connection（抽象化と具体化の組）として書いてください。抽象側で性質が成り立てば、具体側でも成り立つことを明示してください。」
- **関連する頁：** [declare-proof-target-and-scope.md](../declare-proof-target-and-scope.md) は、有界な検査の範囲を明示する話である。Galois connection そのものではないが、近似の保証の書き方として隣り合う。
- **参照：** [Wikipedia の Galois connection の項](https://en.wikipedia.org/wiki/Galois_connection)、[Cousot と Cousot の POPL 1977 の論文](https://dl.acm.org/doi/10.1145/512950.512973)、[Wikipedia の Abstract interpretation の項](https://en.wikipedia.org/wiki/Abstract_interpretation)

#### widening operators

- **場面：** 抽象の格子の高さ（列の長さ）が無限だと、どんどん粗い近似を足しても計算が終わらないことがある。widening は、近似を意図的に大きく飛ばして、有限回で止まるようにする演算である。精度は落ちるが、停止する。
- **言葉：** widening operators
- **要点：** **終わらない近似の列を、意図的に粗く飛ばして、有限回で止める。**
- **身近な例：**
  - 見積もりが少しずつ増えて終わらないとき、上限を一気に「上限なし」まで上げて打ち切ること
  - 血圧の記録が少しずつ上がるとき、ある段から「これ以上は上限開放」として打ち切ること
  - 迷路の探索で、残りが多すぎると分かった区画を、一気に「未探索のまま」へまとめること
- **指示の例：** 「ループを含む解析が停止しないときは、widening operator で近似を粗くして停止させてください。どこで精度を捨てたかを記録し、必要なら narrowing で戻せるか検討してください。」今の日常のハーネス作業にすぐ当てはまる場面は限られる。
- **関連する頁：** Galois connections の節。
- **参照：** [Wikipedia の Abstract interpretation の項](https://en.wikipedia.org/wiki/Abstract_interpretation)（widening と narrowing の説明を含む）。Cousot と Cousot の抽象解釈の枠組みで導入された。

#### octagon domains

- **場面：** 変数の範囲だけ（区間）だと、変数同士の関係が落ちる。多面体は精度が高いが重い。octagon は、±x ± y ≤ c の形の制約だけを追跡する抽象領域で、その中間にある。
- **言葉：** octagon domains
- **要点：** **二つの変数の和や差の上限だけを追う、重さと精度の中間の近似である。**
- **身近な例：**
  - 「荷物はそれぞれ 10kg 以下」だけでなく、「二つ合わせても 15kg 以下」まで書くこと
  - 二人の到着時刻について、各自の幅だけでなく、「差は 10 分以内」まで残すこと
  - 予算の項目ごとに上限を付けるだけでなく、「A と B の合計も上限以下」と書くこと
- **指示の例：** 数値の関係を静的解析する依頼なら使える。今の日常のハーネス作業にすぐ当てはまる場面は限られる。「区間では足りず、多面体は重いときは、octagon domain（±x ± y ≤ c）で関係を追ってください。」
- **関連する頁：** なし。
- **参照：** [Miné の The Octagon Abstract Domain（2006 年）](https://doi.org/10.1007/s10990-006-8609-1)（[著者による PDF](https://www-apr.lip6.fr/~mine/publi/article-mine-HOSC06.pdf)）

#### size-change termination

- **場面：** 関数やループが止まることを示す一つの原理である。起こり得る無限の呼び出し列のどれでも、ある値が整礎な順序で無限に小さくなっていくなら、実際には無限の呼び出しは起き得ない。局所的な引数の大小の関係だけから判定できる。
- **言葉：** size-change termination
- **要点：** **どの呼び出しの無限列でも、どれかの値が無限に小さくなるなら、止まらざるを得ない。**
- **身近な例：**
  - 砂時計の砂が、どの手順を繰り返してもいつかは減り切ること
  - 冊数の減る貸出だけで棚を空にする仕事は、いつか終わること
  - 残りページが、どの章の順で読んでも減り続ける本は、いつか読み終わること
- **指示の例：** 「このループや再帰が止まることを、size-change termination の考え方で示してください。起こり得る呼び出しの列のどれでも、整礎な尺度で見て引数か測度が無限に減少することを書いてください。Verus で書くなら、その減少が `decreases` に表れているかを見てください。」Verus の `decreases` は整礎な減少を書く仕組みであり、size-change termination の判定アルゴリズムそのものではない。考え方として近い、という照合者の読みである。
- **関連する頁：** [declare-proof-target-and-scope.md](../declare-proof-target-and-scope.md) は、Verus が本番の Rust のループの停止を検証する、という位置づけを書く。
- **参照：** [Lee、Jones、Ben-Amram の POPL 2001 の論文](https://doi.org/10.1145/360204.360210)

### 並行性

linearizability のカードは、上の @poteto の一覧にある。この投稿の並行性の分類にも挙がっている。カードは繰り返さない。

#### hazard pointers

- **場面：** ロック無しのデータ構造では、ある糸が使っている番地を、別の糸が解放してしまう危険がある。使っている最中の番地を hazard として公開しておき、回収する側は、誰の hazard にも載っていない番地だけを解放する。
- **言葉：** hazard pointers
- **要点：** **今使っている番地を先に公開し、そこに載っているものは回収しない。**
- **身近な例：**
  - 図書館で「いま読んでいる」札を付けた本は、棚から下げないこと
  - 工事中の区画に「作業中」の旗を立て、旗があるあいだは解体しないこと
  - 貸出中の鍵の札が戻るまで、その部屋を別の用途に使わないこと
- **指示の例：** 「ロック無しのデータ構造のメモリ回収は、hazard pointers のように、使用中の番地を公開してから参照し、公開中の番地は解放しないでください。解放後の参照が起きないことを、テストか証明で示してください。」Rust でロック無しの構造を書く依頼向けである。今のハーネス作業にすぐ出てくる場面は限られる。
- **関連する頁：** なし。
- **参照：** [Michael の 2004 年の論文（IEEE TPDS）](https://doi.org/10.1109/TPDS.2004.8)、[Wikipedia の Hazard pointer の項](https://en.wikipedia.org/wiki/Hazard_pointer)

#### dynamic partial-order reduction

- **場面：** 並行プログラムのテストやモデル検査では、操作の順序をすべて並べると組み合わせが爆発する。結果が変わらない順序の入れ替えは、同じものと見て省略してよい。どの操作が衝突するかを実行しながら見つけ、必要な順序だけを追加で調べるのが動的な部分順序簡約である。
- **言葉：** dynamic partial-order reduction
- **要点：** **結果が変わらない順序の入れ替えは、実行を見ながら省いて調べる。**
- **身近な例：**
  - 料理で、互いに使わない器具の手順は、順番を入れ替えても同じなので、片方だけ試せばよいこと
  - 別々の部屋の掃除は、順番を入れ替えても結果が同じなので、一つの順だけ確認すること
  - 共有しないファイルを編集する作業は、順を入れ替えても衝突しないので、代表の順だけ試すこと
- **指示の例：** 「並行のテストは、すべての順序を並べず、dynamic partial-order reduction（DPOR）のように、衝突しない操作の入れ替えは省略してください。省略した順序と、実際に調べた順序を記録してください。」
- **関連する頁：** [choosing-verifiers-by-failure-mode.md](../choosing-verifiers-by-failure-mode.md)。[formal-methods-dst-fuzzing-as-verifiers.md](../formal-methods-dst-fuzzing-as-verifiers.md)
- **参照：** [Flanagan と Godefroid の POPL 2005 の論文](https://doi.org/10.1145/1040305.1040315)（[著者による PDF](https://patricegodefroid.github.io/public_psfiles/popl2005.pdf)）

#### quorum intersection

- **場面：** 複製したデータへの読み書きで、どの二つの定足数（quorum）も必ず共有の要素を持つ、という条件である。これを満たせば、古い多数派と新しい多数派が交わらない、ということが起きない。
- **言葉：** quorum intersection
- **要点：** **どの二つの多数派も、必ず一つは重なるようにしておく。**
- **身近な例：**
  - 二つの委員会の決議が有効なら、必ず共通の委員が一人はいること
  - 二つの鍵セットのどれを使っても、必ず同じ一本の鍵が含まれること
  - 二つの投票が成立するなら、少なくとも一人は両方に入っていること
- **指示の例：** 分散合意や複製を設計する依頼なら使える。今の日常のハーネス作業にすぐ当てはまる場面は思い浮かばない。「読みと書きの quorum が必ず交わること（quorum intersection）を、性質として書いて確かめてください。」
- **関連する頁：** なし。
- **参照：** [Wikipedia の Quorum (distributed computing) の項](https://en.wikipedia.org/wiki/Quorum_(distributed_computing))、[Gifford の 1979 年の論文](https://dl.acm.org/doi/10.1145/800215.806583)

#### FLP impossibility

- **場面：** 非同期の分散システムで、一つのプロセスでも故障し得るとき、合意（全員が同じ値を決め、必ずいつか決まること）を、決定的なプロトコルでは保証できない、という不可能性である。止まらないこと、安全性、故障耐性を同時には取れない。
- **言葉：** FLP impossibility
- **要点：** **非同期で一つでも故障し得るなら、必ず決まる合意は、決定的な手順では保証できない。**
- **身近な例：**
  - 手紙がいつ届くか分からず、一人が返事をやめ得るとき、「全員がいつか必ず同じ案に決める」手順を組めないこと
  - 会議の開始時刻がばらばらで、一人が来ないかもしれないとき、必ずその日のうちに満場一致できるとは言えないこと
  - 配達が遅れることも、一人が欠けることもあり得るとき、全員が同じ内容を「必ずいつか」受け取ると約束できないこと
- **指示の例：** 分散合意を設計する依頼なら使える。「この前提は FLP impossibility に当たるため、必ず終了する決定的な合意は置けません。部分同期、乱数、失敗検出のどれを足すかを先に決めてください。」今の日常のハーネス作業にすぐ当てはまる場面は限られる。
- **関連する頁：** liveness の節。
- **参照：** [Fischer、Lynch、Paterson の 1985 年の論文（JACM）](https://doi.org/10.1145/3149.214121)（[著者による PDF](https://groups.csail.mit.edu/tds/papers/Lynch/jacm85.pdf)）、[Wikipedia の Consensus (computer science) の項](https://en.wikipedia.org/wiki/Consensus_(computer_science))
