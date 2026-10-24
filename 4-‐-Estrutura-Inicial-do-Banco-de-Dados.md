# Documentação das tabelas — Casa Barretto

Documentação extraída do arquivo `Casa_Barretto_DER.drawio`. Os tipos e nomes abaixo seguem o diagrama. `PK` indica chave primária e `FK` indica chave estrangeira. Campos que aparecem apenas como reticências no DER geral foram recuperados das páginas detalhadas quando disponíveis.

## Diagrama entidade-relacionamento (DER)

```mermaid
erDiagram
    CARGOS {
        BIGINT_UNSIGNED id PK
        VARCHAR_30 codigo
        VARCHAR_100 nome
        SMALLINT_UNSIGNED nivel
        VARCHAR_255 descricao
        BOOLEAN ativo
    }
    USUARIOS {
        BIGINT_UNSIGNED id PK
        BIGINT_UNSIGNED cargo_id FK
        VARCHAR_150 nome
        VARCHAR_254 email
        VARCHAR_25 telefone
        VARCHAR_255 senha_hash
        BOOLEAN ativo
        BOOLEAN deve_alterar_senha
        DATETIME ultimo_acesso
        DATETIME senha_alterada_em
        DATETIME criado_em
        DATETIME atualizado_em
    }
    CARGO_PERMISSOES {
        BIGINT_UNSIGNED cargo_id PK, FK
        BIGINT_UNSIGNED permissao_id PK, FK
    }
    USUARIO_PERMISSOES {
        BIGINT_UNSIGNED usuario_id PK, FK
        BIGINT_UNSIGNED permissao_id PK, FK
        BIGINT_UNSIGNED alterado_por FK
        BOOLEAN permitido
        DATETIME alterado_em
    }
    SESSOES_USUARIO {
        BIGINT_UNSIGNED id PK
        BIGINT_UNSIGNED usuario_id FK
        CHAR_64 token_hash
        DATETIME criado_em
        DATETIME expira_em
        DATETIME revogado_em
        BOOLEAN persistente
    }
    RECUPERACOES_SENHA {
        BIGINT_UNSIGNED id PK
        BIGINT_UNSIGNED usuario_id FK
        CHAR_64 token_hash
        DATETIME criado_em
        DATETIME expira_em
        DATETIME utilizado_em
    }
    MODULOS {
        BIGINT_UNSIGNED id PK
        VARCHAR_30 codigo
        VARCHAR_100 nome
        BOOLEAN exclusivo_adm
    }
    PERMISSOES {
        BIGINT_UNSIGNED id PK
        BIGINT_UNSIGNED modulo_id FK
        VARCHAR_30 acao
        VARCHAR_255 descricao
    }
    CONDICOES_PAGAMENTO {
        BIGINT_UNSIGNED id PK
        VARCHAR_100 nome
        SMALLINT_UNSIGNED dias_primeiro_vencimento
        SMALLINT_UNSIGNED intervalo_dias
        SMALLINT_UNSIGNED numero_parcelas_padrao
        BOOLEAN ativo
    }
    ARQUIVOS {
        BIGINT_UNSIGNED id PK
        BIGINT_UNSIGNED enviado_por FK
        VARCHAR_255 nome_original
        VARCHAR_500 caminho_armazenamento
        VARCHAR_100 mime_type
        BIGINT_UNSIGNED tamanho_bytes
        CHAR_64 sha256
        DATETIME criado_em
    }
    PESSOA_ANEXOS {
        BIGINT_UNSIGNED pessoa_id PK, FK
        BIGINT_UNSIGNED arquivo_id PK, FK
        VARCHAR_255 descricao
    }
    AUDITORIA {
        BIGINT_UNSIGNED id PK
        BIGINT_UNSIGNED usuario_id FK
        VARCHAR_80 entidade
        BIGINT_UNSIGNED registro_id
        VARCHAR_40 acao
        JSON detalhes
        DATETIME criado_em
    }
    PESSOAS {
        BIGINT_UNSIGNED id PK
        BIGINT_UNSIGNED condicao_pagamento_id FK
        BIGINT_UNSIGNED foto_arquivo_id FK
        BIGINT_UNSIGNED criado_por FK
        ENUM tipo_cadastro
        ENUM tipo_pessoa
        VARCHAR_200 nome_razao_social
        VARCHAR_200 nome_fantasia
        VARCHAR_14 cpf_cnpj
        VARCHAR_254 email
        VARCHAR_25 telefone
        DATE data_nascimento
        VARCHAR_80 nacionalidade
        VARCHAR_100 profissao
        VARCHAR_30 rg
        VARCHAR_30 inscricao_estadual
        VARCHAR_150 representante_legal
        VARCHAR_11 cpf_representante
        DECIMAL_14_2 limite_credito
        BOOLEAN permite_ultrapassar_limite
        BOOLEAN ativo
        DATETIME criado_em
        DATETIME atualizado_em
    }
    ENDERECOS_PESSOA {
        BIGINT_UNSIGNED id PK
        BIGINT_UNSIGNED pessoa_id FK
        ENUM tipo
        VARCHAR_100 descricao
        BOOLEAN principal
        VARCHAR_8 cep
        VARCHAR_200 rua
        VARCHAR_20 numero
        VARCHAR_100 bairro
        VARCHAR_100 cidade
        CHAR_2 uf
        VARCHAR_150 complemento
        BOOLEAN ativo
        BIGINT_UNSIGNED principal_pessoa_id
    }
    EMPRESAS {
        BIGINT_UNSIGNED id PK
        BIGINT_UNSIGNED logo_arquivo_id FK
        BIGINT_UNSIGNED atualizado_por FK
        VARCHAR_200 razao_social
        VARCHAR_200 nome_fantasia
        VARCHAR_14 cnpj
        VARCHAR_254 email
        VARCHAR_25 telefone
        VARCHAR_8 cep
        VARCHAR_200 rua
        VARCHAR_20 numero
        VARCHAR_100 bairro
        VARCHAR_100 cidade
        CHAR_2 uf
        VARCHAR_150 complemento
        DATETIME atualizado_em
    }
    PREFERENCIAS_CONTRATO {
        BIGINT_UNSIGNED empresa_id PK, FK
        BOOLEAN numeracao_automatica
        VARCHAR_20 prefixo_contrato
        BIGINT_UNSIGNED proximo_numero_contrato
        VARCHAR_20 prefixo_locacao
        BIGINT_UNSIGNED proximo_numero_locacao
        TEXT condicoes_gerais
        ENUM regra_vencimento
        SMALLINT_UNSIGNED dias_alerta_vencimento
        ENUM contagem_diarias
        CHAR_3 moeda
        TINYINT_UNSIGNED casas_decimais
        ENUM formato_pdf
        BOOLEAN exibir_produtos
        BOOLEAN exibir_diarias
        BOOLEAN exibir_subtotais
        BOOLEAN exibir_total
    }
    CATEGORIAS {
        BIGINT_UNSIGNED id PK
        VARCHAR_100 nome
        BOOLEAN ativo
    }
    PRODUTOS {
        BIGINT_UNSIGNED id PK
        BIGINT_UNSIGNED categoria_id FK
        BIGINT_UNSIGNED fornecedor_id FK
        BIGINT_UNSIGNED criado_por FK
        VARCHAR_40 codigo
        VARCHAR_200 nome
        VARCHAR_500 descricao
        DECIMAL_14_2 valor_total_bem
        INT_UNSIGNED limite_inicial
        INT_UNSIGNED limite_maximo
        INT_UNSIGNED maximo_estoque
        BOOLEAN ativo
        DATETIME criado_em
    }
    PRECOS_PRODUTO {
        BIGINT_UNSIGNED produto_id PK, FK
        ENUM periodicidade PK
        DECIMAL_14_2 valor
    }
    UNIDADES_FISICAS {
        BIGINT_UNSIGNED id PK
        BIGINT_UNSIGNED produto_id FK
        VARCHAR_50 codigo
        ENUM estado_operacional
        VARCHAR_200 localidade
        DATETIME ultima_vistoria_em
        TEXT observacoes
        DATETIME criado_em
    }
    MANUTENCOES {
        BIGINT_UNSIGNED id PK
        BIGINT_UNSIGNED unidade_id FK
        BIGINT_UNSIGNED responsavel_usuario_id FK
        BIGINT_UNSIGNED criado_por FK
        VARCHAR_100 tipo
        ENUM prioridade
        ENUM status
        DATETIME data_prevista
        DATETIME iniciada_em
        DATETIME concluida_em
        VARCHAR_150 responsavel_externo
        TEXT descricao
        DECIMAL_14_2 custo
        DATETIME criado_em
    }
    CONTRATOS {
        BIGINT_UNSIGNED id PK
        BIGINT_UNSIGNED empresa_id FK
        BIGINT_UNSIGNED cliente_id FK
        BIGINT_UNSIGNED endereco_entrega_id FK
        BIGINT_UNSIGNED condicao_pagamento_id FK
        BIGINT_UNSIGNED criado_por FK
        VARCHAR_50 numero_locacao
        VARCHAR_50 numero_contrato
        DATE data_emissao
        ENUM prazo
        DATE data_inicio
        DATE data_fim
        ENUM periodicidade
        ENUM status
        TINYINT_UNSIGNED dia_vencimento
        DATE primeiro_vencimento
        SMALLINT_UNSIGNED numero_parcelas
        DECIMAL_14_2 frete_deslocamento
        DECIMAL_14_2 outros_valores
        DECIMAL_14_2 caucao
        TEXT observacoes
        TEXT condicoes_gerais_snapshot
        JSON dados_cliente_snapshot
        JSON dados_empresa_snapshot
        JSON dados_entrega_snapshot
        DATETIME criado_em
        DATETIME finalizado_em
        DATETIME cancelado_em
        VARCHAR_500 motivo_cancelamento
    }
    CONTRATO_ITENS {
        BIGINT_UNSIGNED id PK
        BIGINT_UNSIGNED contrato_id FK
        BIGINT_UNSIGNED produto_id FK
        VARCHAR_500 descricao_snapshot
        DECIMAL_14_2 valor_unitario_bem_snapshot
        INT_UNSIGNED quantidade
        ENUM periodicidade
        DECIMAL_10_4 numero_periodos
        DECIMAL_14_2 valor_unitario
        DECIMAL_14_2 desconto
        DECIMAL_14_2 outros
        DECIMAL_14_2 subtotal
    }
    AGENDA_UNIDADES {
        BIGINT_UNSIGNED id PK
        BIGINT_UNSIGNED unidade_id FK
        BIGINT_UNSIGNED produto_id FK
        BIGINT_UNSIGNED contrato_item_id FK
        BIGINT_UNSIGNED manutencao_id FK
        BIGINT_UNSIGNED criado_por FK
        DATETIME inicio
        DATETIME fim
        ENUM status
        DATETIME devolvida_em
    }
    CONTRATO_DOCUMENTOS {
        BIGINT_UNSIGNED id PK
        BIGINT_UNSIGNED contrato_id FK
        BIGINT_UNSIGNED arquivo_id FK
        BIGINT_UNSIGNED gerado_por FK
        INT_UNSIGNED versao
        ENUM tipo
        DATETIME gerado_em
    }
    PARCELAS {
        BIGINT_UNSIGNED id PK
        BIGINT_UNSIGNED contrato_id FK
        INT_UNSIGNED numero
        DATE competencia
        DATE vencimento
        DECIMAL_14_2 valor_original
        DECIMAL_14_2 acrescimo
        DECIMAL_14_2 desconto
        BOOLEAN cancelada
        VARCHAR_500 observacoes
    }
    PAGAMENTOS {
        BIGINT_UNSIGNED id PK
        BIGINT_UNSIGNED parcela_id FK
        BIGINT_UNSIGNED comprovante_arquivo_id FK
        BIGINT_UNSIGNED registrado_por FK
        BIGINT_UNSIGNED estornado_por FK
        DECIMAL_14_2 valor
        DATETIME pago_em
        ENUM forma
        DATETIME estornado_em
        VARCHAR_500 motivo_estorno
        DATETIME criado_em
    }

    MODULOS ||--o{ PERMISSOES : modulo_id
    CARGOS ||--o{ CARGO_PERMISSOES : cargo_id
    PERMISSOES ||--o{ CARGO_PERMISSOES : permissao_id
    CARGOS ||--o{ USUARIOS : cargo_id
    USUARIOS ||--o{ USUARIO_PERMISSOES : usuario_id
    PERMISSOES ||--o{ USUARIO_PERMISSOES : permissao_id
    USUARIOS ||--o{ USUARIO_PERMISSOES : alterado_por
    USUARIOS ||--o{ SESSOES_USUARIO : usuario_id
    USUARIOS ||--o{ RECUPERACOES_SENHA : usuario_id
    USUARIOS ||--o{ ARQUIVOS : enviado_por
    CONDICOES_PAGAMENTO ||--o{ PESSOAS : condicao_pagamento_id
    ARQUIVOS o|--o{ PESSOAS : foto_arquivo_id
    USUARIOS ||--o{ PESSOAS : criado_por
    PESSOAS ||--o{ ENDERECOS_PESSOA : pessoa_id
    PESSOAS ||--o{ PESSOA_ANEXOS : pessoa_id
    ARQUIVOS ||--o{ PESSOA_ANEXOS : arquivo_id
    ARQUIVOS o|--o{ EMPRESAS : logo_arquivo_id
    USUARIOS ||--o{ EMPRESAS : atualizado_por
    EMPRESAS ||--o| PREFERENCIAS_CONTRATO : empresa_id
    CATEGORIAS ||--o{ PRODUTOS : categoria_id
    PESSOAS ||--o{ PRODUTOS : fornecedor_id
    USUARIOS ||--o{ PRODUTOS : criado_por
    PRODUTOS ||--o{ PRECOS_PRODUTO : produto_id
    PRODUTOS ||--o{ UNIDADES_FISICAS : produto_id
    UNIDADES_FISICAS ||--o{ MANUTENCOES : unidade_id
    USUARIOS o|--o{ MANUTENCOES : responsavel_usuario_id
    USUARIOS ||--o{ MANUTENCOES : criado_por
    EMPRESAS ||--o{ CONTRATOS : empresa_id
    PESSOAS ||--o{ CONTRATOS : cliente_id
    ENDERECOS_PESSOA ||--o{ CONTRATOS : endereco_entrega_id
    CONDICOES_PAGAMENTO ||--o{ CONTRATOS : condicao_pagamento_id
    USUARIOS ||--o{ CONTRATOS : criado_por
    CONTRATOS ||--o{ CONTRATO_ITENS : contrato_id
    PRODUTOS ||--o{ CONTRATO_ITENS : produto_id
    UNIDADES_FISICAS ||--o{ AGENDA_UNIDADES : unidade_id
    CONTRATO_ITENS o|--o{ AGENDA_UNIDADES : contrato_item_id
    MANUTENCOES o|--o{ AGENDA_UNIDADES : manutencao_id
    USUARIOS ||--o{ AGENDA_UNIDADES : criado_por
    CONTRATOS ||--o{ CONTRATO_DOCUMENTOS : contrato_id
    ARQUIVOS ||--o| CONTRATO_DOCUMENTOS : arquivo_id
    USUARIOS ||--o{ CONTRATO_DOCUMENTOS : gerado_por
    CONTRATOS ||--o{ PARCELAS : contrato_id
    PARCELAS ||--o{ PAGAMENTOS : parcela_id
    ARQUIVOS o|--o{ PAGAMENTOS : comprovante_arquivo_id
    USUARIOS ||--o{ PAGAMENTOS : registrado_por
    USUARIOS o|--o{ PAGAMENTOS : estornado_por
    USUARIOS o|--o{ AUDITORIA : usuario_id
```

### Notação utilizada no diagrama

| Símbolo/termo | Significado | Como interpretar |
|---|---|---|
| `PK` | Chave primária (*Primary Key*) | Identifica unicamente cada registro da tabela. |
| `FK` | Chave estrangeira (*Foreign Key*) | Campo que referencia um registro de outra tabela. |
| `PK, FK` | Campo que é chave primária e estrangeira | Participa da identificação do registro e também estabelece uma referência a outra tabela. |
| `1` ou barra | Um | Indica participação de exatamente um registro naquele lado do relacionamento, conforme o marcador do diagrama. |
| `0` ou círculo (`○`) | Zero/opcionalidade | Indica que a participação pode ser opcional, conforme o marcador do diagrama. |
| Pé de galinha | Muitos | Indica que podem existir vários registros relacionados. |
| `1:N` | Um para muitos | Um registro da entidade de origem pode estar associado a vários registros da entidade de destino. |
| `N:N` | Muitos para muitos | Vários registros de cada entidade podem se relacionar; normalmente é implementado por uma tabela associativa. |
| `ENUM` | Tipo enumerado | O campo aceita valores de um conjunto definido no banco; os valores específicos não são presumidos nesta documentação. |
| `—` na coluna Chave | Sem marcação de chave identificada | O campo não aparece marcado como PK ou FK na documentação do diagrama. |

A tabela abaixo consolida os relacionamentos representados no DER. A cardinalidade é descrita a partir da entidade de origem para a entidade de destino. Quando o relacionamento usa uma tabela associativa, ela aparece como destino da relação. As cardinalidades refletem o padrão indicado pelas chaves estrangeiras e pelo diagrama; a obrigatoriedade de cada lado depende também das restrições de nulidade do banco.

## `cargos`

| Campo | Tipo | Chave | Descrição |
|---|---|---|---|
| `id` | `BIGINT UNSIGNED` | PK | Identificador único do registro. |
| `codigo` | `VARCHAR(30)` | — | Código de identificação do registro. |
| `nome` | `VARCHAR(100)` | — | Nome do registro. |
| `nivel` | `SMALLINT UNSIGNED` | — | Nível hierárquico ou de acesso. |
| `descricao` | `VARCHAR(255)` | — | Descrição textual do registro. |
| `ativo` | `BOOLEAN` | — | Indica se o registro está ativo. |

## `usuarios`

| Campo | Tipo | Chave | Descrição |
|---|---|---|---|
| `id` | `BIGINT UNSIGNED` | PK | Identificador único do registro. |
| `cargo_id` | `BIGINT UNSIGNED` | FK | Identificador do cargo associado. |
| `nome` | `VARCHAR(150)` | — | Nome do registro. |
| `email` | `VARCHAR(254)` | — | Endereço de e-mail. |
| `telefone` | `VARCHAR(25)` | — | Número de telefone para contato. |
| `senha_hash` | `VARCHAR(255)` | — | Hash da senha; não armazena a senha em texto puro. |
| `ativo` | `BOOLEAN` | — | Indica se o registro está ativo. |
| `deve_alterar_senha` | `BOOLEAN` | — | Indica se o usuário deve alterar a senha no próximo acesso. |
| `ultimo_acesso` | `DATETIME` | — | Data e hora do último acesso. |
| `senha_alterada_em` | `DATETIME` | — | Data e hora da última alteração da senha. |
| `criado_em` | `DATETIME` | — | Data e hora de criação do registro. |
| `atualizado_em` | `DATETIME` | — | Data e hora da última atualização do registro. |

## `cargo_permissoes`

| Campo | Tipo | Chave | Descrição |
|---|---|---|---|
| `cargo_id` | `BIGINT UNSIGNED` | PK, FK | Identificador do cargo associado. |
| `permissao_id` | `BIGINT UNSIGNED` | PK, FK | Identificador da permissão associada. |

## `usuario_permissoes`

| Campo | Tipo | Chave | Descrição |
|---|---|---|---|
| `usuario_id` | `BIGINT UNSIGNED` | PK, FK | Identificador do usuário associado. |
| `permissao_id` | `BIGINT UNSIGNED` | PK, FK | Identificador da permissão associada. |
| `alterado_por` | `BIGINT UNSIGNED` | FK | Usuário responsável pela alteração. |
| `permitido` | `BOOLEAN` | — | Indica se a permissão está concedida. |
| `alterado_em` | `DATETIME` | — | Data e hora da última alteração. |

## `sessoes_usuario`

| Campo | Tipo | Chave | Descrição |
|---|---|---|---|
| `id` | `BIGINT UNSIGNED` | PK | Identificador único do registro. |
| `usuario_id` | `BIGINT UNSIGNED` | FK | Identificador do usuário associado. |
| `token_hash` | `CHAR(64)` | — | Hash do token de autenticação ou recuperação. |
| `criado_em` | `DATETIME` | — | Data e hora de criação do registro. |
| `expira_em` | `DATETIME` | — | Data e hora em que o token ou sessão expira. |
| `revogado_em` | `DATETIME` | — | Data e hora em que a sessão foi revogada. |
| `persistente` | `BOOLEAN` | — | Indica se a sessão deve permanecer ativa de forma persistente. |

## `recuperacoes_senha`

| Campo | Tipo | Chave | Descrição |
|---|---|---|---|
| `id` | `BIGINT UNSIGNED` | PK | Identificador único do registro. |
| `usuario_id` | `BIGINT UNSIGNED` | FK | Identificador do usuário associado. |
| `token_hash` | `CHAR(64)` | — | Hash do token de autenticação ou recuperação. |
| `criado_em` | `DATETIME` | — | Data e hora de criação do registro. |
| `expira_em` | `DATETIME` | — | Data e hora em que o token ou sessão expira. |
| `utilizado_em` | `DATETIME` | — | Data e hora em que o token foi utilizado. |

## `modulos`

| Campo | Tipo | Chave | Descrição |
|---|---|---|---|
| `id` | `BIGINT UNSIGNED` | PK | Identificador único do registro. |
| `codigo` | `VARCHAR(30)` | — | Código de identificação do registro. |
| `nome` | `VARCHAR(100)` | — | Nome do registro. |
| `exclusivo_adm` | `BOOLEAN` | — | Indica se o módulo é exclusivo de administradores. |

## `permissoes`

| Campo | Tipo | Chave | Descrição |
|---|---|---|---|
| `id` | `BIGINT UNSIGNED` | PK | Identificador único do registro. |
| `modulo_id` | `BIGINT UNSIGNED` | FK | Identificador do módulo ao qual a permissão pertence. |
| `acao` | `VARCHAR(30)` | — | Ação ou operação autorizada/registrada. |
| `descricao` | `VARCHAR(255)` | — | Descrição textual do registro. |

## `condicoes_pagamento`

| Campo | Tipo | Chave | Descrição |
|---|---|---|---|
| `id` | `BIGINT UNSIGNED` | PK | Identificador único do registro. |
| `nome` | `VARCHAR(100)` | — | Nome do registro. |
| `dias_primeiro_vencimento` | `SMALLINT UNSIGNED` | — | Quantidade de dias até o primeiro vencimento. |
| `intervalo_dias` | `SMALLINT UNSIGNED` | — | Intervalo em dias entre vencimentos. |
| `numero_parcelas_padrao` | `SMALLINT UNSIGNED` | — | Quantidade padrão de parcelas. |
| `ativo` | `BOOLEAN` | — | Indica se o registro está ativo. |

## `arquivos`

| Campo | Tipo | Chave | Descrição |
|---|---|---|---|
| `id` | `BIGINT UNSIGNED` | PK | Identificador único do registro. |
| `enviado_por` | `BIGINT UNSIGNED` | FK | Usuário que enviou ou cadastrou o arquivo. |
| `nome_original` | `VARCHAR(255)` | — | Nome original do arquivo enviado. |
| `caminho_armazenamento` | `VARCHAR(500)` | — | Caminho ou localização do arquivo armazenado. |
| `mime_type` | `VARCHAR(100)` | — | Tipo MIME do arquivo. |
| `tamanho_bytes` | `BIGINT UNSIGNED` | — | Tamanho do arquivo em bytes. |
| `sha256` | `CHAR(64)` | — | Hash SHA-256 usado para verificação de integridade. |
| `criado_em` | `DATETIME` | — | Data e hora de criação do registro. |

## `pessoa_anexos`

| Campo | Tipo | Chave | Descrição |
|---|---|---|---|
| `pessoa_id` | `BIGINT UNSIGNED` | PK, FK | Identificador da pessoa associada. |
| `arquivo_id` | `BIGINT UNSIGNED` | PK, FK | Identificador do arquivo associado. |
| `descricao` | `VARCHAR(255)` | — | Descrição textual do registro. |

## `auditoria`

| Campo | Tipo | Chave | Descrição |
|---|---|---|---|
| `id` | `BIGINT UNSIGNED` | PK | Identificador único do registro. |
| `usuario_id` | `BIGINT UNSIGNED` | FK | Identificador do usuário associado. |
| `entidade` | `VARCHAR(80)` | — | Nome da entidade/tabela afetada pela operação. |
| `registro_id` | `BIGINT UNSIGNED` | — | Identificador do registro afetado. |
| `acao` | `VARCHAR(40)` | — | Ação ou operação autorizada/registrada. |
| `detalhes` | `JSON` | — | Detalhes adicionais da ocorrência em formato JSON. |
| `criado_em` | `DATETIME` | — | Data e hora de criação do registro. |

## `pessoas`

| Campo | Tipo | Chave | Descrição |
|---|---|---|---|
| `id` | `BIGINT UNSIGNED` | PK | Identificador único do registro. |
| `condicao_pagamento_id` | `BIGINT UNSIGNED` | FK | Condição de pagamento associada. |
| `foto_arquivo_id` | `BIGINT UNSIGNED` | FK | Arquivo utilizado como foto da pessoa. |
| `criado_por` | `BIGINT UNSIGNED` | FK | Usuário responsável pela criação do registro. |
| `tipo_cadastro` | `ENUM` | — | Classificação do cadastro conforme opções definidas no sistema. |
| `tipo_pessoa` | `ENUM` | — | Indica a categoria da pessoa conforme opções definidas no sistema. |
| `nome_razao_social` | `VARCHAR(200)` | — | Nome da pessoa ou razão social da empresa. |
| `nome_fantasia` | `VARCHAR(200)` | — | Nome fantasia da pessoa jurídica, quando aplicável. |
| `cpf_cnpj` | `VARCHAR(14)` | — | CPF ou CNPJ do cadastro. |
| `email` | `VARCHAR(254)` | — | Endereço de e-mail. |
| `telefone` | `VARCHAR(25)` | — | Número de telefone para contato. |
| `data_nascimento` | `DATE` | — | Data de nascimento da pessoa. |
| `nacionalidade` | `VARCHAR(80)` | — | Nacionalidade da pessoa. |
| `profissao` | `VARCHAR(100)` | — | Profissão da pessoa. |
| `rg` | `VARCHAR(30)` | — | Número do Registro Geral (RG). |
| `inscricao_estadual` | `VARCHAR(30)` | — | Inscrição estadual, quando aplicável. |
| `representante_legal` | `VARCHAR(150)` | — | Nome do representante legal. |
| `cpf_representante` | `VARCHAR(11)` | — | CPF do representante legal. |
| `limite_credito` | `DECIMAL(14,2)` | — | Limite de crédito definido para o cadastro. |
| `permite_ultrapassar_limite` | `BOOLEAN` | — | Indica se o limite de crédito pode ser ultrapassado. |
| `ativo` | `BOOLEAN` | — | Indica se o registro está ativo. |
| `criado_em` | `DATETIME` | — | Data e hora de criação do registro. |
| `atualizado_em` | `DATETIME` | — | Data e hora da última atualização do registro. |

## `enderecos_pessoa`

| Campo | Tipo | Chave | Descrição |
|---|---|---|---|
| `id` | `BIGINT UNSIGNED` | PK | Identificador único do registro. |
| `pessoa_id` | `BIGINT UNSIGNED` | FK | Identificador da pessoa associada. |
| `tipo` | `ENUM` | — | Tipo ou classificação do registro. |
| `descricao` | `VARCHAR(100)` | — | Descrição textual do registro. |
| `principal` | `BOOLEAN` | — | Indica se o endereço é o principal. |
| `cep` | `VARCHAR(8)` | — | Código de Endereçamento Postal. |
| `rua` | `VARCHAR(200)` | — | Nome da rua ou logradouro. |
| `numero` | `VARCHAR(20)` | — | Número do imóvel no logradouro. |
| `bairro` | `VARCHAR(100)` | — | Bairro do endereço. |
| `cidade` | `VARCHAR(100)` | — | Cidade do endereço. |
| `uf` | `CHAR(2)` | — | Sigla da unidade federativa. |
| `complemento` | `VARCHAR(150)` | — | Complemento do endereço. |
| `ativo` | `BOOLEAN` | — | Indica se o registro está ativo. |
| `principal_pessoa_id` | `BIGINT UNSIGNED` | — | Referência à pessoa relacionada ao endereço principal, conforme modelagem do diagrama. |

## `empresas`

| Campo | Tipo | Chave | Descrição |
|---|---|---|---|
| `id` | `BIGINT UNSIGNED` | PK | Identificador único do registro. |
| `logo_arquivo_id` | `BIGINT UNSIGNED` | FK | Arquivo utilizado como logotipo da empresa. |
| `atualizado_por` | `BIGINT UNSIGNED` | FK | Usuário responsável pela última atualização. |
| `razao_social` | `VARCHAR(200)` | — | Razão social da empresa. |
| `nome_fantasia` | `VARCHAR(200)` | — | Nome fantasia da pessoa jurídica, quando aplicável. |
| `cnpj` | `VARCHAR(14)` | — | Cadastro Nacional da Pessoa Jurídica. |
| `email` | `VARCHAR(254)` | — | Endereço de e-mail. |
| `telefone` | `VARCHAR(25)` | — | Número de telefone para contato. |
| `cep` | `VARCHAR(8)` | — | Código de Endereçamento Postal. |
| `rua` | `VARCHAR(200)` | — | Nome da rua ou logradouro. |
| `numero` | `VARCHAR(20)` | — | Número do imóvel no logradouro. |
| `bairro` | `VARCHAR(100)` | — | Bairro do endereço. |
| `cidade` | `VARCHAR(100)` | — | Cidade do endereço. |
| `uf` | `CHAR(2)` | — | Sigla da unidade federativa. |
| `complemento` | `VARCHAR(150)` | — | Complemento do endereço. |
| `atualizado_em` | `DATETIME` | — | Data e hora da última atualização do registro. |

## `preferencias_contrato`

| Campo | Tipo | Chave | Descrição |
|---|---|---|---|
| `empresa_id` | `BIGINT UNSIGNED` | PK, FK | Identificador da empresa associada. |
| `numeracao_automatica` | `BOOLEAN` | — | Indica se a numeração é gerada automaticamente. |
| `prefixo_contrato` | `VARCHAR(20)` | — | Prefixo utilizado na numeração dos contratos. |
| `proximo_numero_contrato` | `BIGINT UNSIGNED` | — | Próximo número a ser utilizado para contrato. |
| `prefixo_locacao` | `VARCHAR(20)` | — | Prefixo utilizado na numeração das locações. |
| `proximo_numero_locacao` | `BIGINT UNSIGNED` | — | Próximo número a ser utilizado para locação. |
| `condicoes_gerais` | `TEXT` | — | Texto padrão com as condições gerais do contrato. |
| `regra_vencimento` | `ENUM` | — | Regra de vencimento configurada para os contratos. |
| `dias_alerta_vencimento` | `SMALLINT UNSIGNED` | — | Antecedência, em dias, para alertas de vencimento. |
| `contagem_diarias` | `ENUM` | — | Regra de contagem das diárias. |
| `moeda` | `CHAR(3)` | — | Código da moeda utilizada. |
| `casas_decimais` | `TINYINT UNSIGNED` | — | Quantidade de casas decimais usada na apresentação dos valores. |
| `formato_pdf` | `ENUM` | — | Formato de geração do documento PDF. |
| `exibir_produtos` | `BOOLEAN` | — | Indica se os produtos devem aparecer no documento. |
| `exibir_diarias` | `BOOLEAN` | — | Indica se as diárias devem aparecer no documento. |
| `exibir_subtotais` | `BOOLEAN` | — | Indica se os subtotais devem aparecer no documento. |
| `exibir_total` | `BOOLEAN` | — | Indica se o total deve aparecer no documento. |

## `categorias`

| Campo | Tipo | Chave | Descrição |
|---|---|---|---|
| `id` | `BIGINT UNSIGNED` | PK | Identificador único do registro. |
| `nome` | `VARCHAR(100)` | — | Nome do registro. |
| `ativo` | `BOOLEAN` | — | Indica se o registro está ativo. |

## `produtos`

| Campo | Tipo | Chave | Descrição |
|---|---|---|---|
| `id` | `BIGINT UNSIGNED` | PK | Identificador único do registro. |
| `categoria_id` | `BIGINT UNSIGNED` | FK | Categoria à qual o produto pertence. |
| `fornecedor_id` | `BIGINT UNSIGNED` | FK | Pessoa cadastrada como fornecedora do produto. |
| `criado_por` | `BIGINT UNSIGNED` | FK | Usuário responsável pela criação do registro. |
| `codigo` | `VARCHAR(40)` | — | Código de identificação do registro. |
| `nome` | `VARCHAR(200)` | — | Nome do registro. |
| `descricao` | `VARCHAR(500)` | — | Descrição textual do registro. |
| `valor_total_bem` | `DECIMAL(14,2)` | — | Valor total estimado do bem/produto. |
| `limite_inicial` | `INT UNSIGNED` | — | Limite inicial de unidades ou quantidade, conforme regra do produto. |
| `limite_maximo` | `INT UNSIGNED` | — | Limite máximo permitido para o produto. |
| `maximo_estoque` | `INT UNSIGNED` | — | Quantidade máxima de estoque definida para o produto. |
| `ativo` | `BOOLEAN` | — | Indica se o registro está ativo. |
| `criado_em` | `DATETIME` | — | Data e hora de criação do registro. |

## `precos_produto`

| Campo | Tipo | Chave | Descrição |
|---|---|---|---|
| `produto_id` | `BIGINT UNSIGNED` | PK, FK | Identificador do produto associado. |
| `periodicidade` | `ENUM` | PK | Periodicidade de cobrança ou preço. |
| `valor` | `DECIMAL(14,2)` | — | Valor monetário ou numérico do registro. |

## `unidades_fisicas`

| Campo | Tipo | Chave | Descrição |
|---|---|---|---|
| `id` | `BIGINT UNSIGNED` | PK | Identificador único do registro. |
| `produto_id` | `BIGINT UNSIGNED` | FK | Identificador do produto associado. |
| `codigo` | `VARCHAR(50)` | — | Código de identificação do registro. |
| `estado_operacional` | `ENUM` | — | Estado operacional atual da unidade física. |
| `localidade` | `VARCHAR(200)` | — | Localização atual da unidade física. |
| `ultima_vistoria_em` | `DATETIME` | — | Data e hora da última vistoria. |
| `observacoes` | `TEXT` | — | Observações complementares. |
| `criado_em` | `DATETIME` | — | Data e hora de criação do registro. |

## `manutencoes`

| Campo | Tipo | Chave | Descrição |
|---|---|---|---|
| `id` | `BIGINT UNSIGNED` | PK | Identificador único do registro. |
| `unidade_id` | `BIGINT UNSIGNED` | FK | Identificador da unidade física associada. |
| `responsavel_usuario_id` | `BIGINT UNSIGNED` | FK | Usuário responsável pela manutenção. |
| `criado_por` | `BIGINT UNSIGNED` | FK | Usuário responsável pela criação do registro. |
| `tipo` | `VARCHAR(100)` | — | Tipo ou classificação do registro. |
| `prioridade` | `ENUM` | — | Prioridade atribuída à manutenção. |
| `status` | `ENUM` | — | Situação atual do registro. |
| `data_prevista` | `DATETIME` | — | Data e hora previstas para a atividade. |
| `iniciada_em` | `DATETIME` | — | Data e hora de início da atividade. |
| `concluida_em` | `DATETIME` | — | Data e hora de conclusão da atividade. |
| `responsavel_externo` | `VARCHAR(150)` | — | Nome do responsável externo pela atividade. |
| `descricao` | `TEXT` | — | Descrição textual do registro. |
| `custo` | `DECIMAL(14,2)` | — | Custo da manutenção. |
| `criado_em` | `DATETIME` | — | Data e hora de criação do registro. |

## `contratos`

| Campo | Tipo | Chave | Descrição |
|---|---|---|---|
| `id` | `BIGINT UNSIGNED` | PK | Identificador único do registro. |
| `empresa_id` | `BIGINT UNSIGNED` | FK | Identificador da empresa associada. |
| `cliente_id` | `BIGINT UNSIGNED` | FK | Pessoa cadastrada como cliente do contrato. |
| `endereco_entrega_id` | `BIGINT UNSIGNED` | FK | Endereço de entrega associado ao contrato. |
| `condicao_pagamento_id` | `BIGINT UNSIGNED` | FK | Condição de pagamento associada. |
| `criado_por` | `BIGINT UNSIGNED` | FK | Usuário responsável pela criação do registro. |
| `numero_locacao` | `VARCHAR(50)` | — | Número identificador da locação. |
| `numero_contrato` | `VARCHAR(50)` | — | Número identificador do contrato. |
| `data_emissao` | `DATE` | — | Data de emissão do contrato. |
| `prazo` | `ENUM` | — | Tipo ou duração do prazo contratual. |
| `data_inicio` | `DATE` | — | Data de início da locação/contrato. |
| `data_fim` | `DATE` | — | Data de término previsto do contrato. |
| `periodicidade` | `ENUM` | — | Periodicidade de cobrança ou preço. |
| `status` | `ENUM` | — | Situação atual do registro. |
| `dia_vencimento` | `TINYINT UNSIGNED` | — | Dia do mês definido para vencimento. |
| `primeiro_vencimento` | `DATE` | — | Data do primeiro vencimento. |
| `numero_parcelas` | `SMALLINT UNSIGNED` | — | Quantidade de parcelas do contrato. |
| `frete_deslocamento` | `DECIMAL(14,2)` | — | Valor de frete ou deslocamento. |
| `outros_valores` | `DECIMAL(14,2)` | — | Outros valores cobrados no contrato. |
| `caucao` | `DECIMAL(14,2)` | — | Valor de caução definido para o contrato. |
| `observacoes` | `TEXT` | — | Observações complementares. |
| `condicoes_gerais_snapshot` | `TEXT` | — | Cópia das condições gerais no momento da contratação. |
| `dados_cliente_snapshot` | `JSON` | — | Cópia dos dados do cliente no momento da contratação, em JSON. |
| `dados_empresa_snapshot` | `JSON` | — | Cópia dos dados da empresa no momento da contratação, em JSON. |
| `dados_entrega_snapshot` | `JSON` | — | Cópia dos dados de entrega no momento da contratação, em JSON. |
| `criado_em` | `DATETIME` | — | Data e hora de criação do registro. |
| `finalizado_em` | `DATETIME` | — | Data e hora em que o contrato foi finalizado. |
| `cancelado_em` | `DATETIME` | — | Data e hora em que o contrato foi cancelado. |
| `motivo_cancelamento` | `VARCHAR(500)` | — | Motivo informado para o cancelamento. |

## `contrato_itens`

| Campo | Tipo | Chave | Descrição |
|---|---|---|---|
| `id` | `BIGINT UNSIGNED` | PK | Identificador único do registro. |
| `contrato_id` | `BIGINT UNSIGNED` | FK | Identificador do contrato associado. |
| `produto_id` | `BIGINT UNSIGNED` | FK | Identificador do produto associado. |
| `descricao_snapshot` | `VARCHAR(500)` | — | Descrição do produto registrada como cópia no item do contrato. |
| `valor_unitario_bem_snapshot` | `DECIMAL(14,2)` | — | Valor unitário do bem copiado no momento da contratação. |
| `quantidade` | `INT UNSIGNED` | — | Quantidade contratada. |
| `periodicidade` | `ENUM` | — | Periodicidade de cobrança ou preço. |
| `numero_periodos` | `DECIMAL(10,4)` | — | Quantidade de períodos considerados no cálculo. |
| `valor_unitario` | `DECIMAL(14,2)` | — | Valor unitário cobrado. |
| `desconto` | `DECIMAL(14,2)` | — | Valor de desconto aplicado. |
| `outros` | `DECIMAL(14,2)` | — | Outros valores adicionais do item. |
| `subtotal` | `DECIMAL(14,2)` | — | Valor total calculado para o item. |

## `agenda_unidades`

| Campo | Tipo | Chave | Descrição |
|---|---|---|---|
| `id` | `BIGINT UNSIGNED` | PK | Identificador único do registro. |
| `unidade_id` | `BIGINT UNSIGNED` | FK | Identificador da unidade física associada. |
| `produto_id` | `BIGINT UNSIGNED` | FK | Identificador do produto associado. |
| `contrato_item_id` | `BIGINT UNSIGNED` | FK | Identificador do item de contrato associado. |
| `manutencao_id` | `BIGINT UNSIGNED` | FK | Identificador da manutenção associada. |
| `criado_por` | `BIGINT UNSIGNED` | FK | Usuário responsável pela criação do registro. |
| `inicio` | `DATETIME` | — | Data e hora de início do período agendado. |
| `fim` | `DATETIME` | — | Data e hora de término do período agendado. |
| `status` | `ENUM` | — | Situação atual do registro. |
| `devolvida_em` | `DATETIME` | — | Data e hora em que a unidade foi devolvida. |

## `contrato_documentos`

| Campo | Tipo | Chave | Descrição |
|---|---|---|---|
| `id` | `BIGINT UNSIGNED` | PK | Identificador único do registro. |
| `contrato_id` | `BIGINT UNSIGNED` | FK | Identificador do contrato associado. |
| `arquivo_id` | `BIGINT UNSIGNED` | FK | Identificador do arquivo associado. |
| `gerado_por` | `BIGINT UNSIGNED` | FK | Usuário que gerou o documento. |
| `versao` | `INT UNSIGNED` | — | Número da versão do documento. |
| `tipo` | `ENUM` | — | Tipo ou classificação do registro. |
| `gerado_em` | `DATETIME` | — | Data e hora de geração do documento. |

## `parcelas`

| Campo | Tipo | Chave | Descrição |
|---|---|---|---|
| `id` | `BIGINT UNSIGNED` | PK | Identificador único do registro. |
| `contrato_id` | `BIGINT UNSIGNED` | FK | Identificador do contrato associado. |
| `numero` | `INT UNSIGNED` | — | Número sequencial da parcela. |
| `competencia` | `DATE` | — | Data de competência da parcela. |
| `vencimento` | `DATE` | — | Data de vencimento da parcela. |
| `valor_original` | `DECIMAL(14,2)` | — | Valor original da parcela antes de ajustes. |
| `acrescimo` | `DECIMAL(14,2)` | — | Valor adicional aplicado à parcela. |
| `desconto` | `DECIMAL(14,2)` | — | Valor de desconto aplicado. |
| `cancelada` | `BOOLEAN` | — | Indica se a parcela foi cancelada. |
| `observacoes` | `VARCHAR(500)` | — | Observações complementares. |

## `pagamentos`

| Campo | Tipo | Chave | Descrição |
|---|---|---|---|
| `id` | `BIGINT UNSIGNED` | PK | Identificador único do registro. |
| `parcela_id` | `BIGINT UNSIGNED` | FK | Identificador da parcela relacionada ao pagamento. |
| `comprovante_arquivo_id` | `BIGINT UNSIGNED` | FK | Arquivo do comprovante de pagamento. |
| `registrado_por` | `BIGINT UNSIGNED` | FK | Usuário que registrou o pagamento. |
| `estornado_por` | `BIGINT UNSIGNED` | FK | Usuário que realizou ou registrou o estorno. |
| `valor` | `DECIMAL(14,2)` | — | Valor monetário ou numérico do registro. |
| `pago_em` | `DATETIME` | — | Data e hora em que o pagamento foi realizado. |
| `forma` | `ENUM` | — | Forma de pagamento. |
| `estornado_em` | `DATETIME` | — | Data e hora em que o pagamento foi estornado. |
| `motivo_estorno` | `VARCHAR(500)` | — | Motivo informado para o estorno. |
| `criado_em` | `DATETIME` | — | Data e hora de criação do registro. |

### Relações entre entidades

| Entidade origem | Cardinalidade | Entidade destino | Relação |
|---|---|---|---|
| `modulos` | 1:N | `permissoes` | Um módulo pode possuir várias permissões; cada permissão pertence a um módulo. |
| `cargos` | 1:N | `usuarios` | Um cargo pode estar associado a vários usuários; cada usuário referencia um cargo. |
| `cargos` | 1:N | `cargo_permissoes` | A tabela associativa registra as permissões vinculadas a cada cargo. |
| `permissoes` | 1:N | `cargo_permissoes` | A tabela associativa permite vincular uma permissão a vários cargos. |
| `usuarios` | 1:N | `usuario_permissoes` | Registra permissões específicas atribuídas ou alteradas para usuários. |
| `permissoes` | 1:N | `usuario_permissoes` | Uma permissão pode aparecer em várias associações de usuários. |
| `usuarios` | 1:N | `sessoes_usuario` | Um usuário pode possuir várias sessões. |
| `usuarios` | 1:N | `recuperacoes_senha` | Um usuário pode ter vários registros de recuperação de senha. |
| `usuarios` | 1:N | `arquivos` | Um usuário pode enviar vários arquivos. |
| `condicoes_pagamento` | 1:N | `pessoas` | Uma condição de pagamento pode ser utilizada por várias pessoas cadastradas. |
| `arquivos` | 1:N | `pessoas` | Um arquivo pode ser referenciado como foto por cadastros de pessoas, conforme a FK do diagrama. |
| `usuarios` | 1:N | `pessoas` | Um usuário pode criar vários cadastros de pessoas. |
| `pessoas` | 1:N | `enderecos_pessoa` | Uma pessoa pode possuir vários endereços. |
| `pessoas` | 1:N | `pessoa_anexos` | A tabela associativa relaciona pessoas e arquivos anexados. |
| `arquivos` | 1:N | `pessoa_anexos` | Um arquivo pode ser anexado a registros de pessoas por meio da tabela associativa. |
| `arquivos` | 1:N | `empresas` | Um arquivo pode ser utilizado como logotipo de uma empresa. |
| `usuarios` | 1:N | `empresas` | Um usuário pode atualizar o cadastro da empresa. |
| `empresas` | 1:1 | `preferencias_contrato` | As preferências de contrato são identificadas pelo `empresa_id`, que também é PK. |
| `categorias` | 1:N | `produtos` | Uma categoria pode agrupar vários produtos. |
| `pessoas` | 1:N | `produtos` | Uma pessoa cadastrada pode ser referenciada como fornecedora de vários produtos. |
| `usuarios` | 1:N | `produtos` | Um usuário pode cadastrar vários produtos. |
| `produtos` | 1:N | `precos_produto` | Um produto pode ter preços para diferentes periodicidades. |
| `produtos` | 1:N | `unidades_fisicas` | Um produto pode possuir várias unidades físicas. |
| `unidades_fisicas` | 1:N | `manutencoes` | Uma unidade física pode ter vários registros de manutenção. |
| `usuarios` | 1:N | `manutencoes` | Usuários podem ser responsáveis por manutenções ou criá-las. |
| `empresas` | 1:N | `contratos` | Uma empresa pode estar associada a vários contratos. |
| `pessoas` | 1:N | `contratos` | Uma pessoa cadastrada como cliente pode possuir vários contratos. |
| `enderecos_pessoa` | 1:N | `contratos` | Um endereço pode ser referenciado como endereço de entrega em vários contratos. |
| `condicoes_pagamento` | 1:N | `contratos` | Uma condição de pagamento pode ser utilizada em vários contratos. |
| `usuarios` | 1:N | `contratos` | Um usuário pode criar vários contratos. |
| `contratos` | 1:N | `contrato_itens` | Um contrato pode conter vários itens. |
| `produtos` | 1:N | `contrato_itens` | Um produto pode aparecer em vários itens de contrato. |
| `unidades_fisicas` | 1:N | `agenda_unidades` | Uma unidade física pode possuir vários períodos/lançamentos na agenda. |
| `contrato_itens` | 1:N | `agenda_unidades` | Um item de contrato pode gerar vários registros de agenda. |
| `manutencoes` | 1:N | `agenda_unidades` | Uma manutenção pode estar vinculada a registros da agenda de unidades. |
| `usuarios` | 1:N | `agenda_unidades` | Um usuário pode registrar vários eventos na agenda. |
| `contratos` | 1:N | `contrato_documentos` | Um contrato pode possuir vários documentos ou versões. |
| `arquivos` | 1:N | `contrato_documentos` | Um arquivo pode ser associado a documentos de contrato. |
| `usuarios` | 1:N | `contrato_documentos` | Um usuário pode gerar vários documentos de contrato. |
| `contratos` | 1:N | `parcelas` | Um contrato pode gerar várias parcelas. |
| `parcelas` | 1:N | `pagamentos` | Uma parcela pode ter registros de pagamento, incluindo eventuais estornos. |
| `arquivos` | 1:N | `pagamentos` | Um arquivo pode ser referenciado como comprovante de pagamento. |
| `usuarios` | 1:N | `pagamentos` | Usuários podem registrar pagamentos ou estornos. |
| `usuarios` | 1:N | `auditoria` | Um usuário pode gerar vários registros de auditoria. |

## Observações

- A documentação lista os campos identificados nas páginas do diagrama e inclui uma descrição funcional de cada campo para facilitar a leitura.
- As descrições explicam a finalidade aparente dos nomes dos campos; não substituem regras de negócio ou documentação de implementação que não estejam representadas no DER.
- Quando um atributo aparece em mais de uma página, ele é listado apenas uma vez por tabela.
- Os valores possíveis dos campos `ENUM`, restrições de nulidade, índices únicos e regras de validação não foram presumidos além do que está explícito no desenho.
