# GBSC-Pro bench photographs

Bench evidence for [gbsc-pro](https://github.com/TheCodeSharman/gbsc-pro) — 67
photographs and one video, 146 MB, of a TV5725 scaler driving a RISC OS RiscPC
at 320x256@50 into a 1080p50 panel.

**The paths mirror the main repo exactly**, so this tree drops straight into a
`gbsc-pro` checkout:

```sh
git clone https://github.com/TheCodeSharman/gbsc-pro-bench-photos.git
cp -a gbsc-pro-bench-photos/docs  gbsc-pro-bench-photos/tools  gbsc-pro/
```

`gbsc-pro` ignores these paths, so the copied files stay untracked there.

| path | count | what |
|---|---|---|
| `docs/photos/2026-08-05-horizontal-geometry/` | 18 | the session that measured the write origin |
| `docs/photos/2026-08-08-geometry-engine/` | 3 | the first flash of the geometry engine |
| `tools/gbsc-pro-hwtest/snapshots/` | 13 | 2026-08-02, the earliest geometry photographs |
| `tools/gbsc-pro-hwtest/snapshots/photos/` | 33 | the numbered bench series |

**What each photograph shows is written down in the main repo, not here.** Every
image has a row in a table giving the register state it was taken at and what it
decided:

- `docs/photos/2026-08-05-horizontal-geometry/README.md`
- `docs/photos/2026-08-08-geometry-engine/README.md`
- `tools/gbsc-pro-hwtest/snapshots/LOG.md`

Those tables stayed behind deliberately. They are the part that is read, they
diff usefully, and they are worth having in the repo the code lives in.

## Why the images are not in the main repo

Two independent reasons, both measured on 2026-08-13.

**GitHub will not accept them via LFS.** `TheCodeSharman/gbsc-pro` is a public
fork of `RetroScaler/gbsc-pro`, and LFS objects on a fork bill to the parent's
storage, so GitHub refuses the upload outright:

```
batch response: @TheCodeSharman can not upload new objects to public fork
```

**And Nix copies the working tree.** Evaluating the flake from a dirty git tree
copies every tracked-or-unignored file into the store, once per distinct tree
state — the copy tracks tree size 1:1. 146 MB of photographs was 146 MB per
`nix develop`. Ignoring them is what stops that; untracking alone does nothing,
because untracked-and-unignored is still copied.

## Why this repo does not use LFS either

The photographs are write-once — 67 unique blobs across the whole of the main
repo's history, each added exactly once and never revised — so LFS has no
duplicate revisions to deduplicate and would save nothing. 146 MB sits well
inside GitHub's 1 GB recommendation and the largest single file is 8.4 MB
against a 100 MB hard limit.

What LFS *would* add is a meter: 1 GB of free bandwidth per month, against which
every full clone spends 146 MB. Plain objects have no such limit. If this repo
ever grows past a gigabyte the trade changes, and converting a
photographs-only repo is cheap — nothing here shares history with anything else.
