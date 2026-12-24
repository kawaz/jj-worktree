---
title: 次のリリースで成果物の attestation を検証する
status: resolved
category: task
created: 2026-12-24
origin: kawaz/bump-semver のセッションから
close_reason: implemented
---

# 次のリリースで成果物の attestation を検証する

成果物に `actions/attest` で attestation を付ける構成 (`build.yml` と `release.yml`) を入れた。`build.yml` は version を上げた push でしか動かないので、actionlint を通しただけで、実際の動作は未確認。壊れていても tag と release を作る前に止まる。

次のリリースの後に、公開された成果物を全部検証してこの issue を閉じる。

```bash
V=<リリースした version> REPO=jj-worktree
d=$(mktemp -d) && gh release download "v$V" -R "kawaz/$REPO" -D "$d"
for f in "$d"/*; do
  gh attestation verify "$f" --repo "kawaz/$REPO" \
    --signer-workflow "kawaz/$REPO/.github/workflows/build.yml" >/dev/null 2>&1 || echo "NG: $f"
done
```

決まりと背景は claude-rules-personal の reference `justfile/release-pipeline` の「成果物の attestation」にある。

## 結果 (2026-12-24)

v0.3.0 で確認した。成果物 12 個が全部検証に通った。macOS のバイナリは Developer ID の署名が付いたまま動く。12 個を同時に検証すると 1 個が一時的に失敗したが、単独でやり直すと通った。
