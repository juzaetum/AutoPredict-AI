# AutoPredict AI 🚗🤖

<div align="center">

**Plataforma RAG para Diagnóstico Automotivo Preditivo**

![Status](https://img.shields.io/badge/Status-Sprint%201-blue)
![License](https://img.shields.io/badge/License-MIT-green)
![AI](https://img.shields.io/badge/AI-RAG-orange)

</div>

---

## 📋 Índice

- [Sobre o Projeto](#sobre-o-projeto)
- [Domínio](#domínio)
- [Problema de Negócio](#problema-de-negócio)
- [Solução Proposta](#solução-proposta)
- [Arquitetura](#arquitetura)
- [Datasets](#datasets)
- [Requisitos](#requisitos)
- [Metodologia Scrum](#metodologia-scrum)
- [Product Backlog](#product-backlog)
- [Tecnologias](#tecnologias)
- [Roadmap](#roadmap)

---

## 🎯 Sobre o Projeto

A **AutoPredict AI** é uma plataforma de inteligência artificial especializada em **manutenção preditiva de veículos**, utilizando técnicas avançadas de **Retrieval-Augmented Generation (RAG)** para auxiliar no diagnóstico e prevenção de falhas automotivas.

### Objetivos

- 🔧 Reduzir custos de manutenção
- 🛡️ Aumentar a segurança dos veículos
- ⚡ Evitar paradas inesperadas
- 📊 Melhorar a gestão de frotas
- 🤖 Auxiliar técnicos e engenheiros no diagnóstico

---

## 🏭 Domínio

**Manutenção Preditiva de Veículos**

O projeto opera no domínio de manutenção preditiva automotiva, utilizando:

- 📡 Dados de sensores automotivos
- 📝 Histórico de manutenção
- ⚠️ Registros de falhas
- 🔍 Análise de padrões

A aplicação de IA permite identificar padrões que indicam possíveis problemas mecânicos ou eletrônicos **antes** que ocorram falhas críticas.

---

## 💼 Problema de Negócio

### Desafios Enfrentados

Empresas que operam frotas de veículos (transporte, logística, mobilidade) enfrentam:

- ❌ Falhas inesperadas em veículos
- 💰 Custos elevados de manutenção
- 📊 Dificuldade de analisar grandes volumes de dados de sensores
- 🔧 Diagnóstico lento de problemas mecânicos/eletrônicos

### Consequências

- ⏱️ Atrasos operacionais
- 📈 Aumento de custos
- ⚠️ Riscos de segurança
- 🚫 Paradas não planejadas

---

## 💡 Solução Proposta

Desenvolvimento de uma **plataforma baseada em IA** que permite:

✅ Consultar dados de veículos de forma inteligente  
✅ Identificar possíveis causas de falhas  
✅ Auxiliar engenheiros e técnicos na tomada de decisão  
✅ Prever necessidade de manutenção  
✅ Analisar padrões de falhas históricos  

---

## 🏗️ Arquitetura

A solução é composta por três camadas principais:

### 📦 Camada de Dados

- **Data Lake**: MinIO (armazenamento de objetos)
- **Banco Relacional**: PostgreSQL (metadados)
- **Banco Vetorial**: Milvus (embeddings)
- **Padrão Medallion**: Bronze → Silver → Gold

### 🧠 Camada de IA

- **LLM Local**: Ollama
- **Pipeline RAG**: Retrieval-Augmented Generation
- **Embeddings**: Modelos de vetorização

### 🌐 Camada de Aplicação

- **API REST**: FastAPI
- **Interface**: Gradio
- **Documentação**: Swagger/OpenAPI

### 🐳 Infraestrutura

- Docker & Docker Compose
- Makefile para automação
- Ambiente containerizado

```
┌─────────────────────────────────────────────────┐
│              Interface (Gradio)                 │
└────────────────┬────────────────────────────────┘
                 │
┌────────────────▼────────────────────────────────┐
│              API REST (FastAPI)                 │
└────────────────┬────────────────────────────────┘
                 │
┌────────────────▼────────────────────────────────┐
│           Pipeline RAG + LLM (Ollama)           │
└────┬───────────┬───────────────┬────────────────┘
     │           │               │
┌────▼────┐ ┌───▼─────┐   ┌─────▼──────┐
│ MinIO   │ │ Milvus  │   │ PostgreSQL │
│(Data    │ │(Vetores)│   │ (Metadata) │
│ Lake)   │ │         │   │            │
└─────────┘ └─────────┘   └────────────┘
```

---

## 📊 Datasets

Para simular os dados da AutoPredict AI, serão utilizados datasets públicos relacionados a manutenção e diagnóstico automotivo:

### Datasets Selecionados

1. **[Vehicle Maintenance Data](https://www.kaggle.com/datasets/chavindudulaj/vehicle-maintenance-data)**
   - Registros de manutenção preventiva e corretiva
   - Histórico de peças substituídas

2. **[Car Predictive Maintenance Data](https://www.kaggle.com/datasets/pragyanaianddsschool/car-predictive-maintenance-data)**
   - Dados de sensores em tempo real
   - Padrões de falhas

3. **[Engine Fault Detection Data](https://www.kaggle.com/datasets/ziya07/engine-fault-detection-data)**
   - Falhas de motor
   - Códigos de diagnóstico (DTC)

### Informações Contidas

- 🌡️ Temperatura do motor
- 🛢️ Pressão do óleo
- 📳 Vibração
- ⚠️ Falhas detectadas
- 📅 Histórico de manutenção
- 🔧 Componentes afetados

---

## 📝 Requisitos

### Requisitos Funcionais

| ID | Descrição |
|----|-----------|
| **RF1** | O sistema deve permitir consultas sobre dados de manutenção de veículos |
| **RF2** | O sistema deve recuperar informações relevantes a partir de um banco de dados de documentos e registros |
| **RF3** | O sistema deve gerar respostas usando um modelo de linguagem (LLM) |
| **RF4** | O sistema deve permitir consulta via interface web |
| **RF5** | O sistema deve fornecer informações relacionadas a falhas e possíveis diagnósticos |

### Requisitos Não Funcionais

| ID | Descrição |
|----|-----------|
| **RNF1** | O sistema deve ser executado em ambiente containerizado utilizando Docker |
| **RNF2** | A arquitetura deve seguir o padrão de governança de dados Medallion (Bronze, Silver, Gold) |
| **RNF3** | O sistema deve possuir uma API REST para acesso às funcionalidades |
| **RNF4** | Os dados devem ser armazenados em um Data Lake |
| **RNF5** | O sistema deve possuir documentação técnica |

---

## 🏃 Metodologia Scrum

O projeto segue a metodologia **Scrum** com sprints de 2 semanas.

### Papéis Definidos

| Papel | Responsabilidade |
|-------|------------------|
| **Product Owner** | Definir requisitos do produto e priorizar o backlog |
| **Scrum Master** | Garantir o processo Scrum e remover impedimentos |
| **Development Team** | Desenvolvimento técnico do sistema |

### Distribuição de Papéis

| Papel | Responsável |
|-------|-------------|
| Product Owner | Integrante do grupo |
| Scrum Master | Integrante do grupo |
| Desenvolvedor Backend | Integrante do grupo |
| Desenvolvedor Dados/IA | Integrante do grupo |

---

## 📋 Product Backlog

### Sprint 1 - Definição do Produto ✅

| ID | Item | Prioridade | Status |
|----|------|------------|--------|
| 1 | Definir domínio do projeto | Alta | ✅ Concluído |
| 2 | Definir empresa fictícia | Alta | ✅ Concluído |
| 3 | Definir problema de negócio | Alta | ✅ Concluído |
| 4 | Levantar requisitos funcionais | Alta | ✅ Concluído |
| 5 | Levantar requisitos não funcionais | Alta | ✅ Concluído |
| 6 | Definir papéis Scrum (PO, SM, Dev Team) | Alta | ✅ Concluído |
| 7 | Selecionar datasets públicos | Alta | ✅ Concluído |
| 8 | Definir arquitetura inicial do sistema | Alta | ✅ Concluído |
| 9 | Criar repositório do projeto | Média | ✅ Concluído |
| 10 | Criar Product Backlog inicial | Alta | ✅ Concluído |

---

### Sprint 2 - Infraestrutura Base 📅

| ID | Item | Prioridade | Status |
|----|------|------------|--------|
| 11 | Instalar Docker e Docker Compose | Alta | 📅 Planejado |
| 12 | Criar docker-compose do projeto | Alta | 📅 Planejado |
| 13 | Configurar container do MinIO | Alta | 📅 Planejado |
| 14 | Criar buckets do Data Lake (Bronze, Silver, Gold) | Alta | 📅 Planejado |
| 15 | Configurar PostgreSQL para metadados | Alta | 📅 Planejado |
| 16 | Criar esquema inicial do banco | Média | 📅 Planejado |
| 17 | Configurar Milvus (Vector Database) | Alta | 📅 Planejado |
| 18 | Testar comunicação entre containers | Alta | 📅 Planejado |
| 19 | Criar scripts de inicialização da infraestrutura | Média | 📅 Planejado |
| 20 | Documentar setup do ambiente | Alta | 📅 Planejado |
| 21 | Criar guia de instalação do projeto | Alta | 📅 Planejado |
| 22 | Documentar arquitetura da infraestrutura | Média | 📅 Planejado |

---

### Sprint 3 - Ingestão de Dados 📅

| ID | Item | Prioridade | Status |
|----|------|------------|--------|
| 23 | Criar script de download dos datasets | Alta | 📅 Planejado |
| 24 | Implementar pipeline de ingestão (Bronze) | Alta | 📅 Planejado |
| 25 | Armazenar dados brutos no Data Lake | Alta | 📅 Planejado |
| 26 | Implementar limpeza de dados (Silver) | Alta | 📅 Planejado |
| 27 | Tratar valores faltantes | Média | 📅 Planejado |
| 28 | Padronizar formato dos dados | Média | 📅 Planejado |
| 29 | Gerar dataset processado (Gold) | Alta | 📅 Planejado |
| 30 | Criar logs do pipeline | Média | 📅 Planejado |
| 31 | Criar testes do pipeline de dados | Alta | 📅 Planejado |

---

### Sprint 4 - Pipeline RAG 📅

| ID | Item | Prioridade | Status |
|----|------|------------|--------|
| 32 | Definir arquitetura do pipeline RAG | Alta | 📅 Planejado |
| 33 | Implementar geração de embeddings | Alta | 📅 Planejado |
| 34 | Processar dados textuais para embeddings | Alta | 📅 Planejado |
| 35 | Armazenar embeddings no Milvus | Alta | 📅 Planejado |
| 36 | Implementar busca vetorial | Alta | 📅 Planejado |
| 37 | Integrar LLM local com Ollama | Alta | 📅 Planejado |
| 38 | Implementar pipeline de recuperação de contexto | Alta | 📅 Planejado |
| 39 | Implementar geração de respostas | Alta | 📅 Planejado |
| 40 | Testar recuperação de documentos | Média | 📅 Planejado |

---

### Sprint 5 - API REST 📅

| ID | Item | Prioridade | Status |
|----|------|------------|--------|
| 41 | Definir arquitetura da API | Alta | 📅 Planejado |
| 42 | Criar API REST com FastAPI | Alta | 📅 Planejado |
| 43 | Criar endpoint de consulta | Alta | 📅 Planejado |
| 44 | Integrar API com pipeline RAG | Alta | 📅 Planejado |
| 45 | Implementar tratamento de erros | Média | 📅 Planejado |
| 46 | Criar logs da API | Média | 📅 Planejado |
| 47 | Criar documentação automática (Swagger) | Média | 📅 Planejado |

---

### Sprint 6 - Interface Gradio 📅

| ID | Item | Prioridade | Status |
|----|------|------------|--------|
| 48 | Definir arquitetura da interface | Média | 📅 Planejado |
| 49 | Criar interface web com Gradio | Alta | 📅 Planejado |
| 50 | Implementar campo de consulta do usuário | Alta | 📅 Planejado |
| 51 | Exibir respostas do modelo | Alta | 📅 Planejado |
| 52 | Exibir documentos recuperados | Média | 📅 Planejado |
| 53 | Integrar interface com API | Alta | 📅 Planejado |
| 54 | Melhorar layout da interface | Baixa | 📅 Planejado |

---

### Sprint 7 - Testes 📅

| ID | Item | Prioridade | Status |
|----|------|------------|--------|
| 55 | Criar testes unitários | Alta | 📅 Planejado |
| 56 | Testar pipeline de dados | Alta | 📅 Planejado |
| 57 | Testar recuperação de documentos | Alta | 📅 Planejado |
| 58 | Testar geração de respostas | Alta | 📅 Planejado |
| 59 | Testar API REST | Média | 📅 Planejado |
| 60 | Testar interface do usuário | Média | 📅 Planejado |
| 61 | Executar testes de integração | Alta | 📅 Planejado |

---

### Sprint 8 - Validação do Sistema 📅

| ID | Item | Prioridade | Status |
|----|------|------------|--------|
| 62 | Definir métricas de avaliação | Alta | 📅 Planejado |
| 63 | Avaliar qualidade das respostas | Alta | 📅 Planejado |
| 64 | Avaliar precisão da recuperação | Alta | 📅 Planejado |
| 65 | Realizar testes com usuários | Média | 📅 Planejado |
| 66 | Ajustar parâmetros do modelo | Média | 📅 Planejado |

---

### Sprint 9 - Otimização 📅

| ID | Item | Prioridade | Status |
|----|------|------------|--------|
| 67 | Otimizar pipeline de embeddings | Média | 📅 Planejado |
| 68 | Melhorar performance da busca vetorial | Média | 📅 Planejado |
| 69 | Reduzir latência das respostas | Média | 📅 Planejado |
| 70 | Otimizar uso de memória | Baixa | 📅 Planejado |

---

### Sprint 10 - Deploy 📅

| ID | Item | Prioridade | Status |
|----|------|------------|--------|
| 71 | Criar container final da aplicação | Alta | 📅 Planejado |
| 72 | Configurar variáveis de ambiente | Média | 📅 Planejado |
| 73 | Preparar ambiente de deploy | Alta | 📅 Planejado |
| 74 | Realizar deploy da aplicação | Alta | 📅 Planejado |
| 75 | Testar sistema em ambiente de produção | Alta | 📅 Planejado |

---

### Sprint 11 - Documentação Final 📅

| ID | Item | Prioridade | Status |
|----|------|------------|--------|
| 76 | Documentar arquitetura do sistema | Alta | 📅 Planejado |
| 77 | Documentar pipeline de dados | Alta | 📅 Planejado |
| 78 | Documentar pipeline RAG | Alta | 📅 Planejado |
| 79 | Criar manual do usuário | Média | 📅 Planejado |
| 80 | Criar README final do projeto | Alta | 📅 Planejado |

---

### Sprint 12 - Entrega 📅

| ID | Item | Prioridade | Status |
|----|------|------------|--------|
| 81 | Preparar apresentação do projeto | Alta | 📅 Planejado |
| 82 | Criar slides da apresentação | Alta | 📅 Planejado |
| 83 | Gravar demonstração do sistema | Média | 📅 Planejado |
| 84 | Revisar documentação final | Alta | 📅 Planejado |
| 85 | Entregar projeto final | Alta | 📅 Planejado |
---

## 🛠️ Tecnologias

### Backend & API
![Python](https://img.shields.io/badge/Python-3.11+-blue?logo=python)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)

### Inteligência Artificial
![Ollama](https://img.shields.io/badge/Ollama-LLM-orange)
![RAG](https://img.shields.io/badge/RAG-Pipeline-purple)

### Dados
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?logo=postgresql&logoColor=white)
![MinIO](https://img.shields.io/badge/MinIO-C72E49?logo=minio&logoColor=white)
![Milvus](https://img.shields.io/badge/Milvus-Vector%20DB-blue)

### Interface
![Gradio](https://img.shields.io/badge/Gradio-FF7C00?logo=gradio&logoColor=white)

### Infraestrutura
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker%20Compose-2496ED?logo=docker&logoColor=white)

---

## 🗺️ Roadmap

### Sprint 1 - Definição do Produto (Atual) ✅
- [x] Escolha do domínio
- [x] Definição da empresa fictícia
- [x] Definição do problema de negócio
- [x] Levantamento de requisitos
- [x] Definição dos papéis Scrum
- [x] Product Backlog inicial

### Sprint 2 - Infraestrutura Base 📅
- [ ] Configuração do Docker Compose
- [ ] Setup do MinIO (Data Lake)
- [ ] Setup do PostgreSQL
- [ ] Setup do Milvus
- [ ] Documentação de setup

### Sprint 3 - Ingestão de Dados 📅
- [ ] Pipeline de ingestão (Bronze)
- [ ] Limpeza de dados (Silver)
- [ ] Dados processados (Gold)
- [ ] Testes de pipeline

### Sprint 4 - Pipeline RAG 📅
- [ ] Implementação do RAG
- [ ] Integração com LLM (Ollama)
- [ ] Geração de embeddings
- [ ] Testes de recuperação

### Sprints 5-12 📅
- [ ] API REST
- [ ] Interface Gradio
- [ ] Testes e validação
- [ ] Documentação final
- [ ] Deploy

---

## 📄 Entregáveis da Sprint 1

### ✅ Documentação
- [x] README.md completo
- [x] Definição do domínio
- [x] Descrição da empresa fictícia
- [x] Problema de negócio identificado
- [x] Requisitos levantados

### ✅ Planejamento
- [x] Papéis Scrum definidos
- [x] Product Backlog inicial
- [x] Arquitetura conceitual
- [x] Datasets selecionados

---

## 👥 Equipe

*[Adicione aqui os nomes dos integrantes do grupo]*

---

## 📞 Contato

Para mais informações sobre o projeto AutoPredict AI:

- 📧 Email: [matheusponte2010@hotmail.com]
- 🐙 GitHub: [github.com/Mathdiogo/AutoPredict-AI]

---

## 📜 Licença

Este projeto é desenvolvido para fins acadêmicos.

---

<div align="center">

**AutoPredict AI** - Prevendo o futuro da manutenção automotiva 🚗✨

*Desenvolvido com ❤️ por [Nome da Equipe]*

</div>
