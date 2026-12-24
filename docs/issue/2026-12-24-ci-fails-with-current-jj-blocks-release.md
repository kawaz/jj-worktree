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
- macOS で PR #4 のコードは走らせていない

## 直す順番 (案)

1. PR #4 を取り込む。実装を読んだ範囲で、取り込みを止める問題は見つからなかった。自動レビューの未解決の指摘が残っていて、`git worktree prune --dry-run` が失敗した時に lock の判定をせず workspace の記録を消す点などは、取り込んだ後に直せる
2. 下の修正を入れる (PR #4 の上に当てる形)
3. attestation の commit と一緒に push し、CI が通ることを確かめる

```diff
--- a/src/work
+++ b/src/work
@@ -37,19 +37,24 @@
     v
 }
 
-/// Parse workspace names from `jj workspace list` output.
-/// Each line format: "<wsname>: <change-id> <description>"
-fn parse_workspace_names(ws_list_output: &str) -> Vec<String> {
-    ws_list_output
+/// Names of the workspaces known to jj.
+///
+/// Reads them through a template instead of the default output, which is meant
+/// for people: jj 0.48 prints the current one as `default (current): ...`.
+/// `json(name)` keeps names that need quoting (e.g. with spaces) unambiguous.
+fn list_workspace_names(repo_root: &Path) -> Result<Vec<String>, Box<dyn std::error::Error>> {
+    let output = jj::run_stdout(
+        Some(repo_root),
+        &["workspace", "list", "-T", r#"json(name) ++ "\n""#],
+    )?;
+    parse_workspace_names(&output)
+}
+
+fn parse_workspace_names(output: &str) -> Result<Vec<String>, Box<dyn std::error::Error>> {
+    output
         .lines()
-        .filter_map(|line| {
-            let trimmed = line.trim();
-            if trimmed.is_empty() {
-                return None;
-            }
-            trimmed.split(':').next().map(|s| s.trim().to_string())
-        })
-        .filter(|name| !name.is_empty())
+        .filter(|line| !line.trim().is_empty())
+        .map(|line| Ok(serde_json::from_str::<String>(line.trim())?))
         .collect()
 }
 
@@ -257,10 +262,9 @@
         jj::find_repo_root(cwd).ok_or("not inside a jj repository (no .jj directory found)")?;
 
     // Get workspace list from jj
-    let ws_list_output = jj::run_stdout(Some(&repo_root), &["workspace", "list"])?;
 
     // Parse workspace names: each line starts with "<wsname>: ..."
-    let ws_names = parse_workspace_names(&ws_list_output);
+    let ws_names = list_workspace_names(&repo_root)?;
 
     if ws_names.is_empty() {
         return Ok(());
@@ -601,12 +605,11 @@
         Some(root) => root,
         None => return,
     };
-    let ws_list_output = match jj::run_stdout(Some(&repo_root), &["workspace", "list"]) {
-        Ok(output) => output,
-        Err(_) => return,
+    let Ok(ws_names) = list_workspace_names(&repo_root) else {
+        return;
     };
     let prune_view = git_prune_view(&repo_root, prune_args);
-    for ws_name in parse_workspace_names(&ws_list_output) {
+    for ws_name in ws_names {
         if PROTECTED_WORKSPACES.contains(&ws_name.as_str()) {
             continue;
         }
@@ -700,8 +703,7 @@
     repo_root: &Path,
     target_path: &Path,
 ) -> Result<String, Box<dyn std::error::Error>> {
-    let ws_list_output = jj::run_stdout(Some(repo_root), &["workspace", "list"])?;
-    let ws_names = parse_workspace_names(&ws_list_output);
+    let ws_names = list_workspace_names(repo_root)?;
 
     // Try to match by path
     for ws_name in &ws_names {
```
