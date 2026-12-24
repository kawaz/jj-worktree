---
title: 今の jj ではテストが通らず、CI を待つようにした release が進まない
status: resolved
close_reason: implemented
category: bug
created: 2026-12-24
origin: kawaz/bump-semver のセッションから
---

# 今の jj ではテストが通らず、CI を待つようにした release が進まない

release.yml を「ci.yml が通ってから進む」形にした。ci.yml は `cargo install jj-cli --locked` で最新の jj を入れるので、今の jj で落ちるテストがあると release も止まる。CI が通っていない版を出さないための形なので、元に戻さずテストの側を直す。

## 観測 (2026-12-24、macOS、jj 0.47.1、`JJ_CONFIG=/dev/null`、`cargo test`)

- `add_via_shim_worktree_add`: 終わらない。jj が内部で呼ぶ `git worktree add --orphan` を shim がまた jj に変換し、再帰し続ける。**プロセスが約 3,400 個まで増えたので、直すまで手元で `just ci` / `just push` を走らせない**
- `remove_refuses_default_workspace`: 失敗する。期待は `protected`、実際は `no workspace found for path`

Linux の runner では確かめていない。PR #4 の CI は 2026-10-15 に 2 回とも失敗しているが、落ちた理由は見ていない。

## 関係する物

- PR #4 (外部の方から、OPEN) が、shim が知らない `git worktree` の呼び出しを本物の git に渡す変更で、1 件目と同じ現象を扱っている。2 件目が直るかは見ていない
- ci.yml に `timeout-minutes` が無いので、CI でも再帰すると job が長く止まりうる

## 影響

attestation と `build.yml` を入れた commit は、`just push` が上の再帰に当たるので push していない。この issue を直した後に一緒に push する。

## 原因と確認の結果 (2026-12-24 追記)

ネットワークを切り、プロセス数を 400 に制限した Linux のコンテナ (git 2.47.3) で `cargo test` を走らせた。

| コード | jj 0.46.0 | jj 0.48.0 |
|---|---|---|
| main | 1 件失敗 (再帰) | 2 件失敗 |
| PR #4 | 全部通る | 1 件失敗 (`remove_refuses_default_workspace`) |
| PR #4 + 下の修正 | 全部通る | 全部通る |

- **1 件目 (再帰)**: PR #4 が直す。親プロセスが jj の時は本物の git に渡す
- **2 件目**: PR #4 とは別の、このリポの不具合。jj 0.48.0 は `jj workspace list` で今の workspace を `default (current): ...` と表示する。`parse_workspace_names` は `:` より前を名前として読むので `default (current)` になり、パスの照合にも保護の判定にも当たらない
- **PR #4 の CI は動いていない**: 2 回とも job が 1 つも作られないまま失敗扱いになっている。テストの失敗ではない。初めての方の PR に要る実行の承認が付かず、期限が切れたと見ている

## 対応 (2026-12-24)

- PR #4 をマージした
- workspace の名前を `jj workspace list -T 'json(name) ++ "\n"'` で取るようにした。人向けの表示を読まないので、表示の変化に影響されない
- 直した後、macOS (jj 0.47.1) と Linux のコンテナ (jj 0.46.0、0.48.0) で全テストが通った

PR #4 の自動レビューの指摘のうち未解決の物は [pr4-review-leftovers](./2026-12-24-pr4-review-leftovers.md) に移した。
