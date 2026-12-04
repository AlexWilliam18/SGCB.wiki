## 3 - Viabilidade do Projeto

### Viabilidade Operacional

A Viabilidade Operacional avalia as competências técnicas e as ferramentas necessárias para planejar, modelar, desenvolver e manter o **Sistema de Gestão de Locação (Rental Management System — RMS)**.

#### Conhecimentos Necessários

| Área de Conhecimento | Aplicação no Projeto | Etapas em que é Utilizado |
| :--- | :--- | :--- |
| **Desenvolvimento de sistemas Web** | Construção da aplicação SaaS e de suas funcionalidades de locação | Desenvolvimento, Manutenção |
| **Lógica de programação** | Implementação das regras de negócio (cálculo de diárias, multas, disponibilidade de pátio) | Desenvolvimento, Testes |
| **Modelagem de dados** | Estruturação do banco relacional (clientes, equipamentos, contratos, faturas) | Análise, Planejamento |
| **Desenvolvimento de interfaces** | Criação de telas operacionais intuitivas e responsivas (desktop e mobile) | Desenvolvimento |
| **Controle de versão** | Gerenciamento do código-fonte e colaboração simultânea da equipe | Todas as etapas |

#### Ferramentas Utilizadas no Projeto

| Tecnologia / Ferramenta | Conhecimento Necessário | Papel no Projeto |
| :--- | :--- | :--- |
| **VS Code** | Configuração de ambiente, extensões (PHP Intelephense, GitLens, formatadores), depuração (Xdebug) e produtividade. | Ambiente centralizado para escrita e edição do código. |
| **MySQL** | Modelagem relacional, normalização (1FN a 3FN), chaves primárias/estrangeiras, queries SQL (DML/DDL), índices e integridade referencial. | Armazenamento persistente do banco de dados do RMS. |
| **PHP 8.5** | Programação Orientada a Objetos (POO), arquitetura MVC, recursos modernos (tipagem estrita, *readonly*, *match*), PDO com *prepared statements* e sessões. | Lógica do back-end, regras de locação e APIs internas. |
| **Node.js** | JavaScript, lógica de programação, terminal, gerenciamento de pacotes (npm) e renderização headless/HTML-to-PDF. | Conversão de minutas HTML5 para PDF na geração de contratos e recibos. |
| **JavaScript** | Manipulação da DOM, consumo de rotas via Fetch API/AJAX, eventos, máscaras de *input* (CPF/CNPJ, valores) e lógica assíncrona. | Interatividade das telas, cálculo dinâmico de locações e validações em tempo real. |
| **HTML5** | Estruturação semântica de páginas, formulários com atributos nativos, acessibilidade e organização de templates. | Estrutura base das telas e minutas contratuais. |
| **CSS3** | Box model, Flexbox, CSS Grid, *media queries* para responsividade e regras específicas para impressão (`@media print`). | Estilização visual e formatação de documentos para impressão. |
| **Bootstrap** | Sistema de grid responsivo (12 colunas), classes utilitárias e componentes prontos (modais, tabelas, alertas, *cards*). | Padronização visual e adaptação rápida para computadores e dispositivos móveis. |
| **Git & GitHub** | Versionamento (`clone`, `branch`, `commit`, `pull`, `push`, `merge`), resolução de conflitos, *feature branching* e *Pull Requests*. | Controle de versões e integração contínua do código da equipe. |
| **VS Code Live Share** | Uso do VS Code, rede e fluxo colaborativo com Git. | Programação em par (*pair programming*) e depuração em tempo real entre os desenvolvedores. |

---

### Viabilidade Técnica

A Viabilidade Técnica analisa se a pilha tecnológica e a infraestrutura escolhidas são adequadas, escaláveis e sustentáveis para construir e operar o RMS em modelo SaaS.

| Camada / Recurso | Tecnologia | Função no Projeto | Justificativa da Viabilidade |
| :--- | :--- | :--- | :--- |
| **Ambiente de Desenvolvimento** | VS Code | Edição, depuração e escrita centralizada do código-fonte por toda a equipe. | Gratuito, leve, multiplataforma e com ecossistema maduro para PHP, SQL, JS e Git. |
| **Banco de Dados (Persistência)** | MySQL | Armazenamento relacional de clientes, catálogo de equipamentos, contratos, movimentações de pátio e faturamento. | *Open-source*, alta maturidade, suporte nativo a transações seguras (ACID) e baixa latência com PHP. |
| **Back-end (Regras de Negócio)** | PHP 8.5 | Controle de disponibilidade, cálculo de períodos de locação, validação cadastral, faturamento e controle de acesso. | Baixo custo de hospedagem, alto desempenho e tipagem estrita na versão 8.5, reduzindo falhas em produção. |
| **Front-end (Comportamento)** | JavaScript | Interatividade das telas, cálculo instantâneo de orçamentos, máscaras de entrada e filtros sem recarregar a página. | Execução nativa no navegador, dispensando *frameworks* pesados e reduzindo o consumo de banda. |
| **Front-end (Estruturação)** | HTML5 | Estrutura semântica dos formulários de contrato, painéis de pátio e relatórios operacionais. | Padrão universal da web, custo zero e compatibilidade nativa com validações de formulário. |
| **Front-end (Estilização)** | CSS3 | Identidade visual da plataforma e diagramação limpa para impressão de contratos e romaneios (`@media print`). | Suporte nativo nos navegadores, garantindo precisão visual tanto em tela quanto no papel. |
| **Front-end (Framework UI)** | Bootstrap | Aceleração do desenvolvimento com componentes prontos (modais, tabelas, alertas) e design responsivo. | Reduz o tempo de construção de telas e garante usabilidade tanto no escritório quanto na conferência de pátio via celular. |
| **Controle de Versão** | Git & GitHub | Rastreamento de alterações, histórico de versões e sincronização do trabalho simultâneo do time. | Padrão da indústria, seguro, gratuito para repositórios privados e integrado ao VS Code. |

---

### Viabilidade de Cronograma

O horizonte total do projeto compreende **30 meses (2,5 anos)**, divididos entre o desenvolvimento do Produto Mínimo Viável (MVP), o lançamento comercial com expansão funcional e a maturação da carteira de clientes.

#### Fase 1 — Desenvolvimento do MVP (Setembro a Dezembro de 2026)

| Período | Etapa | Atividades Principais |
| :--- | :--- | :--- |
| **Setembro/2026** | Planejamento e Modelagem | Levantamento de requisitos junto a clientes, regras de negócio e modelagem do banco de dados (MySQL). |
| **Outubro/2026** | Base Arquitetural e Contratos | Estruturação do ambiente MVC em PHP 8.5, autenticação e preparação da estrutura de minutas contratuais. |
| **Outubro a Novembro/2026** | Desenvolvimento do MVP | Construção dos módulos essenciais: Cadastro de Clientes, Controle de Equipamentos/Pátio, Orçamentos e Contratos de Locação. |
| **Dezembro/2026** | Testes e Implantação Piloto | Testes integrados, validação de segurança, documentação técnica e implantação da versão inicial para operação comercial. |

**Resultado esperado:** primeira versão funcional do RMS pronta para implantação nos primeiros clientes.

#### Fase 2 — Operação Comercial Ano 1 e Expansão Funcional (Janeiro a Dezembro de 2027)

| Período / Frente | Foco | Atividades Principais |
| :--- | :--- | :--- |
| **Fev a Jun/2027 — Novos Módulos** | Evolução do Produto | Implementação do **Sistema de Agenda Embutido** (controle visual de entregas, retiradas, reservas e manutenções preventivas). |
| **Fev a Jun/2027 — Arquitetura SaaS** | Multi-Tenant | Isolamento seguro de dados e configurações por cliente, permitindo escalar múltiplas empresas na mesma infraestrutura. |
| **Fev a Jun/2027 — Qualidade e Integração** | Performance e Desacoplamento | Otimização de consultas SQL, melhorias de usabilidade mobile e comunicação modular entre contratos, agenda e faturamento. |
| **Jan a Dez/2027 — Tração Comercial** | Aquisição de Clientes | Prospecção regional, implantação presencial assistida e alcance da meta de **50 clientes ativos** ao final do Ano 1. |

**Resultado esperado:** plataforma SaaS consolidada, operando com 50 clientes ativos e receita recorrente previsível.

#### Fase 3 — Escala e Maturação da Operação (Janeiro de 2028 a Fevereiro de 2029)

| Período | Etapa | Atividades Principais |
| :--- | :--- | :--- |
| **Jan/2028 a Fev/2029** | Maturação e Payback | Expansão da base de clientes além dos 50 iniciais, recuperação integral do investimento (CAPEX no 2º trimestre do Ano 2) e evolução contínua de relatórios gerenciais. |

---

### Viabilidade Econômica

#### 1. Premissas do Projeto

| Premissa | Valor Adotado | Observação |
| :--- | :--- | :--- |
| **Duração do Projeto** | 30 meses (2,5 anos) | Compreende desenvolvimento do MVP (4 meses) e 26 meses de operação, validação e maturação |
| **Tamanho da Equipe** | 5 sócios | Desenvolvedores full-stack, prospecção comercial, suporte e implantação presencial |
| **Modelo de Trabalho** | Presencial / Híbrido flexível | Base operacional enxuta em Itapira-SP com visitas comerciais e implantações regionais |
| **Remuneração dos Sócios** | R$ 2.800,00 / mês por sócio | Total de R$ 14.000,00/mês (R$ 168.000,00/ano em pró-labore inicial durante a validação) |
| **Regime Tributário** | Simples Nacional (Anexo III) | Enquadramento garantido pelo Fator R ($\ge 28\%$) para o CNAE 6203-1/00 |
| **Alíquota Efetiva** | 7,01% (média anual) | Progressão entre a 1ª e a 2ª faixa do Anexo III sobre receita bruta de R$ 291,25 mil no Ano 1 |
| **Margem Operacional** | ~8,9% líquida no Ano 1 | Lucro líquido de R$ 26.033,02 no 1º ano operacional; *payback* total do CAPEX no 2º trimestre do Ano 2 |

---

#### 2. Investimento Inicial em Equipamentos e Estrutura (CAPEX)

Dimensionamento enxuto para 5 postos de trabalho simultâneos, ambiente de desenvolvimento e estrutura comercial/suporte.

| Categoria | Item / Especificação | Qtd | Valor Unit. (R$) | Total (R$) |
| :--- | :--- | :---: | :---: | :---: |
| **Equipamentos Principais (TI)** | Notebook Dell/Lenovo Core i7/Ryzen 7, 32GB RAM, SSD 1TB NVMe | 5 | 5.500,00 | 27.500,00 |
| **Equipamentos Principais (TI)** | Monitores 27" Full HD IPS ergonômicos | 5 | 1.050,00 | 5.250,00 |
| **Equipamentos Principais (TI)** | Kits periféricos ergonômicos (teclado, mouse, headset com cancelamento) | 5 | 450,00 | 2.250,00 |
| **Equipamentos Principais (TI)** | No-Break Senoidal Corporativo 2200VA (proteção dos 5 postos e rede) | 1 | 2.400,00 | 2.400,00 |
| **Equipamentos Principais (TI)** | Roteador corporativo Wi-Fi 6 + Switch Gigabit Gerenciável de 8 portas | 1 | 900,00 | 900,00 |
| **Mobiliário e Ergonomia** | Cadeiras ergonômicas certificadas NR-17 | 5 | 850,00 | 4.250,00 |
| **Mobiliário e Ergonomia** | Plataforma de trabalho integrada (ilha para 6 lugares com calha elétrica) | 1 | 3.400,00 | 3.400,00 |
| **Climatização e Infraestrutura** | Ar-condicionado Split Inverter 18.000 BTUs + Instalação técnica | 1 | 3.800,00 | 3.800,00 |
| **Equipamentos de Apoio** | Smartphones corporativos (linhas do Comercial e do Suporte) | 2 | 1.200,00 | 2.400,00 |
| **Copa e Apoio Operacional** | Frigobar, micro-ondas, cafeteira, bebedouro e lixeiras | 1 | 2.500,00 | 2.500,00 |
| **Legalização da Empresa** | Registro JUCESP, taxa municipal Itapira, e-CNPJs e alvará | 1 | 1.800,00 | 1.800,00 |
| **Total do CAPEX Inicial** | | | | **56.450,00** |

---

#### 3. Custos Operacionais Mensais e Anuais (OPEX)

Acomodação de 5 postos em sala comercial de aproximadamente 60 m² a 75 m² em Itapira-SP, com estrutura enxuta para operação comercial regional.

| Categoria | Descrição da Despesa | Custo Mensal (R$) | Custo Anual (R$) |
| :--- | :--- | :---: | :---: |
| **Espaço Físico** | Aluguel de sala comercial ampla (60 m² a 75 m² em Itapira) | 1.800,00 | 21.600,00 |
| **Espaço Físico** | Taxa condominial e manutenção predial | 250,00 | 3.000,00 |
| **Espaço Físico** | IPTU proporcional mensal | 140,00 | 1.680,00 |
| **Contas Básicas** | Energia elétrica (CPFL Santa Cruz — 5 computadores + ar 18k BTUs) | 680,00 | 8.160,00 |
| **Contas Básicas** | Água e esgoto (SAAE Itapira — consumo comercial para 5 pessoas) | 130,00 | 1.560,00 |
| **Telecomunicações** | Internet Fibra Óptica Corporativa (600 Mbps com redundância) | 220,00 | 2.640,00 |
| **Telecomunicações** | Planos móveis corporativos com WhatsApp ilimitado (2 linhas) | 130,00 | 1.560,00 |
| **Serviços Contábeis** | Honorários contábeis (gestão do Simples Nacional e folha da equipe) | 650,00 | 7.800,00 |
| **Infraestrutura em Nuvem** | Servidores (AWS/DigitalOcean), banco MySQL, domínio, e-mails e backups | 950,00 | 11.400,00 |
| **Deslocamento Regional** | Combustível e pedágio (visitas comerciais: Baixa Mogiana e Circuito das Águas) | 1.100,00 | 13.200,00 |
| **Material e Limpeza** | Produtos de limpeza, papel, materiais de escritório e insumos de copa | 250,00 | 3.000,00 |
| **Remuneração da Equipe** | Pró-labore total dos 5 sócios (R$ 2.800,00 cada) | 14.000,00 | 168.000,00 |
| **Total Custos Operacionais** | **OPEX Base (sem impostos sobre notas fiscais)** | **20.400,00** | **244.800,00** |

---

#### 4. Metas Comerciais e Precificação do SaaS (Ano 1 Operacional)

Com 2 sócios dedicados à prospecção comercial e 1 à implantação presencial, a operação projeta fechar **50 clientes ativos** ao final dos primeiros 12 meses de vendas, com precificação competitiva para pequenas e médias empresas do setor:

* **Assinatura mensal recorrente (MRR):** R$ 650,00 por cliente (acesso multiusuário, controle de pátio/equipamentos, agenda e emissão de contratos).
* **Taxa de implantação/setup:** R$ 1.600,00 (cobrada uma única vez na entrada para cobrir migração de cadastros, parametrização de minutas contratuais e treinamento presencial).
* **Meta de clientes:** Crescimento progressivo iniciando com 3 clientes no mês 1 e atingindo 50 clientes ativos no mês 12 (gerando R$ 32.500,00/mês de MRR contratado de saída).

| Mês | Novos Clientes | Clientes Ativos | Rec. Setups (R$) | Rec. Mensal (R$) | Faturamento Bruto (R$) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | 3 | 3 | 4.800,00 | 1.950,00 | 6.750,00 |
| **2** | 4 | 7 | 6.400,00 | 4.550,00 | 10.950,00 |
| **3** | 4 | 11 | 6.400,00 | 7.150,00 | 13.550,00 |
| **4** | 4 | 15 | 6.400,00 | 9.750,00 | 16.150,00 |
| **5** | 5 | 20 | 8.000,00 | 13.000,00 | 21.000,00 |
| **6** | 5 | 25 | 8.000,00 | 16.250,00 | 24.250,00 |
| **7** | 5 | 30 | 8.000,00 | 19.500,00 | 27.500,00 |
| **8** | 5 | 35 | 8.000,00 | 22.750,00 | 30.750,00 |
| **9** | 4 | 39 | 6.400,00 | 25.350,00 | 31.750,00 |
| **10** | 4 | 43 | 6.400,00 | 27.950,00 | 34.350,00 |
| **11** | 4 | 47 | 6.400,00 | 30.550,00 | 36.950,00 |
| **12** | 3 | 50 | 4.800,00 | 32.500,00 | 37.300,00 |
| **Total** | **50** | **50** | **80.000,00** | **211.250,00** | **291.250,00** |

---

#### 5. Cálculo Detalhado de Impostos (Simples Nacional)

A empresa enquadra-se no **CNAE 6203-1/00** (desenvolvimento e licenciamento de programas de computador não customizáveis).

**Validação do Fator R**

A tributação pelo Anexo III exige folha de pagamento/pró-labore $\ge 28\%$ da receita bruta:
* Folha anual da equipe: **R$ 168.000,00**
* Faturamento bruto anual projetado: **R$ 291.250,00**

$$\text{Fator R} = \frac{168.000,00}{291.250,00} = 57,68\%$$

Com Fator R de **57,68%**, a operação permanece enquadrada no Anexo III durante todo o período.

**Apuração Fiscal Progressiva do Ano 1**

Nos primeiros 5 meses, com a receita acumulada dentro da 1ª faixa (até R$ 180.000,00), a alíquota é de 6,00%. A partir do 6º mês, a receita acumulada anualizada ingressa na 2ª faixa do Anexo III (alíquota nominal de 11,20% com parcela a deduzir de R$ 9.360,00), elevando gradualmente a alíquota efetiva:

| Mês | Faturamento Bruto (R$) | Alíquota Efetiva Apurada | Valor do DAS Recolhido (R$) |
| :---: | :---: | :---: | :---: |
| **1** | 6.750,00 | 6,00% | 405,00 |
| **2** | 10.950,00 | 6,00% | 657,00 |
| **3** | 13.550,00 | 6,00% | 813,00 |
| **4** | 16.150,00 | 6,00% | 969,00 |
| **5** | 21.000,00 | 6,00% | 1.260,00 |
| **6** | 24.250,00 | 6,15% | 1.491,38 |
| **7** | 27.500,00 | 6,66% | 1.831,50 |
| **8** | 30.750,00 | 7,06% | 2.169,50 |
| **9** | 31.750,00 | 7,36% | 2.336,80 |
| **10** | 34.350,00 | 7,61% | 2.614,04 |
| **11** | 36.950,00 | 7,82% | 2.889,49 |
| **12** | 37.300,00 | 7,99% | 2.980,27 |
| **Total** | **291.250,00** | **7,01% (média anual)** | **20.416,98** |

---

#### 6. Fluxo de Caixa Mês a Mês (Garantia de Saldo Positivo)

Para sustentar os meses iniciais de aquisição de clientes sem saldo negativo, adota-se um **Capital de Giro Inicial de R$ 50.000,00** (somado ao CAPEX de R$ 56.450,00, totalizando **R$ 106.450,00** de aporte inicial).

| Mês | Rec. Bruta Total (R$) | Impostos DAS (R$) | OPEX Fixo (R$) | Resultado Líquido do Mês (R$) | Saldo Bancário em Caixa (R$) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **0** | — | — | — | — | **50.000,00** *(Aporte Giro)* |
| **1** | 6.750,00 | 405,00 | 20.400,00 | -14.055,00 | **35.945,00** |
| **2** | 10.950,00 | 657,00 | 20.400,00 | -10.107,00 | **25.838,00** |
| **3** | 13.550,00 | 813,00 | 20.400,00 | -7.663,00 | **18.175,00** |
| **4** | 16.150,00 | 969,00 | 20.400,00 | -5.219,00 | **12.956,00** |
| **5** | 21.000,00 | 1.260,00 | 20.400,00 | -660,00 | **12.296,00** *(Ponto Mínimo)* |
| **6** | 24.250,00 | 1.491,38 | 20.400,00 | +2.358,62 | **14.654,62** *(Break-even)* |
| **7** | 27.500,00 | 1.831,50 | 20.400,00 | +5.268,50 | **19.923,12** |
| **8** | 30.750,00 | 2.169,50 | 20.400,00 | +8.180,50 | **28.103,62** |
| **9** | 31.750,00 | 2.336,80 | 20.400,00 | +9.013,20 | **37.116,82** |
| **10** | 34.350,00 | 2.614,04 | 20.400,00 | +11.335,96 | **48.452,78** |
| **11** | 36.950,00 | 2.889,49 | 20.400,00 | +13.660,51 | **62.113,29** |
| **12** | 37.300,00 | 2.980,27 | 20.400,00 | +13.919,73 | **76.033,02** |
| **Total** | **291.250,00** | **20.416,98** | **244.800,00** | **+26.033,02** | **76.033,02** |

* **Ponto de Equilíbrio (*Break-even*):** Alcançado no **Mês 6** (com 25 clientes ativos), quando o faturamento mensal passa a cobrir integralmente os custos fixos e impostos.
* **Segurança de Caixa:** O saldo mínimo ocorre no **Mês 5** (**R$ 12.296,00**), encerrando o 12º mês em **R$ 76.033,02** (recomposição integral dos R$ 50.000,00 de capital de giro somada a **R$ 26.033,02** de lucro líquido acumulado).

---

#### 7. Resumo Executivo e Gastos Totais

##### Indicadores Consolidados do Ano 1

| Indicador Estratégico | Valor / Parâmetro | Detalhamento |
| :--- | :--- | :--- |
| **Perfil da Equipe** | **5 Sócios (R$ 2,8k/mês cada)** | Equipe dedicada ao desenvolvimento do RMS, vendas e implantação presencial. |
| **Investimento em Estrutura (CAPEX)** | **R$ 56.450,00** | 5 notebooks, 5 monitores, ar-condicionado 18k BTUs, no-break 2200VA, móveis e legalização. |
| **Capital de Giro Inicial Requerido** | **R$ 50.000,00** | Reserva que garante caixa positivo durante a curva de aquisição (mínima de R$ 12,3k no Mês 5). |
| **Aporte de Capital Total Inicial** | **R$ 106.450,00** | Montante financeiro total (CAPEX + Capital de Giro) para viabilizar o negócio. |
| **Custo Operacional Mensal (OPEX)** | **R$ 20.400,00 / mês** | Despesas prediais em Itapira, nuvem, deslocamento regional e folha de R$ 14k. |
| **Faturamento Bruto Projetado (Ano 1)** | **R$ 291.250,00** | 50 clientes ativos (R$ 211,25k em mensalidades + R$ 80k em taxas de implantação). |
| **Tributação Total Anual (Simples Nacional)** | **R$ 20.416,98** | Alíquota média anual de 7,01% via Anexo III (Fator R em 57,68%). |
| **Ponto de Equilíbrio (*Break-even*)** | **Mês 6 (25 clientes)** | Momento em que a receita mensal supera todas as despesas operacionais e tributos. |
| **Lucro Líquido do Exercício (Ano 1)** | **R$ 26.033,02** | Resultado líquido após pagamento de pró-labore, despesas fixas e impostos. |
| **Saldo Bancário Final em Conta (Mês 12)** | **R$ 76.033,02** | Recomposição integral do capital de giro inicial + lucro líquido acumulado. |
| **Receita Recorrente Contratada de Saída** | **R$ 32.500,00 / mês** | Base contratual de MRR garantida para o início do Ano 2 (R$ 390 mil/ano em assinaturas). |

##### Resumo dos Gastos Totais

| Categoria de Gasto | Valor Mensal Médio (R$) | Valor Anual Consolidado (R$) | Descrição |
| :--- | :---: | :---: | :--- |
| **Equipe (Pró-labore)** | 14.000,00 | 168.000,00 | 5 sócios com retirada inicial de R$ 2.800,00 cada |
| **Custos Operacionais Fixos** | 6.400,00 | 76.800,00 | Aluguel comercial, energia, água, nuvem, combustível e contabilidade |
| **Subtotal Operacional Fixo (OPEX)** | **20.400,00** | **244.800,00** | Custo fixo recorrente para manter a operação ativa |
| **Impostos (Simples Nacional — DAS)** | 1.701,42 *(média)* | 20.416,98 | Varia de R$ 405,00 (Mês 1) a R$ 2.980,27 (Mês 12) |
| **Total Operacional Corrente (OPEX + Impostos)** | **22.101,42** *(média)* | **265.216,98** | Custo total da operação em andamento |
| **Investimento Inicial (CAPEX)** | Pontual *(Mês 0)* | 56.450,00 | Equipamentos de TI, mobiliário, climatização e abertura da empresa |
| **Desembolso Total Bruto do Ano 1** | — | **321.666,98** | Volume total de desembolsos no primeiro ano (operação + estrutura inicial) |

* **Desembolso Mensal no Início (Mês 1):** **R$ 20.805,00** *(R$ 20.400,00 de custos fixos + R$ 405,00 de DAS).*
* **Desembolso Mensal no Final do 1º Ano (Mês 12):** **R$ 23.380,27** *(R$ 20.400,00 de custos fixos + R$ 2.980,27 de DAS sobre 50 clientes ativos).*