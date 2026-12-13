# Local integration provenance

This branch is based on upstream `Tensai75/nzb-monkey-go` commit
`149551416b1c7f87f3a7d456ba33dcaf71072f47` (`update text for macOS support`).
The original upstream history is retained in this fork.

## Local overlay

The tracked sources from the local NZB Monkey service were overlaid on that
exact upstream commit. This adds the following local adaptations:

- direct-search clean-empty exit status (`4`) for the adapter's one-time
  preceding-day fallback;
- structured `MONKEY_PROGRESS` telemetry, including direct-search line and byte
  counters;
- vendored NNTP and NNTP pool implementations used by the service, including
  transport-abort and concurrent-close regression tests.

## Vendored dependency provenance

- `libs/nntp`: `github.com/Tensai75/nntp` v0.1.5,
  commit `72813847e87fe715db79680a7de7f37847a79f25`.
- `libs/nntpPool`: `github.com/Tensai75/nntpPool` v0.1.3,
  commit `5df6e0158ad60a41e88dbb8311636b6ef1f0cb0f`.

Each vendored component retains its original `LICENSE`. The root `go.mod`
uses in-repository `./libs/nntp` and `./libs/nntpPool` replacements so this
fork builds without a sibling `../libs` checkout.

## Scope

This is an integration branch for the NZB Monkey service. It is not a claim
that all upstream direct-search concurrency behavior has been changed; the
vendored changes specifically address closing pooled NNTP transports while an
operation is blocked and cancellation during pool acquisition.
