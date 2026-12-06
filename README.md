# @palasde/node-red-myatmosphere

With the pinned Node/npm toolchain and package dependencies prepared, run `./test.ps1 ci` for the node and workflow smoke checks. `./test.ps1 all` runs package test discovery, verifies the package contents and checks the release workflow.

A Node-RED node for subscribing to real-time device measurements from MyAtmosphere.

## Development

All development and demo configurations use the same locked source image: Node-RED
5.0.10, Node.js 24.23.0 LTS and npm 12.2.3. Demo now exercises this checkout's client
instead of installing a separately published `@latest` package. Node-RED 5 is the
sole qualification target. The obsolete Node-RED 3 startup configuration is retired;
existing saved flow directories remain untouched.
Back up existing Node-RED data before first starting the newer runtime. Local
qualification uses an empty disposable user directory, never existing flows or credentials.

On Windows, use `fnm use` from the repository root to select the Node version
in `.nvmrc`. Use the npm version declared in `packageManager`. To refresh the
private lockfile, run `npm update --ignore-scripts` in `runtime` so npm can
resolve its bundled dependencies. The private runtime audit still reports
advisories in npm's bundled `glob`, `minimatch` and `tar`, and in the Node-RED
registry's `tar` 7.x dependency.

Folder `scripts` contains several PowerShell scripts for running Node-RED in a docker container on the locally.

Start Node-RED in development mode with installing MyAtmosphere node from `\src\node-red-myatmosphere` folder:

```sh
.\start-dev.ps1
```

This script uses `nodered-data` folder as a data volume to preserve flows.

Stop Node-RED in development mode (removes running container)

```sh
.\stop-dev.ps1
```

Create tarball (.tgz files) of npm package without publishing it to the npm registry. Stores output into `\dist` folder:

```sh
.\pack.ps1
```

## Publishing

Publishing is intentionally tag-driven. Push an exact `vX.Y.Z` tag only after
the package version has been updated to the matching `X.Y.Z` value in
`src/node-red-myatmosphere/package.json`. The release workflow runs the locked
dependency install, focused tests, and package validation before publishing
with npm provenance.

The workflow is safe to rerun: when npm already contains that version, it
continues only if the registry checksum exactly matches the package built from
the tag. It then creates or verifies the GitHub Release for the same commit.
It never permits manual publishing or a GitHub Release to publish a different
source revision.

Configure npm trusted publishing for this repository and the `publish.yml`
workflow before the first tag-based release. No `NPM_TOKEN` GitHub secret is
used or required by this workflow.

### Updating node in Node-RED library

> To update an existing node, you can either resubmit it the same way as you would for a new node, or request a refresh from the node’s page on the flow library through the ‘request refresh’ link. This is only visible to logged in users.

## Test logs

Running `pwsh -NoProfile -File ./test.ps1 ci`, `all` or a test subset prints the path to a fresh log under `.artifacts/tests/`. Each run keeps `console.log` and `result.json`, including on failure.
