# External Secrets Operator tutorial

Companion example for [External Secrets Operator Tutorial for Kubernetes](https://reclear.io/blog/external-secrets-operator-tutorial-kubernetes).

It installs External Secrets Operator `2.15.0` into a disposable kind cluster, creates a fake `ClusterSecretStore`, reconciles an `ExternalSecret`, and verifies the generated Kubernetes Secret. The fake provider is test-only and must not represent a production secret backend.

## Tested versions

- ESO chart `2.15.0`
- Kubernetes CLI `1.32.2`
- Helm `3.17.1`
- kind `0.20.0`
- Kubernetes node image `kindest/node:v1.32.2`
- Docker `29.3.1`

## Prerequisites

Install Docker, kind, kubectl, and Helm. Verify the client tools:

```bash
kind version
kubectl version --client
helm version --short
```

## Create and validate

Run the complete local setup:

```bash
make setup
make validate
```

`make setup` creates a kind cluster named `eso-tutorial`, installs the pinned ESO chart, waits for the deployment, and applies the test store and ExternalSecret resources.

`make validate` renders the pinned ESO chart with CRDs, verifies the expected custom-resource kinds and names in the test manifests, and does not require a Kubernetes cluster or a preconfigured Helm repository.

Inspect the reconciliation status:

```bash
kubectl get clustersecretstore fake
kubectl get externalsecret -n demo
kubectl describe externalsecret application-secrets -n demo
kubectl get secret application-secrets -n demo
```

Decode the test-only log level to verify the mapped value:

```bash
kubectl get secret application-secrets -n demo \
  -o jsonpath='{.data.LOG_LEVEL}' | base64 --decode
```

The command should print `info`.

## Cleanup

Delete the disposable cluster:

```bash
make clean
```

## Security and limitations

- The fake provider returns static values. It does not authenticate to a real secret manager or provide provider audit logs.
- Production provider credentials belong behind workload identity or a tightly scoped provider authentication object.
- The generated Kubernetes Secret is still protected only by Kubernetes RBAC and etcd encryption settings.
- The example does not enable encryption at rest, configure network policy, or deploy an application workload.
