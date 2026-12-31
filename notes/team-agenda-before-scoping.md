# scoping の前にチームの議題を Linear で扱う

2026-11-29 時点の運用案。チームがこれから判断する議題は Linear Project にまとめ、着手を決めた調査や実装は scoping を経て GitHub Issue にする。プロジェクトをまたいで「何を決める必要があるか」を見渡せるようにし、GitHub を普段使わない人も事例を持ち込めるようにしたい。チームでの運用は未検証である。

## 何を一つの議題にするか

チームで独立して答えを出したい問いを、一つの Project にする。同じ問いに関する問い合わせや既存の不具合報告は、その Project の判断材料に加える。議題を持ち込む人は「何が起きたか」「何を相談したいか」を書けばよい。運用案では、議題の一覧をリポジトリ単位に分けず、定例で一緒に開く。

## Productboard の product brief を Linear の議題に使う

Productboard は、作るものを決める前に、取り組む価値があるかを確かめるための短い文書を product brief と呼ぶ。対象者と困りごと、現在の回避策、今取り組む理由、改善を判断する目安、制約や未確認の仮説をまとめる。成功の目安には、機能を出した日よりも、利用者の行動や負担がどう変われば成功と言えるかを書く。調査で分かったことがあれば書き直す。記事は1〜2ページを目安とし、小さく明確な修正はそのまま進めてもよいとしている。[Productboard の product brief 解説とテンプレート](https://www.productboard.com/glossary/product-brief/)

チームでは Linear Project の概要を brief の置き場所にする。たとえば CI の診断なら「診断ツールを導入する」を成功条件にすると、導入後も担当者が再実行を繰り返しているかを見落とす。「担当者が最初の失敗ログから終了理由を特定できる」なら、過去のログを一件読んで、今の方法でどこまで分かるかを先に確かめられる。結果を概要に戻し、次に調査するか、実装に進むか、見送るかを決める。個人であれば、既存メモに再検討の条件を一行残すだけでもよい。[Linear のアイデア段階からの計画例](https://linear.app/learn/project-planning)

Productboard 自体を議題の置き場所に選ぶ場合は、既存 Issue との関係に注意が要る。公式連携では Productboard の feature から GitHub Issue を新規作成し、両者を行き来できる。すでにある GitHub Issue を後から feature に紐づける操作は、この連携ではサポートされていない。過去の Issue も議論の根拠に使いたい今回の案では、Productboard からは brief の書き方を取り入れ、Linear に根拠を集める。[Productboard の GitHub 連携と制約](https://support.productboard.com/hc/en-us/articles/360056319254-Integrate-with-GitHub-Issues)

## GitHub Issue をどう結ぶか

Project の Resources に外部リンクを追加し、議題との関係が分かる名前を付ける。「判断材料」は相談のきっかけになった既存 Issue や検証記録。「決定後の調査」「決定後の実装」は、話し合いの結果、着手を決めた仕事である。該当する作業 Issue がすでにあればそれを使い、新規なら scoping で範囲を決めて作る。作業 Issue からも Project の決定へリンクする。まずは URL で結び、進捗の自動同期が必要になった時点で連携を検討する。[Linear Project の外部リンク](https://linear.app/docs/projects#external-links)・[GitHub Issues との同期](https://linear.app/docs/github-to-linear)

たとえば「CI 失敗の理由を再実行せずに特定できるようにするか」が議題なら、feedback-loop #207 と everystate の検証記録が判断材料になる。検証では、終了理由を記録すると既知の不具合をログから検出できた。実際の CI で診断に困った事例があるかは未確認である。「過去の失敗を一件調べる」と決めたら、その調査を Issue にする。「既存ログで十分」と判断したら、理由を Project に残して議題を閉じる。どちらの結論でも、何を根拠に決めたかをチームが後から確認できる。[feedback-loop #207](https://github.com/thkt/feedback-loop/issues/207)・[everystate の検証記録](test-combination-for-run-cancel.md)
