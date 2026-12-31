# poteto と pstack の頁の入口（2026-12）

このリポジトリにある、Lauren Tan（@poteto）と pstack に関する頁を、テーマごとに並べた入口である。各頁の主張と照合結果は、リンク先に書く。この頁は案内であり、新しい検証ではない。

## TL;DR

- poteto と pstack の頁は、意図の言い直し、指示と原則、検証、長時間の運用、形式検証に分かれる。
- 同じ著者でも、講演、投稿、skill の本文では、書いてある範囲が違う。採否は各頁の照合を読んで決める。
- 2026-12-31 に GitHub で見た poteto 側の道具は、下の「2026-12-31 に見た道具」に未検証の curator notes として残す。

| 項目 | 内容 |
| --- | --- |
| 出典 | このリポジトリの既存頁。道具の所在は 2026-12-31 に GitHub で確認した |
| 考察日 | 2026-12-31 |
| 考察の材料 | 下に並べた頁と、GitHub 上の公開リポジトリ |
| 検証 | なし。リンク先の頁も、多くは照合であり、手元での再現ではない |

## 意図と言葉

- [意図を自分の言葉に直す](../sources/in-your-own-words-poteto.md)：作業の前に、目的と問題を自分の言葉で言い直させる skill の照合である。
- [頼み文を直す reframe と sharpen](../sources/pstack-reframe-and-sharpen.md)：何を作るかと言い直す skill と、進め方と確かめ方を足す skill の照合である。
- [依頼とレビューの用語集](vocabulary-for-asking-agents.md)：名前で指せないと頼めない、という投稿をきっかけにした用語集である。

## 指示と原則

- [poteto-mode の24原則](../sources/poteto-mode-principles.md)：pstack の入口 skill が並べる原則を、5本の軸として読む。
- [指示を残す前に比べる 3 条件](../sources/poteto-agent-instructions-eval.md)：結果を確かめる手段を先に置く、という整理の照合である。
- [新しいプロジェクトで使う 3 つのスキル](poteto-three-elemental-skills.md)：`/design-principles`、`/project-goals`、`/empirical-research` の役割の考察である。
- [All Code Is Slop の講演](../sources/all-code-is-slop-poteto-talk.md)：コードの品質を、コードベースと検査の側で保つ講演の照合である。
- [大胆な依頼の例](../sources/delusional-prompts-poteto-davis7.md)：届きそうにない目標を置く依頼と、davis7 の解説の整理である。

## 検証

- [rageprompt に見る検証パターン](../sources/poteto-rageprompt-verification-patterns.md)：起動して確かめる、性質で書く、といった検証の型の整理である。
- [根本原因を直す原則](../sources/pstack-fix-root-causes.md)：応急処置を広げない、という原則の照合である。
- [laiso が pstack の手順の遵守を測った実験](../sources/pstack-claude-code-experiment-laiso.md)：手順が実行ログで守られるかを比べた記事の照合である。
- [7 日間の統計と運用](../sources/poteto-grok-build-projects-7-day-stats.md)：新しいプロジェクトの運用を画像で示した投稿の整理である。

## 長時間の作業と工場

- [一晩作業させる条件](../sources/pstack-overnight-and-self-starting-loops.md)：席を離れて agent に任せる段の照合である。
- [ソフトウェア工場の対談](../sources/poteto-software-factories-talk.md)：自動化の前にループの品質を上げる、という対談の照合である。

## 形式検証

- [形式検証と状態図](../sources/pstack-formal-verification.md)：状態機械を TLA+ で検査し、図にする skill の照合である。
- [意図どおりでも意図が誤っていたらどうするか](../sources/formal-verification-intent-poteto.md)：検証は意図への一致までで、意図の正しさは保証しない、という発言の整理である。
- [壊れ方から検証手法を選ぶ](choosing-verifiers-by-failure-mode.md)：形式検証を含む検証手法の選び方の考察である。関連する形式検証の頁は、その頁の一覧から辿れる。

## 2026-12-31 に見た道具

以下は、2026-12-31 に GitHub で所在と更新の様子を見た記録である。手元では動かしていない（未検証）。採否の判断ではない。

- [pstack](https://github.com/cursor/plugins/tree/main/pstack)：`cursor/plugins` の `main` にある。`plugin.json` の版は `0.15.51`。同じ日時点で更新が続いていた。
- [poteto/verification-skill-example](https://github.com/poteto/verification-skill-example)：機能マップつきの検証 skill の見本である。ライセンスのファイルは無かった。
- [poteto/how](https://github.com/poteto/how)：アーキテクチャを説明する skill である。最後の更新は 2026-04 だった。
- [poteto/brainmaxxing](https://github.com/poteto/brainmaxxing)：reflect / ruminate の記憶の道具である。最後の更新は 2026-02 で、その後は止まっていた。
- [poteto/noodle](https://github.com/poteto/noodle)：skill を回すスケジューリングのループで、Go で書かれている。最新のリリースは `v0.1.5`。最後の push は 2026-03-19 で、その後は止まっていた。文書は [poteto.github.io/noodle](https://poteto.github.io/noodle/) にある。

## 確かめていないこと

- 上の道具を、手元の環境で動かしたときの挙動。
- 各頁の主張を、今の pstack の版で再現した結果。

## 見直す条件

- poteto か pstack の頁をこのリポジトリに足したとき。この入口にも1行足す。
- 上の道具の所在、版、更新の様子が変わったとき。
