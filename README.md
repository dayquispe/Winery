# 🍷 Winery – Web Service SOAP


## 👥 Integrantes do Grupo

- Gustavo Moreno Coelho – RM556289
- Nicolas Aquino Borges – RM556617
- Dayana Ticona Quispe – RM558023
- Matheus Alves – RM555177
- Gustavo Atanazio dos Santos – RM559098

---

## 📚 Sobre o Projeto

Este projeto foi desenvolvido como parte do **Checkpoint 1 da disciplina Arquitetura Orientada a Serviços (SOA) e Web Serv**.

O objetivo da atividade é aplicar conceitos básicos de **Arquitetura Orientada a Serviços (SOA)** através da criação de um **Web Service SOAP**, implementando tanto o lado de **publicação dos serviços (Server)** quanto o lado de **consumo dos serviços (Client)**.

O sistema simula um **estoque de vinhos**, permitindo consultar o menu de vinhos disponíveis e realizar pedidos através dos serviços publicados.

---

## 🏗 Estrutura do Projeto

O sistema foi dividido em dois módulos principais:

### 📡 Publisher
Responsável por **publicar os serviços SOAP**.

- WinerySys

Serviços publicados:
- WineStockService – retorna o menu de vinhos disponíveis.
- WineWarningService – envia aviso de estoque insuficiente.

### 💻 Consumer
Responsável por **consumir os serviços publicados**.

- WineStockClient – consulta o menu de vinhos.
- WineOrderClient – realiza pedidos e recebe avisos de estoque.

---

## ⚙ Tecnologias Utilizadas

- Java
- Maven
- SOAP (JAX-WS)