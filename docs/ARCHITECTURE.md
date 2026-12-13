# Arquitetura Técnica — DirectGrabber

> **Versão:** `1.0.0` | **Stack Principal:** `Python + TypeScript`

## 1. Visão Topológica

```mermaid
flowchart TB
    USER["Usuário / Cliente / API"]
    subgraph CORE["DirectGrabber (Python + TypeScript)"]
        backend["backend (28 arq.)"]
        frontend["frontend (30 arq.)"]
    end
    USER --> backend
    backend --> frontend
    subgraph INFRA["Dados, Mensageria & IA"]
        PG["PostgreSQL / pgvector"]
    end
    frontend -.-> PG
```

## 2. Responsabilidade dos Módulos

### `backend/`
- **Arquivos mapeados:** 28
- **Container próprio (Dockerfile):** Sim
- **Propósito identificado:** Módulo `backend`

### `frontend/`
- **Arquivos mapeados:** 30
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** Módulo `frontend`

## 3. Superfícies de Integração

- **Rotas HTTP mapeadas:** 11
- **Subcomandos CLI mapeados:** 0
- **Variáveis de ambiente detectadas:** 7

*Mantido pelo Agente CLIO (`Pantheon IO · penta-spec-cli`).*
