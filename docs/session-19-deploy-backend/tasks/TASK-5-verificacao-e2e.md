# TASK-5 — Verificação end-to-end

## Dependências
Todas as anteriores + sessão 17 (Cloudflare) + sessão 18 (infra AWS).

## O que fazer

- [ ] Push para main dispara workflow de deploy
- [ ] Imagem aparece no GHCR
- [ ] CodeDeploy completa deployment com sucesso
- [ ] `curl https://api.contratoai.com.br/actuator/health` retorna `{"status":"UP"}`
- [ ] Logs visíveis no CloudWatch
- [ ] Flyway migrations executaram (tabelas criadas)
- [ ] Rollback funciona se health check falhar
