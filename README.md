<div align="center">

# 🔍 TechMarket Discovery Service

### Serviço responsável pelo registro e descoberta dinâmica de microsserviços utilizando Eureka Server.

<br/>

[![Java](https://img.shields.io/badge/Java_21-ED8B00?style=for-the-badge\&logo=openjdk\&logoColor=white)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge\&logo=spring-boot\&logoColor=white)](https://spring.io/projects/spring-boot)
[![Eureka Server](https://img.shields.io/badge/Eureka_Server-FF6F00?style=for-the-badge\&logo=netflix\&logoColor=white)](https://spring.io/projects/spring-cloud-netflix)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge\&logo=docker\&logoColor=white)](https://www.docker.com/)

</div>

---

## 📋 Índice

* [Sobre o Discovery Service](#-sobre-o-discovery-service)
* [Principais Funcionalidades](#️-principais-funcionalidades)
* [Arquitetura e Papel no Sistema](#-arquitetura-e-papel-no-sistema)
* [Tecnologias Utilizadas](#️-tecnologias-utilizadas)
* [Dependências Relevantes](#-dependências-relevantes)
* [Funcionamento do Eureka](#-funcionamento-do-eureka)
* [Boas Práticas Aplicadas](#-boas-práticas-aplicadas)
* [Integração com Outros Serviços](#-integração-com-outros-serviços)
* [Repositórios](#-repositórios)
* [Autor](#-autor)

---

## 💡 Sobre o Discovery Service

O **Discovery Service** é o microsserviço responsável por atuar como **Service Registry** dentro da arquitetura do TechMarket. Ele utiliza o **Eureka Server** para permitir que os serviços se registrem e descubram uns aos outros dinamicamente.

Em uma arquitetura de microsserviços, isso elimina a necessidade de configurações fixas de endereço (host/porta), permitindo maior flexibilidade e escalabilidade.

Esse serviço foi projetado com foco em:

* **Descoberta dinâmica de serviços**
* **Desacoplamento entre microsserviços**
* **Escalabilidade**
* **Alta disponibilidade**

---

## ⚙️ Principais Funcionalidades

* 🔍 Registro automático de microsserviços
* 🌐 Descoberta dinâmica de serviços
* 🔄 Atualização de instâncias em tempo real
* ⚖️ Suporte a balanceamento de carga (via Gateway)
* 📊 Dashboard de monitoramento (Eureka UI)
* 🧭 Centralização da topologia do sistema

---

## 🧱 Arquitetura e Papel no Sistema

O Discovery Service se posiciona como:

```id="4xj1kp"
                Discovery Service (Eureka)
                          ↑
   ---------------------------------------------
   ↑           ↑          ↑         ↑         ↑
Gateway    Identity    Product    Order    Payment
```

### Responsabilidades:

| Responsabilidade | Descrição                       |
| ---------------- | ------------------------------- |
| Registro         | Registro de serviços            |
| Descoberta       | Localização dinâmica            |
| Monitoramento    | Visualização via dashboard      |
| Topologia        | Mapeamento do ecossistema       |
| Integração       | Base para roteamento do Gateway |

---

## 🛠️ Tecnologias Utilizadas

### Backend

* Java 21
* Spring Boot 3.5
* Spring Cloud Netflix Eureka Server

### Cloud & Infra

* Docker

---

## 📦 Dependências Relevantes

Principais dependências do projeto:

* `spring-cloud-starter-netflix-eureka-server`

---

## 🔄 Funcionamento do Eureka

1. Um microsserviço inicia
2. Ele se registra no Eureka Server
3. O Eureka mantém a lista de instâncias ativas
4. Outros serviços consultam o Eureka para descobrir endpoints
5. O Gateway utiliza essas informações para roteamento dinâmico

---

## 📊 Boas Práticas Aplicadas

* Uso de Service Discovery para desacoplamento
* Eliminação de configurações fixas (host/porta)
* Registro automático de serviços
* Arquitetura escalável e distribuída
* Centralização de descoberta
* Preparação para alta disponibilidade (clusterização futura)

---

## 🔗 Integração com Outros Serviços

| Serviço          | Integração                             |
| ---------------- | -------------------------------------- |
| Gateway Service  | Descoberta de serviços para roteamento |
| Identity Service | Registro automático                    |
| Product Service  | Registro automático                    |
| Order Service    | Registro automático                    |
| Payment Service  | Registro automático                    |

---

## 📁 Repositórios

O TechMarket é organizado como um **monorepo com submódulos Git**. Cada serviço possui seu próprio repositório:

| Serviço | Descrição | Repositório |
|---------|-----------|-------------|
| 🗂️ **techmarket** | Repositório principal (monorepo + Docker Compose) | [github.com/felipesora/techmarket](https://github.com/felipesora/techmarket) |
| 🔍 **discovery-service** | Eureka Server para service discovery | [github.com/felipesora/techmarket-discovery-service](https://github.com/felipesora/techmarket-discovery-service) |
| 🌐 **gateway-service** | API Gateway com Spring Cloud Gateway | [github.com/felipesora/techmarket-gateway-service](https://github.com/felipesora/techmarket-gateway-service) |
| 🔐 **identity-service** | Autenticação e gerenciamento de usuários (JWT) | [github.com/felipesora/techmarket-identity-service](https://github.com/felipesora/techmarket-identity-service) |
| 📦 **product-service** | Catálogo e gerenciamento de produtos | [github.com/felipesora/techmarket-product-service](https://github.com/felipesora/techmarket-product-service) |
| 🛒 **order-service** | Criação e acompanhamento de pedidos | [github.com/felipesora/techmarket-order-service](https://github.com/felipesora/techmarket-order-service) |
| 💳 **payment-service** | Processamento de pagamentos via mensageria | [github.com/felipesora/techmarket-payment-service](https://github.com/felipesora/techmarket-payment-service) |
| 🖥️ **techmarket-web** | Frontend da plataforma em Angular | [github.com/felipesora/techmarket-web](https://github.com/felipesora/techmarket-web) |

---

## 👨‍💻 Autor

Desenvolvido por **Felipe Sora**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/felipesora)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/felipesora)
