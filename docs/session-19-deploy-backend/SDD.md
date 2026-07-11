# SDD — Sessão 19: Deploy do Backend

## 1. Contexto e Problema

A infraestrutura AWS está provisionada (sessão 18) e o EC2 está rodando com Docker, mas nenhuma aplicação está deployada. O backend Spring Boot roda apenas localmente via `docker-compose`.

Precisamos: buildar a imagem Docker do backend, publicar no GHCR (GitHub Container Registry), configurar o Docker Compose de produção no EC2, e validar que a API responde em `api.contratoai.com.br`.

## 2. Escopo da Correção

### O que muda

| Componente | Mudança |
|---|---|
| `Dockerfile` (backend) | Criar/ajustar Dockerfile multi-stage para produção |
| `docker-compose.prod.yml` (backend) | Criar compose de produção (backend + PostgreSQL) |
| GitHub Actions | Workflow de build + push para GHCR |
| EC2 | Pull da imagem, docker-compose up |
| CodeDeploy | Scripts de deploy (appspec.yml, start/stop scripts) |
| Cloudflare DNS | Atualizar record `api` com IP real do EC2 |

### O que NÃO muda

- Código Java do backend — nenhuma mudança
- Módulos Terraform — nenhuma mudança
- Frontend — nenhuma mudança
- Banco de dados schema — Flyway roda automaticamente no boot

## 3. Design da Solução

### 3.1 Dockerfile multi-stage
- Stage 1: Maven build com JDK 21
- Stage 2: Runtime com JRE 21 (imagem slim)
- Health check configurado
- Non-root user

### 3.2 Docker Compose produção
- Backend (porta 8080) + PostgreSQL 16 (porta 5432, volume persistente)
- Environment variables via Secrets Manager (script de init puxa do SM)
- Restart policy: `unless-stopped`
- Logging driver: `awslogs` para CloudWatch

### 3.3 CodeDeploy flow
```
git push main → GitHub Actions → build image → push GHCR
                                → create deployment → CodeDeploy
                                → EC2 pulls image → docker-compose up
```

## 4. Fluxo após a correção

```
GitHub (push main)
     │
     ▼
GitHub Actions ──► Build Docker image
     │              Push to GHCR
     ▼
CodeDeploy ──────► EC2 (sa-east-1)
                    │
                    ├── docker pull ghcr.io/jokerfoxyy/contrato-ia-backend:latest
                    ├── docker-compose -f docker-compose.prod.yml up -d
                    │
                    ├── Backend :8080 ◄── Cloudflare ◄── api.contratoai.com.br
                    └── PostgreSQL :5432 (local, volume EBS)
```

## 5. Arquivos a modificar/criar

| Arquivo | Repo | Tipo | Descrição |
|---|---|---|---|
| `Dockerfile` | backend | CRIAR/MODIFICAR | Multi-stage build para produção |
| `docker-compose.prod.yml` | backend | CRIAR | Compose de produção |
| `.github/workflows/deploy.yml` | backend | CRIAR/MODIFICAR | Build + push GHCR + CodeDeploy |
| `scripts/deploy/start.sh` | backend | CRIAR | Script de start para CodeDeploy |
| `scripts/deploy/stop.sh` | backend | CRIAR | Script de stop para CodeDeploy |
| `appspec.yml` | backend | CRIAR/MODIFICAR | CodeDeploy spec |

## 6. Critérios de Aceite

- [ ] Dockerfile builda sem erros com `docker build`
- [ ] Imagem publicada no GHCR com tag `latest` + SHA
- [ ] `docker-compose.prod.yml` sobe backend + PostgreSQL no EC2
- [ ] Flyway migrations rodam automaticamente no boot
- [ ] API responde em `https://api.contratoai.com.br/actuator/health`
- [ ] Logs aparecem no CloudWatch
- [ ] CodeDeploy deployment completa com sucesso
- [ ] Health check do EC2 passa

## 7. Considerações adicionais

### Segurança
- Imagem Docker roda com user não-root
- Secrets puxados do AWS Secrets Manager — nunca em variáveis de ambiente fixas
- GHCR packages configurados como private

### Rollback
- CodeDeploy suporta rollback automático se health check falhar
- Versões anteriores da imagem ficam no GHCR por tag SHA
