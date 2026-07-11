# SDD — Sessão 24: Versionamento de Contratos

## 1. Contexto e Problema

Quando o usuário edita um contrato gerado, a versão anterior é perdida. Não há histórico de mudanças, impossibilitando comparação ou rollback. Para uso jurídico, rastreabilidade é essencial.

## 2. Escopo da Correção

### O que muda

| Componente | Mudança |
|---|---|
| `DocumentVersion` entity | CRIAR — versionamento por documento |
| `DocumentVersionRepository` | CRIAR |
| `DocumentVersionService` | CRIAR — salvar versão, listar, restaurar, diff |
| `DocumentController` | MODIFICAR — endpoints de versão |
| Flyway V10 | CRIAR — tabela `document_versions` |
| Frontend | CRIAR — timeline de versões + diff viewer |

### O que NÃO muda

- Geração de documentos (cada geração cria versão automaticamente)
- PDF/DOCX export (exporta versão atual)
- Autenticação e rate limiting

## 3. Design da Solução

### Modelo de dados
```sql
document_versions (
  id UUID PK,
  document_id UUID FK → documents,
  version_number INT,
  content TEXT,
  content_hash VARCHAR(64),
  change_description VARCHAR(255),
  created_by UUID FK → users,
  created_at TIMESTAMP
)
```

### Fluxo
- Cada vez que `generatedContent` muda, uma nova versão é criada automaticamente
- Usuário pode visualizar diff entre versões (client-side diff library)
- Restaurar versão anterior cria nova versão (nunca deleta)

## 5. Arquivos a modificar/criar

| Arquivo | Tipo |
|---|---|
| `DocumentVersion.java` | CRIAR |
| `DocumentVersionRepository.java` | CRIAR |
| `DocumentVersionService.java` | CRIAR |
| `DocumentController.java` | MODIFICAR |
| `V10__create_document_versions.sql` | CRIAR |
| Frontend: version timeline + diff | CRIAR |
| Testes | CRIAR |

## 6. Critérios de Aceite

- [ ] Cada edição cria nova versão automaticamente
- [ ] Listagem de versões por documento (ordenado por data)
- [ ] Diff entre 2 versões funciona
- [ ] Restaurar versão anterior cria nova versão
- [ ] Content hash calculado por versão (integridade)
- [ ] Frontend mostra timeline visual
- [ ] Coverage ≥ 90%
