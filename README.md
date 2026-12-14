# phems-deployment-template

The site repository for one Federated Node, delivered by Flux. Make yours from this template ("Use this template" on GitHub), then follow the steps below. Full guide: [Deploy with Flux](https://github.com/Aridhia-Open-Source/PHEMS_federated_node/wiki/Deploy-With-Flux).

Flux applies whatever is merged into `main`. Change the node by pull request; `ci/validate.sh` checks it first: `.github/workflows/validate.yml` runs it on GitHub, `.gitea/workflows/validate.yml` on Gitea Actions, `azure-pipelines.yml` on Azure DevOps. Keep the one you use.

## Set up

1. Make your own repository from this template (private).
2. In a clone of the Federated Node repository, on the machine that has your cluster's `kubectl` context:
   - `mise run flux sops-key --site <your site checkout>` makes the cluster's key, loads it into the cluster and writes its public half into `.sops.yaml`.
3. In your site checkout, edit:
   - `helmrelease.yaml`: the chart `version` to run.
   - `values.yaml`: your host name and node id.
   - `secrets/sops/first-user-secret.yaml` and `superuser-secret.yaml`: replace `REPLACE_ME`, then `sops -e -i <file>`.
4. Commit on a branch, open a pull request, merge it.
5. `mise run flux connect --repo https://github.com/<org>/<your repository>` points Flux at it.
6. `mise run flux status` shows the node coming up.

Projects, datasets and git repositories are added later in `node-config/` (see `node-config/gitea.yaml`).
