# 6 問の根拠を探すと、索引の上位 3 件だけで 2 記事がそろったのは 2 問だった

## TL;DR

- 各問に必要な記事を 2 件ずつ先に選んだ。両方に辿り着けたのは、索引の見出しを文字で照合すると 6 問中 2 問、そこからリンクを 1 回辿ると 4 問だった。
- 届かなかった 2 問の関連ページに、何を照合できるかとリンクを追記した。同じ 6 問では全問で両方に辿れた。新しい質問への効果は未検証。
- 2026-12-13 に gpt-6.3-astra と Python で確認した。リンク先を候補に含めた結果であり、回答の正しさや作業の改善は測っていない。

## 結論

[質問から根拠を探す](../QUESTIONS.md)を、[目的別の索引](../INDEX.md)と並ぶ入口にする。複数の資料を組み合わせて初めて答えられる問いには、必要な根拠と、そこからは言えないことを残す。

## どの問いに使えるか

[Google Cloud Knowledge Catalog のゴールデン クエリ](../sources/google-knowledge-catalog.md)を参考に、よく似た語を含む記事だけで判断材料がそろうかを調べた。手元で検索したのは索引のリンク名で、Google Cloud、scout、recall の検索性能は測っていない。

## 採用した理由

「テストが全部通っても、壊れた検査を見逃すのはなぜか」では、テストの検出力を測った記事が見つかった。一方、別のロックが同じ拒否結果を返した private の TS プロジェクトの実例には届かなかった。そこで[テストの検出力の記事](measure-tests-before-adding-practices.md)に、拒否した仕組みを見分ける例としてリンクを加えた。

## 却下した案

| 案 | 却下した理由 |
| --- | --- |
| 上位に 1 件でも根拠があれば成功とする | 初回から 6 問すべてが成功になり、もう一つの根拠が欠けた 4 問を区別できない |
| リンク先を全部そのまま agent に渡す | 問い 2 では候補が 12 件増えた。全件を読ませる効果と費用は測っていない |

## 検証

| 項目 | 内容 |
| --- | --- |
| 検証日 | 2026-12-13 |
| モデル | gpt-6.3-astra。順位付けと集計は文字列の比較だけで行った |
| ツール | Python 3.15.3、標準ライブラリ |
| 対象 | [質問 1〜6 と各 2 件の根拠](../QUESTIONS.md)。索引は初回 152 項目、追記後 155 項目 |

### 再現手順

1. 以下をリポジトリのルートで Python で実行する。質問と見出しを小文字にして空白を除き、共通する連続 2 文字の種類が多い順に並べる。同点では索引順を保つ。
2. 各問について、上位 3 件に含まれた根拠の数、そこから Markdown のリンクを 1 回辿って含まれた数、増えた候補数を読む。リンク先の本文からさらに先へは進まない。
3. 追記前との違いを調べるには、下の表の問 3 と 6 で追加したリンクを集計から外す。初回以降に索引の項目も増えたので、上位 3 件が変わっていないかを確認する。

```python
from pathlib import Path
import re
s = Path('QUESTIONS.md').read_text()
questions = re.findall('^\\d+\\. (.+)$', s, re.M)
refs = [re.findall('\\]\\(([^)]+)\\)', row) for row in s.splitlines() if re.match('^\\| \\d+ ', row)]
index = re.findall('^- (?:検証|考察|出典)\u3000\\[([^\\]]+)\\]\\(([^)]+)\\)', Path('INDEX.md').read_text(), re.M)

def pairs(t):
    t = re.sub('\\s+', '', t.lower())
    return set(zip(t, t[1:]))
print(len(index), len(questions), len(refs))
for q, expected in zip(questions, refs):
    hits = sorted(index, key=lambda p: -len(pairs(q) & pairs(p[0])))[:3]
    direct = {p for _, p in hits}
    linked = set()
    for p in direct:
        for link in re.findall('\\]\\(([^)#]+)', Path(p).read_text()):
            if link.endswith('.md') and '://' not in link:
                linked.add(str((Path(p).parent / link).resolve().relative_to(Path.cwd())))
    print(len(direct & set(expected)), len((direct | linked) & set(expected)), len(linked - direct))
```

### 結果

| 問い | 上位 3 件だけ | リンクを 1 回辿る | 追記後に 1 回辿る |
| --- | --- | --- | --- |
| 1 scout の受信上限 | 2 | 2 | 2 |
| 2 同じ失敗の繰り返し | 1 | 2 | 2 |
| 3 テストの見逃し | 1 | 1 | 2 |
| 4 指示の効果 | 1 | 2 | 2 |
| 5 レビューの省略 | 2 | 2 | 2 |
| 6 仕様と実装の食い違い | 1 | 1 | 2 |

問 3 では[実装を壊した検証](measure-tests-before-adding-practices.md)から [private の TS プロジェクトの拒否理由](rejection-test-must-identify-the-guard.md)へ、問 6 では[入力 0 の反例](anneal-clamp-counterexample.md)から[証明の対象と範囲](../notes/declare-proof-target-and-scope.md)へリンクした。検索結果の上位 3 件だけで両方がそろったのは、追記後も 2 問だった。

## 見直す条件

[来歴を辿る手順](../notes/knowledge-retrieval.md)を使って、今回のリンク追加に使わなかった問いで測るとき。検索上位に正しい資料があっても、古い判断や未検証の提案を採用済みとして答えた場合も見直す。

## 採用後の記録

今回の反映先は質問の対応表、索引、上の 2 記事。ハーネスの変更はない。採点用の問いを見てリンクを補ったため、6 問中 6 問という結果を未知の問いの成功率には使えない。
