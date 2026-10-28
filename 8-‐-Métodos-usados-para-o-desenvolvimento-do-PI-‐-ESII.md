# ESII — Modelagem de Processo de Negócio e Estrutura de Dados · PI-2 · SGCB / Casas Barreto

Este documento consolida a modelagem de processos de negócio (**AS-IS** e **TO-BE**) do **Sistema de Gestão Casas Barreto (SGCB)** e relaciona cada etapa operacional à estrutura de tabelas do **Diagrama Entidade-Relacionamento (DER)** do banco de dados.

---

## 1. Cenário Atual: Locação de Containers sem o Sistema (AS-IS)

Como a locação acontece hoje, com controles manuais. Os números de **1 a 6** marcam os pontos de dificuldade que o SGCB pretende resolver.

### 1.1. Participantes (Lanes / Raias)
* **Cliente**
* **Atendente**
* **Pátio**
* **Financeiro**

### 1.2. Fluxo do Processo Atual
1. **Início (*Cliente*):** O cliente identifica que precisa de um container e realiza a tarefa **"Pedir container por telefone ou WhatsApp"**.
2. **Registro Inicial (*Atendente*):** Recebe a solicitação e executa **"Anotar pedido em caderno ou planilha"** *(Ponto de dificuldade 1)*.
3. **Verificação Física (*Pátio*):** Executa **"Conferir no pátio se há container livre"** *(Ponto de dificuldade 2)*.
4. **Decisão Exclusiva — *Há container livre?* (*Atendente*):**
   * **Não:** O processo é encerrado no evento de fim **"Pedido não atendido"**.
   * **Sim:** O atendente segue para **"Montar orçamento e contrato em papel"** *(Ponto de dificuldade 3)*.
5. **Avaliação do Cliente (*Cliente*):** Executa **"Analisar e assinar contrato"**.
6. **Decisão Exclusiva — *Aceitou?* (*Cliente*):**
   * **Não:** O processo é encerrado no evento de fim **"Cliente desistiu"**.
   * **Sim:** O fluxo segue para a operação de pátio.
7. **Entrega e Controle de Saída (*Pátio*):**
   * Executa **"Separar e entregar container"**.
   * Em seguida, executa **"Anotar saída na planilha de controle"** *(Ponto de dificuldade 4)*.
8. **Faturamento Manual (*Financeiro*):** Executa **"Emitir cobrança e conferir pagamentos à mão"** *(Ponto de dificuldade 5)*.
9. **Utilização (*Cliente*):** Executa **"Usar e devolver o container"**.
10. **Devolução e Vistoria (*Pátio*):** Executa **"Vistoriar container devolvido"**.
11. **Decisão Exclusiva — *Tem avaria?* (*Pátio*):**
    * **Sim:** Executa **"Providenciar reparo"** e depois segue para **"Atualizar planilha como disponível"** *(Ponto de dificuldade 6)*.
    * **Não:** Segue diretamente para **"Atualizar planilha como disponível"** *(Ponto de dificuldade 6)*.
12. **Conferência de Quitação — Decisão Exclusiva: *Pagamentos quitados?* (*Financeiro*):**
    * **Não:** Executa **"Cobrar pendência do cliente"** até que os pagamentos sejam quitados.
    * **Sim:** Libera o encerramento para o atendimento.
13. **Encerramento (*Atendente*):** Executa **"Encerrar e arquivar contrato em papel"**, atingindo o evento de fim **"Locação encerrada"**.

### 1.3. Pontos de Dificuldade do Processo Atual
1. **Pedido anotado à mão:** Em caderno ou planilha, sujeito a perda e erro de digitação.
2. **Disponibilidade conferida indo ao pátio ou ligando:** O que atrasa a resposta ao cliente.
3. **Orçamento e contrato montados em papel:** Sem padrão e sem cópia digital.
4. **Saída do container registrada numa planilha separada:** Que precisa ser mantida à parte.
5. **Cobrança e conferência de pagamentos feitas manualmente:** Sem alerta de atraso.
6. **Volta do container à disponibilidade:** Depende de alguém lembrar de atualizar a planilha.

---

## 2. Cenário Futuro: Locação de Containers com o SGCB (TO-BE)

O mesmo processo com o sistema implantado. A raia **Sistema SGCB** mostra o que o sistema passa a fazer sozinho (tarefas de serviço); as decisões humanas, a entrega, a vistoria e o reparo continuam com as pessoas.

### 2.1. Participantes (Lanes / Raias)
* **Cliente**
* **Atendente** *(Usuários com cargo/permissão de atendimento)*
* **Sistema SGCB** *(Processamento automatizado / Regras de negócio e persistência no banco)*
* **Pátio** *(Usuários com cargo/permissão de operação de pátio/manutenção)*
* **Financeiro** *(Usuários com cargo/permissão financeira)*

### 2.2. Fluxo do Processo Futuro (Mapeado com as Tabelas do DER)

1. **Início (*Cliente*):** O cliente precisa de um container e executa **"Solicitar locação"**.
2. **Identificação do Cliente (*Atendente*):**
   * Executa **"Buscar ou cadastrar cliente no sistema"**.
   * **Tabelas envolvidas:** `PESSOAS`, `ENDERECOS_PESSOA`, `PESSOA_ANEXOS`, `ARQUIVOS` e `CONDICOES_PAGAMENTO`.
3. **Registro do Pedido (*Atendente*):**
   * Executa **"Registrar pedido com produto e período"**.
   * **Tabelas envolvidas:** `CONTRATOS` (status inicial/rascunho), `CONTRATO_ITENS`, `PRODUTOS` e `PRECOS_PRODUTO`.
4. **Consulta de Disponibilidade (*Sistema SGCB — Tarefa de Serviço*):**
   * Executa **"Consultar agenda de disponibilidade"**.
   * **Tabelas envolvidas:** `UNIDADES_FISICAS` (verificando `estado_operacional`) e `AGENDA_UNIDADES` (verificando conflitos entre `inicio` e `fim`).
5. **Decisão Exclusiva — *Há unidade livre no período?* (*Sistema SGCB*):**
   * **Não:** O fluxo retorna ao **Atendente** na tarefa **"Oferecer outra data ou produto"**, que ajusta os dados em **"Registrar pedido com produto e período"**.
   * **Sim:** O sistema avança para a reserva e geração documental.
6. **Reserva e Emissão do Contrato (*Sistema SGCB — Tarefa de Serviço*):**
   * Executa **"Reservar unidade e gerar contrato em PDF"**.
   * **Tabelas envolvidas:**
     * `AGENDA_UNIDADES` (cria registro vinculando `unidade_id`, `produto_id` e `contrato_item_id` com status de reserva).
     * `PREFERENCIAS_CONTRATO` e `EMPRESAS` (obtém prefixos, numeração automática, condições gerais e formato do PDF).
     * `CONTRATOS` (salva snapshots `condicoes_gerais_snapshot`, `dados_cliente_snapshot`, `dados_empresa_snapshot`, `dados_entrega_snapshot`).
     * `ARQUIVOS` e `CONTRATO_DOCUMENTOS` (armazena o PDF gerado com controle de `versao` e `tipo`).
7. **Revisão e Assinatura (*Cliente*):** Executa **"Revisar e assinar contrato"**.
8. **Decisão Exclusiva — *Aceitou?* (*Cliente*):**
   * **Não:** O processo termina no evento **"Reserva cancelada"** (atualizando `CONTRATOS.status`, `CONTRATOS.cancelado_em`, `CONTRATOS.motivo_cancelamento` e liberando `AGENDA_UNIDADES`).
   * **Sim:** O fluxo segue para ativação no sistema.
9. **Ativação e Faturamento (*Sistema SGCB — Tarefa de Serviço*):**
   * Executa **"Ativar contrato e gerar parcelas"**.
   * **Tabelas envolvidas:** `CONTRATOS` (atualiza `status`) e `PARCELAS` (gera as parcelas com `numero`, `competencia`, `vencimento` e `valor_original` com base em `CONDICOES_PAGAMENTO`).
10. **Entrega Física (*Pátio*):**
    * Executa **"Entregar container e confirmar no sistema"**.
11. **Atualização de Status de Locação (*Sistema SGCB — Tarefa de Serviço*):**
    * Executa **"Marcar unidade como locada"** e, em seguida, **"Controlar vencimentos e sinalizar atrasos"**.
    * **Tabelas envolvidas:** `UNIDADES_FISICAS` (`estado_operacional`), `AGENDA_UNIDADES` (`status`) e monitoramento sobre `PARCELAS` (`vencimento`).
12. **Recebimento Financeiro (*Financeiro*):**
    * Executa **"Registrar pagamentos recebidos"**.
    * **Tabelas envolvidas:** `PAGAMENTOS` (`parcela_id`, `valor`, `pago_em`, `forma`, `registrado_por`, `comprovante_arquivo_id`) e `ARQUIVOS`.
13. **Uso e Devolução (*Cliente*):** Executa **"Usar e devolver o container"**.
14. **Vistoria de Retorno (*Pátio*):**
    * Executa **"Vistoriar e registrar devolução"**.
    * **Tabelas envolvidas:** `AGENDA_UNIDADES` (`devolvida_em`) e `UNIDADES_FISICAS` (`ultima_vistoria_em`, `observacoes`).
15. **Decisão Exclusiva — *Precisa de manutenção?* (*Pátio*):**
    * **Sim:** O pátio executa **"Registrar e executar manutenção"** (alimentando as tabelas `MANUTENCOES` e `AGENDA_UNIDADES` com `manutencao_id`), e após concluída (`MANUTENCOES.concluida_em`), o **Sistema SGCB** executa **"Liberar unidade para nova locação"**.
    * **Não:** Segue diretamente para o **Sistema SGCB** executar **"Liberar unidade para nova locação"** (`UNIDADES_FISICAS.estado_operacional`).
16. **Verificação de Quitação — Decisão Exclusiva: *Contrato quitado?* (*Sistema SGCB*):**
    * **Não:** Aciona o **Financeiro** na tarefa **"Cobrar pendência do cliente"** (consultando saldo em `PARCELAS` vs `PAGAMENTOS`).
    * **Sim:** Libera o encerramento para o atendente.
17. **Finalização (*Atendente*):**
    * Executa **"Finalizar contrato"** (`CONTRATOS.finalizado_em`, `CONTRATOS.status`), alcançando o evento de fim **"Locação encerrada"**.

### 2.3. O que muda com o sistema
* A disponibilidade é consultada na agenda do sistema (`AGENDA_UNIDADES` / `UNIDADES_FISICAS`), sem ir ao pátio.
* A reserva da unidade e o contrato em PDF (`CONTRATO_DOCUMENTOS` / `ARQUIVOS`) são gerados a partir do pedido.
* Ao ativar o contrato, as parcelas (`PARCELAS`) são geradas e os vencimentos passam a ser acompanhados.
* O status da unidade (`UNIDADES_FISICAS.estado_operacional`: locada, em manutenção, disponível) muda conforme o pátio confirma cada etapa.
* A quitação do contrato (`PARCELAS` x `PAGAMENTOS`) é verificada antes do encerramento (`CONTRATOS.finalizado_em`).

---

## 3. Comparativo entre os Cenários e Premissas

### 3.1. Tabela Comparativa (Com Mapeamento para o DER)

| ETAPA | CENÁRIO ATUAL | CENÁRIO FUTURO COM O SGCB | TABELAS DO DER RELACIONADAS |
| :--- | :--- | :--- | :--- |
| **Pedido do cliente** | Anotado em caderno ou planilha | Registrado no sistema, com o cadastro do cliente | `PESSOAS`, `ENDERECOS_PESSOA`, `CONTRATOS`, `CONTRATO_ITENS` |
| **Disponibilidade** | Conferida no pátio ou por telefone | Consultada automaticamente na agenda | `PRODUTOS`, `UNIDADES_FISICAS`, `AGENDA_UNIDADES` |
| **Contrato** | Montado em papel | Gerado em PDF pelo sistema | `PREFERENCIAS_CONTRATO`, `CONTRATOS`, `CONTRATO_DOCUMENTOS`, `ARQUIVOS` |
| **Saída e devolução** | Anotadas em planilha à parte | Confirmadas pelo pátio no sistema; status atualizado | `UNIDADES_FISICAS`, `AGENDA_UNIDADES`, `AUDITORIA` |
| **Cobrança** | Emitida e conferida à mão | Parcelas geradas e atrasos sinalizados pelo sistema | `CONDICOES_PAGAMENTO`, `PARCELAS`, `PAGAMENTOS`, `ARQUIVOS` |
| **Manutenção** | Combinada informalmente | Registrada no sistema, ligada à unidade | `MANUTENCOES`, `UNIDADES_FISICAS`, `AGENDA_UNIDADES` |
| **Encerramento** | Contrato arquivado em papel | Sistema confere quitação; atendente finaliza | `CONTRATOS`, `PARCELAS`, `PAGAMENTOS`, `AUDITORIA` |

### 3.2. Premissas Usadas no Cenário Atual
*Pontos assumidos para modelar o processo de hoje. Confirmar com a Casas Barreto e ajustar o diagrama se algum for diferente:*
* A Casas Barreto recebe pedidos por telefone ou WhatsApp.
* O controle atual de pedidos e containers é feito em caderno ou planilha.
* Os contratos hoje são feitos em papel.
* Pátio (entrega, vistoria, reparo) e financeiro são funções separadas do atendimento. Se for a mesma pessoa, as lanes se juntam. *(Nota técnica: No DER, essa flexibilidade já é suportada por `CARGOS`, `PERMISSOES`, `CARGO_PERMISSOES` e `USUARIO_PERMISSOES`, permitindo que um único usuário acumule permissões ou que funções sejam segregadas em diferentes cargos).*

---

## 4. Estrutura Completa das Tabelas (DER)

Abaixo está o Diagrama Entidade-Relacionamento (DER) em formato Mermaid que estrutura o banco de dados do SGCB:

```mermaid
erDiagram
    CARGOS {
        BIGINT_UNSIGNED id PK
        VARCHAR_30 codigo UK
        VARCHAR_100 nome
        SMALLINT_UNSIGNED nivel
        VARCHAR_255 descricao
        BOOLEAN ativo
    }
    USUARIOS {
        BIGINT_UNSIGNED id PK
        BIGINT_UNSIGNED cargo_id FK
        VARCHAR_150 nome
        VARCHAR_254 email UK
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
        CHAR_64 token_hash UK
        DATETIME criado_em
        DATETIME expira_em
        DATETIME revogado_em
        BOOLEAN persistente
    }
    RECUPERACOES_SENHA {
        BIGINT_UNSIGNED id PK
        BIGINT_UNSIGNED usuario_id FK
        CHAR_64 token_hash UK
        DATETIME criado_em
        DATETIME expira_em
        DATETIME utilizado_em
    }
    MODULOS {
        BIGINT_UNSIGNED id PK
        VARCHAR_30 codigo UK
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
        VARCHAR_100 nome UK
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
        VARCHAR_14 cpf_cnpj UK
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
        BIGINT_UNSIGNED principal_pessoa_id UK
    }
    EMPRESAS {
        BIGINT_UNSIGNED id PK
        BIGINT_UNSIGNED logo_arquivo_id FK
        BIGINT_UNSIGNED atualizado_por FK
        VARCHAR_200 razao_social
        VARCHAR_200 nome_fantasia
        VARCHAR_14 cnpj UK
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
        VARCHAR_100 nome UK
        BOOLEAN ativo
    }
    PRODUTOS {
        BIGINT_UNSIGNED id PK
        BIGINT_UNSIGNED categoria_id FK
        BIGINT_UNSIGNED fornecedor_id FK
        BIGINT_UNSIGNED criado_por FK
        VARCHAR_40 codigo UK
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
        VARCHAR_50 codigo UK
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
        VARCHAR_50 numero_locacao UK
        VARCHAR_50 numero_contrato UK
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
    UNIDADES_FISICAS o|--o{ AGENDA_UNIDADES : unidade_id
    PRODUTOS ||--o{ AGENDA_UNIDADES : produto_id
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

---

## 5. Análise Técnica do Modelo DER

O modelo de dados apresentado possui um nível de maturidade excelente e adere de forma rigorosa aos requisitos do processo futuro (TO-BE). Abaixo estão os destaques arquiteturais e recomendações técnicas:

### 5.1. Pontos Fortes da Modelagem
1. **Imutabilidade Jurídica com *Snapshots* (`CONTRATOS` e `CONTRATO_ITENS`):**
   * O uso dos campos `condicoes_gerais_snapshot`, `dados_cliente_snapshot`, `dados_empresa_snapshot`, `dados_entrega_snapshot`, `descricao_snapshot` e `valor_unitario_bem_snapshot` evita que alterações cadastrais futuras (ex.: mudança de endereço do cliente ou preço do produto) adulterem o histórico de contratos já emitidos.
2. **Controle Híbrido de Permissões (RBAC + Overrides):**
   * A combinação de `CARGOS` + `CARGO_PERMISSOES` com exceções individuais em `USUARIO_PERMISSOES` (usando a flag `permitido` para conceder ou revogar uma permissão específica do cargo) garante flexibilidade total caso a Casas Barreto una ou separe funções entre Atendimento, Pátio e Financeiro.
3. **Separação entre Produto de Catálogo e Ativo Físico Serializado (`PRODUTOS` vs `UNIDADES_FISICAS`):**
   * Permite orçar por tipo de container (`PRODUTOS` e `PRECOS_PRODUTO` por periodicidade) e controlar individualmente cada container físico (`UNIDADES_FISICAS.codigo`) no pátio, junto com seu histórico de vistorias e manutenções.
4. **Centralização de Disponibilidade (`AGENDA_UNIDADES`):**
   * A tabela `AGENDA_UNIDADES` unifica tanto bloqueios por locação (`contrato_item_id`) quanto bloqueios por reparo (`manutencao_id`), resolvendo diretamente os pontos de dificuldade 2, 4 e 6 do cenário atual.
5. **Gestão Centralizada de Arquivos e Integridade (`ARQUIVOS`):**
   * Armazenar metadados e o hash `sha256` em uma tabela dedicada permite reaproveitar a estrutura para fotos de pessoas, logotipos de empresas, PDFs de contratos (`CONTRATO_DOCUMENTOS`) e comprovantes de pagamento (`PAGAMENTOS`).
6. **Garantia de Endereço Principal Único (`ENDERECOS_PESSOA.principal_pessoa_id UK`):**
   * Excelente solução para SGBDs como MySQL/MariaDB (onde colunas `NULL` não conflitam em índices `UNIQUE`): preencher `principal_pessoa_id = pessoa_id` apenas quando `principal = TRUE` (e `NULL` nos demais) garante via banco de dados que uma pessoa tenha no máximo um endereço principal.

### 5.2. Recomendações de Implementação e Refinamento
1. **Prevenção de Dupla Reserva (*Overbooking*) em `AGENDA_UNIDADES`:**
   * Criar índice composto em `(unidade_id, status, inicio, fim)` para otimizar a consulta da tarefa *"Consultar agenda de disponibilidade"*.
   * Validar via *trigger* ou transação com *lock* (`SELECT ... FOR UPDATE`) para impedir interseção de períodos ativos para o mesmo `unidade_id`.
2. **Redundância Controlada em `AGENDA_UNIDADES.produto_id`:**
   * Como `AGENDA_UNIDADES` possui `produto_id` e também `unidade_id` (que já pertence a um `produto_id`), essa coluna é útil quando a reserva inicial é feita apenas por *tipo de produto* antes do pátio definir qual *unidade física* específica será entregue. Recomenda-se uma *constraint* ou regra de aplicação garantindo que, quando `unidade_id` for preenchido, seu `produto_id` corresponda ao `AGENDA_UNIDADES.produto_id`.
3. **Suporte a Pagamentos Parciais e Estornos (`PARCELAS` e `PAGAMENTOS`):**
   * O relacionamento `1:N` entre `PARCELAS` e `PAGAMENTOS` permite baixas parciais e reenvio de pagamento após um estorno (`estornado_em`). Para facilitar consultas de inadimplência na tarefa *"Controlar vencimentos e sinalizar atrasos"*, recomenda-se criar uma *View* ou coluna calculada/status em `PARCELAS` consolidando o total líquido pago (`SUM(PAGAMENTOS.valor)` onde `estornado_em IS NULL`).
4. **Unicidade em `PERMISSOES`:**
   * Adicionar uma chave única composta `UK (modulo_id, acao)` na tabela `PERMISSOES` para evitar o cadastro duplicado da mesma ação dentro de um mesmo módulo.