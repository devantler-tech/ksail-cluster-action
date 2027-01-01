# KSail Cluster

Create a Kubernetes cluster in a GitHub Actions job, deploy your manifests to it and test them. Choose between
kind, K3s, Talos and vCluster with one input. The cluster runs in Docker on the runner, so you need no cloud account.

```mermaid
flowchart TD
  accTitle: Default KSail Cluster Action workflow
  accDescr: A workflow author adds the action to a GitHub Actions job on a Linux runner. The action creates a Vanilla kind cluster in Docker. Later steps use the cluster kubeconfig with kubectl or KSail.
  author["Workflow author"]
  action["KSail Cluster Action on a Linux runner"]
  cluster["Vanilla (kind) cluster in Docker"]
  checks["Later kubectl or KSail checks"]
  author -->|Adds a workflow step| action
  action -->|Creates| cluster
  cluster -->|Cluster kubeconfig| checks
```

GitOps deployment is opt-in. With Flux or Argo CD configured, enable `push` to send manifests to the cluster's
registry and `reconcile` to wait for deployment. See the [Usage examples](#usage).

## Usage

```yaml
steps:
  - uses: actions/checkout@v7
  - uses: devantler-tech/ksail-cluster-action@v1.0.0
    with:
      distribution: Talos
  - run: kubectl get nodes
```

`kubectl` uses the new cluster right away. The action also installs [KSail](https://ksail.devantler.tech), so later
steps can run commands such as `ksail workload apply` or `ksail workload scan`.

It needs a Linux runner with Docker, such as `ubuntu-latest`.

### Test your GitOps repository

If your repository has a KSail project, the action can deploy it with Flux or Argo CD and wait until everything runs:

```yaml
- uses: devantler-tech/ksail-cluster-action@v1.0.0
  with:
    config: ksail.ci.yaml
    init: "false"
    validate: "true"
    push: "true"
    reconcile: "true"
```

See the [KSail guide for CI](https://ksail.devantler.tech/guides/cicd-integration/) for a complete workflow.

## Inputs

| Name              | Description                                                                                                        | Default   |
|-------------------|--------------------------------------------------------------------------------------------------------------------|-----------|
| `distribution`    | Cluster to create: `Vanilla` (kind), `K3s` (k3d), `Talos` or `VCluster`                                            | `Vanilla` |
| `config`          | Path to a KSail configuration file, such as `ksail.ci.yaml`. Set `init` to `false` when you use one.               |           |
| `init`            | Create a KSail project before the cluster. Set it to `false` when the repository already has one.                  | `true`    |
| `args`            | More arguments for the KSail command that sets the cluster up, such as `--gitops-engine Flux`                      |           |
| `provider`        | Where the cluster runs: `Docker` (in the job), `Hetzner` or `Omni`                                                 | `Docker`  |
| `validate`        | Check the manifests before the cluster is created                                                                  | `false`   |
| `push`            | Push the manifests to the cluster's registry after it is created                                                   | `false`   |
| `reconcile`       | Wait until Flux or Argo CD has deployed the pushed manifests                                                       | `false`   |
| `mirror-registry` | Comma-separated registries to mirror, such as `docker.io=https://mirror.gcr.io`. Replaces KSail's default mirrors. |           |
| `cache`           | Keep downloaded images and Helm charts between runs                                                                | `true`    |
| `sops-age-key`    | Age private key that decrypts SOPS secrets. Pass it from a repository secret.                                      |           |
| `ksail-version`   | KSail version without the leading `v`, such as `7.230.2`, or `latest`                                              | `latest`  |

## Outputs

| Name         | Description                               |
|--------------|-------------------------------------------|
| `kubeconfig` | Path to the kubeconfig of the new cluster |

## Clusters outside the runner

A cluster in Docker disappears with the runner. A cluster on Hetzner or Omni keeps running, and keeps costing money,
until you delete it. End the job with a step that always runs:

```yaml
- if: always()
  run: ksail cluster delete
```

Hetzner needs `HCLOUD_TOKEN` as an environment variable. Omni needs `OMNI_SERVICE_ACCOUNT_KEY` and `OMNI_ENDPOINT`.

## Help

Report a problem with a cluster in [KSail](https://github.com/devantler-tech/ksail/issues), where the code of this
action lives. KSail has its own [license](https://github.com/devantler-tech/ksail/blob/main/LICENSE).
