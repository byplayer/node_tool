---
name: update-node-and-packages
description: Bump Node.js in .tool-versions to the latest stable release, install it with asdf, commit, then run ./upgrade_packages.sh to upgrade packages and open a PR. Use when asked to "update node latest", "upgrade packages", "run upgrade_packages.sh", or similar.
---

# Update Node.js to latest and upgrade packages

Running this skill is explicit permission to commit, push, and open a PR
(`upgrade_packages.sh` does all three).

## 1. Find the latest stable Node.js

`asdf latest nodejs` depends on node-build definitions, which often lag behind
new releases. Use nodejs.org as the source of truth:

```bash
curl -s https://nodejs.org/dist/index.json \
  | python3 -c "import json,sys;print(next(x['version'] for x in json.load(sys.stdin) if '-' not in x['version']).lstrip('v'))"
```

Compare it with the `nodejs` line in `.tool-versions`. If they match, skip to step 4.

## 2. Update `.tool-versions` and install

```bash
V=<new version>
sed -i '' "s/^nodejs .*/nodejs $V/" .tool-versions
asdf install nodejs "$V"
```

If this fails with `node-build: definition not found`, create a temporary
definition from the official SHASUMS and point node-build at it with
`NODE_BUILD_DEFINITIONS`. Do not edit files inside the asdf plugin directory:

```bash
D=$(mktemp -d); mkdir -p "$D/defs"; out="$D/defs/$V"
curl -sf "https://nodejs.org/dist/v$V/SHASUMS256.txt" -o "$D/sums"
for p in aix-ppc64 darwin-arm64 darwin-x64 linux-arm64 linux-ppc64le linux-s390x linux-x64-musl linux-x64; do
  f="node-v$V-$p.tar.gz"; s=$(awk -v f="$f" '$2==f{print $1}' "$D/sums")
  [ -n "$s" ] && echo "binary $p \"https://nodejs.org/dist/v$V/$f#$s\"" >> "$out"
done
f="node-v$V.tar.gz"; s=$(awk -v f="$f" '$2==f{print $1}' "$D/sums")
printf '\ninstall_package "node-v%s" "https://nodejs.org/dist/v%s/%s#%s"\n' "$V" "$V" "$f" "$s" >> "$out"
NODE_BUILD_DEFINITIONS="$D/defs" asdf install nodejs "$V"
```

Verify with `asdf list nodejs`.

## 3. Commit the Node.js bump on the current branch

`upgrade_packages.sh` creates its branch from the current HEAD, so this commit
goes into the same PR:

```bash
git add .tool-versions
git commit -m "⬆️ bump up node.js version to $V"
```

## 4. Run the package upgrade

```bash
./upgrade_packages.sh
```

It runs `pnpm update --latest`, syncs `packageManager`, runs `./install.sh`,
creates the `update_packages_<timestamp>` branch, commits, pushes, and opens a
PR. If there are no package changes and no Node.js bump, it exits without doing
anything.

## 5. Report

Tell the user the old and new Node.js versions, the main package changes
(`git show --stat HEAD` / the `package.json` diff), and the PR URL.
