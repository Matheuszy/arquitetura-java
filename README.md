# Java Infrastructure & Docker Deployment Practice

Este repositório contém um projeto focado no estudo e aplicação de conceitos de **infraestrutura como código**, conteinerização e automação de deploy utilizando Java. O objetivo principal é demonstrar o domínio de ferramentas de runtime e orquestração de serviços.

---

## 🎯 Objetivos do Projeto
* **Conteinerização:** Criação de imagens Docker otimizadas (Multi-stage build).
* **Orquestração:** Gerenciamento de múltiplos serviços (App + Banco de Dados) via Docker Compose.
* **Persistência:** Configuração de volumes para garantir a integridade dos dados.
* **Redes:** Isolamento de comunicação entre containers.

## 🛠️ Tecnologias e Ferramentas
* **Linguagem:** Java 17+
* **Framework:** Spring Boot 
* **Build Tool:** Maven
* **Container:** Docker & Docker Hub
* **Orquestração:** Docker Compose
* **Banco de Dados:** MySQL

---

## 🏗️ Arquitetura da Infraestrutura

Abaixo, a estrutura de como os containers se comunicam dentro da rede interna do Docker:

1.  **App Container:** Roda a aplicação Java, expondo a porta `8080`.
2.  **DB Container:** Roda o banco de dados, acessível apenas pela rede interna para o container da aplicação.
3.  **Volumes:** Persistência de logs da aplicação e dados do banco de dados no host.

---

## 🚀 Como Executar o Projeto

### Pré-requisitos
* Docker instalado
* Docker Compose instalado

### Passo a Passo

1. **Clone o repositório:**
   ```bash
   git clone git@github.com:Matheuszy/arquitetura-java.git
´´´
Build da Imagem e Inicialização:
Utilize o comando abaixo para realizar o build da aplicação (via Docker Multi-stage) e subir os serviços:
docker-compose up -d --build