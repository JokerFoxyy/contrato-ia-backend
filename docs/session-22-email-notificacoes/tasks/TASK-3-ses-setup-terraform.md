# TASK-3 — Setup SES + Terraform IAM
## Dependências: Sessão 18 (infra AWS deve existir)
## O que fazer
- Verificar domínio `contratoai.com.br` no SES (DNS records no Cloudflare)
- Adicionar IAM policy de SES ao role do EC2 no Terraform
- Solicitar saída do SES sandbox (se necessário)
## Critério de aceite
- [ ] Domínio verificado no SES
- [ ] EC2 tem permissão de enviar emails via SES
- [ ] Email de teste enviado com sucesso
