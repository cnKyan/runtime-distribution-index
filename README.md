# runtime-distribution-index

Platform runtime distribution manifests and cached binary metadata.

This repository stores versioned platform bundles and update manifests used by downstream desktop clients. It is not an application source tree.

## Contents

- Versioned release artifacts (`.zip`, `.dmg`, installers)
- Electron-updater metadata (`latest-*.yml`)

## Usage

Downstream build pipelines publish manifests here. Client applications resolve updates via standard GitHub Releases metadata.
