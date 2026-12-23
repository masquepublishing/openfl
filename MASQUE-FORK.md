# Masque fork of OpenFL

This file exists only on Masque branches. It is not upstream content.

## Branches

| Branch | Purpose |
|---|---|
| `9.5.2-masque` | What Masque games build against. Release tag `9.5.2` plus the commits below. |
| `develop` | Plain mirror of `openfl/openfl` `develop`. No Masque commits — keep it that way. |
| `bugfix/*` | Work branches for upstream pull requests. |

Games consume this through `project.xml`, not by hand:

```xml
<haxelib name="openfl"
         version="git"
         git-path="https://github.com/masquepublishing/openfl.git"
         git-branch="9.5.2-masque"/>
```

`haxe/Build/haxelibsSet.py <package>` in `//dev/main` applies it and prints a
`verified:` line naming the branch and commit actually installed.

## What is on `9.5.2-masque`

Tag `9.5.2` plus ten commits, newest first:

- **`566705452`, `363b875ae`, `b72df9ca4` — recover from a WebGL context loss.**
  Stock OpenFL keeps five kinds of GL object from the lost context, so the
  display list went blank, or black after the next redraw. Each is now rebuilt when its context is
  not the current one:
  - the static default shaders (`OpenGLRenderer`, `Shader`). `363b875ae` replaced
    our version of this part with upstream's, copied from `ca023f9ed`
    (openfl/openfl#2974). The rest of that commit is multi-window support and
    was left out.
  - the hardware `cacheAsBitmap` renderer (`DisplayObjectRenderer`), ours.
  - the `Graphics` buffers (`Context3DGraphics`), ours.
  - the `Tilemap` buffer (`Context3DTilemap`) and the `Video` texture
    (`Video`), ours. Left stale, these two overwrite other objects' vertices
    or pictures: Pool's ball tray was distorted after a loss.
- **`70211ad98`, `d0f391d6d` — skip idle Stage3D frames, opt-in.** Stock OpenFL
  recomposites every Stage3D each frame, which also redraws the whole display
  list, even when Starling drew nothing. Define `openfl_stage3d_skip_idle` in
  `project.xml` to composite only when a Stage3D has presented, moved, or been
  shown or hidden, or when the display list is redrawn anyway. With it on,
  hiding a Stage3D also clears its last picture. It is off by default because
  an app that draws without calling `present()` would freeze, and because idle
  frames cancel `window.onRender`. Without the define the generated code
  matches stock. Treat the pair as one change.
- **`9f8cfee35`, `178c1ccff` — embedded font names match case-insensitively.**
  Font lookup was exact-match on `fontName`, while browsers match CSS font
  families case-insensitively, so on html5 a name differing only in case drew
  the right glyphs but laid out with generic metrics (ascent 1.0, descent
  0.185 em). Flash Player resolves embedded names case-insensitively, so that
  is now the default; exact matches still win. Define
  `openfl_case_sensitive_font_match` to restore exact-only lookup.
  `178c1ccff` added the behaviour behind an opt-in define and `9f8cfee35`
  made it the default, so treat the pair as one change.
- **`0d6f9ea2f` — scale9Grid on objects whose local origin is not (0, 0).**
  `toScale9Position()` measured slice margins from 0, but its coordinates live
  in the object's local space, which begins at `bounds.x`/`bounds.y`. Adds an
  `unscaledStart` parameter and rebases all 51 call sites.
- **`6b8ef09f7` — scale9Grid on mirrored (negatively scaled) objects.**
  `toScale9Position()` returned `0.0` for any negative scale, collapsing the
  object to a sliver. A negative scale is a flip, not a degenerate scale.
  Fixes Masque case 800277 (SnackJack's How-to-Play "Next" button).
- **`8f137075d` — nine-slice scale9grid clipping regression.** Sizes the canvas
  from the object's own scale rather than the full world transform.

## Read this before moving off 9.5.2

**All three scale9Grid commits drop at the next base move. Upstream has an
equivalent for each; do not rebase any of them forward.** Checked 2026-12-04
against `develop` and `9.6.0-dev` by reading the code, not by rendering:

| Ours | Upstream replacement |
|---|---|
| `8f137075d` clipping | `caffa4277` (closes #2861). Same result in the default config: both size a scale9Grid object from `abs(__owner.scaleX/Y) * pixelRatio` in `Graphics.__update()`. They differ only under `openfl_force_hw_graphics` and `openfl_legacy_scale9grid`, which no Masque project sets. |
| `6b8ef09f7` mirror | `64399c706`, our pull request #2890 as Josh landed it. |
| `0d6f9ea2f` origin | `570d05705` plus the #2892 series (`1599eeb33`, `a50ddcde3`, `add673b02`, `b6cb2af59`, `f0242e4d0`, `288f0a75a`). Upstream rebases the grid at each call site (`scale9Grid.x - bounds.x`) instead of adding a parameter; every `toScale9Position()` call in Cairo, Canvas and Context3D graphics is rebased. Ours is incompatible with that shape and conflicts at every site. |

Do not cherry-pick the upstream commits onto `9.5.2` as a short list: they sit
on later `develop` commits that touch the same four graphics files and conflict.
Move the base instead.

**Carry `9f8cfee35` and `178c1ccff`.** The font-match pair is not upstream. It
is rebased onto `develop` as `3ee450327` on `bugfix/flash-font-name-matching`
for a pull request; drop the pair only once that lands.

**Carry `d0f391d6d` and `70211ad98` too**, until openfl/openfl#2994 lands. That
version also ignores moves and hides when `openfl_share_context` is set, where
ours blanks the Stage3D. No Masque project sets it.

**Carry part of the context loss fix.** Checked 2026-12-22 by reading the code:

- Shader part (`363b875ae`): already on `9.6.0-dev` in `ca023f9ed`, so drop it on
  that base. It is not on `develop`.
- `DisplayObjectRenderer` and `Context3DGraphics` parts of `b72df9ca4`, and all
  of `566705452`: on neither branch, so carry them until openfl/openfl#2993
  lands. The shader part alone is not enough: a
  redrawn `cacheAsBitmap` object still blanked the display list.

The inline Vector iterator commits on `masque/vector-inline-iterator`
(`b1883098e`, `c3cb2cdbf`) are cherry-picks of upstream `7897ff41c` and
`80d02e9f2`, which are on `9.6.0-dev`. They drop out on any base that has them.

## Keeping the fork current

`develop` is a mirror — fast-forward it from upstream, never commit to it:

```bash
git remote add upstream https://github.com/openfl/openfl.git   # once
git fetch upstream develop
git push origin upstream/develop:refs/heads/develop
```

Release tags are not mirrored here, except `9.5.2` so that this branch's base
is visible. The workflow triggers on `on: [push, pull_request]` with no ref
filter, so pushing tags in bulk can start one CI run per tag — check whether
Actions are enabled on this fork before doing that.
