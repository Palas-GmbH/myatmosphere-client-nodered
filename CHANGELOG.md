# Changelog


## Unreleased

- Refresh the development and demo runtime to Node.js 24.23.0 LTS, npm 12.2.3, and Node-RED 5.0.10. Refresh both lockfiles and verify the private runtime lock in CI.
- PDP-765: Require Node-RED 5 for development/demo qualification, using Node-RED 5.0.9, Node 24.22.0 LTS and npm 12.2.1. Use one locked source image and retire obsolete v3 startup configuration. Preserve saved flows; back them up before runtime migration. The bundled npm advisory is tracked in PDP-905. A future package publication must use a new version.
