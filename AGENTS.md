# kubeconfig

Go CLI (module `github.com/morgan-howarth/ctx`, Go 1.25) that discovers EKS clusters across all AWS SSO profiles and regions and merges them into `~/.kube/config`. All code is in `main.go`. See `README.md` for user-facing usage.

## Build

- Build with `make`, not a bare `go build`, so the binary lands in `../bin/kubeconfig`. `make clean` removes it.
- Releases use `.goreleaser.yaml` (linux/darwin, amd64/arm64, `CGO_ENABLED=0`). Its `before` hook runs `go mod tidy`.
- There are no tests.

## How it works

1. `parseAWSProfiles` reads `[profile ...]` entries and `sso_role_name` from `~/.aws/config`, filtered by `--account-prefix` and `--role`.
2. `main` fans out one goroutine per profile and one per region. A 20-slot semaphore (`maxConcurrency`) caps concurrent AWS calls.
3. `discoverClusters` calls `ListClusters` and `DescribeCluster` with a 30s timeout and retries up to 5 times with exponential backoff on `failed to refresh cached credentials` (SSO cache contention).
4. `updateKubeconfig` upserts cluster, user and context entries named after the cluster. The user entry execs `aws eks get-token --cluster-name <n> --region <r>` with `AWS_PROFILE` set. With `--dry-run` it writes to a temp file instead.

## Gotchas

- The scanned regions are the hardcoded `regions` slice at the top of `main.go`.
- Clusters whose names start with `sre` are skipped (`discoverClusters`).
- Cluster names are the kubeconfig keys, so the same cluster name in two accounts overwrites one entry (last write wins).
- Existing entries in `~/.kube/config` are updated in place and never pruned.
- Profile parsing is a line scan, not a real INI parser. `sso_role_name` is matched by prefix, so it is sensitive to formatting.
- Errors are matched by substring (`ForbiddenException`, `token is expired`, ...) to give friendly messages. Re-check these if the SDK's error text changes.
- `.gitignore` ignores extensionless files, so `Makefile` needs `git add -f`. The same rule hides the stray `kubeconfig` and `ctx` binaries in this directory.
- `README.md` is stale in places: it says Go 1.24+ (`go.mod` says 1.25) and uses two different GitHub org names in its download links.
