# macos-shenanigans — READ before trusting any filename check on a Mac

> **The golden rule: on a stock Mac a path *lookup* is fuzzy, but a directory *listing* is exact.**
> `exists()` / `open()` / `[ -f ]` will happily resolve a name whose case — or Unicode
> normalization — does not match what is on disk. `readdir()` returns the bytes as stored.
> So the dev Mac says "the file is there", the Linux server 404s, and nothing warns you.
> Everything below is empirically reproduced on APFS (macOS 26, git 2.5x).
>
> **Scope:** macOS ships **case-insensitive APFS** as the default boot format, which is why this
> bites every stock Mac — but a case-**sensitive** APFS volume is a supported option (§3), so
> none of this is a property of "APFS" as such. Check the volume you are actually on:
> ```console
> $ touch ./_A; [ -e ./_a ] && echo "INSENSITIVE (this file applies)" || echo "sensitive"; rm ./_A
> ```

## §1 — `Path.exists()` is case-insensitive; it CANNOT guard a filename

```python
Path('logo.webp').exists()          # True
Path('Logo.webp').exists()          # True   <-- only this one is real
{p.name for p in Path('.').iterdir()}    # {'Logo.webp'}  <-- the truth
```

A default-format Mac volume is case-**insensitive** but case-**preserving**. Any code that derives a path from a key
(`f'/static/{key}.webp'`, an import, an asset manifest, a URL route) and validates it with
`exists()` is unguarded: it renders fine locally and 404s on the case-sensitive server.

**Cure — compare against a directory listing, never a stat:**
```python
if name not in {p.name for p in dir.iterdir()}:
    raise SystemExit(f'{name} missing (case matters on the server)')
```
`iterdir()` returns names exactly as stored, so the string compare is case-sensitive on
*every* platform — the guard **fails on the Mac**, reproducing the Linux-only bug locally.

**Same trap, different axis:** APFS is also normalization-**insensitive**. A filename written
as NFC `café.txt` is stored NFC, but `exists()` returns True for the NFD spelling too (older
HFS+ went further and *stored* names in a decomposed form — Apple's own Unicode-3.2-based
decomposition, close to but not byte-identical with NFD). Identical cure — compare listed names, and compare
them normalized if you accept user-supplied filenames.

## §2 — git is BLIND to a case-only rename: a clean `git status` does not mean the tree matches HEAD

With `core.ignorecase=true` (the macOS default), after `mv Logo.webp logo.webp`:

| command | result |
|---|---|
| `git status --porcelain` | *(empty — reports clean)* |
| `git ls-files` | `Logo.webp` |
| `ls` | `logo.webp` |
| `git add -A` | stages nothing |
| `git checkout -- .` | no-op, disk keeps the new name |

So you can neither commit the rename nor undo it with the usual commands, and every "is my
tree clean?" check lies. **This is the trap that hides a half-finished rename during a
review** — you believe you reverted, and you did not.

**Cures**, in order of preference:
- `git mv old new` — handles case-only renames correctly even without `-f`.
- **Not `git config core.ignorecase false`.** On a case-insensitive volume git then sees only an
  untracked `?? logo.webp` — no delete, because `Logo.webp` still resolves. A following
  `git add -A && git commit` records **both** spellings: the case-colliding paths of §3 below.
- To undo it: **`rm` the wrongly-cased file, then `git checkout -- .`** This is the one that
  always works, because the path is genuinely absent when checkout runs.
- **`git reset --hard` is NOT a reliable undo here**, despite looking like the obvious one. It
  restores the stored spelling only when git already considers the path **dirty** — because then it
  rewrites the file, and the write resolves back onto the stored name. A case-*only* rename is
  **clean**, so there is nothing to rewrite and the wrong spelling survives. Content changes and
  mode changes both count as dirty; the casing alone does not:

  ```console
  $ mv Logo.webp logo.webp && git reset --hard -q && ls *.webp
  logo.webp                      # clean -> reset did nothing
  $ echo x >> logo.webp   && git reset --hard -q && ls *.webp
  Logo.webp                      # content dirty -> rewritten, correctly cased
  $ mv Logo.webp logo.webp && chmod +x logo.webp && git reset --hard -q && ls *.webp
  Logo.webp                      # mode dirty -> same
  ```

  Which is worse than a rule you can rely on either way: the *same command* silently does or does
  not undo the rename depending on whether you also happened to touch the file.

  So "I reset --hard, so I'm back to HEAD" is exactly the false-clean belief this section warns
  about, one level up. (git 2.51.0, macOS 26.5.2.)

## §3 — a repo that legitimately contains `F.txt` **and** `f.txt` cannot be checked out on macOS

`git clone` warns once, then writes **one** of the two, and the survivor's twin is left
permanently `modified` in `git status`. You cannot reach a clean tree; `checkout`, `stash`
and `reset --hard` will not clear it.

In the run above (git 2.5x) nothing was lost: `git commit -a` and even an explicit
`git add F.txt` staged nothing, because the alias resolved to the survivor whose content
already matched the index. **Do not lean on that** — git's alias handling here is a guard,
not a documented guarantee, and the survivor's spelling is what an explicit path resolves to.
Treat the state as unsafe to commit from, not as safe-by-construction. Either way CI is green
on Linux while the Mac dev is permanently dirty and cannot bisect or `stash` cleanly.

**Cure:** put that checkout on a case-sensitive volume and work there. Look the container up;
never copy a disk number. On an Apple Silicon Mac, `disk1` can be the small iBoot system
container (`Apple_APFS_ISC`) while the one holding `/` is `disk3`:

```console
$ diskutil apfs addVolume "$(diskutil info / | awk '/APFS Container:/{print $3}')" "Case-sensitive APFS" code
```

Or skip the container entirely with a disk image:
`hdiutil create -size 20g -fs "Case-sensitive APFS" -volname code -type SPARSE code.sparseimage`,
then `hdiutil attach code.sparseimage`.

## §4 — proving it on Linux: a bind mount from APFS LEAKS the case-insensitivity

The obvious "just run it in a container" check is invalid if the files come in over `-v`:

```console
$ docker run --rm -v "$PWD":/m alpine test -e /m/logo.webp && echo EXISTS
EXISTS          # wrong case, and the container's own rootfs IS case-sensitive
```

The host filesystem resolves the path, so the mount inherits macOS semantics. **Copy the
files onto the container's own filesystem first** (`cp /m/* /c/`, or `COPY` in a Dockerfile)
— then the wrong case is genuinely absent and the test means something.

## §5 — BSD `sed -i` takes a mandatory backup suffix; `sed -i -e` silently litters `file-e`

GNU `sed -i 's/x/y/' f` is a syntax error on macOS (`-i` eats `s/x/y/` as the suffix, then
tries to run `f` as the script). The muscle-memory fix — adding `-e` — *works* but writes a
backup you did not ask for:

```console
$ sed -i -e 's/a/b/' s.txt
$ ls s.txt*
s.txt   s.txt-e          # committed by accident more often than anyone admits
```

Use `sed -i '' 's/x/y/' f` on macOS, or better: for surgical edits prefer an exact
old→new editor over in-place regex (see `shell-shenanigans.md` §5 — `sed -i`/`perl -i` are
irreversible without a backup, and can self-match).

## §6 — `/tmp`, `/var` and `/etc` are symlinks into `/private`

`os.path.realpath('/tmp')` → `/private/tmp`. Any code comparing a resolved path against a
literal `/tmp/...` prefix — sandbox allowlists, "is this file inside my temp dir?" checks —
fails on macOS only. Compare resolved-against-resolved, never resolved-against-literal.

## §7: memory leaks that are not in your code, and that killing your job may not fix

You tap the TV and the fridge works again. The leak is not in your code, the process that caused it
looks small, and the cure can have nothing to do with it. The Linux habit (find the fat PID, kill it) points at the wrong thing.

**Symptom:** the Mac swaps, freezes or logs you out, yet the processes you can see add up to far less than the memory used.
**First hints, not proof (no sudo needed on macOS 26.6.2, other versions may want it):**

```console
$ ioclasscount | grep '^IOSurface ='          # about 1,000 on an idle Mac here, 18,326 in the leak: row 1 or 2
$ zprint | grep 'kalloc.1024'                 # inuse column x 1 KiB; GiB and climbing: row 3 or 4 (data_shared.* on macOS 26.3)
$ footprint $(pgrep -f Virtualization.VirtualMachine) | grep phys_footprint    # row 5
$ vm_stat | grep -E 'wired|compressor'
```

| # | basis | who triggers it | what holds the memory | what gives it back | how to avoid it |
|---|---|---|---|---|---|
| 1 | measured + reported | Playwright **WebKit** recording trace screenshots or video while **every display is asleep** | WindowServer keeps the surfaces of each captured frame; closing the browser does not help | **Wake the display:** `caffeinate -u -d -t 25` | Hold it awake: `caffeinate -d -i <cmd>` (already asleep: run `caffeinate -u -t 5` first; `-u` alone is not enough), or set `screenshots: false` in the `trace` option. Chromium and Firefox did not pile up |
| 2 | reported | An app that calls `SCScreenshotManager.captureImage(in:)` | The app leaks each image, but the memory is billed to WindowServer, so the app looks small | Fix or quit the app | Use `captureImage(contentFilter:configuration:)`, which did not leak |
| 3 | measured + reported | **Scripts started through their `#!` line**, above all scripts that start scripts | kernel zone `data.kalloc.1024`, about 1 KiB per launch | No way found except a reboot; stopping the scripts stops the growth | In a hot loop run `sh file.sh`, not `./file.sh`; do the loop inside one process |
| 4 | reported | Claude Code sessions still running after an npm reinstall replaced their files, while monitoring software looks up their path | same zone, 1 KiB per lookup | Reported: only a reboot; restarting the sessions stops the growth | Restart long sessions after an update. The exact kernel trigger is unknown: deleting a running copy of `sleep` did not reproduce it |
| 5 | reported | A Linux VM on Apple's Virtualization.framework (Colima `vz` and similar) | the VM process stays near its peak even after the guest frees them | Stop or restart the VM | Give the VM a low memory limit, or use a runtime with its own VM monitor (krunkit, OrbStack); switching means recreating the VM, so back up first |
| 6 | reported | A Metal program that frees a residency set (such as model weights) before doing any GPU work | wired GPU memory | Exit the program | Do one tiny piece of GPU work before freeing; llama.cpp does so since PR 26082 |

**Evidence**
- Row 1: measured (macOS 26.6.2, 48 GiB): waking the display took 18,326 surfaces to 789 and compressed data from 111 to 17 GiB within 3 s.
  A/B/C run, same 46 WebKit tests, about 60 s each: display awake with traces on, 802 to 855 surfaces; display asleep with `screenshots: false`,
  844 to 843; display asleep with traces on, 843 to 1,968 and 2.5 GiB more compressed data. Waking the display took the surfaces back to 812, but only
  0.4 of those 2.5 GiB came back within two minutes; what holds the rest is not known. Cause, conditions and cures: [playwright#43066](https://github.com/microsoft/playwright/issues/43066) (closed: no better fix than the workaround on their side; Apple FB25101947).
- Row 3, measured on macOS 26.6.2, 400 to 1,000 launches each: `#!/bin/sh`, `#!/bin/bash`, `#!/usr/bin/env bash` and `#!/bin/zsh` cost about 1 KiB
  per launch and a script that starts a script about 2; a binary, `sh file.sh` and `bash -c` cost about 0. After 27 days up the zone held 1.1 GiB.
  [Photon](https://photon.codes/blog/we-found-a-kernel-memory-leak-in-macos-that-any-shell-script-can-trigger), on 26.5, saw about 0 for a lone script and
  1 KiB for each nested one, found the script paths in the leaked buffers, and lost 12.3 GB in 38 days on one machine.
- Rows 2, 4, 5 and 6 are reported by others, not reproduced here: [interspace#9](https://github.com/cnrad/interspace/pull/9),
  [claude-code#113733](https://github.com/anthropics/claude-code/issues/113733), [macos-container-vm-memory](https://github.com/nagstaku/macos-container-vm-memory),
  [llama.cpp#25937](https://github.com/ggml-org/llama.cpp/issues/25937).

**Not on this list?** Rule out the ordinary causes (a big process, your own code), then search the web for the symptom plus the name of the holder (`WindowServer`, `IOSurface`, the zone name) before
telling anyone that only a reboot helps.

## §8: on macOS 26 and later, `sort -u`, `uniq`, `comm`, `join` and `awk ==` treat different non-Latin text as EQUAL

A failed build, counted as a pass on a stock macOS 26 (`LANG=en_US.UTF-8`):

```console
$ printf '✅ build\n❌ build\n✅ build\n' | sort | uniq -c
   3 ✅ build
$ printf '中環,10\n旺角,10\n' | sort -u
中環,10
$ awk 'BEGIN { print ("中環" == "旺角") }'
1
```

Exit code 0, nothing on stderr. **New in macOS 26, still in 27:** 15.8.3 gets these right; 26.5.2, 26.7.3
and 27.2.1 do not. The
`en_US.UTF-8` table is byte-identical on 15.8.3 and 26.7.3, so the comparison code changed, not the data. On
15.8.3 `strcoll("甲", "乙")` returns 9945, their code-point difference. On 26.5.2 it returns 0, and such characters
are skipped: `server❌` equals `server` too.

That covers all 20,992 basic Chinese characters, kana, Hangul, Greek, Cyrillic, the emoji, `✅`/`❌`, and
`–`/`—`. 24 other locales link to the same table, among them `en_GB`, `en_HK`, `de_DE` and `fr_FR`. Others have
their own gaps: `ru_RU` tells Cyrillic apart and still merges Chinese and `✅`/`❌`.

Lines that also differ in ASCII survive, which is why it hides: `中環 10` / `旺角 12` is fine, and
`中環 10` / `旺角 10` is one line. Length does not save you either: `uniq`, `comm`
and `awk ==` merge `旺角` and `尖沙咀`. Only `sort -u` also looks at length and keeps those two apart.

| Wrong | Right on the same input |
|---|---|
| `sort -u`, `uniq`, `comm`, `join`, `awk` `==` / `!=`, `expr =`, Homebrew `gsort -u` and `gcomm` | `[ = ]`, `[[ == ]]`, `awk '!seen[$0]++'`, `grep -Fx`, `diff`, `sqlite3`, `perl`, Python |

Homebrew's `guniq` compares correctly, but `sort | guniq -c` is still wrong: `sort` leaves equal lines
scattered, so `guniq` counts each run separately.

**Cure: compare bytes.** Per command, or once for the whole session or script:

```bash
LC_ALL=C sort -u names.txt     # one command; in a pipeline EVERY stage needs it
export LC_COLLATE=C            # whole script; keeps UTF-8 for `wc -m`, `cut -c`, `tr`
```

- ✗ `LC_ALL=C sort | uniq -c`: the prefix covers `sort` only, and `uniq` still merges.
- ✗ `LC_COLLATE=C` does nothing if `LC_ALL` is already set to something else; `LC_ALL` wins.
- ✗ Switching to `zh_HK.UTF-8` fixes most Chinese and merges `✅`/`❌`, kana and accents instead.
- Side effect of the cure: capitals sort before lowercase, in `ls` and globs too.

**Your Linux CI will not catch it.** On Debian 13 (glibc) and Alpine 3.25 (musl), both with
`LC_ALL=en_US.UTF-8`, the three examples above come out right, so a script can pass there and miscount on the
laptop. (Old glibc had a similar bug: [Launchpad 1774857](https://bugs.launchpad.net/bugs/1774857).)

**Burned:** 12 lines tagged `全民百科` and 6 tagged `健康源` came back from `uniq -c` as `18 全民百科`.
The second source vanished from the tally.
