# Comandos SQL Avançado
 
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
## 4. Procedures com parâmetros
 
Procedures que recebem valores na chamada. O código é o mesmo, mas o resultado muda conforme o valor enviado. Os parâmetros usam o prefixo `p_` para não serem confundidos com o nome das colunas.
 
**Arquivo:** `database/procedures/sp_com_parametros.sql`
 
| Procedure | Tipo | O que faz |
|---|---|---|
| [BuscarUnidadesPorProdutoEstado](#buscarunidadesporprodutoestado) | Consulta | Lista os containers de um produto em um estado escolhido |
| [BuscarProdutoPorId](#buscarprodutoporid) | Consulta | Busca um produto pelo id |
| [BuscarProdutoPorNome](#buscarprodutopornome) | Consulta | Busca um produto pelo nome |
| [BuscarProdutosPorCategoria](#buscarprodutosporcategoria) | Consulta | Lista os produtos de uma categoria |
| [ListarProdutosCategoriaPorNome](#listarprodutoscategoriapornome) | Consulta | Lista os produtos de uma categoria em ordem alfabética |
| [BuscarProdutosPorFaixaValor](#buscarprodutosporfaixavalor) | Consulta | Lista os produtos dentro de uma faixa de valor |
| [BuscarContratosPorDataInicio](#buscarcontratospordatainicio) | Consulta | Lista os contratos que começam em uma data |
| [InserirProduto](#inserirproduto) | Cadastro | Cadastra um novo produto |
| [AtualizarValorProduto](#atualizarvalorproduto) | Alteração | Altera o valor do bem de um produto |
| [ExcluirProduto](#excluirproduto) | Exclusão | Exclui um produto pelo id |
 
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
CALL BuscarUnidadesPorProdutoEstado(1, 'DISPONIVEL');
CALL BuscarUnidadesPorProdutoEstado(1, 'LOCADA');
```
 
#### Exemplo de resultado
 
`CALL BuscarUnidadesPorProdutoEstado(1, 'DISPONIVEL');`
 
| id | produto_id | codigo | estado_operacional | localidade |
|---|---|---|---|---|
| 1 | 1 | CB-001 | DISPONIVEL | Pátio Itapira |
| 3 | 1 | CB-003 | DISPONIVEL | Pátio Itapira |
 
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
CALL BuscarProdutoPorId(1);
```
 
#### Exemplo de resultado
 
| id | categoria_id | codigo | nome | descricao | valor_total_bem | ativo |
|---|---|---|---|---|---|---|
| 1 | 1 | C20-ESC | Container 20 pés escritório | Escritório com ar-condicionado | 35000.00 | 1 |
 
Se o id não existir, o resultado vem vazio, sem erro.
 
---
 
### BuscarProdutoPorNome
 
Busca um produto pelo nome completo. A busca não diferencia maiúsculas de minúsculas nem acentos: `'container sanitario'` encontra `Container sanitário`.
 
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
CALL BuscarProdutoPorNome('Container sanitário');
```
 
#### Exemplo de resultado
 
| id | categoria_id | codigo | nome | descricao | valor_total_bem | ativo |
|---|---|---|---|---|---|---|
| 5 | 3 | C10-SAN | Container sanitário | Banheiro com 2 vasos | 18000.00 | 1 |
 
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
CALL BuscarProdutosPorCategoria(2);
```
 
#### Exemplo de resultado
 
(categoria 2 = Almoxarifado)
 
| id | categoria_id | codigo | nome | descricao | valor_total_bem | ativo |
|---|---|---|---|---|---|---|
| 3 | 2 | C20-ALM | Container 20 pés almoxarifado | Depósito de materiais | 22000.00 | 1 |
| 4 | 2 | C40-ALM | Container 40 pés almoxarifado | Depósito grande | 30000.00 | 1 |
 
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
CALL ListarProdutosCategoriaPorNome(1);
```
 
#### Exemplo de resultado
 
(categoria 1 = Escritório)
 
| id | categoria_id | codigo | nome | descricao | valor_total_bem | ativo |
|---|---|---|---|---|---|---|
| 1 | 1 | C20-ESC | Container 20 pés escritório | Escritório com ar-condicionado | 35000.00 | 1 |
| 2 | 1 | C40-ESC | Container 40 pés escritório | Escritório amplo com divisória | 52000.00 | 1 |
 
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
 
#### Exemplo de resultado
 
| id | categoria_id | codigo | nome | descricao | valor_total_bem | ativo |
|---|---|---|---|---|---|---|
| 1 | 1 | C20-ESC | Container 20 pés escritório | Escritório com ar-condicionado | 35000.00 | 1 |
| 3 | 2 | C20-ALM | Container 20 pés almoxarifado | Depósito de materiais | 22000.00 | 1 |
| 4 | 2 | C40-ALM | Container 40 pés almoxarifado | Depósito grande | 30000.00 | 1 |
 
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
CALL InserirProduto(1, 'C10-ESC', 'Container 10 pés escritório', 'Escritório compacto', 28000.00);
```
 
#### Resultado esperado
 
não retorna tabela. O produto passa a existir e pode ser conferido com `CALL BuscarProdutoPorNome('Container 10 pés escritório');`.
 
| id | categoria_id | codigo | nome | descricao | valor_total_bem | ativo |
|---|---|---|---|---|---|---|
| 6 | 1 | C10-ESC | Container 10 pés escritório | Escritório compacto | 28000.00 | 1 |
 
Se o código já existir, o banco recusa o cadastro (código duplicado). Se a categoria não existir, o banco também recusa.
 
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
CALL AtualizarValorProduto(1, 37000.00);
```
 
#### Resultado esperado
 
não retorna tabela. O valor do produto 1 passa de 35000.00 para 37000.00 (confira com `CALL BuscarProdutoPorId(1);`). Se o id não existir, nada é alterado e não há erro.
 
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
CALL ExcluirProduto(6);
```
 
#### Resultado esperado
 
não retorna tabela. O produto deixa de existir (`CALL BuscarProdutoPorId(6);` volta vazio).
 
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
 
#### Exemplo de resultado
 
| id | cliente_id | numero_locacao | numero_contrato | data_emissao | data_inicio | data_fim | status | numero_parcelas |
|---|---|---|---|---|---|---|---|---|
| 1 | 1 | LOC-0001 | CT-0001 | 2026-10-20 | 2026-11-01 | 2027-01-31 | ATIVO | 3 |
| 2 | 1 | LOC-0002 | CT-0002 | 2026-10-20 | 2026-11-01 | 2026-11-30 | ATIVO | 1 |
