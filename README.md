# DirectGrabber

> *Integrante do ecossistema **MultiVerso IO · IO Santos Group** — documentação técnica mantida pelo **Agente CLIO** (`Pantheon IO · penta-spec-cli`).*

<div align="center">

**Solução Full-Stack Moderna para Extração, Backup e Download Automatizado de Mídias do Instagram Direct.**

![Version](https://img.shields.io/badge/version-1.0.0-4f46e5)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES2023-F7DF1E?logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-20+-339933?logo=node.js&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-v2-E92063?logo=pydantic&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-Tested-0A9EDC?logo=pytest&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![React](https://img.shields.io/badge/React-18+-61DAFB?logo=react&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5+-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![CLIO](https://img.shields.io/badge/CLIO_Docs-Pantheon_IO-059669)

</div>

---

## 📖 Sumário

- [Visão Geral](#-visão-geral)
- [Arquitetura & Fluxo](#-arquitetura--fluxo)
- [Stack & Tecnologias Reais](#-stack--tecnologias-reais)
- [Estrutura de Pastas](#-estrutura-de-pastas)
- [Endpoints HTTP Detectados](#-endpoints-http-detectados)
- [Variáveis de Ambiente](#-variáveis-de-ambiente)
- [Documentação Completa (`docs/`)](#-documentação-completa-docs)
- [Como Executar Localmente](#-como-executar-localmente)
- [Testes & Qualidade](#-testes--qualidade)

---

## 🌟 Visão Geral

Solução Full-Stack Moderna para Extração, Backup e Download Automatizado de Mídias do Instagram Direct.

| Dimensão | Estado Mapeado no Repositório |
| :--- | :--- |
| **Stack Principal** | `Python + TypeScript` |
| **Versão** | `1.0.0` |
| **Base de Código** | `53` arquivo(s)-fonte · `2` arquivo(s) de teste |
| **Containerização** | Docker Compose + Dockerfiles disponíveis |
| **Endpoints / Scripts** | `11` rota(s) HTTP · `0` script(s) · `0` comando(s) CLI |

---

## 🏗️ Arquitetura & Fluxo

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

---

## 🛠️ Stack & Tecnologias Reais

| Categoria / Tecnologia | Status no Repositório |
| :--- | :--- |
| **CSS3** | Detectado nos manifestos e código-fonte real |
| **Docker** | Detectado nos manifestos e código-fonte real |
| **FastAPI** | Detectado nos manifestos e código-fonte real |
| **HTML5** | Detectado nos manifestos e código-fonte real |
| **JavaScript** | Detectado nos manifestos e código-fonte real |
| **Node.js** | Detectado nos manifestos e código-fonte real |
| **PostgreSQL** | Detectado nos manifestos e código-fonte real |
| **Pydantic** | Detectado nos manifestos e código-fonte real |
| **Pytest** | Detectado nos manifestos e código-fonte real |
| **Python** | Detectado nos manifestos e código-fonte real |
| **React** | Detectado nos manifestos e código-fonte real |
| **Tailwind CSS** | Detectado nos manifestos e código-fonte real |
| **TypeScript** | Detectado nos manifestos e código-fonte real |
| **Vite** | Detectado nos manifestos e código-fonte real |

---

## 📁 Estrutura de Pastas

| Módulo | Caminho | Arquivos | Docker | Papel Identificado |
| :--- | :--- | :---: | :---: | :--- |
| **backend** | `backend/` | 28 | Sim | Módulo `backend` |
| **frontend** | `frontend/` | 30 | Não | Módulo `frontend` |

```text
DirectGrabber/
├── backend/
│   ├── app/
│   ├── assets/
│   ├── storage/
│   ├── tests/
│   ├── .env.example
│   ├── Dockerfile
│   └── requirements.txt
├── frontend/
│   ├── src/
│   ├── index.html
│   ├── package-lock.json
│   ├── package.json
│   ├── postcss.config.js
│   ├── tailwind.config.js
│   ├── tsconfig.json
│   ├── tsconfig.node.json
│   └── vite.config.ts
├── .env.example
├── .gitignore
├── create_project.py
├── docker-compose.yml
├── README.md
└── start-local.sh
```

---

## 🔌 Endpoints HTTP Detectados

| Método | Rota | Arquivo |
| :---: | :--- | :--- |
| `GET` | `/session/status` | `create_project.py` |
| `POST` | `/session/save` | `create_project.py` |
| `DELETE` | `/session` | `create_project.py` |
| `POST` | `/start` | `create_project.py` |
| `GET` | `/{task_id}/status` | `create_project.py` |
| `GET` | `/` | `create_project.py` |
| `GET` | `/thread/{thread_id}` | `create_project.py` |
| `GET` | `/{media_id}` | `create_project.py` |
| `GET` | `/{media_id}/file` | `create_project.py` |
| `POST` | `/session/start` | `backend/app/api/v1/endpoints/auth.py` |
| `POST` | `/import-cookies` | `backend/app/api/v1/endpoints/auth.py` |

---

## 🔐 Variáveis de Ambiente

Configure estas variáveis em um arquivo `.env` local (nunca versione segredos no Git):

```env
API_V1_STR=
CORS_ORIGINS=
DATABASE_URL=
DOWNLOADS_DIR=
PROJECT_NAME=
SESSIONS_DIR=
VERSION=
```

---

## 📚 Documentação Completa (`docs/`)

| Guia | Descrição |
| :--- | :--- |
| [**docs/ARCHITECTURE.md**](docs/ARCHITECTURE.md) | Topologia do sistema, diagrama Mermaid, responsabilidades dos módulos e superfícies de integração. |
| [**docs/CONTRIBUTING.md**](docs/CONTRIBUTING.md) | Fluxo de contribuição, padrões de commit e checklist de validação Zero-Trust. |

---

## 💻 Como Executar Localmente

### Python

```bash
# 1. Crie e ative o ambiente virtual
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1 | Linux/macOS: source .venv/bin/activate

# 2. Instale as dependências
pip install -r requirements.txt  # ou pip install -e .
```

### Node.js / Frontend

```bash
npm install
npm run dev
```

### Com Docker Compose

```bash
cp .env.example .env
docker compose up --build
```

---

## ✅ Testes & Qualidade

```bash
python -m pytest -v
penta-spec doctor -p .
```

---

<div align="center">
Desenvolvido por <b>IO Santos Group / MultiVerso IO</b> · Documentado pelo <b>Agente CLIO (Pantheon IO)</b> em 2026-12-13 23:18 UTC
</div>
