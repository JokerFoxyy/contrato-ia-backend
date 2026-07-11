# TASK-1 — Criar StripeService e StripeConfig

## Dependências
Nenhuma — independente.

## O que fazer
- `StripeConfig.java` — bean com Stripe API key do application.yml
- `StripeService.java` — métodos: createCheckoutSession, createCustomer, getSubscription, cancelSubscription
- Testes unitários com mock do Stripe SDK

## Critério de aceite
- [ ] StripeService criado com métodos de checkout e subscription
- [ ] Testes unitários passando
- [ ] Stripe API key não hardcoded
