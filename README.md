# q8s agent

The q8s agent is the one thing [q8s](https://q8s.io) installs in a Kubernetes cluster. It does two
jobs:

- **It publishes** what the console shows for the cluster: the state of its resources, CPU, memory,
  disk and network metrics, and container logs. It sends them to NATS JetStream; the console reads
  them from there.
- **It carries out** what you do in the console: scale, restart, delete, apply, a terminal in a
  container, a shell on a node, and Helm installs, upgrades, rollbacks and uninstalls. It does
  these only on commands signed by your console, and only when it was installed with the console's
  key. Without that key it is read-only.

The agent makes outgoing connections only. The console never connects to the cluster, so the
cluster needs no public API address and no inbound port: a cluster on a private network works the
same as any other.

This repository is where the agent's packages are published. It holds no source code.

| | |
|---|---|
| Image | `ghcr.io/q8s-kubernetes/agent` |
| Helm chart | `oci://ghcr.io/q8s-kubernetes/charts/q8s-agent` |
| Current version | `0.5.0` |
| Namespace | `q8s` |

Both are public: no registry login and no image pull Secret are needed.

Since 0.5.0 the agent also does what the separate Helm companion (`q8s-helm`) did. There is
nothing else to install.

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
  --set nats.auth.existingSecret=q8s-agent-nats \
  --set console.publicKey=<console-key> \
  --set rbac.clusterAdmin=true
kubectl -n q8s rollout restart deployment/q8s-agent
```

- `<tenant-id>` and `<cluster-id>` are the ids the console shows for your company and the cluster.
- `<your-nats-token>` is your company's NATS token. Every cluster of your company connects with
  it, so keep it secret.
- `<console-key>` is the cluster's console key. It is a public key, not a secret: it lets the
  agent check that a command really comes from your console.
- With several NATS servers in `nats.url`, escape the commas (`\,`): Helm's `--set` splits on them.
- The last line restarts the agent. A pod reads the NATS token once, when it starts, and Helm
  leaves a pod alone when nothing about the chart changed, so without it a replaced token would
  not be picked up.

The command can be run again: it replaces the Secret and upgrades the agent.

## Pair it with the console

An agent installed with the console's key creates its own keys on first start and writes their
fingerprint to its log:

```bash
kubectl -n q8s logs deployment/q8s-agent | grep "pairing fingerprint"
```

On the cluster's card in the console, open **Actions and Helm**, compare the fingerprint shown
there with the one in the log, and confirm. From then on the console and the agent recognise each
other, and the card says *Actions go through the agent*. Until then the console sends the agent
no action.

The agent keeps its keys in the Secret `q8s-agent-keys`, which survives an upgrade and an
uninstall, so a reinstalled agent stays paired. Delete that Secret to make the agent create new
keys, and pair again.

## Check that it runs

```bash
kubectl -n q8s rollout status deployment/q8s-agent
kubectl -n q8s logs deployment/q8s-agent
```

A ready pod means NATS is connected. The log then has one `kind synced` line for each kind of
resource; a `kind not available` warning names a kind the cluster does not serve. With the
console's key it also has `actions are on`, the pairing fingerprint and `tunnel ready`.

The **Test** button on the cluster's card asks the agent for the cluster's nodes and says
*Connected through the agent* when the whole path works.

## What it may do

**Reading.** The chart creates a ClusterRole with `get`, `list` and `watch` on the kinds the
console shows. Without `console.publicKey` that is all the agent has, and nothing can make it
change the cluster.

**Acting.** With `console.publicKey` the agent needs rights to act with. Set exactly one of:

| Value | Meaning |
|---|---|
| `rbac.clusterAdmin=true` | The built-in `cluster-admin` role. The console can then do anything in the cluster, including installing any chart and opening a shell on a node. The console's command uses this. |
| `rbac.namespaces={apps,tools}` | The built-in `admin` role in those namespaces only. The agent refuses a request or a terminal outside them itself. A shell on a node is not available, unless `kube-system` is listed. The namespaces must exist first. |

Whoever controls your console's key for the cluster can do what these rights allow, so grant what
the cluster needs and no more.

What the agent takes can be switched off one by one (all default to on, and all need
`console.publicKey`):

| Value | Meaning |
|---|---|
| `actions.api` | Scale, restart, delete, apply, namespaces, and reading a Secret's values on request. |
| `actions.exec` | Terminals in containers, and so shells on nodes. Not a wall while `actions.api` is on: an API request can create a pod that runs any command. |
| `actions.helm` | Helm install, upgrade, rollback and uninstall, and reading a release's values and manifest. |
| `allowedRepositories` | `https` address prefixes charts may be downloaded from. Empty: any public `https` address. |

**How a command reaches the agent.** Every command is signed with a key that exists only in your
console's database, and travels encrypted. The agent checks the signature before it does
anything, and a key stored in the cluster is never enough to give it a command.

Other settings that decide what leaves the cluster:

| Value | Default | Meaning |
|---|---|---|
| `state.includeSecretData` | `false` | Secret values are replaced with empty strings before they are published (the keys are kept). Set to `true` only if the console must always show them. |
| `metrics.disk.enabled` | `true` | Reads each pod's disk and network usage from the kubelet through the API server's node proxy. This needs `get` on `nodes/proxy`, a broad permission. Set to `false` to drop it; the console then shows no disk usage and no pod network throughput. |
| `logs.enabled` | `true` | Ships container logs. `logs.excludeNamespaces` and `logs.includeNamespaces` choose the namespaces. |

See every value with:

```bash
helm show values oci://ghcr.io/q8s-kubernetes/charts/q8s-agent
```

## A read-only agent

Leave out `console.publicKey` and `rbac.clusterAdmin`. The agent then only reads and publishes:
the console shows the cluster, and every action on it is refused.

## Upgrade and remove

Run the console's install command again, or:

```bash
helm upgrade q8s-agent oci://ghcr.io/q8s-kubernetes/charts/q8s-agent -n q8s --reset-then-reuse-values --version <version>
```

(`--reset-then-reuse-values` needs Helm 3.14 or later. It keeps your settings and takes the new
version's defaults for everything else.)

```bash
helm uninstall q8s-agent -n q8s
```

Run only one agent for a cluster: two would publish everything twice.

### From 0.4.x with the Helm companion

Run the console's install command (it upgrades the agent to 0.5.0 with the console's key), then
remove the companion:

```bash
helm -n q8s uninstall q8s-helm
```

On its first start the agent copies the companion's keys from the Secret `q8s-helm-keys` into its
own, so the cluster stays paired. That old Secret can be deleted afterwards.

## License

The images and charts published here are licensed under the [Apache License 2.0](LICENSE).
