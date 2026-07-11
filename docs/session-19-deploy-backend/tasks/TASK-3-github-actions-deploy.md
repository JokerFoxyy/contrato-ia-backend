# TASK-3 — Workflow GitHub Actions para build + deploy

## Dependências
TASK-1 + TASK-2

## O que fazer
- Criar/ajustar `.github/workflows/deploy.yml`
- Trigger: push to `main`
- Steps: checkout → setup JDK 21 → build image → push GHCR → trigger CodeDeploy
- Tags: `latest` + `sha-${{ github.sha }}`

## Critério de aceite
- [ ] Workflow builda e pusha imagem para GHCR
- [ ] CodeDeploy deployment triggered automaticamente
- [ ] Imagem taggeada com latest + SHA
