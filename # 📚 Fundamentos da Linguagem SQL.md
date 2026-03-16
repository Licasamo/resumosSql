# 📚 Fundamentos da Linguagem SQL

Este repositório consolida os principais conceitos, estruturas e boas práticas da Linguagem de Consulta Estruturada (SQL), abrangendo desde a manipulação de dados até técnicas avançadas de normalização e relacionamento entre tabelas.

---

## 1. Anatomia de uma Declaração SQL
Uma instrução SQL é composta de elementos específicos que dizem ao banco como processar o pedido,:

* **Comentários (`--`):** Documentam o código.
* **Palavras-chave:** Reservadas e com significado especial.
* **Cláusulas:** Blocos que constroem a instrução.
* **Funções:** Ferramentas internas que transformam dados.
* **Identificadores:** Nomes de objetos de banco como tabelas ou colunas.
* **Operadores:** Usados para comparações.
* **Literais:** Valores constantes ou strings

### Ordem Lógica de Avaliação
O SQL não processa as cláusulas na ordem em que são escritas. A execução lógica padrão segue esta sequência:
1. `FROM` 
2. `WHERE` 
3. `SELECT` 
4. `ORDER BY` 

---

## 2. DML - Linguagem de Manipulação de Dados
Enquanto a DDL define o "recipiente", usamos DML (Data Manipulation Language) para gerenciar o conteúdo interno e alterar os dados reais armazenados dentro de nossas tabelas. 

Contamos com três comandos primários:
* **INSERT:** Adiciona novas linhas de dados[cite: 221]. Pode ser feito via entrada manual especificando `VALUES` ou consultando uma tabela de origem usando `SELECT`.
* **UPDATE:** Modifica informações existentes[cite: 222]. **Regra de ouro:** Sempre use a cláusula `WHERE` para evitar atualizações em massa não intencionais.
* **DELETE:** Remove registros específicos[cite: 223, 238]. De forma semelhante ao update, exige o uso do `WHERE` para filtrar as linhas.

### Tabela Resumo DML
| Comando  | Ação que tomamos  | Efeito nos Dados |
| :--- | :--- | :--- |
| **INSERT**  | Adicionar [cite: 246] | Novas linhas são criadas.  |
| **UPDATE**  | Editar [cite: 249] | Valores existentes são alterados. 0] |
| **DELETE** 1] | Remover 2] | Linhas selecionadas são apagadas. 3] |

---

## 3. Chave Estrangeira (Foreign Key)
A chave estrangeira é um campo de uma tabela que aponta para a chave primária de outra tabela, servindo para criar relacionamento entre elas. Em resumo, é o que "liga" as tabelas em um banco relacional.

**Por que precisamos dela?**
* Garante a integridade dos dados e evita inconsistências.
* Evita a existência de registros "órfãos" (dados sem relação real).
* Representa as relações reais do dia a dia (ex: cliente → pedido).

---

## 4. Normalização de Banco de Dados
Normalizar é organizar as informações para que cada dado exista apenas uma vez, evitando repetição, erros e bagunça nas tabelas. 

Os estágios da normalização incluem:
1.  **Primeira Forma Normal (1FN):** Os campos devem ser atômicos, ou seja, possuir um único valor por célula.
2.  **Segunda Forma Normal (2FN):** A tabela deve estar na 1FN e removermos as dependências parciais. Cada entidade passa a ter sua própria tabela e chave primária.
3.  **Terceira Forma Normal (3FN):** Deve estar na 2FN e remover dependências transitivas. Campos que não são chave devem depender exclusivamente da chave primária.

O resultado de um banco normalizado é a ausência de redundância, relacionamentos claros e manutenção facilitada, tornando o sistema mais eficiente e confiável.

---

## 5. Métodos de Combinação
Para cruzar e visualizar dados de múltiplas origens, utilizamos junções e operadores de conjunto.

### JOINS (Adição Horizontal)
Conectamos tabelas lateralmente através de uma coluna comum (Chave).
* **Inner Join:** Traz apenas o que existe em ambas as tabelas.
* **Left Join:** Mantém tudo da esquerda e traz as correspondências da direita.
* **Right Join:** Mantém tudo da direita e traz as correspondências da esquerda.
* **Full Join:** Traz tudo de ambos os lados, havendo ou não correspondência.

### Operadores SET (Adição Vertical)
Empilhamos resultados de consultas diferentes, desde que tenham a mesma estrutura de colunas.
* **UNION:** Combina os resultados e remove duplicados.
* **UNION ALL:** Combina tudo, incluindo duplicados (processamento mais rápido).
* **EXCEPT / MINUS:** Mostra o que existe no primeiro conjunto, mas não no segundo.
* **INTERSECT:** Mostra apenas o que é comum a ambos os conjuntos.