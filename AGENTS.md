# AGENTS.md

This file provides guidance to coding agents (e.g. Claude Code, claude.ai/code) when working with code in this repository.

## Repository purpose

The AppsCode/kubeops fork of [sigs.k8s.io/prometheus-adapter](https://github.com/kubernetes-sigs/prometheus-adapter) — implements Kubernetes Custom Metrics, Resource Metrics, and External Metrics APIs on top of a Prometheus backend. Once installed, the HPA (`autoscaling/v2`) can target any Prometheus metric, and `kubectl top` works without a separate metrics-server when Prometheus already collects node/pod resource metrics.

The Go module path stays at upstream: `sigs.k8s.io/prometheus-adapter`. The git remote is `kubeops/prometheus-adapter`. This fork tracks upstream and carries AppsCode-specific patches on top.

Two binaries:
- `adapter` — the long-running aggregated apiserver exposing the metrics APIs.
- `config-gen` — a one-shot tool to generate an adapter config from a Prometheus instance.

## Architecture (upstream layout)

- `cmd/adapter/` — main adapter binary.
- `cmd/config-gen/` — config-generator CLI.
- `pkg/api/` — metrics API types and surface.
- `pkg/client/` — Prometheus HTTP client wrapper.
- `pkg/config/` — adapter config parsing (`config.yaml`).
- `pkg/custom-provider/` — implementation of the **Custom Metrics API** backed by PromQL queries.
- `pkg/external-provider/` — implementation of the **External Metrics API** backed by PromQL.
- `pkg/resourceprovider/` — implementation of the **Resource Metrics API** (drop-in metrics-server replacement).
- `pkg/naming/` — metric-name ↔ Kubernetes-resource mapping rules (the heart of the config).
- `deploy/` — install manifests.
- `docs/`:
  - `config-walkthrough.md`, `config.md` — config docs (the load-bearing reference for end users).
  - `walkthrough.md` — end-to-end usage walkthrough.
- `test/` — integration / e2e tests.
- `Dockerfile` — release image.
- `VERSION`, `RELEASE.md` — release metadata and process notes.

## Common commands

This repo uses the upstream `sigs.k8s.io/prometheus-adapter` Makefile (local Go toolchain). Consult `Makefile` for the exact target set. Commonly-used:

- `make build` — Go build.
- `make test` — Go tests.
- `make verify` — lint / verify.

Run a single Go test:

```
go test ./pkg/custom-provider/... -run TestName -v
```

## Conventions

- Module path is `sigs.k8s.io/prometheus-adapter` (**upstream**); imports must use that, not the `kubeops/prometheus-adapter` URL.
- **Upstream-tracking** fork. Prefer rebasing onto upstream over diverging. AppsCode patches must stay tightly scoped so the rebase pain stays manageable.
- License: Apache-2.0 (`LICENSE`, `NOTICE`, `OWNERS`, `SECURITY.md`, `code-of-conduct.md`).
- Sign off commits (`git commit -s`); contributions follow `CONTRIBUTING.md`.
- The Kubernetes metrics APIs surface (`pkg/api/`) is **stable** kube API — do not break the wire format.
- Config (`config.yaml`) is documented in `docs/config-walkthrough.md` + `docs/config.md`. **End-user contract.** Don't change semantics without updating the docs in the same PR.
- Three concerns, three providers: custom-metrics, external-metrics, resource-metrics. Keep them in their respective `pkg/*-provider/` subdirectories; resist cross-provider helpers that grow into a fourth abstraction layer.
