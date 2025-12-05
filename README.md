🛍️ Sistema de Gerenciamento de Loja (Python + SQLite)

Este projeto é um sistema simples de gerenciamento de loja, feito em Python, utilizando um banco de dados SQLite.
Ele permite:

✅ Cadastrar produtos
✅ Listar produtos
✅ Atualizar estoque
✅ Remover produtos
✅ Registrar vendas
✅ Atualizar automaticamente o estoque após a venda

Um ótimo projeto para quem está começando no Python e quer aprender sobre CRUD, banco de dados e organização de código.

🧰 Tecnologias utilizadas

Python 3

SQLite3 (banco local, leve e embutido)

Biblioteca padrão datetime

📦 Funcionalidades
🔹 1. Cadastrar produto

O usuário informa:

Nome

Descrição

Quantidade

Preço
E o produto é salvo no banco.

🔹 2. Listar produtos

Mostra:

ID

Nome

Descrição

Quantidade

Preço formatado

🔹 3. Atualizar quantidade

Permite alterar o estoque de um produto já cadastrado.

🔹 4. Remover produto

Exclui um produto pelo ID.

🔹 5. Registrar venda

Salva a venda na tabela vendas

Atualiza automaticamente a quantidade no estoque

Registra a data e hora da venda

🗃️ Estrutura do Banco de Dados
Tabela produtos
Campo	Tipo	Descrição
id	INTEGER	Chave primária
nome	TEXT	Nome do produto
descricao	TEXT	Descrição
quantidade	INTEGER	Quantidade disponível
preco	REAL	Preço do produto
Tabela vendas
Campo	Tipo	Descrição
id	INTEGER	Chave primária
produto_id	INTEGER	ID do produto vendido
quantidade	INTEGER	Quantidade vendida
data	TEXT	Data e hora da venda
