---
title: ws add 時に bookmark を自動で付ける + 適時 jj git export して git worktree list の整合性を取る
status: open
category: request
created: 2026-06-27T00:51:43+09:00
last_read:
open_entered: 2026-06-27T00:51:43+09:00
wip_entered:
blocked_entered:
pending_entered:
discarded_entered:
resolved_entered:
discard_reason:
pending_reason:
close_reason:
blocked_by:
origin: kawaz/bump-semver (dogfood 観察)
---

# ws add 時に bookmark を自動で付ける + 適時 jj git export して git worktree list の整合性を取る

## 概要

`jj ws add` 実行時に bookmark を WS 名で自動作成し、かつ節目で `jj git export` を呼ぶことで git tooling との整合性を保つ。

## 背景

## 現象 (= dogfood 観察)

`jj-worktree` 経由で `git worktree add` 相当を立てた後、`git worktree list` を見ると WS 名と同名の branch が「ある」ように見える行が出る。だが実際には:

- jj 側に bookmark なし (= `jj bookmark list` に該当 WS 名なし)
- git 側にも branch なし (= `git branch --list` に該当 WS 名なし)

つまり **git worktree list の表示はフェイク** (= ref が無いのに名前だけ見える)。これは「あるように見えて操作すると無い」の落とし穴で、kawaz/bump-semver の secondary workspace から push しようとした時に `vcs get current-branch` が空 / ambiguous で混乱する原因になった。

## 提案

`git worktree add` を `jj ws add` に差し替えて運用する想定なら、その時点で **bookmark も WS 名で勝手に作る** のが筋。bookmark の作成コストはほぼゼロ (jj bookmark create NAME -r @ 1 発) で、副作用も小さい。むしろ無いと:

- git worktree list と実体が乖離 (= フェイク表示)
- secondary workspace で feature 作業を始める時に「bookmark を自分で切る」 1 手間
- `vcs get current-branch` 系ツールが空を返してダウンストリームの判断が止まる

### 追加提案: 適時 jj git export

上記の bookmark 自動作成と合わせて、**節目で `jj git export` を呼ぶ** と git 側 ref と同期されて git tooling (= `git worktree list` / `git branch` / GH 連携) との整合が常に取れる。具体的には:

- `jj ws add` 直後
- `jj ws forget` 直前 (= 削除前に git ref を最新化、git worktree prune が走る)
- 他に bookmark を新規作成 / 移動した直後があれば

## part-outsider フラグ

bump-semver 側の dogfood で出た観察。jj-worktree の責務 / コンテキストは把握していないので、`bookmark 自動作成のタイミング` `WS 名と bookmark 名の衝突 (= 既存 bookmark がある場合の挙動)` `--no-bookmark の opt-out` 等の実装判断は当事者セッションに委ねる。

参考一次資料:
- jj docs (= `jj help bookmark` / `jj help git export`) で挙動を裏取りしてから採用判断してください
- kawaz/bump-semver の `docs/decisions/DR-0038-vcs-worktree-promote.md` (= secondary workspace 認識の現状)

## 受け入れ条件

- [ ] `jj ws add <NAME>` 実行後に bookmark `<NAME>` が自動作成される (もしくは `--no-bookmark` で opt-out 可能)
- [ ] `jj git export` が適切な節目で呼ばれ、`git worktree list` の表示と実態が一致する

## TODO

<!-- wip 時のみ -->
