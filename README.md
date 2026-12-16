# gitops-manifests

Repositório **GitOps** (kustomize) que o **ArgoCD** observa. É a fonte da verdade
da POC multi-cluster: ArgoCD roda no cluster `poc-prod`, mas reconcilia workloads
nos clusters `poc-prod` e `poc-dev`.

```
.
├── argocd/apps/
│   ├── poc-argo-app-dev.yaml
│   ├── poc-argo-app-prod.yaml
│   └── poc-podinfo-dev.yaml
└── projects/poc/
    ├── argo-app/
    │   ├── base/
    │   └── overlays/
    │       ├── dev/   # cluster poc-dev, tag X.Y.Z, OpenTelemetry ligado
    │       └── prod/  # cluster poc-prod, tag X.Y.Z
    └── podinfo/
        ├── base/      # stefanprodan/podinfo, versão fixada
        └── overlays/
            └── dev/   # cluster poc-dev, tracing ligado
```

## Quem mexe em quê

- **`projects/poc/argo-app/overlays/dev`** — bump automático do CI do `argocd-app` a
  cada versão nova publicada na `main`, com a tag `X.Y.Z`.
- **`projects/poc/argo-app/overlays/prod`** — bump da promoção para produção, disparada
  à mão no `argocd-app` com a versão `X.Y.Z`.
- **`projects/poc/podinfo`** — o podinfo que o `argo-app` de dev chama; a versão muda à
  mão no `images` da base.
- **`argocd/apps`** — App-of-Apps: uma `Application` por app e cluster.

## PRs de bump

O CI do `argocd-app` abre os PRs de bump com o GitHub App `victor-ln-lab-ci`: o commit sai
com o bot como autor e assinado pelo GitHub, o PR leva a label `ci-bump` e entra em
auto-merge (squash). O workflow `validate-image-bump.yml` (check `Validate allowed diff`)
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
| `poc-podinfo-dev`   | `projects/poc/podinfo/overlays/dev`   | `poc` no cluster `poc-dev` |

Os dois overlays do `argo-app` usam `ExternalSecret` com o mesmo `ClusterSecretStore`
`openbao-cluster-store`. No cluster `poc-dev`, esse store aponta para o OpenBao
exposto pelo cluster `poc-prod`. O podinfo não usa segredo.

## Observabilidade no dev

O coletor OpenTelemetry só existe no cluster `poc-dev` (namespace `observability`, ver
`k8s-manifests/observability/`), então só os overlays `dev` mandam telemetria para ele, por
OTLP/HTTP em `http://otel-collector.observability.svc.cluster.local:4318`. Um patch do
Deployment (`deployment-otel.yaml`) em cada overlay `dev` define as variáveis:

| App | Variáveis |
| --- | --------- |
| `argo-app` | `OTEL_SERVICE_NAME=argo-app`, endpoint, `OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf`, `OTEL_TRACES_SAMPLER=always_on`, `OTEL_SEMCONV_STABILITY_OPT_IN=http`, `PODINFO_URL=http://podinfo.poc.svc.cluster.local:9898` e `HIGH_CARDINALITY=false` |
| `podinfo` | `OTEL_SERVICE_NAME=podinfo`, endpoint, protocolo, `OTEL_LOGS_EXPORTER=none` e `--level=debug` |

Os logs das duas apps chegam ao Loki pelo stdout, que o coletor lê com `trace_id` e
`span_id`; por isso o podinfo não exporta log por OTLP, e o `--level=debug` liga o log por
requisição dele. `HIGH_CARDINALITY=true` liga, de propósito, o caminho bruto como rótulo de
métrica no `argo-app`, para demonstrar explosão de cardinalidade. O overlay `prod` do
`argo-app` não tem nenhuma dessas variáveis: lá a API sobe sem exportar e a rota
`/items/{id}/enrich` responde sem chamar o podinfo.

Validar localmente:

```sh
kustomize build projects/poc/argo-app/overlays/dev
kustomize build projects/poc/argo-app/overlays/prod
kustomize build projects/poc/podinfo/overlays/dev
```
