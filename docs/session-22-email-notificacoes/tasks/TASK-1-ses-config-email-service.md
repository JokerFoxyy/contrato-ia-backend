# TASK-1 — SesConfig + EmailService + EmailTemplateService
## Dependências: Nenhuma
## O que fazer
- Criar `SesConfig.java` com SES client (AWS SDK v2)
- Criar `EmailService.java` com método `sendEmail(to, subject, htmlBody)` assíncrono
- Criar `EmailTemplateService.java` com templates para cada tipo de notificação
- Criar templates HTML em `resources/email/`
- Testes unitários com SES mockado
## Critério de aceite
- [ ] EmailService envia email via SES (mockado em testes)
- [ ] 5 templates HTML criados (documento, assinatura, pagamento, bem-vindo, assinatura concluída)
- [ ] Envio assíncrono (@Async ou CompletableFuture)
