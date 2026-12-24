---
title: 今の jj ではテストが通らず、CI を待つようにした release が進まない
status: open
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
