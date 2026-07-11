# TASK-1 — Criar Dockerfile multi-stage para produção

## Dependências
Nenhuma — independente.

## O que fazer
- Criar `Dockerfile` no repo backend com multi-stage (Maven build + JRE runtime)
- Stage build: `eclipse-temurin:21-jdk` + `mvn package -DskipTests`
- Stage runtime: `eclipse-temurin:21-jre-alpine` + non-root user + health check
- Expor porta 8080

## Critério de aceite
- [ ] `docker build -t contrato-ia-backend .` passa sem erros
- [ ] Imagem final < 300MB
- [ ] Roda com user não-root
- [ ] Health check configurado
