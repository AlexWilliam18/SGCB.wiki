## 7 - Comandos SQL Avançado
 
Esta página documenta os recursos avançados de SQL do banco `sgcb`: consultas salvas (views) e blocos de comandos salvos no banco (stored procedures). Cada item traz o que faz, o código, como usar e um exemplo do resultado esperado.
 
## Sumário
 
1. [View simples](#1-view-simples)
2. [View complexa](#2-view-complexa)
3. [Procedure simples](#3-procedure-simples)
4. [Procedures com parâmetros](#4-procedures-com-parâmetros)

## Antes de começar
 
- **Arquivos no repositório:** views em `database/views/` e procedures em `database/procedures/`.
- **Pré-requisito:** as tabelas da migração `database/migrations/001_create_schema_casa_barretto.sql` precisam existir.
- **Como criar no banco:** no phpMyAdmin, selecione o banco `sgcb`, abra a aba **Importar** e envie o arquivo `.sql`. Para procedures, use sempre a aba Importar (e não a aba SQL), porque os arquivos usam `DELIMITER`.
- **Dados de exemplo:** os resultados mostrados nesta página usam `database/seeds/seed_teste_procedures.sql`.
- Nos exemplos com `SELECT *`, são mostradas só as colunas principais.
---
 
## 1. View simples
 
Uma view é uma consulta salva no banco que funciona como uma tabela: basta fazer `SELECT` nela, sem reescrever os `JOIN`s toda vez.
 
### vw_unidades_fisicas
 
Lista todos os containers físicos já com o nome do produto (modelo) e da categoria. Junta as tabelas `unidades_fisicas`, `produtos` e `categorias`.
 
**Arquivo:** `database/views/vw_unidades_fisicas.sql`
 
#### Código
 
```sql
CREATE OR REPLACE VIEW vw_unidades_fisicas AS
SELECT
  u.id                  AS unidade_id,       -- id do container
  u.codigo              AS codigo_unidade,   -- código pintado no container
  p.codigo              AS codigo_produto,   -- código do modelo
  p.nome                AS produto,          -- nome do modelo
  c.nome                AS categoria,        -- categoria do modelo
  u.estado_operacional,                      -- DISPONIVEL, LOCADA, MANUTENCAO...
  u.localidade,                              -- onde o container está
  u.ultima_vistoria_em                       -- data da última vistoria
FROM unidades_fisicas u
-- liga cada container ao seu modelo (produto)
INNER JOIN produtos p
ON p.id = u.produto_id
-- liga o modelo à sua categoria
INNER JOIN categorias c
ON c.id = p.categoria_id;
```
 
#### Colunas retornadas
 
| Coluna | Descrição |
|---|---|
| `unidade_id` | Id do container |
| `codigo_unidade` | Código de identificação do container |
| `codigo_produto` | Código do modelo |
| `produto` | Nome do modelo |
| `categoria` | Categoria do modelo |
| `estado_operacional` | `DISPONIVEL`, `LOCADA`, `MANUTENCAO` ou `INATIVA` |
| `localidade` | Onde o container está |
| `ultima_vistoria_em` | Data e hora da última vistoria |
 
#### Como usar
 
```sql
-- Todos os containers
SELECT * FROM vw_unidades_fisicas;
 
-- Só os disponíveis, em ordem de código
SELECT * FROM vw_unidades_fisicas
WHERE estado_operacional = 'DISPONIVEL'
ORDER BY codigo_unidade;
```
 
#### Exemplo de resultado
 
`SELECT * FROM vw_unidades_fisicas;`
 
| unidade_id | codigo_unidade | codigo_produto | produto | categoria | estado_operacional | localidade | ultima_vistoria_em |
|---|---|---|---|---|---|---|---|
| 1 | CB-001 | C20-ESC | Container 20 pés escritório | Escritório | DISPONIVEL | Pátio Itapira | NULL |
| 2 | CB-002 | C20-ESC | Container 20 pés escritório | Escritório | LOCADA | Obra Centro - Itapira | NULL |
| 3 | CB-003 | C20-ESC | Container 20 pés escritório | Escritório | DISPONIVEL | Pátio Itapira | NULL |
| 4 | CB-004 | C20-ESC | Container 20 pés escritório | Escritório | MANUTENCAO | Oficina | NULL |
| 5 | CB-101 | C40-ESC | Container 40 pés escritório | Escritório | DISPONIVEL | Pátio Itapira | NULL |
| 6 | CB-201 | C20-ALM | Container 20 pés almoxarifado | Almoxarifado | LOCADA | Obra Mogi Mirim | NULL |
 
---
 
## 2. View complexa
 
View que, além de juntar tabelas, faz cálculos e agrupamentos (contagem, soma, menor e maior valor) e entrega um resumo pronto.
 
### vw_resumo_parcelas_contratos
 
Mostra uma linha por contrato com o resumo das parcelas: quantas são, o valor total a receber e o primeiro e o último vencimento. Junta as tabelas `contratos`, `pessoas` e `parcelas`.
 
**Regras do cálculo:**
- Parcelas canceladas não entram.
- Valor de cada parcela = `valor_original + acrescimo - desconto`.
- Só aparecem contratos que têm pelo menos uma parcela.
**Arquivo:** `database/views/vw_resumo_parcelas_contratos.sql`
 
#### Código
 
```sql
CREATE OR REPLACE VIEW vw_resumo_parcelas_contratos AS
SELECT
  c.id                                                 AS contrato_id,          -- id do contrato
  c.numero_contrato,                                                            -- número impresso no contrato
  UPPER(p.nome_razao_social)                           AS cliente,              -- nome do cliente em maiúsculas
  c.status,                                                                     -- situação do contrato
  YEAR(c.data_inicio)                                  AS ano_inicio,           -- ano em que a locação começou
  COUNT(pa.id)                                         AS total_parcelas,       -- quantidade de parcelas
  SUM(pa.valor_original + pa.acrescimo - pa.desconto)  AS valor_total,          -- soma do valor devido
  MIN(pa.vencimento)                                   AS primeiro_vencimento,  -- vencimento mais antigo
  MAX(pa.vencimento)                                   AS ultimo_vencimento     -- vencimento mais distante
FROM contratos c
-- liga o contrato ao cliente que alugou
INNER JOIN pessoas p
ON p.id = c.cliente_id
-- liga o contrato às suas parcelas
INNER JOIN parcelas pa
ON pa.contrato_id = c.id
-- ignora parcelas canceladas antes de agrupar
WHERE pa.cancelada = FALSE
-- uma linha para cada contrato
GROUP BY
  c.id,
  c.numero_contrato,
  p.nome_razao_social,
  c.status,
  c.data_inicio;
```
 
#### Colunas retornadas
 
| Coluna | Descrição |
|---|---|
| `contrato_id` | Id do contrato |
| `numero_contrato` | Número do contrato |
| `cliente` | Nome ou razão social do cliente, em maiúsculas |
| `status` | Situação do contrato (`RASCUNHO`, `ATIVO`, `FINALIZADO`, `CANCELADO`) |
| `ano_inicio` | Ano de início da locação |
| `total_parcelas` | Quantidade de parcelas não canceladas |
| `valor_total` | Soma do valor das parcelas |
| `primeiro_vencimento` | Data do vencimento mais antigo |
| `ultimo_vencimento` | Data do vencimento mais distante |
 
#### Como usar
 
```sql
-- Resumo de todos os contratos
SELECT * FROM vw_resumo_parcelas_contratos;
 
-- Só os contratos ativos, do maior valor para o menor
SELECT * FROM vw_resumo_parcelas_contratos
WHERE status = 'ATIVO'
ORDER BY valor_total DESC;
```
 
#### Exemplo de resultado
 
`SELECT * FROM vw_resumo_parcelas_contratos;`
 
| contrato_id | numero_contrato | cliente | status | ano_inicio | total_parcelas | valor_total | primeiro_vencimento | ultimo_vencimento |
|---|---|---|---|---|---|---|---|---|
| 1 | CT-0001 | CONSTRUTORA EXEMPLO LTDA | ATIVO | 2026 | 3 | 13650.00 | 2026-11-10 | 2027-01-10 |
| 2 | CT-0002 | CONSTRUTORA EXEMPLO LTDA | ATIVO | 2026 | 1 | 1600.00 | 2026-11-10 | 2026-11-10 |
| 3 | CT-0003 | CONSTRUTORA EXEMPLO LTDA | RASCUNHO | 2026 | 1 | 2000.00 | 2026-12-10 | 2026-12-10 |
 
No contrato 3, uma das duas parcelas está cancelada, por isso aparece só 1.
 
---

## 3. Procedure simples
 
Uma stored procedure é um bloco de comandos SQL salvo no banco e executado com `CALL`. Esta é a versão mais simples do projeto: recebe só o id do produto (`IN`) e devolve a quantidade encontrada (`OUT`).
 
**Para recriar uma procedure que já existe:** apague antes com `DROP PROCEDURE NomeDaProcedure;` e importe o arquivo de novo.
 
**Arquivo:** `database/procedures/ConsultarUnidadesDisponiveis.sql`
 
### ConsultarUnidadesDisponiveis
 
Recebe o id de um produto (modelo de container), lista os containers desse produto que estão `DISPONIVEL` e devolve a quantidade em um parâmetro de saída.
 
#### Parâmetros
 
| Parâmetro | Tipo | Entrada/Saída | Descrição |
|---|---|---|---|
| `codigoProduto` | `BIGINT UNSIGNED` | Entrada (`IN`) | Id do produto pesquisado |
| `quantidade` | `INT` | Saída (`OUT`) | Total de containers disponíveis |
 
#### Código
 
```sql
DROP PROCEDURE IF EXISTS ConsultarUnidadesDisponiveis;
 
DELIMITER $$
 
CREATE PROCEDURE ConsultarUnidadesDisponiveis(
  IN codigoProduto BIGINT UNSIGNED,   -- entrada: id do produto pesquisado
  OUT quantidade INT                  -- saída: total de containers disponíveis
)
BEGIN
  -- 1) Lista os containers disponíveis do produto informado.
  SELECT
    u.id         AS unidade_id,
    u.codigo     AS codigo_unidade,
    p.nome       AS produto,
    u.localidade
  FROM unidades_fisicas u
  INNER JOIN produtos p
  ON p.id = u.produto_id
  WHERE u.produto_id = codigoProduto
    AND u.estado_operacional = 'DISPONIVEL';
 
  -- 2) Conta os mesmos containers e guarda o resultado no parâmetro OUT.
  SELECT COUNT(*)
  INTO quantidade
  FROM unidades_fisicas
  WHERE produto_id = codigoProduto
    AND estado_operacional = 'DISPONIVEL';
END $$
 
DELIMITER ;
```
 
#### Como chamar
 
Execute as duas linhas juntas, na mesma consulta: o `@qtd` só existe na sessão em que o `CALL` foi feito.
 
```sql
CALL ConsultarUnidadesDisponiveis(1, @qtd);
SELECT @qtd;
```
 
#### Exemplo de resultado
 
| unidade_id | codigo_unidade | produto | localidade |
|---|---|---|---|
| 1 | CB-001 | Container 20 pés escritório | Pátio Itapira |
| 3 | CB-003 | Container 20 pés escritório | Pátio Itapira |
 
| @qtd |
|---|
| 2 |
 
---
<html>
<body>
<!--StartFragment--><html><head></head><body><h2>4. Procedures com parâmetros</h2>
<p>Procedures que recebem valores na chamada. O código é o mesmo, mas o resultado muda conforme o valor enviado. Os parâmetros usam o prefixo <code>p_</code> para não serem confundidos com o nome das colunas.</p>
<p><strong>Arquivo:</strong> <code>database/procedures/sp_com_parametros.sql</code></p>
<p><strong>Dados usados nos testes:</strong> seed do projeto (<code>database/seeds</code>), com os produtos de id 16 a 20 e as categorias 15 (Escritório), 16 (Almoxarifado), 17 (Sanitário) e 18 (Refrigerado). Os resultados abaixo foram obtidos no phpMyAdmin com esses dados. Em um banco carregado do zero os ids podem ser outros; confira com <code>SELECT id, categoria_id, codigo, nome FROM produtos;</code>.</p>
<blockquote>
<p><code>CALL</code> de <code>INSERT</code>, <code>UPDATE</code> ou <code>DELETE</code> não devolve tabela: o phpMyAdmin mostra "O MySQL retornou um conjunto vazio". Isso indica que o comando rodou sem erro; o resultado é conferido com uma consulta.</p>
</blockquote>

Procedure | Tipo | O que faz
-- | -- | --
BuscarUnidadesPorProdutoEstado | Consulta | Lista os containers de um produto em um estado escolhido
BuscarProdutoPorId | Consulta | Busca um produto pelo id
BuscarProdutoPorNome | Consulta | Busca um produto pelo nome
BuscarProdutosPorCategoria | Consulta | Lista os produtos de uma categoria
ListarProdutosCategoriaPorNome | Consulta | Lista os produtos de uma categoria em ordem alfabética
BuscarProdutosPorFaixaValor | Consulta | Lista os produtos dentro de uma faixa de valor
BuscarContratosPorDataInicio | Consulta | Lista os contratos que começam em uma data
InserirProduto | Cadastro | Cadastra um novo produto
AtualizarValorProduto | Alteração | Altera o valor do bem de um produto
ExcluirProduto | Exclusão | Exclui um produto pelo id

</body></html><!--EndFragment-->
</body>
</html>## 4. Procedures com parâmetros
 
Procedures que recebem valores na chamada. O código é o mesmo, mas o resultado muda conforme o valor enviado. Os parâmetros usam o prefixo `p_` para não serem confundidos com o nome das colunas.
 
**Arquivo:** `database/procedures/sp_com_parametros.sql`

**Dados usados nos testes:** seed do projeto (`database/seeds`), com os produtos de id 16 a 20 e as categorias 15 (Escritório), 16 (Almoxarifado), 17 (Sanitário) e 18 (Refrigerado). Os resultados abaixo foram obtidos no phpMyAdmin com esses dados. Em um banco carregado do zero os ids podem ser outros; confira com `SELECT id, categoria_id, codigo, nome FROM produtos;`.

> `CALL` de `INSERT`, `UPDATE` ou `DELETE` não devolve tabela: o phpMyAdmin mostra "O MySQL retornou um conjunto vazio". Isso indica que o comando rodou sem erro; o resultado é conferido com uma consulta.
 
| Procedure | Tipo | O que faz |
|---|---|---|
| [[BuscarUnidadesPorProdutoEstado](https://claude.ai/chat/8c665a6b-50e8-4d31-80b3-157f14e3bf53#buscarunidadesporprodutoestado)](#buscarunidadesporprodutoestado) | Consulta | Lista os containers de um produto em um estado escolhido |
| [[BuscarProdutoPorId](https://claude.ai/chat/8c665a6b-50e8-4d31-80b3-157f14e3bf53#buscarprodutoporid)](#buscarprodutoporid) | Consulta | Busca um produto pelo id |
| [[BuscarProdutoPorNome](https://claude.ai/chat/8c665a6b-50e8-4d31-80b3-157f14e3bf53#buscarprodutopornome)](#buscarprodutopornome) | Consulta | Busca um produto pelo nome |
| [[BuscarProdutosPorCategoria](https://claude.ai/chat/8c665a6b-50e8-4d31-80b3-157f14e3bf53#buscarprodutosporcategoria)](#buscarprodutosporcategoria) | Consulta | Lista os produtos de uma categoria |
| [[ListarProdutosCategoriaPorNome](https://claude.ai/chat/8c665a6b-50e8-4d31-80b3-157f14e3bf53#listarprodutoscategoriapornome)](#listarprodutoscategoriapornome) | Consulta | Lista os produtos de uma categoria em ordem alfabética |
| [[BuscarProdutosPorFaixaValor](https://claude.ai/chat/8c665a6b-50e8-4d31-80b3-157f14e3bf53#buscarprodutosporfaixavalor)](#buscarprodutosporfaixavalor) | Consulta | Lista os produtos dentro de uma faixa de valor |
| [[BuscarContratosPorDataInicio](https://claude.ai/chat/8c665a6b-50e8-4d31-80b3-157f14e3bf53#buscarcontratospordatainicio)](#buscarcontratospordatainicio) | Consulta | Lista os contratos que começam em uma data |
| [[InserirProduto](https://claude.ai/chat/8c665a6b-50e8-4d31-80b3-157f14e3bf53#inserirproduto)](#inserirproduto) | Cadastro | Cadastra um novo produto |
| [[AtualizarValorProduto](https://claude.ai/chat/8c665a6b-50e8-4d31-80b3-157f14e3bf53#atualizarvalorproduto)](#atualizarvalorproduto) | Alteração | Altera o valor do bem de um produto |
| [[ExcluirProduto](https://claude.ai/chat/8c665a6b-50e8-4d31-80b3-157f14e3bf53#excluirproduto)](#excluirproduto) | Exclusão | Exclui um produto pelo id |
 
**Containers**
 
### BuscarUnidadesPorProdutoEstado
 
Lista os containers de um produto que estão em um estado específico. Serve, por exemplo, para ver quais containers de um modelo estão disponíveis para alugar, locados ou em manutenção.
 
#### Parâmetros
 
| Parâmetro | Tipo | Descrição |
|---|---|---|
| `p_produto_id` | `BIGINT UNSIGNED` | Id do produto |
| `p_estado` | `VARCHAR(20)` | `DISPONIVEL`, `LOCADA`, `MANUTENCAO` ou `INATIVA` |
 
#### Código
 
```sql
DELIMITER $$
CREATE PROCEDURE BuscarUnidadesPorProdutoEstado(
  IN p_produto_id BIGINT UNSIGNED,
  IN p_estado     VARCHAR(20)
)
BEGIN
  SELECT *
  FROM unidades_fisicas
  WHERE produto_id = p_produto_id
  AND estado_operacional = p_estado;
END$$
DELIMITER ;
```
 
#### Como chamar
 
```sql
CALL BuscarUnidadesPorProdutoEstado(16, 'DISPONIVEL');
CALL BuscarUnidadesPorProdutoEstado(16, 'LOCADA');
```
 
#### Resultado no teste
 
`CALL BuscarUnidadesPorProdutoEstado(16, 'DISPONIVEL');`
 
| id | produto_id | codigo | estado_operacional | localidade |
|---|---|---|---|---|
| 68 | 16 | C20-ESC-005 | DISPONIVEL | Pátio Jacareí |
| 69 | 16 | C20-ESC-006 | DISPONIVEL | Pátio Jacareí |
 
---
 
**Produtos**
 
### BuscarProdutoPorId
 
Busca um produto pelo id.
 
#### Parâmetros
 
| Parâmetro | Tipo | Descrição |
|---|---|---|
| `p_id` | `BIGINT UNSIGNED` | Id do produto |
 
#### Código
 
```sql
DELIMITER $$
CREATE PROCEDURE BuscarProdutoPorId(
  IN p_id BIGINT UNSIGNED
)
BEGIN
  SELECT *
  FROM produtos
  WHERE id = p_id;
END$$
DELIMITER ;
```
 
#### Como chamar
 
```sql
CALL BuscarProdutoPorId(16);
```
 
#### Resultado no teste
 
| id | categoria_id | codigo | nome | valor_total_bem | ativo |
|---|---|---|---|---|---|
| 16 | 15 | C20-ESC | Contêiner Escritório 20 pés | 38000.00 | 1 |
 
Se o id não existir, o resultado vem vazio, sem erro.
 
---
 
### BuscarProdutoPorNome
 
Busca um produto pelo nome completo. A busca não diferencia maiúsculas de minúsculas nem acentos: `'contêiner escritório 20 pés'` encontra `Contêiner Escritório 20 pés`. O texto precisa ser o nome completo.
 
#### Parâmetros
 
| Parâmetro | Tipo | Descrição |
|---|---|---|
| `p_nome` | `VARCHAR(200)` | Nome do produto |
 
#### Código
 
```sql
DELIMITER $$
CREATE PROCEDURE BuscarProdutoPorNome(
  IN p_nome VARCHAR(200)
)
BEGIN
  SELECT *
  FROM produtos
  WHERE nome = p_nome;
END$$
DELIMITER ;
```
 
#### Como chamar
 
```sql
CALL BuscarProdutoPorNome('Contêiner Escritório 20 pés');
```
 
#### Resultado no teste
 
| id | categoria_id | codigo | nome | valor_total_bem | ativo |
|---|---|---|---|---|---|
| 16 | 15 | C20-ESC | Contêiner Escritório 20 pés | 38000.00 | 1 |
 
---
 
### BuscarProdutosPorCategoria
 
Lista todos os produtos de uma categoria.
 
#### Parâmetros
 
| Parâmetro | Tipo | Descrição |
|---|---|---|
| `p_categoria_id` | `BIGINT UNSIGNED` | Id da categoria |
 
#### Código
 
```sql
DELIMITER $$
CREATE PROCEDURE BuscarProdutosPorCategoria(
  IN p_categoria_id BIGINT UNSIGNED
)
BEGIN
  SELECT *
  FROM produtos
  WHERE categoria_id = p_categoria_id;
END$$
DELIMITER ;
```
 
#### Como chamar
 
```sql
CALL BuscarProdutosPorCategoria(15);
```
 
#### Resultado no teste
 
(categoria 15 = Escritório)
 
| id | categoria_id | codigo | nome | valor_total_bem | ativo |
|---|---|---|---|---|---|
| 16 | 15 | C20-ESC | Contêiner Escritório 20 pés | 38000.00 | 1 |
| 17 | 15 | C10-ESC | Contêiner Escritório 10 pés | 24000.00 | 1 |
 
---
 
### ListarProdutosCategoriaPorNome
 
Lista os produtos de uma categoria em ordem alfabética de nome.
 
#### Parâmetros
 
| Parâmetro | Tipo | Descrição |
|---|---|---|
| `p_categoria_id` | `BIGINT UNSIGNED` | Id da categoria |
 
#### Código
 
```sql
DELIMITER $$
CREATE PROCEDURE ListarProdutosCategoriaPorNome(
  IN p_categoria_id BIGINT UNSIGNED
)
BEGIN
  SELECT *
  FROM produtos
  WHERE categoria_id = p_categoria_id
  ORDER BY nome;
END$$
DELIMITER ;
```
 
#### Como chamar
 
```sql
CALL ListarProdutosCategoriaPorNome(15);
```
 
#### Resultado no teste
 
(categoria 15 = Escritório)
 
| id | categoria_id | codigo | nome | valor_total_bem | ativo |
|---|---|---|---|---|---|
| 17 | 15 | C10-ESC | Contêiner Escritório 10 pés | 24000.00 | 1 |
| 23 | 15 | C12-ESC | Contêiner Escritório 12 pés | 28000.00 | 1 |
| 16 | 15 | C20-ESC | Contêiner Escritório 20 pés | 40000.00 | 1 |

A ordem segue o nome (10, 12, 20 pés), e não o id (17, 23, 16).
 
---
 
### BuscarProdutosPorFaixaValor
 
Lista os produtos cujo valor do bem (`valor_total_bem`) está entre um valor mínimo e um máximo, incluindo os dois limites.
 
#### Parâmetros
 
| Parâmetro | Tipo | Descrição |
|---|---|---|
| `p_valor_minimo` | `DECIMAL(14,2)` | Valor mínimo |
| `p_valor_maximo` | `DECIMAL(14,2)` | Valor máximo |
 
#### Código
 
```sql
DELIMITER $$
CREATE PROCEDURE BuscarProdutosPorFaixaValor(
  IN p_valor_minimo DECIMAL(14,2),
  IN p_valor_maximo DECIMAL(14,2)
)
BEGIN
  SELECT *
  FROM produtos
  WHERE valor_total_bem >= p_valor_minimo
  AND valor_total_bem <= p_valor_maximo;
END$$
DELIMITER ;
```
 
#### Como chamar
 
```sql
CALL BuscarProdutosPorFaixaValor(20000.00, 40000.00);
```
 
#### Resultado no teste
 
| id | categoria_id | codigo | nome | valor_total_bem | ativo |
|---|---|---|---|---|---|
| 16 | 15 | C20-ESC | Contêiner Escritório 20 pés | 40000.00 | 1 |
| 17 | 15 | C10-ESC | Contêiner Escritório 10 pés | 24000.00 | 1 |
| 19 | 17 | C20-SAN | Contêiner Sanitário 20 pés | 30000.00 | 1 |
| 23 | 15 | C12-ESC | Contêiner Escritório 12 pés | 28000.00 | 1 |

O produto 16 aparece porque o `<=` inclui o limite de 40000.00. Os produtos 18 (52000.00) e 20 (120000.00) ficam de fora.
 
---
 
### InserirProduto
 
Cadastra um novo produto, já como ativo.
 
#### Parâmetros
 
| Parâmetro | Tipo | Descrição |
|---|---|---|
| `p_categoria_id` | `BIGINT UNSIGNED` | Id da categoria (precisa existir) |
| `p_codigo` | `VARCHAR(40)` | Código do produto (não pode repetir) |
| `p_nome` | `VARCHAR(200)` | Nome do produto |
| `p_descricao` | `VARCHAR(500)` | Descrição |
| `p_valor_total_bem` | `DECIMAL(14,2)` | Valor do bem (não pode ser negativo) |
 
#### Código
 
```sql
DELIMITER $$
CREATE PROCEDURE InserirProduto(
  IN p_categoria_id    BIGINT UNSIGNED,
  IN p_codigo          VARCHAR(40),
  IN p_nome            VARCHAR(200),
  IN p_descricao       VARCHAR(500),
  IN p_valor_total_bem DECIMAL(14,2)
)
BEGIN
  INSERT INTO produtos(
    categoria_id,
    codigo,
    nome,
    descricao,
    valor_total_bem,
    ativo
  )
  VALUES(
    p_categoria_id,
    p_codigo,
    p_nome,
    p_descricao,
    p_valor_total_bem,
    TRUE
  );
END$$
DELIMITER ;
```
 
#### Como chamar
 
```sql
CALL InserirProduto(15, 'C12-ESC', 'Contêiner Escritório 12 pés', 'Escritório compacto para obra', 28000.00);
CALL InserirProduto(18, 'C20-REF', 'Contêiner Refrigerado 20 pés', 'Câmara fria para alimentos', 85000.00);
```
 
#### Resultado esperado
 
Não retorna tabela. O produto passa a existir e pode ser conferido com `SELECT id FROM produtos WHERE codigo = 'C12-ESC';` (no teste, retornou o id 23).
 
| id | categoria_id | codigo | nome | valor_total_bem | ativo |
|---|---|---|---|---|---|
| 23 | 15 | C12-ESC | Contêiner Escritório 12 pés | 28000.00 | 1 |

Os campos que a procedure não recebe (`fornecedor_id`, `criado_por`, limites de estoque e `criado_em`) ficam `NULL`.

Se o código já existir, o banco recusa o cadastro com o erro **#1062** (entrada duplicada para a chave `codigo`), porque a coluna é `UNIQUE`; isso foi confirmado no teste com o código `TESTE-EXC`. Se a categoria não existir, o banco também recusa (chave estrangeira).
 
---
 
### AtualizarValorProduto
 
Altera o valor do bem (`valor_total_bem`) de um produto.
 
#### Parâmetros
 
| Parâmetro | Tipo | Descrição |
|---|---|---|
| `p_id` | `BIGINT UNSIGNED` | Id do produto |
| `p_valor_total_bem` | `DECIMAL(14,2)` | Novo valor |
 
#### Código
 
```sql
DELIMITER $$
CREATE PROCEDURE AtualizarValorProduto(
  IN p_id              BIGINT UNSIGNED,
  IN p_valor_total_bem DECIMAL(14,2)
)
BEGIN
  UPDATE produtos
  SET valor_total_bem = p_valor_total_bem
  WHERE id = p_id;
END$$
DELIMITER ;
```
 
#### Como chamar
 
```sql
CALL AtualizarValorProduto(16, 40000.00);
CALL AtualizarValorProduto(19, 34000.00);
```
 
#### Resultado esperado
 
Não retorna tabela. Nos testes, o produto 16 passou de 38000.00 para 40000.00 e o produto 19 passou de 32000.00 para 34000.00, conferidos com `CALL BuscarProdutoPorId(19);` antes e depois da alteração. Só a coluna `valor_total_bem` muda. Se o id não existir, nada é alterado e não há erro.
 
---
 
### ExcluirProduto
 
Exclui um produto pelo id.
 
#### Parâmetros
 
| Parâmetro | Tipo | Descrição |
|---|---|---|
| `p_id` | `BIGINT UNSIGNED` | Id do produto |
 
#### Código
 
```sql
DELIMITER $$
CREATE PROCEDURE ExcluirProduto(
  IN p_id BIGINT UNSIGNED
)
BEGIN
  DELETE FROM produtos
  WHERE id = p_id;
END$$
DELIMITER ;
```
 
#### Como chamar
 
```sql
CALL ExcluirProduto(26);
```
 
#### Resultado esperado
 
Não retorna tabela. O produto de teste 26 foi excluído sem erro e deixa de existir (`CALL BuscarProdutoPorId(26);` volta vazio).
 
> Se o produto tiver containers cadastrados em `unidades_fisicas`, o banco **bloqueia** a exclusão (erro 1451, chave estrangeira). Isso evita containers sem produto.
 
---
 
**Contratos**
 
### BuscarContratosPorDataInicio
 
Lista os contratos que começam na data informada.
 
#### Parâmetros
 
| Parâmetro | Tipo | Descrição |
|---|---|---|
| `p_data` | `DATE` | Data de início, no formato `'AAAA-MM-DD'` |
 
#### Código
 
```sql
DELIMITER $$
CREATE PROCEDURE BuscarContratosPorDataInicio(
  IN p_data DATE
)
BEGIN
  SELECT *
  FROM contratos
  WHERE data_inicio = p_data;
END$$
DELIMITER ;
```
 
#### Como chamar
 
```sql
CALL BuscarContratosPorDataInicio('2026-11-01');
```
 
#### Resultado no teste
 
| id | cliente_id | numero_locacao | numero_contrato | data_emissao | data_inicio | data_fim | periodicidade | status |
|---|---|---|---|---|---|---|---|---|
| 43 | 39 | LOC-000009 | CT-000009 | 2026-11-01 | 2026-11-01 | 2026-11-15 | DIARIA | ATIVO |