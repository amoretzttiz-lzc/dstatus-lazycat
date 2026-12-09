# DStatus for LazyCat MicroServer

Automated LazyCat LPK v2 packaging for [DStatus](https://dstatus.sh) (`ghcr.io/fev125/dzstatus:stable`).

- **Package ID**: `shiery.dstatus`
- **Update Strategy**: Tracks the `stable` tag by target-platform OCI digest (`bump: patch`), pinning immutable `@sha256:...` digests on every upstream push via [`ca-x/lazycat-github-action@v1`](https://github.com/ca-x/lazycat-github-action).
- **Privacy**: Packaging templates only; no personal domains, tokens, or monitoring data are stored in this repository.
