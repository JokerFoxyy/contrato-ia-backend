# TASK-3 — Atualizar User entity + Flyway migration

## Dependências
Nenhuma — paralela com TASK-1.

## O que fazer
- Criar `V8__add_stripe_fields.sql`: adicionar `stripe_customer_id`, `plan` (enum), `subscription_status`, `subscription_expires_at`
- Modificar `User.java`: novos campos + enum `Plan` (FREE, PRO, BUSINESS)
- Modificar `UserService.java`: checkPlanLimit usa plan real em vez de hardcoded

## Critério de aceite
- [ ] Migration V8 roda sem erros
- [ ] User entity com campos Stripe
- [ ] Verificação de limite usa plano real
- [ ] Testes atualizados
