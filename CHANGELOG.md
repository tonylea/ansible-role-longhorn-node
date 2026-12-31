# Changelog

All notable changes to this project will be documented in this file. See [commit-and-tag-version](https://github.com/absolute-version/commit-and-tag-version) for commit guidelines.

## [2.0.2](https://github.com/tonylea/ansible-role-longhorn-node/compare/v2.0.1...v2.0.2) (2026-12-31)

### Bug Fixes

* run the package tasks in a dry run without probing for python3-apt ([156f54e](https://github.com/tonylea/ansible-role-longhorn-node/commit/156f54e859864f55ed1e0674d250872f837e1a98))

## [2.0.1](https://github.com/tonylea/ansible-role-longhorn-node/compare/v2.0.0...v2.0.1) (2026-12-31)

### Bug Fixes

* refresh the package lists in a dry run even when apt's cache looks recent ([7349623](https://github.com/tonylea/ansible-role-longhorn-node/commit/734962367f45ef45dae0d84395db3c06d072bd28))
* refresh the package lists in a dry run so a fresh host can find its packages ([2cfd487](https://github.com/tonylea/ansible-role-longhorn-node/commit/2cfd487b4f03895d55bbf2c4cd24cfec715a32e7))
* refresh the package lists once, in every run, and check for iscsid by its file ([b8e8dac](https://github.com/tonylea/ansible-role-longhorn-node/commit/b8e8dacd1f93e8cbd3bedc72be63506898eecdd3))
* skip apt in a dry run on a node without python3-apt ([81bee18](https://github.com/tonylea/ansible-role-longhorn-node/commit/81bee188c52ad3c1a357d98883cf8162e0322f5d))
* skip tasks that need what a real run creates when dry-running a fresh node ([12be717](https://github.com/tonylea/ansible-role-longhorn-node/commit/12be7173d845ddd78f07380bb1c82ad1c27a6e1f))
* tolerate only blkid's no-filesystem result in a dry run ([11a6935](https://github.com/tonylea/ansible-role-longhorn-node/commit/11a6935d05740c1fc05f30529c095652f8622187))

### Documentation

* say CI dry-runs the role on fresh hosts before converging ([c21c6fa](https://github.com/tonylea/ansible-role-longhorn-node/commit/c21c6fa6fcf432e2fcb1f413c914b686ec04adec))
* say every run refreshes apt's package lists, not only a dry run ([f8fe244](https://github.com/tonylea/ansible-role-longhorn-node/commit/f8fe2442727fa3228adbb32a13a1975912cfff36))

## [2.0.0](https://github.com/tonylea/ansible-role-longhorn-node/compare/v1.2.2...v2.0.0) (2026-12-31)

### ⚠ BREAKING CHANGES

* longhorn_node_whole_disk is renamed to longhorn_node_device.
  Inventories that set the old name now fail until they are updated.

### Features

* give Longhorn a given device, a disk or a partition ([6a407c5](https://github.com/tonylea/ansible-role-longhorn-node/commit/6a407c508b458e1d4c4a101c48d32dd8a86a9f6f))

## [1.2.2](https://github.com/tonylea/ansible-role-longhorn-node/compare/v1.2.1...v1.2.2) (2026-12-13)

### Bug Fixes

* run the read-only tasks in check mode so a dry run completes ([a4f9c55](https://github.com/tonylea/ansible-role-longhorn-node/commit/a4f9c55042b795f281c3a3cdc968ec657795136b))

## [1.2.1](https://github.com/tonylea/ansible-role-longhorn-node/compare/v1.2.0...v1.2.1) (2026-11-12)

### Bug Fixes

* always update apt's package lists before installing Longhorn's prerequisites ([f1dcfbd](https://github.com/tonylea/ansible-role-longhorn-node/commit/f1dcfbd6c9420f281dd1ad0d4c22352e506fcefa))
* update apt's package lists before installing Longhorn's prerequisites ([5a712b5](https://github.com/tonylea/ansible-role-longhorn-node/commit/5a712b5604581d1e94a6788b3cf23a40dfd1e1ee))

## [1.2.0](https://github.com/tonylea/ansible-role-longhorn-node/compare/v1.1.0...v1.2.0) (2026-11-12)

### Features

* give Longhorn a whole disk instead of a partition after root ([32d278f](https://github.com/tonylea/ansible-role-longhorn-node/commit/32d278f2ade66069ada926c55412a491dc1d9427))

## [1.1.0](https://github.com/tonylea/ansible-role-longhorn-node/compare/v1.0.2...v1.1.0) (2026-11-10)

### Features

* prepare a node to use Longhorn volumes without storing data ([d890db1](https://github.com/tonylea/ansible-role-longhorn-node/commit/d890db1aedad019b88385c0951f8e3b79fe5ad21))

### Documentation

* add a contributing guide ([f82fbb1](https://github.com/tonylea/ansible-role-longhorn-node/commit/f82fbb1a7b1d00b00023e410895f746933545d5b))
* put each sentence of the README on its own line ([09dadba](https://github.com/tonylea/ansible-role-longhorn-node/commit/09dadbae287d96aae8c3e22c5cf45f77f358ecb7))

## [1.0.2](https://github.com/tonylea/ansible-role-longhorn-node/compare/v1.0.1...v1.0.2) (2026-11-08)

### Bug Fixes

* **ci:** push releases with the repo's deploy key now the token is gone ([09c3164](https://github.com/tonylea/ansible-role-longhorn-node/commit/09c31646505f3d9e418357ca970bc85849c2ec95))

## [1.0.1](https://github.com/tonylea/ansible-role-longhorn-node/compare/v1.0.0...v1.0.1) (2026-11-08)

### Bug Fixes

* create Longhorn's partition right after root, not in the first gap ([c6a268e](https://github.com/tonylea/ansible-role-longhorn-node/commit/c6a268ef16b05f4b1323a776d2fc3141c2b1d397))

## 1.0.0 (2026-11-08)

### Features

* prepare a k3s node to store Longhorn data ([053aafd](https://github.com/tonylea/ansible-role-longhorn-node/commit/053aafdcfe972fd4b1ba7e6d64c684e427666fe7))

### Bug Fixes

* add only the new Longhorn partition to the kernel's table ([b6c453a](https://github.com/tonylea/ansible-role-longhorn-node/commit/b6c453a881a0828875e0f542dae0194c070785ec))
* decide whether Longhorn's partition exists from the partition table ([57fc7c5](https://github.com/tonylea/ansible-role-longhorn-node/commit/57fc7c5d41b6ea8685769fa3d13aec063cb21a51))
* tell the kernel about partition changes under the same conditions that make them ([f526e7d](https://github.com/tonylea/ansible-role-longhorn-node/commit/f526e7d3371b2e1ef9419c5cc681f0a527416096))

### Documentation

* describe what the role prepares and how it is tested ([4bc8a0c](https://github.com/tonylea/ansible-role-longhorn-node/commit/4bc8a0c80266c46e15f9f619942b5b259dcfb1f4))
