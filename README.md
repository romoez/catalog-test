# takapes-catalog-test

A throwaway add-on catalogue, used to exercise Takapes' catalogue fetcher
against a real HTTPS host before deciding where the production one lives.

**This is not the Takapes add-on catalogue.** It exists to prove the fetch,
verify and install path works end to end. The real catalogue's home is a
Milestone 6 decision, pending the licensing review that also keeps the main
repository private.

## What is here

| Path | Tracked | What it is |
|---|---|---|
| `catalog.json` | yes | the index Takapes fetches |
| `release-assets/` | no | the `.takapes` packages, uploaded as **Release** assets |

Packages are Release assets rather than repository files because they are
large binaries replaced wholesale on every version - git would keep every one
of them forever. `catalog.json` is small, textual and hand-edited, so it is
tracked and diffable. That is the same split the main repository's `addons/`
folder makes between authored and vendor content.

## Contents

One package: **Mailpit 1.22.3** (MIT). Deliberately only one, and
deliberately that one - MIT makes redistributing it here unambiguous, and a
single package exercises the fetcher completely. Redis is *not* included: its
licence is `RSALv2 OR SSPLv1 OR AGPL-3.0-only` and the Windows build is a
third-party repackage, which is exactly the review this project has not done
yet.

## Pointing Takapes at it

In `Takapes.ini`:

```ini
[Common]
AddonCatalogUrl=https://raw.githubusercontent.com/romoez/catalog-test/main/catalog.json
```

The **Browse Add-ons Online...** button on the Tools page appears once that
key is set, and is hidden while it is empty. No rebuild is needed - that is
why the address is in the ini rather than only in the binary.

## Rebuilding the catalogue

From the main repository:

```
python addons/build_addon.py mailpit ^
  --out <this folder>\release-assets ^
  --base-url https://github.com/romoez/catalog-test/releases/download/v1/
```

That writes `catalog.json` beside the package with a `sha256` computed from
the real file, so the index can never describe a package differently from the
one it points at. Move the generated `catalog.json` up to the repository root
and upload the `.takapes` to the matching release tag.
