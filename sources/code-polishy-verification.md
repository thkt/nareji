# Code Polishy は変更の完了条件とテストの対象をどう決めるか

2026-11-24 に Code Polishy の README、テスト方針、対象ファイルを選ぶ Go 実装を照合した。文書自体に公開日の記載はない。以下の出典はすべて同じコミットを指す。[照合した版](https://github.com/riteofstring/code-polishy/tree/d960bd00be2075f48435671ca5c950abce4f91ee)

## TL;DR

- 完了条件をリポジトリに置く。人、エージェント、CI が同じ設定とツールの版で判定できる。
- テストは、不具合を観測できる最も狭く安定した境界で書く。どの振る舞いを調べるかと、どのタイミングで実行するかは別々に決める。
- 通常のマージ前検査で省いた mutation は未実行と記す。ファイル選択の実装は、指定したパスと展開後のパスを両方保持する。
- 照合は文書とソースの読解まで。CLI の出力や CI での動作は手元で検証していない。

## 完了条件をどこに置くか

README は、エージェントが作業手順を読む場所を `AGENTS.md`、モジュール境界・テスト・例外を宣言する場所を `.code-polishy.json` としている。ルールとツールの版は `.code-polishy.lock.json` で固定する。作業中は変更に関係するテストを回し、マージ前には比較元を指定してリポジトリ共通の検査を回す。依頼文に毎回テスト手順を書き直す必要がない。[README の運用例](https://github.com/riteofstring/code-polishy/blob/d960bd00be2075f48435671ca5c950abce4f91ee/README.md#how-agents-use-it)

## テストの種類と実行のタイミング

テスト方針では各テスト群に種類、対象、実行コスト、いつ実行するかを指定する。各モジュールには開発中に短時間で回せるテストを持たせ、リポジトリ全体にもモジュールをまたぐ振る舞いを検査するテスト群を持たせる。たとえば private の TS プロジェクトの二重起動なら、実際に開始したターンを数えられる ACP の統合テストで観測できる。停止待ちの表示まで要件に含めるなら、画面で観測するテストにも別の役割がある。後者はこの方針を自分たちの題材に当てはめた例である。[テスト方針](https://github.com/riteofstring/code-polishy/blob/d960bd00be2075f48435671ca5c950abce4f91ee/docs/policies/verification.md)・[private の TS プロジェクトのキャンセル処理での検討](../notes/test-combination-for-run-cancel.md)

mutation が調べるのは、実装を意図的に壊したとき、既存のテストがそれに気づくかどうかである。Code Polishy ではこれを追加検査（`supplemental`）に置く。仕様では通常のマージ前検査が通っても、そこで回していない追加検査は `NOT RUN` と報告する。通常のテストに合格したという記録から、テストの検出力まで確認したと読み取らずに済む。[追加検査の実行条件](https://github.com/riteofstring/code-polishy/blob/d960bd00be2075f48435671ca5c950abce4f91ee/docs/policies/verification.md#required-suite-model)

## 指定された対象と実際に選んだ対象

Go 実装の `explicitSelection` をたどると、`--files` で指定したディレクトリは、検査対象のファイルに展開される。`RequestedSelection.Operands` には正規化した指定パスが、`Expanded` には展開して重複を除いたパスが入る。この二つを見比べると、「どの範囲を頼んだか」と「期待したファイルが選ばれたか」を別々に確かめられる。ここで確認したのは対象選択の段階までで、個々のテストを実行した証拠は別途必要になる。[対象選択の実装](https://github.com/riteofstring/code-polishy/blob/d960bd00be2075f48435671ca5c950abce4f91ee/internal/repository/selection.go)

## feedback-loop で参考にするなら

まず、今ある結果を読んで「何を対象にしたか」「何が通ったか」「何を実行しなかったか」が分かるかを確かめたい。たとえば変更に関係するテストだけを回した場合は、「変更に関係するテストは成功。mutation は今回は未実行」と書ける。一方、mutator を起動して標準エラーに `0 source files` と出た場合は、実行したところ対象がゼロだったと分かる。その文で判断できるなら、同じ説明のために内部の `snapshot.json` まで読む理由はない。

これは適用案である。新しい設定項目を設ける判断材料は、今の結果では実行範囲を判別できなかった具体例とする。[既存テストが拾えない変更を測った事例](../knowledge/measure-tests-before-adding-practices.md)
