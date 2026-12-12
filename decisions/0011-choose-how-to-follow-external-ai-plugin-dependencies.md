---
status: accepted
date: 2026-12-12
---

# Choose how to follow external AI plugin dependencies

## Context and Problem Statement

外から来る AI 向けの plugin は、apm で宣言している（[ADR-0003](0003-choose-the-manager-for-external-ai-plugin-dependencies.md)）。宣言には、配る側の何を追って更新するかも書く。追うものによって、届く変更と、届くまでに挟める確認が変わる。

plugin への依存は、配る側の何を追うか。

## Decision Drivers

* 配る側が届けると決めた変更だけが届くこと
* 第三者が公開した直後の版を避けられること

## Considered Options

* バージョンタグ
* main の最新の commit
* 版の範囲（実際の版は lockfile に任せる）

## Decision Outcome

Chosen option: "バージョンタグ", because 更新が来るのは、配る側が版を切ったときだけになる。タグには日時があるので、第三者の版は公開から日を置いて取り込める。main を追うと、plugin と関係の無い commit でも更新が来て、互いに依存するリポジトリでは片方の更新がもう片方の更新を呼び続ける。commit だけの更新には待つ基準になる日時も渡らない。範囲で書くと、版を選ぶのは apm になる。apm は範囲に合う最新の版を選び、公開からの日数では避けられない。

### Consequences

* Bad, because 自前の plugin は、どのリポジトリも版を切って配ることになり、切り忘れた変更は届かない
* Bad, because タグを打たない第三者の plugin はこの形で追えず、信頼できるかを都度確かめて取り込むことになる
