# cgit Object Format Verification

Date: 2026-09-27. Environment: macOS (Darwin 25.6.0), git 2.55.0. All checks ran in a scratch directory outside the repository. No cgit source or build file was modified.

## CLI and Build

The build command comes from the README. Output went to a scratch directory so the repository's `build/` stayed untouched:

```bash
cmake -S . -B <scratch>/build && cmake --build <scratch>/build
```

The binary is `cgit`. It has no `--help`: running it with no arguments prints `Usage: cgit <command>` and exits 1. The interface below comes from the dispatch table in `src/main.c` and the command handlers:

```
cgit init
cgit hash-object [-w] <file>
cgit cat-file <type | (-p | -t | -e | -s)> <object>
cgit ls-tree [--name-only] <object>
cgit write-tree
cgit commit-tree <tree-hash> [-p <parent-hash>] -m <commit-message>
```

`hash-object` reads a file path only (no `--stdin`), and `-w` persists the object. Objects are always written under `./.cgit/objects` (`CGIT_OBJECTS_DIR` in `src/include/common.h`), never `.git/objects`. To place cgit's output in a real git object store, the checks use either a symlink `.cgit -> .git` inside a fresh `git init` repository, or `git --git-dir=.cgit` pointed at a cgit store. `write-tree` walks the working directory directly: there is no index. `commit-tree` takes author identity from compile-time constants and the timestamp from the system clock.

In the commands below, `$C` is the built cgit binary.

## Check A: Blob Hash Parity

```bash
: > empty.txt
printf 'hello world\n' > short.txt
printf 'line\n' > nl.txt
printf 'line' > nonl.txt
printf 'a\r\nb\r\n' > crlf.txt
head -c 100000 /dev/urandom > random.bin
for f in empty.txt short.txt nl.txt nonl.txt crlf.txt random.bin; do
  git hash-object $f; $C hash-object $f
done
```

| Input | git hash-object | cgit hash-object | Result |
|---|---|---|---|
| empty.txt | e69de29bb2d1d6434b8b29ae775ad8c2e48c5391 | e69de29bb2d1d6434b8b29ae775ad8c2e48c5391 | PASS |
| short.txt | 3b18e512dba79e4c8300dd08aeb37f8e728b8dad | 3b18e512dba79e4c8300dd08aeb37f8e728b8dad | PASS |
| nl.txt (trailing newline) | a999a0c211215fd28e77d6a7c66ade6ec76ccbcb | a999a0c211215fd28e77d6a7c66ade6ec76ccbcb | PASS |
| nonl.txt (no trailing newline) | 266014b0b9d6014e7d14e7e2320e1ae9d6f1efb4 | 266014b0b9d6014e7d14e7e2320e1ae9d6f1efb4 | PASS |
| crlf.txt | c30dea8a3641ea99b125d04d599d843712292759 | c30dea8a3641ea99b125d04d599d843712292759 | PASS |
| random.bin (100 KB) | e5c4bffc4d45bacaf7397bb09093381b410e8f98 | e5c4bffc4d45bacaf7397bb09093381b410e8f98 | PASS |

## Check B: Blob Interoperability

### cgit writes, git reads

```
$ git init -q . && ln -s .git .cgit
$ printf 'hello from cgit\n' > f1.txt
$ $C hash-object -w f1.txt
3c6e1648f91d74246d0df07213cf50db69bbf259
$ git cat-file -t 3c6e1648f91d74246d0df07213cf50db69bbf259
blob
$ git cat-file -s 3c6e1648f91d74246d0df07213cf50db69bbf259
16
$ git cat-file -p 3c6e1648f91d74246d0df07213cf50db69bbf259
hello from cgit
$ git fsck --full --strict
notice: No default references
dangling blob 3c6e1648f91d74246d0df07213cf50db69bbf259
fsck exit=0
```

The empty blob written by cgit (`e69de29b...`) also reads back as `blob`, size `0`, and passes `git fsck --full --strict`. Result: PASS.

### git writes, cgit reads

```
$ printf 'hello from git\n' > f2.txt
$ git hash-object -w f2.txt
39b8315be84520bbb94a6f7bca751e6fc4497413
$ $C cat-file -t 39b8315be84520bbb94a6f7bca751e6fc4497413
blob
$ $C cat-file -s 39b8315be84520bbb94a6f7bca751e6fc4497413
15
$ $C cat-file -p 39b8315be84520bbb94a6f7bca751e6fc4497413
hello from git
$ $C cat-file blob 39b8315be84520bbb94a6f7bca751e6fc4497413
hello from git
$ $C cat-file -e 39b8315be84520bbb94a6f7bca751e6fc4497413; echo $?
0
```

Result: PASS.

### Loose object file bytes

The same content was written by git into a second fresh repository, and the two loose object files were compared:

```
$ cmp cgit-repo/.git/objects/3c/6e16... git-repo/.git/objects/3c/6e16...
differ: char 2, line 1
```

cgit's loose object file:

```
00000000: 789c 4bca c94f 5230 3463 c848 cdc9 c957  x.K..OR04c.H...W
00000010: 482b cacf 5548 4ecf 2ce1 0200 61cb 07e0  H+..UHN.,...a...
```

git's loose object file:

```
00000000: 7801 4bca c94f 5230 3463 c848 cdc9 c957  x.K..OR04c.H...W
00000010: 482b cacf 5548 4ecf 2ce1 0200 61cb 07e0  H+..UHN.,...a...
```

After inflating, both files are identical (`blob 16\0hello from cgit\n`). When git is configured to use zlib's default level, the compressed files match:

```
$ git -c core.loosecompression=-1 hash-object -w f1.txt
$ cmp cgit-repo/.git/objects/3c/6e16... git-repo-level-default/.git/objects/3c/6e16...
(no output, identical)
```

Result: the decompressed object bytes are identical, but the compressed files are not with git's default settings.

## Check C: Trees

Each case builds the same fixture in two directories. One runs `cgit init && cgit write-tree`. The other runs `git init && git add -A && git write-tree`. The cgit store is then verified with `git --git-dir=.cgit fsck --strict`.

| Case | git write-tree | cgit write-tree | fsck on cgit store | Result |
|---|---|---|---|---|
| flat: `a.txt`, `b.txt` (no newline) | 09c3b496598bcd882b8e824db696c00697a7a8d6 | 09c3b496598bcd882b8e824db696c00697a7a8d6 | exit 0 | PASS |
| nested: `a.txt`, `src/main.c`, `src/lib/u.c` | 683e2fcbecb987a525f55af94ff727cfff6e4312 | 683e2fcbecb987a525f55af94ff727cfff6e4312 | exit 0 | PASS |
| exec: `run.sh` (+x), `a.txt` | 1e1a14a5ec87cd9d64429b7423c6dfd81e3f85fb | 1e1a14a5ec87cd9d64429b7423c6dfd81e3f85fb | exit 0 | PASS |
| sort: directory `foo/`, file `foo.txt` | 2475cf550598c57e1d0cdcabb4a058f0bc5ca8e4 | 657932e7afc0e13a968b35bf9535848cdc9c399b | exit 1, `treeNotSorted` | FAIL |
| emptydir: `a.txt`, empty directory `empty/` | 08585692ce06452da6f82ae66b90d98b55536fca | 8e39fe22e02289aacbe566aac184e194f5c15e75 | exit 0 | FAIL |
| symlink: `a.txt`, `link -> a.txt` | fb47d7b8c3880d73e9ee9fe9b4fcefeaabc0e3a9 | 2e57acf34d908ac4eb8dd06e107bd85f3a46644b | exit 0 | FAIL |

`git ls-tree` output for the failing cases:

```
== sort: git's tree
100644 blob 975fbec8256d3e8a3797e7a3611380f27c49f4ac	foo.txt
040000 tree ab69b4abf3bb84d4e268bd42d84e4a9a5e242bd3	foo
== sort: cgit's tree
040000 tree ab69b4abf3bb84d4e268bd42d84e4a9a5e242bd3	foo
100644 blob 975fbec8256d3e8a3797e7a3611380f27c49f4ac	foo.txt
$ git --git-dir=.cgit fsck --strict
error in tree 657932e7afc0e13a968b35bf9535848cdc9c399b: treeNotSorted: not properly sorted

== emptydir: git's tree
100644 blob 78981922613b2afb6025042ff6bd878ac1994e85	a.txt
== emptydir: cgit's tree
100644 blob 78981922613b2afb6025042ff6bd878ac1994e85	a.txt
040000 tree 4b825dc642cb6eb9a060e54bf8d69288fbee4904	empty

== symlink: git's tree
100644 blob 78981922613b2afb6025042ff6bd878ac1994e85	a.txt
120000 blob 8d14cbf983b3fad683171c9418998d9f68340823	link
== symlink: cgit's tree
100644 blob 78981922613b2afb6025042ff6bd878ac1994e85	a.txt
100644 blob 78981922613b2afb6025042ff6bd878ac1994e85	link
```

In the reverse direction, cgit reads a git-written tree correctly:

```
$ git ls-tree 683e2fcbecb987a525f55af94ff727cfff6e4312
100644 blob 78981922613b2afb6025042ff6bd878ac1994e85	a.txt
040000 tree ddc12f98ccb310606993170d979eb2e8010a7ecc	src
$ $C ls-tree 683e2fcbecb987a525f55af94ff727cfff6e4312
100644 blob 78981922613b2afb6025042ff6bd878ac1994e85	a.txt
040000 tree ddc12f98ccb310606993170d979eb2e8010a7ecc	src
$ $C ls-tree --name-only 683e2fcbecb987a525f55af94ff727cfff6e4312
a.txt
src
$ $C cat-file -t 683e2fcbecb987a525f55af94ff727cfff6e4312
tree
```

Result: PASS for ordinary files and directories, FAIL for the three edge cases above.

## Check D: Commits

cgit's commit hash is compared with `git commit-tree` run on the same tree, parent, and message, using the identity and timestamp read back from cgit's commit.

```
$ export GIT_DIR=.cgit
$ $C write-tree
09c3b496598bcd882b8e824db696c00697a7a8d6
$ $C commit-tree 09c3b496... -m "first commit"
251d7d4b4106b633794c8f3b0bfadffac4be3ca2
$ git cat-file -t 251d7d4b...
commit
$ git cat-file -p 251d7d4b...
tree 09c3b496598bcd882b8e824db696c00697a7a8d6
author Francesco Paparatto <frapaparatto@cgit.com> 1790506574 +0200
committer Francesco Paparatto <frapaparatto@cgit.com> 1790506574 +0200

first commit
$ $C commit-tree 09c3b496... -p 251d7d4b... -m "second"
b830ef89da42abb6f6de93fe89006f129b1c4b6d
$ git log --format='%H %s' b830ef89...
b830ef89da42abb6f6de93fe89006f129b1c4b6d second
251d7d4b4106b633794c8f3b0bfadffac4be3ca2 first commit
$ GIT_AUTHOR_NAME=... GIT_AUTHOR_EMAIL=... GIT_COMMITTER_NAME=... GIT_COMMITTER_EMAIL=... \
  GIT_AUTHOR_DATE="1790506574 +0200" GIT_COMMITTER_DATE="1790506574 +0200" \
  git commit-tree 09c3b496... [-p <parent>] -m <same message>
cgit=251d7d4b4106b633794c8f3b0bfadffac4be3ca2 git=251d7d4b4106b633794c8f3b0bfadffac4be3ca2 PASS
cgit=b830ef89da42abb6f6de93fe89006f129b1c4b6d git=b830ef89da42abb6f6de93fe89006f129b1c4b6d PASS
$ git fsck --strict
notice: No default references
dangling commit b830ef89da42abb6f6de93fe89006f129b1c4b6d
fsck exit=0
```

In the reverse direction, cgit reads a git-written commit:

```
$ git commit-tree 09c3b496... -p b830ef89... -m "from git"
a4645f199480d969ddcf8e98322ab2b0618f28aa
$ $C cat-file -t a4645f19...
commit
$ $C cat-file -p a4645f19...
tree 09c3b496598bcd882b8e824db696c00697a7a8d6
parent b830ef89da42abb6f6de93fe89006f129b1c4b6d
author x <x@y> 1790506574 +0200
committer x <x@y> 1790506574 +0200

from git
```

A message that already ends in a newline diverges:

```
$ $C commit-tree 09c3b496... -m $'msg\n'
9f190dbfbe412859d57ac9506338454ffa24f150
$ git commit-tree 09c3b496... -m $'msg\n'   # same identity and date
c88c56b8d4d5d00ae8169b54a926ef32241f4ce9
cgit body tail: 0a6d 7367 0a0a   (\nmsg\n\n)
git body tail:  0a0a 6d73 670a   (\n\nmsg\n)
```

Result: PASS for messages without a trailing newline, with and without a parent. FAIL when the message already ends in a newline.

## Where the Bytes Diverge

The object header format (`<type> <size>\0`), SHA-1 computation, blob encoding, and newline handling in blob content all match git. The divergences are:

1. Zlib level. `compress_data` in `src/core/compression.c` calls `deflateInit(&strm, Z_DEFAULT_COMPRESSION)`, which gives zlib header `78 9c`. Git writes loose objects at `core.loosecompression` default level 1, which gives `78 01`. The inflated bytes are identical, and git reads both.
2. Tree entry order. `serialize_tree` in `src/core/object.c` sorts entries with `strcmp` on the bare name. Git orders directory entries as if their name ended in `/`, so `foo.txt` (`.` is 0x2e) sorts before `foo/` (`/` is 0x2f). cgit produces a tree that `git fsck` rejects with `treeNotSorted`.
3. Empty directories. `write_tree_recursive` emits an entry for every directory, including empty ones. Git has no index entries for them and omits them.
4. Symlinks. `write_tree_recursive` uses `stat`, which follows the link, so the `S_IFLNK` branch never runs. The link is stored as mode `100644` with the target file's content instead of mode `120000` with the link path.
5. Commit message newline. `build_commit_content` always formats the message as `"\n%s\n"`. `git commit-tree -m` appends a newline only if the message lacks one.

## Verdict

Partial.

The object content is byte-identical to git's, and stock git reads and verifies it, for blobs (all six inputs tested, including empty, CRLF, and binary), trees of regular and executable files with nested directories, and commits with and without a parent whose message has no trailing newline. In both directions, git reads cgit's objects and cgit reads git's objects.

Byte identity fails in four cases. Trees that contain a directory whose name is a prefix of a sibling file's name are unsorted and fail `git fsck`. Trees built from a working directory containing an empty directory or a symlink hash differently from git's. Commit messages that already end in a newline also hash differently. With git's default configuration, the compressed loose object files differ in the zlib level byte, even though the decompressed content is identical.
