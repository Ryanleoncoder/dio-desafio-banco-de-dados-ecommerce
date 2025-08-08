# 📦 Desafio de Projeto DIO - Refinando um Projeto Conceitual de Banco de Dados – E-COMMERCE

## 📌 Descrição
Este repositório faz parte do **Desafio de Projeto da Digital Innovation One (DIO)**.  
O objetivo foi **refinar** um modelo de banco de dados feito durante o curso, aplicando ajustes solicitados no enunciado.

## 🎯 Objetivos do Refinamento
A partir do modelo inicial fornecido, foram aplicadas as seguintes melhorias:

1. **Cliente PJ/PF** – Uma conta pode ser **Pessoa Física** (PF) ou **Pessoa Jurídica** (PJ), mas não pode ter as duas informações simultaneamente.  
2. **Pagamento** – Um pedido pode ter **mais de uma forma de pagamento** cadastrada.  
3. **Entrega** – Registro de **status** e **código de rastreio** para acompanhamento da entrega.

## 🛠 Estrutura do Modelo Refinado
Principais entidades:
- **Cliente** (com diferenciação PF ou PJ)
- **Pedido**
- **Produto**
- **Fornecedor**
- **Estoque**
- **Terceiro/Vendedor**
- **Pagamento** *(novo)*
- **Entrega** *(nova)*

Relacionamentos principais:
- Um **Pedido** pode conter vários **Produtos**.
- Um **Pedido** pode ter **vários pagamentos**.
- Um **Pedido** possui **uma entrega**.
- Produtos podem ser fornecidos por **Fornecedores** ou **Vendedores terceiros**.

## 📊 Diagrama ER Refinado
O diagrama abaixo mostra as entidades, relacionamentos e ajustes feitos no modelo inicial:

[Diagrama ER](./diagrama-ecommerce.png)

## 🚀 Tecnologias Utilizadas
- **MySQL Workbench** para modelagem
