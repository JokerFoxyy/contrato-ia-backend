# SDD — Sessão 23: Templates Avançados

## 1. Contexto e Problema

A tabela `templates` tem 5 templates seed (V2 migration) com `system_prompt`, mas `DocumentService.generate()` não usa `template.systemPrompt` na chamada ao Claude — o persona prompt fixo do `ClaudeService` é sempre usado. Os templates existem no banco mas são decorativos.

Além disso, o frontend não tem uma tela para o usuário escolher templates antes de gerar o documento.

## 2. Escopo da Correção

### O que muda

| Componente | Mudança |
|---|---|
| `ClaudeService` (backend) | MODIFICAR — aceitar systemPrompt adicional do template |
| `DocumentService` (backend) | MODIFICAR — passar template.systemPrompt para ClaudeService |
| `TemplateController` (backend) | CRIAR — endpoints CRUD para templates |
| Frontend | CRIAR — tela de seleção de template antes da geração |
| Flyway | CRIAR — V9 adicionar mais templates (locação, NDA, societário, etc.) |

### O que NÃO muda

- Fluxo SQS (geração assíncrona continua igual)
- Autenticação e rate limiting
- PDF/DOCX generation

## 3. Design da Solução

### Fluxo de geração com template
```
Usuário seleciona template → Preenche descrição → POST /generate
→ DocumentService busca template → ClaudeService recebe persona + template prompt
→ Claude gera com contexto especializado
```

### Prompt composition
```
System: [persona prompt fixo do ClaudeService]
        [template.systemPrompt — regras específicas do tipo de contrato]
User:   [userDescription — o que o usuário digitou]
```

## 5. Arquivos a modificar/criar

| Arquivo | Tipo |
|---|---|
| `ClaudeService.java` | MODIFICAR — aceitar template prompt |
| `DocumentService.java` | MODIFICAR — passar template prompt |
| `TemplateController.java` | CRIAR |
| `TemplateService.java` | CRIAR |
| `V9__add_more_templates.sql` | CRIAR |
| Frontend: template selector component | CRIAR |
| Testes | CRIAR |

## 6. Critérios de Aceite

- [ ] ClaudeService aceita system prompt adicional do template
- [ ] Documento gerado com template tem qualidade superior ao sem template
- [ ] CRUD de templates funciona (admin only para criar/editar)
- [ ] Frontend mostra grid de templates para selecionar
- [ ] Pelo menos 10 templates disponíveis (5 seed + 5 novos)
- [ ] Testes cobrindo geração com e sem template
- [ ] Coverage ≥ 90%

## 7. Considerações adicionais

- Templates do sistema são read-only para usuários comuns — apenas admin cria/edita
- Futuramente: templates customizados por empresa (plano BUSINESS)
- Prompts dos templates devem ser testados manualmente com Claude para qualidade
