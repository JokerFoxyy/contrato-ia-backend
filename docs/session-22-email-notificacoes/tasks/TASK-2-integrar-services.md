# TASK-2 — Integrar email nos services existentes
## Dependências: TASK-1
## O que fazer
- DocumentService: disparar email "documento gerado" após status → DRAFT
- SignatureService: disparar email "assinatura pendente" ao criar signature
- StripeWebhookController: disparar email "pagamento falhado"
- UserService: disparar email "bem-vindo" no primeiro login (getOrCreateUser)
## Critério de aceite
- [ ] Email disparado em cada evento (verificado por testes)
- [ ] Falha no email NÃO bloqueia o fluxo principal
