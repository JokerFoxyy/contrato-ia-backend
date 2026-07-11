# TASK-1 — Conectar template.systemPrompt ao ClaudeService
## Dependências: Nenhuma
## O que fazer
- Modificar `ClaudeService.generateDocument()` para aceitar `templatePrompt` opcional
- Compor system message: persona + templatePrompt
- Modificar `DocumentService.generate()` para buscar template e passar prompt
- Testes com e sem template
## Critério de aceite
- [ ] Geração com template usa prompt composto
- [ ] Geração sem template continua funcionando (backward compatible)
- [ ] Testes passando
