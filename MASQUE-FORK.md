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

Tag `9.5.2` plus five commits, newest first:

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

**Drop `0d6f9ea2f`. Do not rebase it forward.**

Upstream fixed the same defect independently, in a different shape:
`570d05705` on `develop` rebases the grid at each call site
(`scale9Grid.x - bounds.x`) instead of adding a parameter. The two approaches
are individually correct and mutually incompatible — carrying ours forward
fights theirs and produces conflicts in every touched call site.

One caveat before assuming the problem is solved upstream: as of `develop`
`6907b7dbe`, their fix covers `drawCircle`, `drawEllipse` and `drawRoundRect`
only. The 32 call sites in `playCommands()` and 10 in `createGradientPattern()`
were still unrebased, so a symbol whose bounds do not start at (0, 0) can still
drift. Re-check that on whatever revision you land on; if the gap remains, fix
it in **their** idiom rather than reapplying `0d6f9ea2f`.

`6b8ef09f7` is submitted upstream as a pull request from
`bugfix/scale9grid-negative-scale`. Carry it until that lands, then drop it.

`9f8cfee35` and `178c1ccff` are rebased onto `develop` as the single commit
`3ee450327` on `bugfix/flash-font-name-matching`, for an upstream pull
request. Carry the pair until that lands, then drop both.

`8f137075d` has not been submitted upstream and needs its own assessment; it
predates the two fixes above and was written for a different symptom.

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
