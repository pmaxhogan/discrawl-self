---
summary: "Release checklist for discrawl-self (GitHub release binaries via GoReleaser)"
---

# Releasing `discrawl`

Always do all steps below. No partial releases.

Assumptions:
- Repo: `Microck/discrawl-self`
- Binary: `discrawl`
- GoReleaser config: `.goreleaser.yaml`

## 0) Prereqs

- Clean working tree on `main`
- Go toolchain from `go.mod`
- GitHub CLI authenticated
- CI green on `main`

## 1) Verify build + tests

```sh
go run github.com/golangci/golangci-lint/v2/cmd/golangci-lint@v2.5.0 run
go test ./... -coverprofile=coverage.out
go tool cover -func=coverage.out | tail -n 1
go build -o /tmp/discrawl ./cmd/discrawl
gh run list -L 5 --branch main
```

Coverage floor: `80%+`

## 2) Update changelog

Add a new section in `CHANGELOG.md`.

Example:

- `## 0.2.0 - 2026-03-08`

## 3) Commit, tag, push

```sh
git checkout main
git pull --ff-only origin main
git commit -am "release: vX.Y.Z"
git tag -a vX.Y.Z -m "Release X.Y.Z"
git push origin main --tags
```

## 4) Verify GitHub release assets

The tag push triggers `.github/workflows/release.yml`.

```sh
gh run list -L 5 --workflow release.yml
gh release view vX.Y.Z
```

Confirm assets exist for:

- `darwin_amd64`
- `darwin_arm64`
- `linux_amd64`
- `linux_arm64`
- `windows_amd64`
- `windows_arm64`

## 5) Verify install paths

After tagging a real release, verify the two supported install paths:

1. GitHub release archive download
2. source build from the fork

This fork intentionally keeps the upstream module path for lower drift, so it does not document `go install github.com/Microck/discrawl-self/...` as a supported path.

Useful commands:

```sh
curl -L -o /tmp/discrawl-darwin-arm64.tgz https://github.com/Microck/discrawl-self/releases/download/vX.Y.Z/discrawl_X.Y.Z_darwin_arm64.tar.gz
shasum -a 256 /tmp/discrawl-darwin-arm64.tgz
tar -xzf /tmp/discrawl-darwin-arm64.tgz -C /tmp
/tmp/discrawl --version
git clone https://github.com/Microck/discrawl-self.git /tmp/discrawl-self-src
go build -o /tmp/discrawl-src /tmp/discrawl-self-src/cmd/discrawl
/tmp/discrawl-src --version
```

## Notes

- Build-time version stamping comes from `-X github.com/steipete/discrawl/internal/cli.version={{ .Version }}`
- If release workflow needs a rerun:

```sh
gh workflow run release.yml -f tag=vX.Y.Z
```
