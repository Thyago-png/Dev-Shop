
# 🛒 Dev Shop - E-commerce com React & TypeScript

O **Dev Shop** é uma aplicação de e-commerce moderna desenvolvida para simular a navegação de uma loja virtual, listagem de produtos, visualização de detalhes dinâmicos e um sistema completo de gerenciamento de carrinho de compras com estados globais.

---

## 🚀 Tecnologias Utilizadas

O projeto foi construído utilizando as seguintes ferramentas e bibliotecas:

* **React** (com Vite)
* **TypeScript** (Tipagem estática e segurança no código)
* **Tailwind CSS v4** (Estilização utilitária e responsiva)
* **React Router DOM** (Gerenciamento de rotas e navegação dinâmica)
* **React Icons** (Pacote de ícones modernos)
* **React Hot Toast** (Notificações animadas de feedback ao usuário)
* **Axios** (Integração e consumo de API)
* **JSON Server** (Simulação de uma API RESTful com banco de dados local)

---

## 📦 Funcionalidades

* [x] Listagem de produtos dinâmica consumindo API local.
* [x] Página de detalhes de cada produto com parâmetros dinâmicos (`useParams`).
* [x] Sistema de Contexto Global (`Context API`) para gerenciar o carrinho de compras.
* [x] Validação para não duplicar itens no carrinho (incrementa a quantidade e atualiza o subtotal).
* [x] Cálculo automatizado do valor total dos produtos com formatação em moeda brasileira (BRL).
* [x] Remoção de itens ou decremento de quantidade direto no carrinho.
* [x] Notificações toast estilizadas ao adicionar produtos.

---

## 🔧 Como Executar o Projeto Localmente

Para rodar este projeto na sua máquina, você precisará ter o [Node.js](https://nodejs.org/) instalado. 
Rodar o npm create vite@latest.
Usar uma Api local fake e rodar com npx json-server db.json.

Como o projeto depende de uma API fake para carregar os produtos, você precisará rodar **dois terminais** simultaneamente.

### 1. Clonar o repositório
```bash
git clone https://github.com/Thyago-png/Dev-Shop.git
