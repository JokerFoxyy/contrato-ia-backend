# SDD — Sessão 22: Notificações por Email

## 1. Contexto e Problema

O ContratoIA não envia nenhum email aos usuários. Eventos importantes como "documento gerado", "assinatura pendente", "assinatura concluída" e "pagamento falhado" passam despercebidos — o usuário precisa ficar verificando manualmente.

## 2. Escopo da Correção

### O que muda

| Componente | Mudança |
|---|---|
| `EmailService` (backend) | CRIAR — envio de emails via AWS SES |
| `EmailTemplateService` (backend) | CRIAR — templates HTML para cada tipo de notificação |
| `SesConfig` (backend) | CRIAR — configuração do AWS SES client |
| `DocumentService` (backend) | MODIFICAR — disparar email após geração concluída |
| `SignatureService` (backend) | MODIFICAR — disparar email para signatários |
| `StripeWebhookController` (backend) | MODIFICAR — email de pagamento falhado |
| Terraform | MODIFICAR — IAM policy para SES |
| SES | Setup — verificar domínio, sair do sandbox |

### O que NÃO muda

- Fluxo de geração de documentos (email é side-effect, não bloqueia)
- Frontend (emails são server-side only)
- Autenticação

## 3. Design da Solução

### Tipos de email
1. **Documento gerado** — "Seu contrato está pronto" + link para download
2. **Assinatura pendente** — "Você tem um contrato para assinar" + link
3. **Assinatura concluída** — "Contrato assinado por todos"
4. **Pagamento falhado** — "Problema no pagamento, atualize seu cartão"
5. **Bem-vindo** — email de boas-vindas no primeiro login

### Arquitetura
- AWS SES (custo: ~$0.10 por 1000 emails)
- Emails disparados de forma assíncrona (via SQS ou @Async)
- Templates HTML com Thymeleaf ou string templates
- Retry com backoff em caso de falha

## 5. Arquivos a modificar/criar

| Arquivo | Tipo |
|---|---|
| `EmailService.java` | CRIAR |
| `EmailTemplateService.java` | CRIAR |
| `SesConfig.java` | CRIAR |
| `email/` templates directory | CRIAR |
| `DocumentService.java` | MODIFICAR |
| `SignatureService.java` | MODIFICAR |
| Terraform IAM policy | MODIFICAR |
| Testes | CRIAR |

## 6. Critérios de Aceite

- [ ] Email enviado quando documento é gerado com sucesso
- [ ] Email enviado para signatários com link de assinatura
- [ ] Email de pagamento falhado enviado via webhook
- [ ] Templates HTML profissionais com branding ContratoIA
- [ ] Envio assíncrono (não bloqueia o request)
- [ ] SES verificado para domínio `contratoai.com.br`
- [ ] Testes com SES mockado

## 7. Considerações adicionais

- SES começa em sandbox — precisa solicitar produção à AWS (review ~24h)
- Implementar unsubscribe link (CAN-SPAM compliance)
- Rate limit de envio: SES sandbox = 1 email/segundo
- Considerar fila dedicada para emails (não misturar com geração de docs)
