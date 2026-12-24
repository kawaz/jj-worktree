---
title: PR #4 の自動レビューで未解決のまま残った指摘を直す
status: open
category: bug
created: 2026-12-24
origin: PR #4 のレビュー
---

# PR #4 の自動レビューで未解決のまま残った指摘を直す

PR #4 を取り込んだ時に残っていた指摘。どれもコードを読んだだけで、再現はしていない。

- [ ] `git worktree prune --dry-run` の結果を取れなかった時 (`git_prune_view` が `None`)、lock や `--expire` を見ずに、ディレクトリの無い workspace の記録を消す。取れなければ何も消さない方が安全
- [ ] `git_prune_view` は `<repo_root>/.git/worktrees` を直接読む。`.git` がファイルのリポでは管理領域が見つからず、lock された worktree を見落とす。`git rev-parse --git-common-dir` で解決する
- [ ] colocate でないリポでは、jj の workspace が git の worktree として登録されない。`git worktree list --porcelain` を本物の git に渡すと、workspace が一覧に出ない
- [ ] リポのディレクトリの外に作った workspace への `git worktree remove` は、変換されずに本物の git に渡る
