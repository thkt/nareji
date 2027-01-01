# 目的別の索引

| 目的 | テーマ |
| --- | --- |
| 開発の進め方 | [要求を決める](#要求を決める) / [設計を見直す](#設計を見直す) / [テストの見逃しを調べる](#テストの見逃しを調べる) |
| 検証と承認 | [状態遷移と証明](#状態遷移と証明) / [ブラウザテストとCI](#ブラウザテストとci) / [レビューとマージ](#レビューとマージ) |
| エージェントの使い方 | [スキルの効果を測る](#スキルの効果を測る) / [モデルと依頼文を選ぶ](#モデルと依頼文を選ぶ) / [長時間の作業と自動化](#長時間の作業と自動化) |
| 環境と情報共有 | [実行環境と権限](#実行環境と権限) / [道具と作業画面](#道具と作業画面) / [知識を共有する](#知識を共有する) |

[質問から根拠を探す](QUESTIONS.md)には、回答に必要な記事と、その記事だけでは判断できないことを並べています。

各節の冒頭は、関連記事を読み比べるための要約です。手元で試した結果は「検証」、これから試したい案は「考察」、外部の事例や主張を調べた記事は「出典」に分けました。

## 要求を決める

「必要だと思う」と「実際に起きた」を分ける。
起きたことなら記録や再現手順を探し、これから実現したいことなら誰が採用を決めるかを明らかにする。
意図を言い直せても、要求の根拠までは確かめられない。

- 検証　[要求の根拠を Issue に残す](knowledge/evidence-before-implementation.md)
- 考察　[scoping で人に判断を戻す条件](notes/development-flow-priorities.md)
- 考察　[Linear で議題を選ぶ](notes/team-agenda-before-scoping.md)
- 考察　[依頼とレビューの用語集（UI・UX、ゲーム、バックエンド、形式手法、日本語、調査、動画制作）](notes/vocabulary-for-asking-agents.md)
- 考察　[用語集の依頼と検証](notes/vocabulary/agent-requests-and-verification.md) / [UI/UX とプロダクト](notes/vocabulary/ui-ux-and-product.md) / [ゲーム](notes/vocabulary/games.md) / [形式手法](notes/vocabulary/formal-methods.md) / [バックエンド](notes/vocabulary/backend.md) / [動画制作](notes/vocabulary/video-production.md) / [調査](notes/vocabulary/research.md)
- 出典　[pstack で意図を自分の言葉に直す](sources/in-your-own-words-poteto.md)
- 出典　[IPA の要求管理ハンドブック](sources/ipa-requirements-management-handbook.md)
- 出典　[Reverse Spec Flow で既存コードから仕様を起こす](sources/reverse-spec-flow-aws.md)
- 出典　[Replica で試作品への反応を指示に変える](sources/replica-review-learnings.md)
- 出典　[Matt Pocock の聞き取りから振り返りまで](sources/pocock-skills-session-retro.md)
- 出典　[Pragmatic Partner が過去の制約を問い直し、人に判断を戻す条件](sources/pragmatic-partner-neon.md)
- 出典　[pstack の reframe と sharpen で問いを見直す](sources/pstack-reframe-and-sharpen.md)

## 設計を見直す

変更の影響を知りたいときは、時間切れ処理を一か所ずつ変えた実験から読む。
後から届くキャンセルの扱いは停止処理と終了理由の両方に響いた。
同じ変更が何度も必要になるときは、週ごとの振り返りで設計の共通点を探せる。

- 検証　[状態遷移を変えて要件同士の結びつきを調べる](knowledge/check-design-coupling-with-mutations.md)
- 検証　[一週間のバグ修正から設計を問い直す](knowledge/weekly-bugfix-retrospective.md)
- 検証　[コメントを消しても残った規則と実験の限界](knowledge/code-comments-for-agents.md)
- 考察　[同じ失敗が起きたとき、どこを変えるか](notes/where-to-prevent-recurring-failures.md)
- 考察　[人が確認する範囲を設計で狭められるか](notes/reduce-review-scope-by-design.md)
- 考察　[コメントから設計の不足を探す](notes/comments-as-design-gap-signal.md)
- 考察　[検証しやすい実装と人が読みやすい実装](notes/design-for-verification-over-human-reading.md)
- 出典　[pstack で応急処置の連鎖を防ぐ](sources/pstack-fix-root-causes.md)
- 出典　[Grok Build が開発の流れをエージェント前提に作り直す](sources/grok-build-reinventing-sdlc.md)
- 出典　[laiso が pstack の手順が守られるかを Claude Code で測った実験](sources/pstack-claude-code-experiment-laiso.md)
- 出典　[Web 設計で測るものと選択の条件](sources/system-design-in-five-pages.md)
- 出典　[定番のシステム設計・運用事例 11 選を一次資料から整理する](sources/classic-systems-engineering-case-studies.md)
- 出典　[Thoughtworks の標準的な選択を覆す条件](sources/sensible-defaults.md)
- 出典　[Anthropic の Rust 移行で検証に時間がかかった理由](sources/migrating-messages-api-to-rust-anthropic.md)
- 出典　[systomic でデザインシステムの約束を lint に移す](sources/systomic.md)
- 出典　[Serval がデザインシステムを面の役割と計算規則にする](sources/design-system-foundations-serval.md)
- 出典　[datafox と SemGuard でファイルをまたぐ規則を調べる](sources/datafox-semantic-guardrails.md)
- 出典　[Kuniwak が TDD の指示と設計の関係を調べた実験](sources/kuniwak-tdd-claude-code-experiment.md)
- 出典　[AEL で設計とコードを結び付けて検査する](sources/ael-agentic-engineering-language.md)
- 出典　[TypeScript 7.1 で分かれた Compiler API の入口と typescript/ast/is](sources/typescript-7-1-compiler-api-and-ast-is.md)

## テストの見逃しを調べる

feedback-loop では既存の380件のテストが、45通りの壊し方のうち12通りを見逃した。
private の TS プロジェクトでは検査を一つ壊しても別の検査が依頼を拒否した。
期待した結果が出たとき、どの仕組みがその結果を出したかまで区別できるかが手がかりになる。

- 検証　[実装を壊して既存テストの検出力を測る](knowledge/measure-tests-before-adding-practices.md)
- 検証　[private の TS プロジェクトで拒否の理由を見分ける](knowledge/rejection-test-must-identify-the-guard.md)
- 検証　[小さな関数でテストの書かせ方を比べる](knowledge/staged-test-writing-toy-trial.md)
- 考察　[繰り返す指摘を検査に移し、失敗の原因を切り分ける](notes/checks-from-human-judgment.md)
- 考察　[private の TS プロジェクトの中断処理をどのテストで守るか](notes/test-combination-for-run-cancel.md)
- 考察　[壊れ方から検証手法を選ぶ（Rust・TypeScript）](notes/choosing-verifiers-by-failure-mode.md)
- 考察　[TypeScript のプロジェクト別に検証手法を組み合わせる](notes/combine-ts-verifiers-by-project-type.md)
- 考察　[自分のリポジトリでの検証の道具の使い分けの棚卸し](notes/verification-tools-usage-in-own-repos.md)
- 出典　[コード品質とプロダクト品質を期待値の出どころで分ける](sources/kitasuke-code-and-product-quality.md)
- 出典　[TanStack Oracles で独立モデルと実装を比べる](sources/tanstack-oracles.md)
- 出典　[OpenClaw の test-audit](sources/test-audit-openclaw.md)
- 出典　[hadome でテストが呼ぶ関数の減少を検知する](sources/hadome.md)
- 出典　[フロントエンドでカバレッジ100%を求める理由](sources/coverage-100-bengo4.md)
- 出典　[Marko Marinovic がテストの見逃しを10件の植え込みで測るプロンプト](sources/marko-find-bugs-tests-would-miss-prompt.md)
- 出典　[poteto の rageprompt に見る検証パターン](sources/poteto-rageprompt-verification-patterns.md)
- 出典　[Addy Osmani のコーディングエージェント向けテスト設計（2026-12）](sources/addyosmani-testing-for-coding-agents.md)

## 状態遷移と証明

通知の例では XState と Lean の Veil が同じ2件の欠陥を見つけた。
違いは修正後にどこまで言えるか。
Veil ではクライアント数を固定せず、各クライアントへの表示が1回以内だとモデル上で証明できた。
実装にも同じ保証が及ぶかは別に確かめる。

- 検証　[XState で悪い状態への最短経路を探す](knowledge/state-machine-check-in-app-language.md)
- 検証　[同じ通知モデルを Lean の Veil で証明する](knowledge/state-machine-proof-in-lean-veil.md)
- 検証　[scout の受信上限を Kani で検証し、Anneal で取り込む](knowledge/scout-chunk-fits-anneal.md)
- 検証　[Anneal の証明失敗例で Rust の返り値と仕様を比べる](knowledge/anneal-clamp-counterexample.md)
- 検証　[製品の関数を Lean で証明する](knowledge/lean-proofs-in-products.md)
- 検証　[TypeScript から Lean の CLI をまとめて呼ぶ](knowledge/lean-function-from-typescript.md)
- 考察　[証明の対象と保証の範囲を書く](notes/declare-proof-target-and-scope.md)
- 考察　[形式手法・決定論的シミュレーション・ファジングの使い分け](notes/formal-methods-dst-fuzzing-as-verifiers.md)
- 考察　[定理モデルから実装を作り直す案](notes/regenerate-implementation-from-theorem-model.md)
- 考察　[AI の生成物を小さな検査器で判定する案](notes/ai-generates-trusted-checker-decides.md)
- 出典　[意図どおりでも意図が誤っていたらどうするか](sources/formal-verification-intent-poteto.md)
- 出典　[mizchi の Z3・TLA+ 実践手順](sources/formal-methods-playbook-mizchi.md)
- 出典　[TLA-ts で TypeScript を TLA+ に変換して検査する](sources/tla-ts-formally-verified-typescript.md)
- 出典　[Google の Anneal が Rust の検証範囲と仮定を残す方法](sources/google-anneal.md)
- 出典　[pstack の形式検証と状態図](sources/pstack-formal-verification.md)
- 出典　[PDD Kit で意図と仕様をレビューする](sources/pdd-kit.md)
- 出典　[AWS Project C2 と並行処理のバグ](sources/aws-project-c2-lean-verification.md)
- 出典　[SQL 最適化と Lean の証明](sources/lean-proved-sql-optimizer-post.md)
- 出典　[freee が業務ルールを Lean で守る仕組み](sources/freee-lean-guardrails-for-agents.md)
- 出典　[code-proof が Lean で欠陥を探し、C では不在を証明する範囲](sources/code-proof-lean-skill.md)
- 出典　[Ben Holmes が性質テストと TLA+ を検証ループに置く考え](sources/agent-verification-loop-bholmes.md)

## ブラウザテストとCI

CI が遅いときは、どのテストを走らせるかと、各テストをどこで走らせるかを分けて考える。
前者には E2E の選択実行、後者には DOM の処理時間の比較や外部 API の代替が参考になる。

- 考察　[UI の制約を文書から実ブラウザまでの5層で確かめる案](notes/verification-layers-for-ui-constraints.md)
- 出典　[E2E の範囲と選択実行を扱う9件の比較](sources/e2e-thickness-and-test-selection.md)
- 出典　[E2E のページ網羅率と RPC 網羅率](sources/e2e-page-rpc-coverage-knowledgework.md)
- 出典　[tsuemura が E2E を主軸にし、利用者の振る舞いを分母にする考え](sources/all-e2e-tsuemura.md)
- 出典　[階層化自動テストで E2E を流れだけに絞る考え](sources/layered-automated-tests-ickx.md)
- 出典　[DOM エミュレーションと実ブラウザの時間内訳](sources/cost-of-the-dom-ypresto.md)
- 出典　[Bombadil で UI の異常を再現する操作列を短くする](sources/bombadil-ui-properties.md)
- 出典　[emulate で外部 API を手元に再現する](sources/emulate.md)
- 検証　[tsrs と Bun の型チェック・lint を比べ、Bun 1.5 に寄せると判断する](knowledge/tsrs-vs-bun-check-typecheck.md)
- 出典　[CI を速くするプロンプトの照合と実測](sources/ci-under-one-minute-prompt.md)
- 出典　[OpenClaw の CI の計算資源削減](sources/openclaw-ci-cost-reduction.md)
- 出典　[Modern Web Guidance の効果を測る](sources/modern-web-guidance.md)
- 出典　[agent-browser がガイドの適用を確かめる範囲](sources/agent-browser-modern-web-guidance.md)
- 出典　[Ramp が CI の時間を測り改善した手順](sources/ramp-ci-3x-faster.md)
- 出典　[Blacksmith で GitHub Actions の runner を替える](sources/blacksmith-github-actions-runner.md)
- 出典　[Bun 1.5 の AOT コンパイルの仕組みと、JIT のまま残す条件](sources/bun-1-5-aot-compilation.md)
- 出典　[Rajat Gupta が挙げる CI/CD 高速化の 59 項目](sources/cicd-59-optimizations-0xrajat.md)
- 出典　[gh event listen で PR と CI の変化を待つ](sources/gh-event-listen.md)
- 出典　[E2E で画面だけを見る場合と内部状態も見る場合](sources/e2e-blackbox-vs-graybox-ai-agents.md)
- 出典　[Nate Berkopec が E2E のブラックボックスを基本にし、ユニットテストを書かない方針](sources/nateberkopec-e2e-blackbox-no-unit-tests.md)
- 出典　[arbitre で GitHub Actions を検査・修正・ローカル実行する](sources/arbitre-github-actions-lint-and-run.md)
- 出典　[Ben Holmes が検証ループを少なく・速く・強くする考え](sources/agent-verification-loop-bholmes.md)

## レビューとマージ

「決めた項目をすべて満たしたか」と「ほかに欠陥がないか」では、レビューを終える条件が違う。
人に残す判断を考えるときは、誤りを戻せるか、気づけるか、見る人が判断できるか、判断力を保ちたい領域かを照らし合わせる。

- 考察　[適合・充足・利用者視点の検証・欠陥探索を分ける](notes/review-kinds-by-criterion.md)
- 考察　[人のレビューを残す4つの軸](notes/where-to-keep-human-review.md)
- 考察　[承認を検査に移す前に測ること](notes/delegating-merge-approval-to-checks.md)
- 考察　[AI に任せた仕事を自分で判断する](notes/critical-thinking-with-agents.md)
- 出典　[人の判断を機械の検査に移す前に決めること](sources/kitasuke-human-judgment.md)
- 出典　[Anthropic がマージ後の不具合から人のレビューを残す範囲を決めた方法](sources/anthropic-pr-approval-outcomes.md)
- 出典　[Anthropic の OSS Scanner が報告とパッチの初期結果をまとめた](sources/anthropic-oss-scanner-dec-2026.md)
- 出典　[OpenHack が手元でソース診断と侵入テストを回す](sources/openhack-local-security-scanner.md)
- 出典　[Claude Code チームの検証とレビューの自動化](sources/claude-code-team-verification.md)
- 出典　[Code Polishy の完了条件](sources/code-polishy-verification.md)
- 出典　[コードベースを総点検するプロンプト集](sources/codebase-sweep-prompts.md)
- 出典　[master prompt で既存プロジェクトを点検するチェックリスト](sources/master-prompt-vibecoded-gabriel.md)
- 出典　[Zevorn の設計から実装へ降りる段階的レビュー](sources/zevorn-layered-code-review.md)
- 出典　[shadcn の improve で監査対象を絞る](sources/improve-skill-shadcn.md)
- 出典　[Magpie がマージに求める証拠](sources/magpie-agent-development.md)
- 出典　[oxc-factory が変更パスで分けるマージ条件](sources/oxc-factory.md)
- 出典　[Uber の開発からマージまでの検査](sources/uber-software-factory.md)
- 出典　[Matt Palmer と Lauren Tan のソフトウェア工場の対談](sources/poteto-software-factories-talk.md)
- 出典　[Joey Chilson が利用者の立場でアプリを使わせる方法](sources/joeychilson-agent-use-app-over-code-review.md)
- 出典　[Tejas Kumar が振り返る人への引き継ぎの失敗](sources/tejas-kumar-ai-software-factories-fail.md)
- 出典　[Ryan Saxe が利用者としての検証を繰り返す方法](sources/rcsaxe-agent-user-testing-loop.md)
- 出典　[Addy Osmani がアプリをエージェントに確かめさせる作り方をまとめた 10 のコツ](sources/addyosmani-claude-code-build-apps.md)
- 出典　[Addy Osmani が大きな仕事をエージェントに渡すときの聞き取り、規則、確認の範囲](sources/addyosmani-hand-bigger-work.md)
- 出典　[勝間 亮がレビュー依頼を下見だけ任せ、承認は自分で行う運用](sources/chief-of-staff-agent-mosh.md)
- 出典　[Ben Holmes が検証ループを少なく・速く・強くする考え](sources/agent-verification-loop-bholmes.md)

## スキルの効果を測る

指示を守ったかと、成果が良くなったかを別々に測る。
たとえば設計文書なら、指定の見出しがそろっているかは前者、会話を知らない別のエージェントが文書だけで設計を説明できるかは後者にあたる。

- 考察　[AGENTS.md とスキルの量を変えて成果を比べる](notes/agent-instruction-comparison.md)
- 考察　[@poteto が新しいプロジェクトで使う 3 つのスキル](notes/poteto-three-elemental-skills.md)
- 考察　[poteto と pstack の頁の入口](notes/poteto-and-pstack-index.md)
- 出典　[Lauren Tan が指示を残す前に比べる 3 条件と、判断を任せる 7 つの手段](sources/poteto-agent-instructions-eval.md)
- 出典　[スキルの評価と scoping の例](sources/skill-evals-makarevych.md)
- 出典　[LLM の評価で何を確かめるか](sources/llm-evals-makarevych.md)
- 出典　[評価を先に書いて開発する](sources/eval-driven-development-makarevych.md)
- 出典　[出荷する機能に合う評価基盤の選び方](sources/eval-frameworks-makarevych.md)
- 出典　[Astryx が CLI の設計を同じ課題で比較した方法](sources/astryx-agent-evals.md)
- 出典　[Elephant-Goldfish で設計文書の伝わり方を試す](sources/elephant-goldfish-model.md)
- 出典　[Hill-Climb で改善を採用する条件](sources/hill-climb.md)
- 出典　[Addy Osmani のスキルを開発工程に割り当てる](sources/addyosmani-agent-skills.md)
- 検証　[依頼にある3条件を指示にも書くか、合格数と使用量で判断する](knowledge/harness-brief-per-success.md)
- 出典　[同じモデルで計画・作業・検証の分け方を比べる](sources/team-harness-briefs-and-verifier-movez.md)

## モデルと依頼文を選ぶ

回答が期待と違ったら、依頼文、モデル、仕事の分け方のどこを変えるかを決める。
たとえば回答の読みやすさが問題なら、窓口のモデルと実作業を担うモデルを分ける案がある。
効果は未検証。

- 考察　[読みやすいモデルに指揮を任せる案](notes/readable-orchestrator-model.md)
- 考察　[Gemini に作業を渡す CLI の設計](notes/gemini-api-cli-delegation.md)
- 考察　[確率を数字で返す判断モデルを手前の振り分けに使う案](notes/decision-model-probability-for-routing.md)
- 出典　[Claude のモデル選択と Fable への頼み方](sources/claude-model-choice-and-fable-prompting.md)
- 出典　[Codex で GPT-6.2 系に頼む方法](sources/prompting-gpt-6-2-in-codex-openai.md)
- 出典　[Amazon Ergo の発表](sources/amazon-ergo-open-weights.md)
- 出典　[Lydia Hallie の Claude Code 活用法](sources/rethinking-claude-code-best-practices-hallie.md)
- 出典　[Boris Cherny の Claude Code 活用法（2026-12）](sources/boris-cherny-claude-code-workflow-2026-12.md)
- 出典　[poteto と davis7 の大胆な依頼の例](sources/delusional-prompts-poteto-davis7.md)
- 出典　[Alex Finn の AI 活用の7項目](sources/ambition-playbook-alexfinn.md)
- 出典　[poteto-mode の24原則](sources/poteto-mode-principles.md)
- 出典　[Parallel の検索精度と費用の比較条件](sources/parallel-search-is-the-new-bottleneck.md)
- 出典　[GPT-6.3 への移行とプロンプトを削って比べる方法](sources/openai-gpt-6-3-latest-model-guide.md)
- 出典　[Search Smuggling で検索語に予想が混ざる影響を調べる](sources/search-smuggling-dan-shapiro.md)
- 出典　[2体の DAT で最後に答える側のペルソナを選んだ実験](sources/two-agent-dat-personas-makino.md)
- 出典　[Theo が挙げるコードベース改善のプロンプト10本](sources/theo-codebase-improvement-prompts.md)
- 出典　[Thariq が slop を避けるために判断の一覧を出させる依頼文](sources/trq212-taste-decisions-prompt.md)
- 出典　[Opus 5.6 のガイドから、モデルに依存しない依頼の書き方を残す](sources/opus-5-6-guide-model-independent-prompting.md)

## 長時間の作業と自動化

作業を始めるきっかけにはイベント購読、終える条件には Stop hook の実験が参考になる。
Claude Code と Codex で共通の完了判定を試せたが、長いテストでどう動くかは未確認。

- 検証　[Stop hook で完了判定を実行する](knowledge/stop-hook-done-command.md)
- 検証　[作業を続けさせる Stop hook の返し方](knowledge/stop-hook-return-channels.md)
- 考察　[手持ちのミニ PC でハーネスの改善実験を回し続ける](notes/continuous-harness-experiments.md)
- 考察　[依頼と返事待ちを見分けるツールの計画](notes/personal-task-follow-up.md)
- 考察　[AI の調整力が組織の規模を決めるという理論論文](notes/organizing-intelligence-coordination.md)
- 出典　[MCP Events で作業を始める](sources/mcp-events-extension.md)
- 出典　[gh event listen で PR と CI の変化を待つ](sources/gh-event-listen.md)
- 出典　[pstack で一晩作業させる条件](sources/pstack-overnight-and-self-starting-loops.md)
- 出典　[現在時刻と返答待ちの扱い](sources/time-awareness-and-async-input-openai.md)
- 出典　[常時稼働の Touka・Pi・Dots の比較](sources/always-on-agents.md)
- 出典　[Grok Bot に任せる作業の例](sources/automate-anything-grok-bot.md)
- 出典　[Matt Pocock の VECTOR 法で非コード業務を AI に任せる](sources/vector-method-matt-pocock.md)
- 出典　[Grok Bot 1.0 の仕組み](sources/grok-bot-1-0-deep-dive.md)
- 出典　[サブエージェントを一つのループに戻す時期](sources/fold-subagents-into-main-loop.md)
- 出典　[トヨタ生産方式に学ぶ異常停止と作業量の調整](sources/toyota-production-system.md)
- 出典　[ChatGPT の Persistent モードとゴールモード](sources/chatgpt-long-running-work.md)
- 出典　[対話の窓口と進行管理を分ける3層構成](sources/ryanvogel-three-layer-agent-workflow.md)
- 出典　[ASRI が組織・通信・学習の設計を変えた実験](sources/agent-management-science.md)
- 出典　[Grok Bot 公式ガイドに見る複数 bot の運用](sources/grok-bot-official-guides.md)
- 出典　[GPT-6.3 Astra の持続的推論と期限管理](sources/openai-persistent-reasoning.md)
- 出典　[@poteto が Grok Build Projects の 7 日間の統計と運用を画像で示した投稿](sources/poteto-grok-build-projects-7-day-stats.md)
- 出典　[勝間 亮が窓口のエージェント1体で並列作業を回した事例](sources/chief-of-staff-agent-mosh.md)

## 実行環境と権限

ファイルへのアクセス、外への通信、認証情報の置き場所を分けて確認する。
apple/container の実験はホストのどこまで見えるか、Docker Sandboxes の実験は通信先の制限とログイン情報の扱いを調べている。

- 検証　[apple/container でマウントした worktree の範囲を確かめる](knowledge/agent-in-apple-container.md)
- 検証　[Docker Sandboxes で通信とトークンの扱いを確かめる](knowledge/agent-in-docker-sandboxes.md)
- 検証　[Bash の書き方を変えて公開コマンドの検査を試す](knowledge/command-string-gate-misses-publish-spellings.md)
- 考察　[Renovate・Dependabot と Socket Zero の併用案](notes/free-tier-security-patches-with-socket-patch-only.md)
- 出典　[Mike Dalessio の「Semantic Versioning is Dead」と単調増加バージョンへの移行](sources/semantic-versioning-is-dead-mike-dalessio.md)
- 出典　[apple/container の設計](sources/apple-container.md)
- 出典　[go-linux がホストへのアクセスを許す条件](sources/go-linux.md)
- 出典　[Anthropic の Zero Trust 手引き](sources/zero-trust-for-ai-agents-anthropic.md)
- 出典　[AWS Continuum による権限の点検](sources/aws-continuum-for-agents.md)
- 出典　[意図しない事故を防ぐ環境点検](sources/ai-codebase-safety-audit-prompt.md)
- 出典　[deepsec が調査対象を絞る仕組み](sources/deepsec.md)
- 出典　[Mantis が指摘の再現性と深刻度を確かめる手順](sources/mantis-security-toolkit.md)
- 出典　[unkernel が Linux を WebAssembly で動かす仕組み](sources/unkernel-linux-wasm.md)
- 出典　[mekiki でパッケージを導入前に点検する](sources/mekiki-oss-verification.md)
- 出典　[gh-secure でリポジトリのセキュリティ設定を有効にするコマンド](sources/gh-secure.md)

## 道具と作業画面

手元で操作を再現するなら Dia と macOS の接続手順、結果を人に見せるなら T3 Code のグラフ表示を参照する。
ログの集計では結果と一緒に読めた行数を返すと、入力の取りこぼしに気づける。

- 検証　[scout で資料を探すときの Brave と Parallel の使い分け](knowledge/scout-search.md)
- 検証　[Claude Code と Codex から Dia と macOS を操作する](knowledge/dia-and-macos-apps-via-mcp.md)
- 検証　[T3 Code の ACP 返信にグラフを表示する](knowledge/charts-in-acp-agent-replies.md)
- 検証　[private の TS プロジェクトのログ集計で入力例と解釈できた行数を示す](knowledge/code-mode-log-aggregation.md)

## 知識を共有する

暗黙の判断を集める入口には下書きへの訂正や共有部品への要望がある。
何度も同じ訂正が出たら、規則に移すか、いつ見直すかを lint の事例から考えられる。

- 検証　[質問に必要な根拠が索引とリンクから見つかるか](knowledge/question-evidence-lookup.md)
- 考察　[質問から判断の来歴を辿り、作業結果まで確かめる](notes/knowledge-retrieval.md)
- 考察　[下書きへの反応から暗黙知を集める](notes/collect-implicit-knowledge-by-reaction.md)
- 考察　[共有ライブラリへの要望を集める](notes/feedback-intake-for-shared-libraries.md)
- 考察　[MAPE-K で lint 規則の採用と見直しを考える](notes/mape-k-lint-rules.md)
- 考察　[提案を行動につなげるピッチの構成](notes/pitch-structure-for-proposals.md)
- 出典　[Google Cloud Knowledge Catalog が質問に答えるために集める情報](sources/google-knowledge-catalog.md)
- 出典　[マネーフォワードのデザインシステムへの意見収集](sources/design-system-feedback-loop-moneyforward.md)
- 出典　[Notion に個人の前提を集めてツール間で共有する](sources/notion-aboutme-ssot.md)
- 出典　[AI を使っても書き手の声を残す](sources/ai-writing-articulation-sunilpai.md)
- 出典　[tsuzuri で一文ごとの意図を記録する](sources/tsuzuri-sentence-intent.md)
- 出典　[poteto の講演 All Code Is Slop](sources/all-code-is-slop-poteto-talk.md)
- 出典　[No AI Slop 宣言と手元の資料の比較](sources/no-ai-slop-manifesto.md)
- 出典　[Vjeux が期待を外すたびに行う短い振り返り](sources/vjeux-agent-mini-retro.md)
- 出典　[引き継ぎで判断をスキルと育つ正本に分ける](sources/designing-for-absence-tokium.md)
