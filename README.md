# App Modernization GitOps

GitOps repository for deploying application modernization infrastructure and EAP workloads on OpenShift using ArgoCD.

## Prerequisites

- OpenShift cluster with cluster-admin access
- `oc` CLI logged in as cluster admin
- `ansible` (for automated setup): `brew install ansible` or `pip install ansible`
- LLM API key for MTA KAI (e.g. from [Red Hat MAAS](https://maas-rhdp.apps.maas.redhatworkshops.io) or Anthropic/OpenAI)
- Red Hat registry pull secret (`pull-secret.txt`) from [console.redhat.com](https://console.redhat.com/openshift/downloads#tool-pull-secret)
- Create users - admin, developer, plateng

## Automated Setup (Ansible)

Run the full setup with a single command:

```bash
ansible-playbook ansible/setup.yaml \
  -e "ocp_api=https://api.<your-cluster>.dyn.redhatworkshops.io:6443" \
  -e "ocp_password=<OCP_PASSWORD>" \
  -e "llm_api_key=<LLM_API_KEY>" \
  -e "pull_secret_file=~/Downloads/pull-secret.txt"
```

On re-run (e.g. after a cluster restart), provide the OpenBao credentials from the first run:

```bash
ansible-playbook ansible/setup.yaml \
  -e "ocp_api=https://api.<your-cluster>.dyn.redhatworkshops.io:6443" \
  -e "ocp_password=<OCP_PASSWORD>" \
  -e "llm_api_key=<LLM_API_KEY>" \
  -e "pull_secret_file=~/Downloads/pull-secret.txt" \
  -e "root_token=<ROOT_TOKEN>" \
  -e "unseal_key=<UNSEAL_KEY>"
```

After the playbook completes, add generators to MTA archetypes via the MTA UI (see step 5 below).

## Manual Setup

### 1. Install GitOps Operator and Create Groups

```bash
oc apply -f gitops/install-gitops.yaml
oc adm groups new cluster-admins admin
oc adm groups new developers developer
oc adm groups new platengs plateng
```

Wait for all pods to be Ready

```bash
oc get pods -n openshift-gitops --watch
```

### 2. Install OpenBao

```bash
oc apply -f gitops/infra/application-openbao.yaml
```

Wait for the `openbao-0` pod to show `1/1 Running`:

```bash
oc get pods -n openbao --watch
```

### 3. Initialize OpenBao Secrets

Initialize:

```bash
oc exec -n openbao openbao-0 -- sh -c 'bao operator init -key-shares=1 -key-threshold=1'
```

Save the Unseal Key and Root Token from the output. Store the unseal key as a Secret for auto-unseal:

```bash
oc create secret generic openbao-unseal-key -n openbao --from-literal=key=<UNSEAL_KEY>
```

The auto-unseal deployment will detect the sealed state and unseal automatically within 30 seconds. Wait for it, then configure secrets engine, Kubernetes auth, and application secrets:

```bash
oc exec -n openbao openbao-0 -- sh -c 'export BAO_TOKEN=<ROOT_TOKEN> && bao secrets enable -version=1 -path=kv kv && bao auth enable kubernetes && bao write auth/kubernetes/config kubernetes_host=https://$KUBERNETES_SERVICE_HOST:$KUBERNETES_SERVICE_PORT && printf "path \"kv/*\" { capabilities = [\"read\",\"list\"] }" | bao policy write eso-policy - && bao write auth/kubernetes/role/eso-role bound_service_account_names=openbao-eso-auth bound_service_account_namespaces=openbao policies=eso-policy ttl=1h && bao write kv/secrets/ai API_KEY="<LLM_API_KEY>"'
```

Wait for the 'openbao' ArgoCD application to be Synced and Healthy:

```bash
oc get applications -n openshift-gitops -w
```

To access the OpenBao UI:

```bash
oc get route -n openbao
```

### 4. Install Infrastructure

Deploys operators, RBAC, Dev Spaces, MTA, ClusterSecretStore, and ExternalSecrets.

```bash
oc apply -f gitops/infra/application-infra.yaml
```

Wait for the 'infra' ArgoCD application to be Synced and Healthy:

```bash
oc get applications -n openshift-gitops -w
```

### 5. Add Applications to MTA

Wait for all 6 MTA pods to show `1/1 Running`:

```bash
oc get pods -n openshift-mta --watch
```

Then configure the applications, archetypes, and analysis profiles:

```
+-----------+      +---------+       +----------------+
|Application|──────|Archetype|───────|Analysis Profile|
+-----------+      +---------+       +----------------+
```

Save and run the following script:

```bash
bash scripts/setup-mta.sh
```

The script is located at [`scripts/setup-mta.sh`](scripts/setup-mta.sh).

After the script completes, add generators to both archetypes via the MTA UI:

1. Navigate to **Archetypes** in MTA
2. Edit each archetype (`eap7-to-eap8` and `eap8-to-quarkus`)
3. Add generators: **Quickstart-Java-Service**, **Quickstart-OpenShift-GitOps**, **Quickstart-OpenShift-Pipelines**

### 6. Set up the Mammoth Application VM and Database VM on OpenShift Virtualization

```bash
oc apply -f gitops/applications/mammoth-ear/application-rehost.yaml
```

Wait for the 'rehost' ArgoCD application to be Synced and Healthy:

```bash
oc get applications -n openshift-gitops -w
```

### 7. Create Red Hat registry pull secret

```bash
oc create namespace cicd
oc create secret docker-registry rh-image-pull-secret \
  -n cicd \
  --docker-server=registry.redhat.io \
  --docker-username=<your-rh-username> \
  --docker-password=<your-rh-password>
oc adm policy add-scc-to-user privileged -z pipeline -n cicd
oc adm policy add-scc-to-user privileged -z tekton-builder -n cicd
```

### 8. Set up CICD and WildFly Server for the Mammoth Application on OpenShift

```bash
oc apply -f gitops/applications/mammoth-ear/application-replatform.yaml
```

Wait for the 'replatform' ArgoCD application to be Synced and Healthy. The BuildConfigs will auto-trigger and build the EAP images.

```bash
oc get applications -n openshift-gitops -w
```

### 9. Set up CICD and Deployment for the Mammoth Backend Microservice on OpenShift

```bash
oc apply -f gitops/applications/mammoth-ear/application-refactor.yaml
```

Wait for the 'refactor' ArgoCD application to be Synced. It will show **Progressing** until the pipeline is run in the next step.

```bash
oc get applications -n openshift-gitops -w
```

### 10. Run the Refactor Pipeline

```bash
oc create -f - <<'EOF'
apiVersion: tekton.dev/v1
kind: PipelineRun
metadata:
  generateName: refactor-mammoth-backend-run-
  namespace: cicd
spec:
  pipelineRef:
    name: refactor-mammoth-backend
  taskRunTemplate:
    serviceAccountName: tekton-builder
    podTemplate:
      securityContext:
        fsGroup: 65534
  workspaces:
    - name: shared-workspace
      persistentVolumeClaim:
        claimName: refactor-pipeline-pvc
EOF
```

## Repository Structure

| Directory                                | Strategy    | Purpose                                                        |
| ---------------------------------------- | ----------- | -------------------------------------------------------------- |
| `gitops/install-gitops.yaml`             | Plain       | Bootstrap GitOps operator + RBAC                               |
| `gitops/infra/`                          | ArgoCD Apps | OpenBao + infrastructure application definitions               |
| `gitops/applications/mammoth-ear/`       | ArgoCD Apps | Rehost, replatform, refactor, and GitLab app definitions       |
| `manifests/plain/openbao/`               | Plain       | OpenBao supplementary resources (Namespace, SA, Route)         |
| `manifests/plain/gitlab/`               | Plain       | GitLab operator, subscription, and GitLab CR                   |
| `manifests/helm/infra/`                  | Helm        | Infra: operators, RBAC, AppProjects, Dev Spaces, MTA           |
| `manifests/helm/rehost/`                | Helm        | PostgreSQL VM and EAP8 VM on OpenShift Virtualization          |
| `manifests/helm/replatform/`             | Helm        | Mammoth EAP8 S2I BuildConfigs, WildFlyServer, and DB config    |
| `manifests/helm/refactor/`              | Helm        | Mammoth Backend Quarkus pipeline and deployment                 |

## Troubleshooting

### `oc exec` fails with webhook error

If `oc exec` returns an error about `devworkspace-webhookserver`, the Dev Spaces operator left a stale webhook. Remove it:

```bash
oc delete validatingwebhookconfiguration controller.devworkspace.io
```

The webhook is recreated when the Dev Spaces operator fully deploys during step 4.

### OpenBao is sealed / ClusterSecretStore shows "unable to create client" / 'infra' application shows Degraded status in ArgoCD

OpenBao seals itself whenever its pod restarts. The auto-unseal deployment handles this automatically if the `openbao-unseal-key` Secret exists. Check:

```bash
oc get secret openbao-unseal-key -n openbao
oc logs -l app=openbao-auto-unseal -n openbao --tail=5
```

If the Secret is missing, create it:

```bash
oc create secret generic openbao-unseal-key -n openbao --from-literal=key=<UNSEAL_KEY>
```

If the root token has changed (permission denied when writing config), reconfigure Kubernetes auth:

```bash
oc exec -n openbao openbao-0 -- sh -c 'export BAO_TOKEN=<ROOT_TOKEN> && bao write auth/kubernetes/config kubernetes_host=https://$KUBERNETES_SERVICE_HOST:$KUBERNETES_SERVICE_PORT'
```

The ClusterSecretStore and ExternalSecrets will reconnect automatically once OpenBao is unsealed.

### Pipeline build fails with registry auth error

If buildah can't pull from `registry.redhat.io`, ensure the `rh-image-pull-secret` exists in the `cicd` namespace and is passed as the `registry-credentials` workspace in the PipelineRun.

### PostgreSQL VM not responding after cluster restart

After an OCP cluster restart, the PostgreSQL VM may show `Running` but be unresponsive. Delete the VM and let ArgoCD recreate it:

```bash
oc delete vm postgresql-vm -n rehost
```

Wait for cloud-init to complete (5-10 minutes), then restart the refactor pod:

```bash
oc delete pod -l app=mammoth-backend -n refactor
```

