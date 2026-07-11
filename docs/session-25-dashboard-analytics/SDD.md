# SDD — Sessão 25: Dashboard Analytics

## 1. Contexto e Problema

O dashboard do ContratoIA mostra dados mockados. Não há métricas reais de uso — contratos por mês, templates mais usados, status dos documentos, uso do plano. O usuário não tem visibilidade sobre sua atividade.

## 2. Escopo da Correção

### O que muda

| Componente | Mudança |
|---|---|
| `AnalyticsService` (backend) | CRIAR — queries de métricas agregadas |
| `AnalyticsController` (backend) | CRIAR — endpoints GET /analytics/* |
| `DocumentRepository` (backend) | MODIFICAR — queries customizadas (count by month, by status, by template) |
| Frontend dashboard | MODIFICAR — substituir dados mock por dados reais + gráficos |

### O que NÃO muda

- Lógica de geração de documentos
- Autenticação e rate limiting
- Estrutura do banco (usar queries em tabelas existentes)

## 3. Design da Solução

### Endpoints
- `GET /v1/analytics/summary` — total docs, docs este mês, plano atual, % uso do plano
- `GET /v1/analytics/documents-by-month` — últimos 12 meses
- `GET /v1/analytics/documents-by-status` — count por status
- `GET /v1/analytics/top-templates` — templates mais usados

### Frontend
- Chart library: ngx-charts ou Chart.js (Angular wrapper)
- Cards de resumo no topo
- Gráfico de barras (docs por mês)
- Gráfico de pizza (status)

## 5. Arquivos a modificar/criar

| Arquivo | Tipo |
|---|---|
| `AnalyticsService.java` | CRIAR |
| `AnalyticsController.java` | CRIAR |
| `AnalyticsDTO.java` | CRIAR |
| `DocumentRepository.java` | MODIFICAR — queries customizadas |
| Frontend: dashboard component | MODIFICAR |
| Frontend: chart components | CRIAR |
| Testes | CRIAR |

## 6. Critérios de Aceite

- [ ] Dashboard mostra dados reais do usuário logado
- [ ] Gráfico de documentos por mês (últimos 12 meses)
- [ ] Card de uso do plano (ex: "2 de 3 documentos usados este mês")
- [ ] Top 5 templates mais usados
- [ ] Dados filtrados por usuário (nunca vê dados de outro)
- [ ] Performance: queries < 200ms
- [ ] Coverage ≥ 90%
