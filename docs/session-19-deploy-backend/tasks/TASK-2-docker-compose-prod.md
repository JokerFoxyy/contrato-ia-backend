# TASK-2 — Criar docker-compose.prod.yml

## Dependências
TASK-1

## O que fazer
- Criar `docker-compose.prod.yml` no repo backend
- Serviços: backend (imagem GHCR) + postgresql:16 (volume persistente)
- Environment via arquivo `.env` (puxado do Secrets Manager no deploy)
- Logging driver `awslogs` para CloudWatch
- Restart policy `unless-stopped`
- Network bridge entre backend e postgres

## Critério de aceite
- [ ] Compose sobe os 2 serviços sem erro
- [ ] PostgreSQL persiste dados em volume nomeado
- [ ] Backend conecta no PostgreSQL
- [ ] Logs vão pro CloudWatch
