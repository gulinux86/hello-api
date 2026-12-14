# hello-api

Português · [English](README.md)

O menor serviço que passa pela plataforma inteira, e o ponto de partida para os
novos:

```
push na main ─▶ ci-templates service-release: build ▶ test ▶ scan ▶ push para o ECR apps/hello-api
             ─▶ pull request no app-gitops fixando o digest (apps/hello-api/values.yaml)
             ─▶ merge ─▶ o Argo CD faz o deploy em app-hello-api, atrás do gateway em /hello
```

| Endpoint | |
|---|---|
| `GET /` | `{"service":"hello-api","message":"…","pod":"<nome do pod>"}` |
| `GET /healthz` | 200 enquanto o processo está vivo — liveness |
| `GET /readyz` | 200 enquanto atende, 503 depois que começa a desligar — readiness |

Ao receber SIGTERM, ele passa a responder não-pronto, termina as requisições em
andamento em até 15s e sai.

Primeira versão em 2026-11-27, onboarding pelo app-gitops#7 e pelo platform-gitops#27.

## O que a plataforma espera de um serviço

- **Escutar na porta 8080**, a porta padrão do chart service.
- **`/healthz` e `/readyz`**, os caminhos padrão das probes do chart.
- **Um usuário numérico, não root** (`USER 65532`): a plataforma roda os pods com
  `runAsNonRoot`, que não consegue verificar um usuário dado por nome.
- **Sistema de arquivos raiz somente leitura**: escreva apenas nos diretórios
  declarados em `writableDirs` no arquivo de valores.
- **Nenhuma vulnerabilidade HIGH ou CRITICAL com correção disponível**: o scan do
  release falha antes de qualquer push. Mantenha o toolchain do Go numa versão minor
  suportada.

## Release

Nada a rodar à mão. `.github/workflows/release.yml` chama o `service-release` do
ci-templates; um pull request aqui faz build e scan, e um push na `main` também envia
a imagem e abre o pull request no app-gitops. Os segredos dele:

| Segredo | |
|---|---|
| `ECR_PUSH_ROLE_ARN` | bootstrap do eks-terraform, output `ecr_push_role_arn` |
| `GITOPS_APP_CLIENT_ID` | o GitHub App `gulinux86-service-release` |
| `GITOPS_APP_PRIVATE_KEY` | a chave privada desse App |

O lado da plataforma fica em outros dois repositórios: `apps/hello-api/values.yaml`
no app-gitops (como ele roda) e `tenants/registry/hello-api.yaml` no platform-gitops
(o namespace e a Application dele).

## Localmente

```bash
docker build -t hello-api . && docker run --rm -p 8080:8080 hello-api
curl localhost:8080/
```
