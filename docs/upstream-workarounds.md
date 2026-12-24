# Upstream workarounds

What this repo carries for problems in kagent's Substrate fork chart v1.1.0
(`kagent-dev/substrate`), kagent v1.1.1 and `agent-substrate/substrate`. Issue
and PR states are as of 2026-12-24. Each section says when the workaround can go.

## Constraint: the release is named `kagent`

The Substrate subchart prefixes every object with the release name and puts
objects in the release namespace. It has no name or namespace overrides. So the
release must be named `kagent`, and values use the prefixed names, such as
`kagent-api.ate-system.svc`. The ACD derives the prefixed endpoints and
identities (`chart/addon-config-definition.yaml`), and `chart/kagent/values.yaml`
repeats them for `helm template`. See
[Architecture](architecture.md#names-and-namespaces).

## Credential provider NetworkPolicy blocks the egress gateway

Upstream problem: the subchart's NetworkPolicy `kagent-k8s-credential-provider`
admits ingress only from pods labelled `app: <release>-atenet-egress`. The egress
gateway pods are labelled `app: atenet-egress`. The gateway cannot fetch
credentials, and requests fail with 503 and `FetchSecret timed out`.

Here: an extra NetworkPolicy, `kagent-k8s-credential-provider-from-egress`, in
`chart/kagent/templates/networkpolicies.yaml`. NetworkPolicies are additive, so
it only adds the missing source.

Upstream:

- kagent-dev/substrate#179: open, filed by us
- kagent-dev/substrate#171 and #174: open, a `networkPolicies.enabled` toggle

Remove when #179 is fixed in the subchart version this chart depends on.

## RustFS keys are plain values

Upstream problem: the chart takes RustFS keys only as values. VKS helm values
are plain text in the AddonConfig.

Here: `substrate.rustfs.enabled=false`, our own RustFS in
`chart/kagent/templates/rustfs.yaml` reading a Secret that the bootstrap Job
generates, and `substrate.ateApi.snapshotLocation` set explicitly, because the
chart no longer derives it without its RustFS.

Upstream:

- kagent-dev/substrate#169: open PR, `rustfs.existingSecret`

Remove when #169 ships: use the chart's RustFS with the existing Secret.

## CA Secrets are created outside the chart

Upstream problem: Substrate needs its CA Secrets before install (the pod
certificate pools, `actor-id`, the egress MITM CA). Upstream creates them in
`kagent install` and `ate-setup`, not in the chart.

Here: the bootstrap Job in `bootstrap/` and `chart/kagent/templates/bootstrap.yaml`,
adapted from kagent's `go/core/pkg/install/substrate_init.go`.

Upstream: agent-substrate/substrate#3175, closed, install bootstrap. Fork chart v1.1.0
still needs the Secrets created beforehand.

Remove when the chart creates these Secrets itself.
