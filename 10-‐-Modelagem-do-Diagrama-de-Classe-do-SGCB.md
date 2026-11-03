## 1. Diagrama de Classes — Controle de Acesso e Usuários

O Módulo de Controle de Acesso e Usuários estabelece a fundação de segurança da aplicação, gerindo de forma granular a autenticação, a hierarquia de papéis corporativos (cargos) e as permissões associadas a cada subsistema. Ele garante a integridade operacional por meio do controle de sessões ativas, recuperação segura de credenciais e uma trilha de auditoria detalhada que rastreia todas as transações críticas executadas pelos utilizadores.

```mermaid
---
config:
  layout: elk
  theme: dark
---
erDiagram
    MODULO {
        int idModulo PK
        string codigo
        string nome
        booleano exclusivoAdm
        Permissao_1_N permissoes
        METODO getPermissoes "Permissao[]"
        METODO isExclusivoAdm "booleano"
        METODO getNome "string"
    }
    CARGO {
        int idCargo PK
        string codigo
        string nome
        int nivel
        string descricao
        Permissao_0_N permissoes
        booleano ativo
        METODO cadastrarCargo "booleano"
        METODO adicionarPermissao "permissao: Permissao : void"
        METODO removerPermissao "permissao: Permissao : void"
        METODO possuiPermissao "permissao: Permissao : booleano"
        METODO inativarCargo "void"
    }
    PERMISSAO {
        int idPermissao PK
        Modulo modulo FK
        string acao
        string descricao
        METODO getAcao "string"
        METODO getModulo "Modulo"
    }
    USUARIO {
        int idUsuario PK
        Cargo cargo FK
        string nome
        string email
        string telefone
        string senhaHash
        booleano ativo
        booleano deveAlterarSenha
        datetime ultimoAcesso
        datetime senhaAlteradaEm
        datetime criadoEm
        datetime atualizadoEm
        METODO login "email: string, senha: string : booleano"
        METODO logout "void"
        METODO alterarSenha "senhaAtual: string, novaSenha: string : booleano"
        METODO temPermissao "codigoModulo: string, acao: string : booleano"
        METODO cadastrarUsuario "booleano"
        METODO inativarUsuario "void"
        METODO getNome "string"
    }
    USUARIO_PERMISSAO {
        Usuario usuario FK
        Permissao permissao FK
        booleano permitido
        Usuario alteradoPor FK
        datetime alteradoEm
        METODO conceder "void"
        METODO negar "void"
        METODO isPermitido "booleano"
    }
    SESSAO_USUARIO {
        int idSessao PK
        Usuario usuario FK
        string tokenHash
        booleano persistente
        datetime criadoEm
        datetime expiraEm
        datetime revogadoEm
        METODO iniciarSessao "string"
        METODO isValida "booleano"
        METODO revogar "void"
    }
    RECUPERACAO_SENHA {
        int idRecuperacao PK
        Usuario usuario FK
        string tokenHash
        datetime criadoEm
        datetime expiraEm
        datetime utilizadoEm
        METODO gerarToken "string"
        METODO isValido "booleano"
        METODO marcarComoUtilizado "void"
    }
    AUDITORIA {
        int idAuditoria PK
        Usuario usuario FK
        string entidade
        int registroId
        string acao "CRIAR | ALTERAR | EXCLUIR"
        string detalhes "JSON"
        datetime criadoEm
        METODO registrar "usuario: Usuario, entidade: string, registroId: int, acao: string : void"
        METODO listarPorEntidade "entidade: string : Auditoria[]"
    }

    MODULO ||--|{ PERMISSAO : "contém"
    CARGO }o--o{ PERMISSAO : "concede"
    CARGO ||--o{ USUARIO : "possui"
    PERMISSAO ||--o{ USUARIO_PERMISSAO : "é ajustada em"
    USUARIO ||--o{ USUARIO_PERMISSAO : "tem exceção"
    USUARIO ||--o{ SESSAO_USUARIO : "abre"
    USUARIO ||--o{ RECUPERACAO_SENHA : "solicita"
    USUARIO ||--o{ AUDITORIA : "registra"
```


## 1.1 Módulo de Controle de Acesso e Utilizadores

Este módulo abrange a autenticação, a estrutura hierárquica de papéis, as permissões granulares e o registo de auditoria do sistema.

* **Entidades Principais:**
* `MODULO`: Subsistemas funcionais da aplicação.
* `CARGO`: Papéis corporativos e níveis de acesso dos colaboradores.
* `PERMISSAO`: Operações e ações específicas dentro de cada módulo.
* `USUARIO`: Colaboradores registados com credenciais de acesso.
* `USUARIO_PERMISSAO`: Exceções e customizações individuais de privilégios.
* `SESSAO_USUARIO`: Controle de tokens e sessões ativas.
* `RECUPERACAO_SENHA`: Gestão de tokens temporários para redefinição de palavra-passe.
* `AUDITORIA`: Trilha de registo de transações críticas (Criação, Alteração, Exclusão).

---

## 2. Diagrama de Classes — Gestão de Alocação de Containers

O Módulo Operacional e Financeiro centraliza a essência do negócio de locação de contentores, integrando o cadastro de clientes e fornecedores, a gestão do inventário de unidades físicas e o ciclo completo de contratos. Ele automatiza desde a definição de preços por periodicidade e agendamentos de manutenção até a geração de títulos de contas a receber (parcelas) e baixas financeiras, assegurando total rastreabilidade comercial e operacional.

```mermaid
---
config:
  layout: elk
  theme: dark
---
erDiagram
    CONDICAO_PAGAMENTO {
        int idCondicaoPagamento PK
        string nome
        int diasPrimeiroVencimento
        int intervaloDias
        int numeroParcelasPadrao
        booleano ativo
        METODO cadastrarCondicao "booleano"
        METODO calcularVencimentos "dataBase: date : date[]"
        METODO inativar "void"
    }
    PESSOA {
        int idPessoa PK
        string tipoCadastro
        string tipoPessoa
        string nomeRazaoSocial
        string nomeFantasia
        string email
        string telefone
        Arquivo foto FK
        CondicaoPagamento condicaoPagamento FK
        decimal limiteCredito
        booleano permiteUltrapassarLimite
        EnderecoPessoa_1_N enderecos
        Arquivo_0_N anexos
        booleano ativo
        datetime criadoEm
        datetime atualizadoEm
        METODO cadastrarPessoa "booleano"
        METODO atualizarDados "booleano"
        METODO validarLimiteCredito "valor: decimal : booleano"
        METODO adicionarEndereco "endereco: EnderecoPessoa : void"
        METODO inativarPessoa "void"
    }
    PESSOA_FISICA {
        string cpf
        string rg
        date dataNascimento
        string nacionalidade
        string profissao
        METODO validarCpf "booleano"
        METODO calcularIdade "int"
    }
    PESSOA_JURIDICA {
        string cnpj
        string inscricaoEstadual
        string representanteLegal
        string cpfRepresentante
        METODO validarCnpj "booleano"
        METODO getRepresentante "string"
    }
    ENDERECO_PESSOA {
        int idEndereco PK
        Pessoa pessoa FK
        string tipo
        string descricao
        booleano principal
        string cep
        string rua
        string numero
        string bairro
        string cidade
        string uf
        string complemento
        booleano ativo
        METODO definirComoPrincipal "void"
        METODO formatarEndereco "string"
        METODO inativar "void"
    }
    EMPRESA {
        int idEmpresa PK
        Arquivo logo FK
        string razaoSocial
        string nomeFantasia
        string cnpj
        string email
        string telefone
        string cep
        string rua
        string numero
        string bairro
        string cidade
        string uf
        string complemento
        datetime atualizadoEm
        METODO atualizarDados "booleano"
        METODO alterarLogo "arquivo: Arquivo : void"
        METODO getDadosSnapshot "string (JSON)"
    }
    PREFERENCIAS_CONTRATO {
        Empresa empresa PK, FK
        booleano numeracaoAutomatica
        string prefixoContrato
        int proximoNumeroContrato
        string prefixoLocacao
        int proximoNumeroLocacao
        string condicoesGerais
        string regraVencimento
        int diasAlertaVencimento
        string contagemDiarias
        string moeda
        int casasDecimais
        string formatoPdf
        booleano exibirProdutos
        booleano exibirDiarias
        booleano exibirSubtotais
        booleano exibirTotal
        METODO salvarPreferencias "booleano"
        METODO gerarNumeroContrato "string"
        METODO gerarNumeroLocacao "string"
    }
    ARQUIVO {
        int idArquivo PK
        string nomeOriginal
        string caminhoArmazenamento
        string mimeType
        int tamanhoBytes
        string sha256
        datetime criadoEm
        METODO validarHash "booleano"
        METODO getCaminho "string"
        METODO excluir "booleano"
    }
    CATEGORIA {
        int idCategoria PK
        string nome
        booleano ativo
        METODO cadastrar "booleano"
        METODO editarNome "novoNome: string : void"
        METODO inativar "void"
    }
    PRODUTO {
        int idProduto PK
        Categoria categoria FK
        Pessoa fornecedor FK
        string codigo
        string nome
        string descricao
        decimal valorTotalBem
        int limiteInicial
        int limiteMaximo
        int maximoEstoque
        PrecoProduto_1_N precos
        booleano ativo
        datetime criadoEm
        METODO cadastrarProduto "booleano"
        METODO obterPreco "periodicidade: string : decimal"
        METODO verificarDisponibilidade "int"
        METODO inativarProduto "void"
    }
    PRECO_PRODUTO {
        Produto produto PK, FK
        string periodicidade PK
        decimal valor
        METODO definirValor "novoValor: decimal : void"
        METODO getValor "decimal"
    }
    UNIDADE_FISICA {
        int idUnidade PK
        Produto produto FK
        string codigo
        string estadoOperacional
        string localidade
        datetime ultimaVistoriaEm
        string observacoes
        datetime criadoEm
        METODO alterarEstado "novoEstado: string : void"
        METODO registrarVistoria "void"
        METODO estaDisponivel "booleano"
        METODO alocar "void"
    }
    MANUTENCAO {
        int idManutencao PK
        UnidadeFisica unidade FK
        string tipo
        string prioridade
        string status
        datetime dataPrevista
        datetime iniciadaEm
        datetime concluidaEm
        string responsavelExterno
        string descricao
        decimal custo
        datetime criadoEm
        METODO agendarManutencao "booleano"
        METODO iniciarManutencao "void"
        METODO concluirManutencao "custo: decimal : void"
        METODO cancelarManutencao "void"
    }
    CONTRATO {
        int idContrato PK
        Empresa empresa FK
        Pessoa cliente FK
        EnderecoPessoa enderecoEntrega FK
        CondicaoPagamento condicaoPagamento FK
        string numeroLocacao
        string numeroContrato
        date dataEmissao
        string prazo
        date dataInicio
        date dataFim
        string periodicidade
        string status
        int diaVencimento
        date primeiroVencimento
        int numeroParcelas
        decimal freteDeslocamento
        decimal outrosValores
        decimal caucao
        string observacoes
        string condicoesGeraisSnapshot
        string dadosClienteSnapshot "JSON"
        string dadosEmpresaSnapshot "JSON"
        string dadosEntregaSnapshot "JSON"
        datetime criadoEm
        datetime finalizadoEm
        datetime canceladoEm
        string motivoCancelamento
        METODO emitirContrato "booleano"
        METODO adicionarItem "item: ContratoItem : void"
        METODO calcularValorTotal "decimal"
        METODO gerarParcelas "Parcela[]"
        METODO finalizarContrato "void"
        METODO cancelarContrato "motivo: string : void"
    }
    CONTRATO_DOCUMENTO {
        int idDocumento PK
        Contrato contrato FK
        Arquivo arquivo FK
        int versao
        string tipo
        datetime geradoEm
        METODO gerarDocumento "Arquivo"
        METODO getVersao "int"
    }
    PARCELA {
        int idParcela PK
        Contrato contrato FK
        int numero
        date competencia
        date vencimento
        decimal valorOriginal
        decimal acrescimo
        decimal desconto
        booleano cancelada
        string observacoes
        METODO calcularValorLiquido "decimal"
        METODO registrarPagamento "pagamento: Pagamento : void"
        METODO estaQuitada "booleano"
        METODO cancelarParcela "void"
    }
    CONTRATO_ITEM {
        int idContratoItem PK
        Contrato contrato FK
        Produto produto FK
        string descricaoSnapshot
        decimal valorUnitarioBemSnapshot
        int quantidade
        string periodicidade
        decimal numeroPeriodos
        decimal valorUnitario
        decimal desconto
        decimal outros
        decimal subtotal
        METODO calcularSubtotal "decimal"
        METODO atualizarQuantidade "qtd: int : void"
    }
    PAGAMENTO {
        int idPagamento PK
        Parcela parcela FK
        Arquivo comprovante FK
        decimal valor
        datetime pagoEm
        string forma
        datetime estornadoEm
        string motivoEstorno
        datetime criadoEm
        METODO confirmarPagamento "booleano"
        METODO estornar "motivo: string : void"
        METODO anexarComprovante "arquivo: Arquivo : void"
    }
    AGENDA_UNIDADE {
        int idAgenda PK
        UnidadeFisica unidade FK
        Produto produto FK
        ContratoItem contratoItem FK
        Manutencao manutencao FK
        datetime inicio
        datetime fim
        string status
        datetime devolvidaEm
        METODO reservarPeriodo "booleano"
        METODO registrarDevolucao "void"
        METODO possuiConflito "inicio: datetime, fim: datetime : booleano"
    }

    CONDICAO_PAGAMENTO ||--o{ PESSOA : "define padrão"
    CONDICAO_PAGAMENTO ||--o{ CONTRATO : "aplica em"
    PESSOA ||--o| PESSOA_FISICA : "especializa"
    PESSOA ||--o| PESSOA_JURIDICA : "especializa"
    PESSOA ||--|{ ENDERECO_PESSOA : "possui"
    PESSOA ||--o{ ARQUIVO : "possui anexo / foto"
    PESSOA ||--o{ PRODUTO : "fornece"
    PESSOA ||--o{ CONTRATO : "contrata"
    EMPRESA ||--|| PREFERENCIAS_CONTRATO : "configura"
    EMPRESA o|--o| ARQUIVO : "possui logo"
    EMPRESA ||--o{ CONTRATO : "emite"
    ENDERECO_PESSOA ||--o{ CONTRATO : "entrega em"
    CATEGORIA ||--o{ PRODUTO : "classifica"
    PRODUTO ||--|{ PRECO_PRODUTO : "precifica"
    PRODUTO ||--o{ UNIDADE_FISICA : "possui"
    PRODUTO ||--o{ CONTRATO_ITEM : "compõe"
    PRODUTO ||--o{ AGENDA_UNIDADE : "referencia"
    UNIDADE_FISICA ||--o{ MANUTENCAO : "passa por"
    UNIDADE_FISICA o|--o{ AGENDA_UNIDADE : "é alocada em"
    CONTRATO ||--|{ CONTRATO_ITEM : "contém"
    CONTRATO ||--o{ CONTRATO_DOCUMENTO : "gera"
    CONTRATO ||--|{ PARCELA : "gera"
    CONTRATO_DOCUMENTO ||--|| ARQUIVO : "armazena"
    PARCELA ||--o{ PAGAMENTO : "recebe"
    PAGAMENTO }o--o| ARQUIVO : "comprovante"
    CONTRATO_ITEM o|--o{ AGENDA_UNIDADE : "reserva"
    MANUTENCAO o|--o{ AGENDA_UNIDADE : "bloqueia"
```

## 2.1 Módulo de Gestão de Alocação de Contentores (Operacional e Financeiro)

Este módulo gere todo o ciclo de vida comercial, inventário físico de contentores, ordens de serviço, contratos de locação e contas a receber.

* **Entidades Principais:**
* `CONDICAO_PAGAMENTO`: Políticas comerciais de prazos e parcelamento.
* `PESSOA` (com especializações `PESSOA_FISICA` e `PESSOA_JURIDICA`): Cadastro unificado de clientes e fornecedores.
* `ENDERECO_PESSOA`: Moradas secundárias ou de entrega associadas às pessoas.
* `EMPRESA` e `PREFERENCIAS_CONTRATO`: Dados da locadora e parâmetros contratuais.
* `ARQUIVO`: Repositório central de metadados de documentos e comprovativos.
* `CATEGORIA` e `PRODUTO`: Catálogo de modelos de contentores e respetivos preços (`PRECO_PRODUTO`).
* `UNIDADE_FISICA`: Instâncias individuais de equipamentos identificadas por número de série.
* `MANUTENCAO`: Ordens de serviço preventivas e corretivas.
* `CONTRATO` e `CONTRATO_ITEM`: Acordos comerciais de locação e itens alocados.
* `AGENDA_UNIDADE`: Linha do tempo de ocupação e disponibilidade física dos contentores.
* `CONTRATO_DOCUMENTO`: Minutas e termos legais em formato PDF.
* `PARCELA` e `PAGAMENTO`: Controle de faturas, contas a receber e baixas bancárias.


### 3. Notação utilizada

| Símbolo/termo | Significado | Como interpretar |
|---|---|---|
| `PK` | Chave primária (*Primary Key*) | Identifica unicamente cada registo/objeto. |
| `FK` | Chave estrangeira (*Foreign Key*) | Atributo que referencia uma entidade/classe relacionada. |
| `UK` | Campo único (*Unique*) | O valor não se pode repetir no sistema (ex.: e-mail, CPF/CNPJ, códigos). |
| `1` ou barra | Um | Participação de exatamente um registo naquele lado da associação. |
| `0` ou círculo | Zero / opcionalidade | A participação da entidade pode ser opcional. |
| Pé de galinha | Muitos | Podem existir várias instâncias associadas. |
| `1:N` | Um para muitos | Uma instância da origem relaciona-se com várias do destino. |
| `1:1` | Um para um | Cada instância relaciona-se com no máximo uma do outro lado. |
| `N:N` | Muitos para muitos | Associação múltipla bidirecional entre duas entidades. |
| `—` na coluna Chave | Atributo comum | O campo não é identificador nem restrição única. |

### 4. Tipos de dados utilizados

| Tipo | Descrição / Onde é usado |
|---|---|
| `int` | Números inteiros usados em identificadores (`id`), quantidades, níveis hierárquicos, versões e limites. |
| `string` | Textos em geral (nomes, códigos, e-mails, telefones, descrições, caminhos e dados estruturados em JSON). |
| `booleano` | Valores lógicos de verdadeiro ou falso (`true`/`false`). |
| `decimal` | Valores monetários exatos, limites de crédito e períodos fracionados. |
| `date` / `datetime` | Datas isoladas (`date`) ou registos completos de data e hora (`datetime`). |
| *Referências de Classe* (ex.: `Arquivo`, `Cargo`, `Usuario`, etc.) | Tipos complexos que representam associações e chaves estrangeiras apontando para outras entidades do modelo. |