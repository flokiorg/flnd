# Contributing to flnd

## Sending a change

1. Fork [flokiorg/flnd](https://github.com/flokiorg/flnd) on GitHub, make your change on a branch, and open a pull request.
2. A member brings it to Flokicoin's own git server, where we review and merge. Your commits keep your name.
3. Within three days your pull request gets one answer, and it is closed with it:
   - **It's in**, with a link to the commit. GitHub's copy of `main` shows it soon after.
   - **It isn't**, with the reason and what would change that. To try again, open a new pull request.

GitHub shows your pull request as closed, not merged, even when your change is in: the merge happens on our server.
We can't write comments on GitHub, so please don't wait for questions there. Say in the pull request what the change does
and why.

Found a bug you can't fix yourself? Use the [bug report form](https://github.com/flokiorg/flnd/issues/new/choose). We read every report and
fix what we can, but we can't answer there. Never post your seed or keys.

Found a security hole? Write to security@flokicoin.org, never here.

Have an idea for something new? Send it as a [FEP](https://github.com/flokiorg/feps#the-fep-process). Our community is on
Nostr, and [the way in opens soon](https://docs.flokicoin.org/join).

Members bring a pull request over as [feps describes](https://github.com/flokiorg/feps/blob/main/CONTRIBUTING.md#for-members-bringing-a-pull-request-over),
with this repository's name in place of `feps`.

## Building and testing

```sh
BUILD_TAGS="dev autopilotrpc chainrpc invoicesrpc neutrinorpc peersrpc routerrpc signrpc verrpc walletrpc watchtowerrpc wtclientrpc"
go build -tags="$BUILD_TAGS" ./...
go vet -tags="$BUILD_TAGS" ./...
go test -tags="$BUILD_TAGS" -timeout 20m ./...
```

These are the commands CI runs, so run them before opening a pull request. CI
excludes a handful of packages that need external infrastructure (a bitcoind or
btcd binary, a real neutrino node to sync against, or a Postgres instance) and
do not respect `go test -short`; see `.github/workflows/ci.yaml` for the list.

`make unit` and `make itest` also exist, but they need a `btcd` binary and a
database instance respectively, which is why CI uses plain `go test` with the
exclusions above.

## Pull requests

- Keep each change focused; split unrelated work into separate pull requests.
- Add a `CHANGELOG.md` entry for anything that changes behaviour, under the
  topmost heading in the matching `### Added` / `### Changed` / `### Fixed`
  subsection. If the top heading is a released version, open `## [Unreleased]`
  above it. Don't write a new version number there: merging one releases it.
- Once your pull request has a number, append `(#N)` to the changelog bullets it
  introduces. The release notes are generated from that text, so a bullet
  without its reference loses the link back to the discussion.

Note `docs/release-notes/` is inherited from upstream lnd and describes
upstream's releases, not this fork's. `CHANGELOG.md` is where this project's
own releases are recorded.

## Versioning

There is no `VERSION` file. `CHANGELOG.md` is the only place the version is
recorded, and it is injected into the binaries at build time via
`build.AppVersion` — from the git tag for a release, and from the most recent
tag for a local `make build`.

Nothing else should hold a copy of the version. The components served
individually by `verrpc`, `GetInfo` and `flncli version` are parsed from that
one value; previously they came from hand-edited constants, which is how the
binaries ended up reporting 0.1.21-beta three releases later.

A plain `go build` injects nothing and reports `0.0.0-dev`. That is deliberate:
a development build should never be mistaken for a release. Builds through the
Makefile get `APP_VERSION` injected, so they report the most recent tag.

## How releases are cut

To release, rename the top heading of `CHANGELOG.md` from `## [Unreleased]` to
`## [X.Y.Z]` in a pull request. Its merge to `main` starts
`.github/workflows/release.yml`. If the top heading is `Unreleased`, or its version
has a tag already, nothing is released.

The workflow re-runs the build/vet/test gate, extracts that changelog section as the
release notes, creates and pushes the annotated `vX.Y.Z` tag, then publishes the
`flnd` and `flncli` binaries with GoReleaser.

Do not create the tag by hand — the workflow creates it, and a manual tag would
collide with the one it makes. A tag never moves: if a release fails after its tag
is pushed, the next one takes the next version number.
