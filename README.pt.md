# ci-templates

Português · [English](README.md)

Blocos compartilhados de GitHub Actions: Terraform na AWS e release de um serviço
para a plataforma EKS.

| | Tipo | Para |
|---|---|---|
| [`aws-terraform-setup`](#aws-terraform-setup) | composite action | jobs de Terraform: role OIDC + Terraform |
| [`service-release`](#service-release) | reusable workflow | repositórios de aplicação: imagem para o ECR, digest para o app-gitops |

## `aws-terraform-setup`

Uma composite action para os três passos com que todo job de Terraform na AWS começa:
escolher a role do ambiente, autenticar via OIDC, instalar o Terraform.

```yaml
- uses: gulinux86/ci-templates/.github/actions/aws-terraform-setup@<sha>  # pré-v1
  with:
    role: deploy                    # ou plan
    deploy-role-arn: ${{ secrets.HML_DEPLOY_ROLE_ARN }}
```

**Fixe por SHA de commit, não por tag ou branch.** Uma tag é mutável — quem controla
este repositório pode apontar a `v1` para outro código, e quem a consome rodaria esse
código sem diff em lugar nenhum. Não é hipotético: o `tj-actions/changed-files` foi
comprometido em 2025 exatamente assim, com tags reapontadas para código que vazava
segredos. Um SHA não se move.

A versão vai num comentário no fim da linha, para uma pessoa saber o que o SHA é —
a convenção que os workflows consumidores já seguem para o `actions/checkout` e os
demais.

**Por que composite action e não reusable workflow.** São passos, não um job: rodam no
runner de quem chama, no workspace de quem chama, e as credenciais que exportam ficam
lá para os passos seguintes. Um reusable workflow ganharia um runner próprio, e o
comando `terraform` depois dele não encontraria nada.

Ela também não pode declarar `secrets:` — composite actions não têm esse bloco —,
então os ARNs das roles chegam como inputs e quem chama resolve `secrets.X` antes de
passá-los.

**Por que `role` é um input e não um único ARN.** A separação leitura/escrita é o
ponto: um job de pull request roda o arquivo de workflow do próprio branch, então o job
que só precisa ler nunca pode ter uma credencial capaz de escrever. Passar
`role: plan` com um ARN somente leitura deixa isso explícito em cada chamada, e um ARN
vazio falha de forma visível em vez de autenticar como algo não pretendido.

## `service-release`

Leva um serviço de um commit na `main` a um pull request no
[`app-gitops`](https://github.com/gulinux86/app-gitops) que faz o deploy dele:

```
pull request   build → scan (Trivy)                                   nada é enviado
push na main   build → scan → push para o ECR apps/<app>[/<service>]
               → PR no app-gitops: image: <registry>/apps/<app>:<sha>@sha256:… em
                 apps/<app>[/<service>]/values.yaml
               → a CI do app-gitops valida → merge (ou auto-merge) → o Argo CD faz o deploy
```

No repositório da aplicação, `.github/workflows/release.yml`:

```yaml
name: release
on:
  push:
    branches: [main]
  pull_request:
permissions:
  contents: read
jobs:
  release:
    uses: gulinux86/ci-templates/.github/workflows/service-release.yml@<sha>  # pré-v1
    permissions:
      contents: read
      id-token: write
    with:
      app: orders            # apps/orders/ no app-gitops, ECR apps/orders
      # service: api         # apps/orders/api/ para uma aplicação com vários serviços
      # auto-merge: true     # faz o merge do PR no app-gitops quando os checks passam
    secrets:
      ecr-push-role-arn: ${{ secrets.ECR_PUSH_ROLE_ARN }}
      gitops-app-client-id: ${{ secrets.GITOPS_APP_CLIENT_ID }}
      gitops-app-private-key: ${{ secrets.GITOPS_APP_PRIVATE_KEY }}
```

O workflow nunca inventa um arquivo de valores. Um push antes do onboarding da
aplicação (`apps/<app>/values.yaml` no app-gitops, o tenant no platform-gitops) faz o
build e envia a imagem, deixa-a como o artefato `release-image` e para com um aviso em
vez de um pull request. É assim que uma aplicação nova começa: o `onboard-app` do
platform-gitops cria o repositório, espera esse primeiro build e escreve o arquivo de
valores com essa imagem. Todo push depois disso abre o pull request de release.

**O que ele decide, e por quê:**

- **A tag é o commit** (12 caracteres), e as tags do ECR são imutáveis, então uma tag
  nomeia um build para sempre. O pull request fixa também o digest; a tag é para
  pessoas.
- **O repositório no ECR é criado no primeiro push**, com tags imutáveis, scan no push
  e uma lifecycle policy que mantém as 200 imagens mais novas. Não pelo Terraform: as
  imagens precisam sobreviver ao cluster, e admitir uma aplicação não deveria exigir
  um apply.
- **Scan antes do push.** Uma vulnerabilidade HIGH ou CRITICAL com correção disponível
  falha o build antes de a imagem existir em qualquer lugar. As sem correção, não:
  bloqueariam todo release sem nada que o time pudesse fazer. O Trivy é instalado do
  asset do release com checksum fixado, não pelo `setup-trivy`, cuja busca de tag já
  falhou por horas seguidas.
- **Dois jobs, duas credenciais.** O `build` tem a role de push no ECR e nenhum token
  do app-gitops; o `promote` tem esse token e nenhuma credencial AWS. Um pull request
  não roda nem o push nem o promote.
- **Um GitHub App, não o `GITHUB_TOKEN` nem um token pessoal.** O token do próprio
  workflow não escreve em outro repositório, e um pull request aberto por ele não
  dispararia a CI do app-gitops. Um token de App fica restrito ao app-gitops e expira
  em uma hora.
- **Releases são serializados por serviço e se substituem.** Um release mais novo fecha
  os PRs de release abertos mais antigos do mesmo serviço; fazer o merge de um deles
  depois faria o serviço voltar de versão.

### Configuração inicial (uma vez)

1. **Roles AWS** — `terraform -chdir=bootstrap apply` no
   [`eks-terraform`](https://github.com/gulinux86/eks-terraform) cria a
   `github-actions-ecr-push` (assumível a partir do branch `main` dos seus
   repositórios) e a `github-actions-ecr-read` (para a CI do app-gitops). Outputs
   `ecr_push_role_arn` e `ecr_read_role_arn`. A trust delas aceita os dois formatos de
   `sub` OIDC que o GitHub emite — repositórios mais novos recebem o imutável
   `repo:<owner>@<id>/<repo>@<id>`, e uma trust sem ele falha com `Not authorized to
   perform sts:AssumeRoleWithWebIdentity`.
2. **GitHub App** — Settings → Developer settings → GitHub Apps → New:
   - sem webhook; permissões de repositório **Contents: Read and write** e **Pull
     requests: Read and write**, nada mais;
   - instale-o **só no app-gitops**;
   - anote o **Client ID** e gere uma **private key**.
3. **Segredos**
   - em cada repositório de aplicação: `ECR_PUSH_ROLE_ARN`, `GITOPS_APP_CLIENT_ID`,
     `GITOPS_APP_PRIVATE_KEY`;
   - no app-gitops: `ECR_READ_ROLE_ARN`.
4. **Para `auto-merge: true`** — no app-gitops, ative *Allow auto-merge* e proteja a
   `main` com os jobs da CI como checks obrigatórios. Sem checks obrigatórios, o
   auto-merge faria o merge antes de a CI dizer qualquer coisa.

## O que de propósito não está aqui

Pipelines de Terraform como reusable workflows. Foram testados aqui e voltaram para o
repositório consumidor, porque os que valiam a pena compartilhar acabaram carregando
decisões do projeto — ordem das camadas, um contrato de outputs entre camadas, um
teardown moldado por nove correções particulares de uma plataforma. Um workflow que
precisa de seis inputs para descrever a arquitetura de outra pessoa não é lógica
compartilhada.

O `service-release` é o caso oposto: todo repositório de aplicação roda o mesmo
pipeline, e o que muda entre eles é um nome.

## Consumidores

- [`eks-terraform`](https://github.com/gulinux86/eks-terraform) — plan, deploy, destroy
  (`aws-terraform-setup`)
- repositórios de aplicação implantados pelo app-gitops (`service-release`) — o
  [`hello-api`](https://github.com/gulinux86/hello-api) é a referência: o
  `.github/workflows/release.yml` dele é a chamada acima, nada mais

### Fora do escopo, de propósito

`aks-terraform` e `gcp-serverless-platform-terraform` são Azure e GCP. Autenticação
totalmente diferente, então esta action não serve para eles — compartilhar CI entre
nuvens significaria uma action cujo único passo comum é instalar o Terraform.

Dois projetos AWS irmãos (`aws-plataform-terraform`, `aws-platform-apps`) poderiam
adotá-la. Nenhum dos dois foi lido, então nenhum é declarado como consumidor: um
template justificado por projetos que ninguém conferiu é infraestrutura compartilhada
para uma suposição.

## O que ficou com o consumidor, e por quê

Reusable workflows de Terraform foram testados aqui e voltaram. Os que valiam a pena
compartilhar acabaram carregando decisões específicas de uma plataforma — ordem das
camadas, um contrato de outputs entre camadas, um teardown moldado por nove correções
— e um workflow que precisa de seis inputs para descrever a arquitetura de outra pessoa
não é lógica compartilhada.

O que sobrou do lado do Terraform é pequeno o bastante para continuar genérico: assumir
uma role, instalar um binário.

Os consumidores fixam o commit atual enquanto isto é validado. A tag `v1` vem depois
que um ciclo completo de deploy/destroy passar por aqui — a tag é para pessoas lendo o
comentário; o SHA é o que é resolvido.
