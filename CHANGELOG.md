# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Add `io.giantswarm.application.audience` and `io.giantswarm.application.managed` chart annotations for Backstage visibility.
- Add `architecture`, `nodeSelector` and `tolerations` values so policy-meta-operator can run on arm64 node pools.

### Changed

- Update `github.com/open-policy-agent/opa` to v1.20.2 to fix CVE-2026-137570, and `github.com/tektoncd/chains` to v0.26.0, which no longer pulls in `github.com/go-jose/go-jose/v3` (CVE-2026-116585, CVE-2026-116586). Drop the `go-jose/v3` replace pin.
- Migrate chart metadata annotations to OCI-compatible format.
- Build the binary only once in CI and copy it into the image instead of rebuilding inside the Dockerfile.
- Update `github.com/onsi/ginkgo/v2` to v2.32.1 and the k8s modules to v0.36.3.
- Update the `github.com/containerd/containerd/v2` security pin to v2.3.3.
- Update `golang.org/x/net` to v0.61.0 to fix CVE-2026-78659, CVE-2026-78660, CVE-2026-78669, CVE-2026-97032 and CVE-2026-78663.
- Update `github.com/sigstore/cosign/v3` to v3.1.6 to fix CVE-2026-154345.
- Pass the signal handler context to the PolicyManifest routine so it stops when the manager shuts down.
- Update `go.opentelemetry.io/otel` to v1.47.0 to fix CVE-2026-128086.
- Update `github.com/giantswarm/policy-api` to v0.1.21 to match the vendored CRDs, `sigs.k8s.io/controller-runtime` to v0.25.3, `golang.org/x/crypto` to v0.59.0 (security), `golang.org/x/text` to v0.44.0, and the `sigstore/rekor`, `sigstore/timestamp-authority/v2` and `oras-go/v2` pins.

### Removed

- Drop the stale `oras.land/oras-go` and `github.com/sigstore/timestamp-authority` v1 `replace` pins, which no longer resolve to anything in the module graph.

### Fixed

- Run the chart tests against a Gel (EdgeDB) server: an app-test-suite pre-hook deploys one, creates the `edgedb-server-password` and `edgedb-tls` secrets and installs the chart, which cannot start without them. Drop `smoke-tests-cluster-type` from `.ats/main.yaml`, which app-test-suite 1.x rejects.
- Replace the deprecated Kyverno `AddToScheme` and controller-runtime `Requeue` calls, and regenerate `values.schema.json`, so `pre-commit` passes again.
- Delete the `policy.giantswarm.io` CRDs app-test-suite pre-applies before the chart tests install the chart, which cannot adopt them.
- Decode the ClusterPolicy test fixture with `sigs.k8s.io/yaml` instead of `gopkg.in/yaml.v3`, so Kyverno's `json`-tagged API fields are populated and the `extractTargetKinds` and `shouldExcludeGiantSwarmResources` specs pass again.

## [0.0.4] - 2026-01-27

### Changed

- Resolve updated code linter findings.
- Use AppVersion for image tag defaulting.

## [0.0.3] - 2025-02-04

### Changed

- Change destination namespace to `policy-system`.

## [0.0.2] - 2025-02-03

### Changed

- Fix `AutomatedExceptions` handling and implement cleanup.

## [0.0.1] - 2025-01-23

### Added

- First release of the `policy-meta-operator` app.
- disabled logger development mode to avoid panicking
- changed: `app.giantswarm.io` label group was changed to `application.giantswarm.io`

[Unreleased]: https://github.com/giantswarm/policy-meta-operator/compare/v0.0.4...HEAD
[0.0.4]: https://github.com/giantswarm/policy-meta-operator/compare/v0.0.3...v0.0.4
[0.0.3]: https://github.com/giantswarm/policy-meta-operator/compare/v0.0.2...v0.0.3
[0.0.2]: https://github.com/giantswarm/policy-meta-operator/compare/v0.0.1...v0.0.2
[0.0.1]: https://github.com/giantswarm/policy-meta-operator/releases/tag/v0.0.1
