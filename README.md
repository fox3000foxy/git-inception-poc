# Git Inception PoC

A read-only Git mirror hosted as static files on GitHub Pages. The goal is to offload public clone traffic from a self-hosted Gitea instance and keep the last published snapshot available during outages, without Workers, R2 or D1.

## Status (2026-12-29)

Experiment completed at small scale using two independent test repositories, alpha and beta. No production Gitea data was used. Push support is intentionally out of scope.

| Test | Result |
| --- | --- |
| Multiple bare repositories stored as ordinary files | Passed |
| Git Dumb HTTP clone through custom domain | Passed for alpha and beta |
| Git pull after publication of a new commit | Passed, fast-forward 7a965c5 to 4a021ab |
| git fsck --full | Passed on both initial clones and updated alpha |
| LFS object download via GitHub Raw and Pages | Passed, SHA-256 verified |
| Clone containing an LFS pointer with smudge disabled | Passed |
| Automatic Git LFS checkout | Not implemented |
| Large-scale mirroring and bandwidth | Not tested |

## Layout

```
.nojekyll
index.html
repos/alpha.git/
repos/beta.git/
lfs/objects/<sha256>
```

The bare repositories are regular files in the enclosing repository, not submodules. GitHub Pages serves refs, HEAD, pack indexes and packfiles using Dumb HTTP. No Git server runs on Pages.

## Reproduction (Bash)

From a new empty publication repository:

```sh
mkdir -p repos
for name in alpha beta; do
  src=$(mktemp -d)
  git init -b main "$src"
  printf 'Hello from %s\n' "$name" > "$src/README.md"
  git -C "$src" add README.md
  git -C "$src" commit -m "initial commit"
  git clone --bare --no-local "$src" "repos/$name.git"
  git -C "repos/$name.git" repack -ad
  git -C "repos/$name.git" update-server-info
done
touch .nojekyll
printf 'Git Inception PoC\n' > index.html
git add -f repos .nojekyll index.html
git commit -m "publish static repositories"
```

Publish the enclosing repository and enable Pages from the main branch root. Git identity must be configured locally. The commands above are a Bash reconstruction of the experiment, which was performed in Windows CMD.

Existing test endpoints:

```sh
git clone https://fox3000foxy.com/git-inception-poc/repos/beta.git
git -C beta fsck --full
GIT_LFS_SKIP_SMUDGE=1 git clone https://fox3000foxy.com/git-inception-poc/repos/alpha.git
git -C alpha fsck --full
```

To update a test mirror, fetch new refs into the bare repository, run git repack -ad and git update-server-info, then commit and publish the changed files. For production, preserve old packs during cache overlap and investigate incremental packing rather than blindly repacking on every sync.

## Git LFS

The alpha repository contains a pointer to a 1 MiB zero-filled test file:

```
version https://git-lfs.github.com/spec/v1
oid sha256:30e14955ebf1352266dc2ff8067e68104607e750abb9d3b36582b8af909fcb58
size 1048576
```

The actual bytes are stored as a regular Git blob in the enclosing repository. Both endpoints returned the correct SHA-256:

```sh
oid=30e14955ebf1352266dc2ff8067e68104607e750abb9d3b36582b8af909fcb58
curl -fL "https://fox3000foxy.com/git-inception-poc/lfs/objects/$oid?v=2" -o test.bin
sha256sum test.bin
```

GitHub Raw also worked at https://raw.githubusercontent.com/fox3000foxy/git-inception-poc/main/lfs/objects/ followed by the OID.

An initial Pages request returned 404; a later cache-busting request succeeded. The deployed commit was confirmed as 75dbc4adf96400783118f159902d86ffc39c3445.

Standard Git LFS requires a dynamic POST Batch API even for downloads. Static object hosting alone does not provide automatic LFS checkout. A custom transfer adapter or a small Batch API returning direct download URLs could be evaluated later. No Worker was deployed. Do not rewrite LFS history if preserving original commit IDs is required.

## Future Gitea integration

For a future production deployment:

1. Inventory public repositories and their Git/LFS sizes; exclude private repositories and non-public refs.
2. Build sanitized bare mirrors, preserving public branches, tags and commit IDs. Do not publish hooks, credentials, private refs, sensitive config or unreachable objects.
3. Fetch and verify public LFS objects separately.
4. Schedule synchronization with GitHub Actions, retaining the last successful snapshot if Gitea is unavailable. Use an organization if appropriate for shared administration.
5. Generate a static repository catalog and optionally a browsing interface.
6. Test cache consistency, clone integrity, pack splitting, incremental transfer costs and recovery before rollout.

Gitea remains the source of truth. This is a read-only distribution layer, not a replacement for accounts, issues, pull requests or authenticated pushes.

## Limitations

Dumb HTTP does not support shallow cloning and may download entire packs. Repacking can increase bandwidth and the enclosing repository's history size. Pages deployment and caches can temporarily expose stale references. GitHub file, site, traffic and acceptable-use limits must be checked before scaling; free hosting is not guaranteed unlimited hosting. GitHub account or platform suspension remains a dependency, even with an organization. Keep independent backups. Public mirrors must never contain private repository data.

The proof of concept is intentionally frozen pending further evaluation. No production migration or automated synchronization has been performed.
