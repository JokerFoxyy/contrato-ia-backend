# TASK-2 — Criar StripeWebhookController

## Dependências
TASK-1

## O que fazer
- `StripeWebhookController.java` — endpoint `POST /api/v1/webhooks/stripe`
- Verificar assinatura do webhook (Stripe-Signature header)
- Processar eventos: checkout.session.completed, invoice.payment_succeeded, invoice.payment_failed, customer.subscription.deleted
- Testes de integração com payloads mock

## Critério de aceite
- [ ] Webhook endpoint criado e público (sem JWT — Stripe não autentica via Bearer)
- [ ] Signature verification implementada
- [ ] Todos os 4 eventos processados corretamente
- [ ] Testes de integração passando
