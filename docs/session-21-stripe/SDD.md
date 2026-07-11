# SDD — Sessão 21: Stripe Integration

## 1. Contexto e Problema

O ContratoIA tem 3 planos (FREE, PRO, BUSINESS) mas a verificação é hardcoded (`FREE_PLAN_MONTHLY_LIMIT = 3` em `UserService`). Não existe checkout, gestão de assinaturas, nem webhook para processar pagamentos. As config keys do Stripe estão no `application.yml` mas nenhum service as usa.

Sem Stripe, todos os usuários são tratados como FREE — impossível monetizar.

## 2. Escopo da Correção

### O que muda

| Componente | Mudança |
|---|---|
| `StripeService` (backend) | CRIAR — checkout session, customer management, subscription CRUD |
| `StripeWebhookController` (backend) | CRIAR — endpoint `/api/v1/webhooks/stripe` |
| `UserService` (backend) | MODIFICAR — verificar plano real via Stripe |
| `User` entity (backend) | MODIFICAR — adicionar `stripeCustomerId`, `plan`, `subscriptionStatus` |
| Flyway migration | CRIAR — V8 add stripe columns to users |
| Frontend | CRIAR — tela de pricing + checkout redirect |
| Secrets Manager | MODIFICAR — adicionar Stripe keys |

### O que NÃO muda

- Fluxo de geração de documentos (apenas a verificação de limite muda)
- Autenticação Keycloak
- Módulos Terraform (Stripe é SaaS externo)

## 3. Design da Solução

### Fluxo de checkout
```
Frontend (pricing page) → Stripe Checkout Session → Stripe hosted page
→ Webhook `checkout.session.completed` → Backend atualiza user.plan = PRO
```

### Fluxo de verificação de limite
```
DocumentService.generate()
  → UserService.checkPlanLimit(userId)
    → Se FREE: count docs this month <= 3
    → Se PRO/BUSINESS: sem limite
    → Se subscription expirada: tratar como FREE
```

### Webhook events a processar
- `checkout.session.completed` — ativar assinatura
- `invoice.payment_succeeded` — renovação mensal
- `invoice.payment_failed` — marcar como inadimplente
- `customer.subscription.deleted` — voltar para FREE

## 5. Arquivos a modificar/criar

| Arquivo | Tipo |
|---|---|
| `StripeService.java` | CRIAR |
| `StripeWebhookController.java` | CRIAR |
| `StripeConfig.java` | CRIAR |
| `PlanController.java` | CRIAR |
| `UserService.java` | MODIFICAR |
| `User.java` | MODIFICAR |
| `V8__add_stripe_fields.sql` | CRIAR |
| Frontend: pricing component | CRIAR |
| Testes unitários e integração | CRIAR |

## 6. Critérios de Aceite

- [ ] Checkout session criada via API retorna URL do Stripe
- [ ] Webhook processa `checkout.session.completed` e ativa plano PRO
- [ ] Usuário FREE limitado a 3 docs/mês (verificação real)
- [ ] Usuário PRO sem limite
- [ ] Renovação mensal processada automaticamente
- [ ] Cancelamento via webhook volta user para FREE
- [ ] Testes cobrindo todos os webhook events
- [ ] Stripe keys no Secrets Manager (não hardcoded)

## 7. Considerações adicionais

- Usar Stripe Test Mode durante desenvolvimento
- Webhook signature verification obrigatória (previne replay attacks)
- Considerar grace period de 3 dias para pagamento falhado
- Preços: PRO R$79/mês, BUSINESS R$197/mês
