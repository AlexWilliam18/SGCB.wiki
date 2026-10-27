# Comandos SQL Avançado
 
Esta página documenta os recursos avançados de SQL do banco `sgcb`: consultas salvas (views) e blocos de comandos salvos no banco (stored procedures). Cada item traz o que faz, o código, como usar e um exemplo do resultado esperado.
 
## Sumário
 
1. [View simples](#1-view-simples)
2. [View complexa](#2-view-complexa)
3. [Procedure simples](#3-procedure-simples)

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