# gitops-manifests

Repositório **GitOps** (kustomize) que o **ArgoCD** observa. É a fonte da verdade
da POC multi-cluster: ArgoCD roda no cluster `poc-prod`, mas reconcilia workloads
nos clusters `poc-prod` e `poc-dev`.

```
.
├── argocd/apps/
│   ├── poc-argo-app-dev.yaml
│   └── poc-argo-app-prod.yaml
└── projects/poc/argo-app/
    ├── base/
    └── overlays/
        ├── dev/   # cluster poc-dev, tag X.Y.Z
        └── prod/  # cluster poc-prod, tag X.Y.Z
```

## Quem mexe em quê

- **`projects/poc/argo-app/overlays/dev`** — bump automático do CI do `argocd-app` a
  cada versão nova publicada na `main`, com a tag `X.Y.Z`.
- **`projects/poc/argo-app/overlays/prod`** — bump da promoção para produção, disparada
  à mão no `argocd-app` com a versão `X.Y.Z`.
- **`argocd/apps`** — App-of-Apps: duas `Application`, uma para cada cluster.

## PRs de bump

O CI do `argocd-app` abre os PRs de bump com o GitHub App `victor-ln-lab-ci`: o commit sai
com o bot como autor e assinado pelo GitHub, o PR leva a label `ci-bump` e entra em
auto-merge (squash). O workflow `validate-image-bump.yml` (check `Validar diff permitido`)
valida todo PR para a `main`; nos PRs com `ci-bump`, exige que:

- só mudem `projects/*/*/overlays/{dev,prod}/kustomization.yaml`;
- toda linha alterada seja `newTag:`, com valor `X.Y.Z` (aceita `vX.Y.Z`) ou `sha-<7..40>`;
- o overlay alterado renderize com `kubectl kustomize`.

Se o autor do PR é a variável `BUMP_AUTHOR` (`victor-ln-lab-ci[bot]`), o guarda aprova o PR
com o GitHub App `victor-ln-lab-approver` (`vars.APPROVER_APP_ID` e
`secrets.APPROVER_PRIVATE_KEY`). O merge acontece pelo auto-merge quando a `main` exige
aprovação e o check do guarda (ruleset do repositório).

## Como o ArgoCD consome

O `root-poc-apps` (definido em `k8s-manifests/bootstrap/argocd/app-root.yaml`) aponta
para `argocd/apps` e cria as Applications abaixo:

| Application      | path         | namespace   |
| ---------------- | ------------ | ----------- |
| `poc-argo-app-dev`  | `projects/poc/argo-app/overlays/dev`  | `poc` no cluster `poc-dev` |
| `poc-argo-app-prod` | `projects/poc/argo-app/overlays/prod` | `poc` no cluster `poc-prod` |

Os dois overlays usam `ExternalSecret` com o mesmo `ClusterSecretStore`
`openbao-cluster-store`. No cluster `poc-dev`, esse store aponta para o OpenBao
exposto pelo cluster `poc-prod`.

Validar localmente:

```sh
kustomize build projects/poc/argo-app/overlays/dev
kustomize build projects/poc/argo-app/overlays/prod
```
