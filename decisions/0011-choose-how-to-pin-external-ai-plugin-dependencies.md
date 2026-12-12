---
status: accepted
date: 2026-12-12
---

# Choose how to pin external AI plugin dependencies

## Context and Problem Statement

リポジトリの外から来る AI 向けの plugin は、apm で宣言している（[ADR-0003](0003-choose-the-manager-for-external-ai-plugin-dependencies.md)）。外から来る物には、自分の別のリポジトリが配る自前の plugin と、第三者が配る plugin がある。宣言の1行には、どの plugin を使うかに加えて、どの時点のものを使うかを書く。その書き方で、入る中身と、更新が来るきっかけが決まる。

ここで決めるのは、自前の物も第三者の物も含めて、plugin を使う側の書き方。配る側がどう配るかは含めない。

外から来る plugin への依存を、どう指定するか。

## Decision Drivers

* 使っている plugin の版が変わったときだけ、更新が来ること
* 第三者が公開した直後の版を避けられること
* 同じ指定から、いつも同じ中身が入ること

## Considered Options

* commit の SHA に、バージョンタグを添える
* commit の SHA だけ
* バージョンタグだけ
* 版の範囲

## Decision Outcome

Chosen option: "commit の SHA に、バージョンタグを添える", because 中身は SHA が固定し、更新はタグで追える。更新が来るのは plugin の新しい版が出たときだけで、第三者の版は、タグの日時から公開後の日数を数えて待てる。SHA だけでは追う版が無く、main の最新の commit を追うことになり、plugin と関係の無い commit でも更新が来る。その更新には日時も渡らず、待てない。バージョンタグだけでは、タグが別の commit に付け替えられると、同じ指定が別の中身を指す。版の範囲では、どの版が入るかが指定から決まらず、apm は範囲に合う最新の版を、公開からの日数を見ずに選ぶ。

### Consequences

* Good, because 自前の物も第三者の物も同じ書き方になり、どの版を使っているかが宣言の1行で読める
* Bad, because 自前の plugin は、バージョンタグが付くまで他のリポジトリから使えない
* Neutral, because 第三者がバージョンタグを打ち、使う側が `minimumReleaseAge` のような待機を効かせられるように配っているかは、その配布者を信頼するかの判断材料の1つになる
