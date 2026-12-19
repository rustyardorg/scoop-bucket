# Rustyard for Scoop

[![Tests](https://github.com/rustyardorg/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/rustyardorg/scoop-bucket/actions/workflows/ci.yml) [![Excavator](https://github.com/rustyardorg/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/rustyardorg/scoop-bucket/actions/workflows/excavator.yml)

[Scoop](https://scoop.sh) bucket for [Rustyard](https://rustyard.store), the free, open-source app store for apps written in Rust.

```pwsh
scoop bucket add rustyard https://github.com/rustyardorg/scoop-bucket
scoop install rustyard/rustyard
```

Update it with `scoop update rustyard`. Rustyard sees that Scoop installed it, so it tells you that command instead of replacing itself.

The Excavator workflow checks for a new Rustyard release every four hours and updates the manifest, with the hash from the release's `.sha256` file. Built from [ScoopInstaller/BucketTemplate](https://github.com/ScoopInstaller/BucketTemplate).

Bugs in Rustyard itself go to [rustyardorg/rustyard](https://github.com/rustyardorg/rustyard/issues).
