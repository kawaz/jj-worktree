---
title: release.yml semver gate を canonical pattern に合わせる (latest-release 並列 check 追加)
status: open
category: request
created: 2026-06-28T19:59:29+09:00
last_read:
open_entered: 2026-06-28T19:59:29+09:00
wip_entered:
blocked_entered:
pending_entered:
discarded_entered:
resolved_entered:
discard_reason:
pending_reason:
close_reason:
blocked_by:
origin: bump-semver dogfood
---

# release.yml semver gate を canonical pattern に合わせる (latest-release 並列 check 追加)

## 概要

bump-semver canonical (DR-0039) で release.yml の semver gate pattern が更新された。kawaz/die の dogfood で発覚した「downgrade を release.yml が止められない」事故型 (= `gh release view` 単独 gate で SemVer 比較してない) と同型の hole が本リポにもある。

## 背景

bump-semver canonical (DR-0039) で release.yml の semver gate pattern が更新された。kawaz/die の dogfood で発覚した「downgrade を release.yml が止められない」事故型 (= `gh release view` 単独 gate で SemVer 比較してない) と同型の hole が本リポにもある。

## 現状 (release.yml L18-32 該当)

`gh release view` の重複確認だけで semver compare gate 無し。

## 修正方針

bump-semver canonical の release.yml と DR-0039 を参照して check-version step を書き換え。canonical pattern: `latest-release` + `latest-tag` 並列 check + 最終 `gh release view` 重複 guard。

## 参考

- bump-semver の `.github/workflows/release.yml`
- bump-semver の docs/decisions/DR-0039-release-yml-semver-gate-pattern.md
- kawaz/die dogfood 報告: session 911732b3、2026-06-28

## 優先度

高 (= A 型 = downgrade 通る最弱の事故型)。bump-semver v0.43.0 release 後に着手推奨。

## 受け入れ条件

- [ ] check-version step が `latest-release` + `latest-tag` 並列 check + `gh release view` 重複 guard の canonical pattern になっている
- [ ] downgrade シナリオで release.yml が止められることを確認
