# SDD — Sessão 26: Rate Limiting por Plano

## 1. Contexto e Problema

O `RateLimitFilter` atual aplica rate limiting fixo para todos os usuários (GENERATE, EXPORT, READ tiers). Não diferencia entre planos FREE, PRO e BUSINESS. Um usuário FREE tem o mesmo rate limit que um PRO.

## 2. Escopo da Correção

### O que muda

| Componente | Mudança |
|---|---|
| `RateLimitFilter` (backend) | MODIFICAR — buscar plano do usuário e aplicar config diferente |
| `RateLimiterConfig` (backend) | MODIFICAR — configs por plano (FREE: 5 req/min GENERATE, PRO: 20, BUSINESS: 50) |
| `UserService` (backend) | MODIFICAR — expor método para consultar plano rapidamente (cache) |

### O que NÃO muda

- Tier classification (GENERATE, EXPORT, READ)
- Resposta 429 (formato igual)
- Frontend

## 3. Design da Solução

### Limites por plano

| Tier | FREE | PRO | BUSINESS |
|---|---|---|---|
| GENERATE | 5/min | 20/min | 50/min |
| EXPORT | 10/min | 30/min | 100/min |
| READ | 60/min | 120/min | 300/min |

### Cache do plano
- Consultar plano do User a cada request é caro
- Usar cache em memória (Caffeine) com TTL de 5 minutos
- Key: userId → Plan

## 5. Arquivos a modificar/criar

| Arquivo | Tipo |
|---|---|
| `RateLimitFilter.java` | MODIFICAR |
| `RateLimiterConfiguration.java` | MODIFICAR |
| `UserService.java` | MODIFICAR — cache de plano |
| Testes | MODIFICAR |

## 6. Critérios de Aceite

- [ ] Usuário FREE: 5 GENERATE/min, 10 EXPORT/min, 60 READ/min
- [ ] Usuário PRO: limites maiores conforme tabela
- [ ] Cache de plano funciona (não faz query a cada request)
- [ ] 429 response inclui `tier` e `plan` no body
- [ ] Testes para cada combinação plano x tier
- [ ] Coverage ≥ 90%
