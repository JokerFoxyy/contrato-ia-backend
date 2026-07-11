# TASK-4 — Scripts CodeDeploy (appspec + start/stop)

## Dependências
TASK-2

## O que fazer
- Criar `appspec.yml` na raiz do backend
- Criar `scripts/deploy/stop.sh` — para containers, limpa imagens antigas
- Criar `scripts/deploy/start.sh` — puxa secrets do SM, gera .env, docker-compose up
- Criar `scripts/deploy/validate.sh` — curl health check

## Critério de aceite
- [ ] `appspec.yml` com hooks: BeforeInstall, AfterInstall, ValidateService
- [ ] `stop.sh` para containers gracefully
- [ ] `start.sh` puxa secrets e sobe compose
- [ ] `validate.sh` confirma que /actuator/health retorna 200
