# Roteiro dos Videos - Sprint 2 (LinkSaver)

Pasta com os videos (sem audio):
https://drive.google.com/drive/folders/1sX-TwyBOwx-zdl6QB4WYTI3mhQcRnG-P?usp=drive_link

## 1. Video Mobile (Sprint 2)

1. **GitHub:** `README.md`, `Actions` com CI verde e Release `v0.4.0` (APK).
2. **Offline e cache local:** app abre sem conexao com o servidor (`:8080`
   desligado), salva `ufrn.br` com a tag nova **`faculdade`** (status pendente) e,
   apos fechar o app (`/tmp/fechar.sh`) e reabrir, o link continua salvo offline.
3. **Sincronizacao e Go:** backend ligado (`/tmp/on.sh`), toque em **Sincronizar**
   sobe `ufrn.br` para o PostgreSQL; depois `kotlinlang.org` e salvo online com
   titulo extraido automaticamente pelo servico Go (gRPC).
4. **Busca, rotacao e banco:** filtro na busca, limpeza do campo, rotacao para
   layout adaptativo 40/60 e conferencia dos dois links no PostgreSQL (`/tmp/bd.sh`).
5. **Arquitetura e testes:** camadas de `commonMain` e **45 testes** (`/tmp/arq.sh`).

## 2. Video Web II (Sprint 2)

1. **Repositorio e OpenAPI:** `README.md`, as 2 ADRs em `docs/decisoes/`, workflows
   verdes (`CI` e `Migrate Database (Neon)`) e Swagger UI ao vivo em `/openapi`.
2. **Docker Compose e API (`/tmp/w1.sh`):** 3 containers saudaveis (`postgres`,
   `extrator`, `backend`), `/health`, `POST /links` extraindo titulo e favicon via
   Go, erro RFC 9457 (`ProblemDetail`) para URL invalida e `GET /links` no Postgres.
3. **Degradacao sem o Go (`/tmp/w2.sh`):** container `extrator` parado, `POST /links`
   continua retornando `201 Created` (sem travar nem falhar) e `extrator` religado.
4. **Protobuf, gRPC e testes (`/tmp/w3.sh`):** `buf lint`, contrato `.proto`,
   `grpcurl` (`Health/Check` `SERVING` e `ExtrairMetadados`), `go test -v ./...`
   verde e listagem dos testes do backend (unitarios, gRPC, rotas, Testcontainers e
   Konsist).
