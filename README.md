# q8s agent

The q8s agent runs inside a Kubernetes cluster and publishes what the [q8s](https://q8s.io) console
shows for it: the state of the cluster's resources, CPU, memory, disk and network metrics, and
container logs. It sends them to NATS JetStream; the console reads them from there. The agent only
reads the cluster (`get`, `list` and `watch`) and makes outgoing connections only, so the cluster
needs no public API address and no inbound port.

This repository is where the agent's packages are published. It holds no source code.

| | |
|---|---|
| Image | `ghcr.io/q8s-kubernetes/agent` |
| Helm chart | `oci://ghcr.io/q8s-kubernetes/charts/q8s-agent` |
| Namespace | `q8s` |

Both are public: no registry login and no image pull Secret are needed.

## Install

The q8s console gives the command with everything filled in: open **Clusters**, and on the
cluster's card choose **Install agent**. It has this shape:

```bash
kubectl create namespace q8s --dry-run=client -o yaml | kubectl apply -f -
kubectl -n q8s delete secret q8s-agent-nats --ignore-not-found
kubectl -n q8s create secret generic q8s-agent-nats --from-literal=NATS_TOKEN=<your-nats-token>
helm upgrade --install q8s-agent oci://ghcr.io/q8s-kubernetes/charts/q8s-agent -n q8s \
  --set tenant.id=<tenant-id> \
  --set cluster.id=<cluster-id> \
  --set nats.url=<nats-url> \
  --set nats.auth.existingSecret=q8s-agent-nats
```

- `<tenant-id>` and `<cluster-id>` are the ids the console shows for your company and the cluster.
- `<your-nats-token>` is your company's NATS token. Every cluster of your company connects with
  it, so keep it secret.
- With several NATS servers in `nats.url`, escape the commas (`\,`): Helm's `--set` splits on them.

The command can be run again: it replaces the Secret and upgrades the agent.

## Check that it runs

```bash
kubectl -n q8s rollout status deployment/q8s-agent
kubectl -n q8s logs deployment/q8s-agent
```

A ready pod means NATS is connected. The log then has one `kind synced` line for each kind of
resource; a `kind not available` warning names a kind the cluster does not serve.

## What it may read

The chart creates a ClusterRole with `get`, `list` and `watch` on the kinds the console shows, and
nothing that writes. Two settings widen or narrow what leaves the cluster:

| Value | Default | Meaning |
|---|---|---|
| `state.includeSecretData` | `false` | Secret values are replaced with empty strings (the keys are kept). Set to `true` only if the console must show them. |
| `metrics.disk.enabled` | `true` | Reads each pod's disk and network usage from the kubelet through the API server's node proxy. This needs `get` on `nodes/proxy`, a broad permission. Set to `false` to drop it; the console then shows no disk usage and no pod network throughput. |
| `logs.enabled` | `true` | Ships container logs. `logs.excludeNamespaces` and `logs.includeNamespaces` choose the namespaces. |

See every value with:

```bash
helm show values oci://ghcr.io/q8s-kubernetes/charts/q8s-agent
```

## Upgrade and remove

```bash
helm upgrade q8s-agent oci://ghcr.io/q8s-kubernetes/charts/q8s-agent -n q8s --reuse-values --version <version>
```

```bash
helm uninstall q8s-agent -n q8s
```

Run only one agent for a cluster: two would publish everything twice.

## License

The images and charts published here are licensed under the [Apache License 2.0](LICENSE).
