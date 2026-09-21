<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Revisão de Literatura — SGCB — Sistema de Gestão de Containers Barreto</h1>
<p>Documentação dos estudos utilizados como embasamento teórico do projeto, com ficha de cada trabalho, resumo, relevância para o sistema e processo de <em>snowballing</em>.</p>
<blockquote>
<p><strong>Legenda de status</strong></p>

Selo | Significado
-- | --
✅ | Metadados e conteúdo verificados diretamente na fonte
⚠️ | Informação fornecida pela equipe, ainda não confirmada na fonte
❌ | Fonte inacessível — requer ação manual


<h4>Para frente</h4>
<p>Pendente de consulta.</p></body></html><!--EndFragment-->
</body>
</html># Revisão de Literatura — SGCB — Sistema de Gestão de Containers Barreto

Documentação dos estudos utilizados como embasamento teórico do projeto, com ficha de cada trabalho, resumo, relevância para o sistema e processo de *snowballing*.

> **Legenda de status**
>
> | Selo | Significado |
> |---|---|
> | ✅ | Metadados e conteúdo verificados diretamente na fonte |
> | ⚠️ | Informação fornecida pela equipe, ainda não confirmada na fonte |
> | ❌ | Fonte inacessível — requer ação manual |
>
> **Snowballing:** *para trás* (backward) = trabalhos que o artigo **cita** em suas referências. *Para frente* (forward) = trabalhos que **citam** o artigo.

---

## Índice

1. [[Atieh et al. (2016) — Sistema automatizado de gestão de armazém](https://claude.ai/chat/e53e6bfc-0c39-4875-9a36-4d65387f9c68#1-atieh-et-al-2016--sistema-automatizado-de-gest%C3%A3o-de-armaz%C3%A9m)](#1-atieh-et-al-2016--sistema-automatizado-de-gestão-de-armazém)
2. [[Kelana et al. (2024) — Sistema web de locação de ativos](https://claude.ai/chat/e53e6bfc-0c39-4875-9a36-4d65387f9c68#2-kelana-et-al-2024--sistema-web-de-loca%C3%A7%C3%A3o-de-ativos)](#2-kelana-et-al-2024--sistema-web-de-locação-de-ativos)
3. [[Leonardo e Oliveira (2021) — They>Tools: locação de ferramentas](https://claude.ai/chat/e53e6bfc-0c39-4875-9a36-4d65387f9c68#3-leonardo-e-oliveira-2021--theytools-loca%C3%A7%C3%A3o-de-ferramentas)](#3-leonardo-e-oliveira-2021--theytools-locação-de-ferramentas)
4. [[Documento Academia.edu (pendente)](https://claude.ai/chat/e53e6bfc-0c39-4875-9a36-4d65387f9c68#4-documento-academiaedu-pendente)](#4-documento-academiaedu-pendente)
5. [[Oliveira e Barra (2019) — Sistema de informação para microempresas](https://claude.ai/chat/e53e6bfc-0c39-4875-9a36-4d65387f9c68#5-oliveira-e-barra-2019--sistema-de-informa%C3%A7%C3%A3o-para-microempresas)](#5-oliveira-e-barra-2019--sistema-de-informação-para-microempresas)
6. [[Balena (2019) — Sistema web para gestão imobiliária](https://claude.ai/chat/e53e6bfc-0c39-4875-9a36-4d65387f9c68#6-balena-2019--sistema-web-para-gest%C3%A3o-imobili%C3%A1ria)](#6-balena-2019--sistema-web-para-gestão-imobiliária)
7. [[Jiu e Tony (2025) — Aplicação web com controle de estoque em tempo real](https://claude.ai/chat/e53e6bfc-0c39-4875-9a36-4d65387f9c68#7-jiu-e-tony-2025--aplica%C3%A7%C3%A3o-web-com-controle-de-estoque-em-tempo-real)](#7-jiu-e-tony-2025--aplicação-web-com-controle-de-estoque-em-tempo-real)
8. [[Siagian e Suendri (2025) — Periodic Review System em PWA](https://claude.ai/chat/e53e6bfc-0c39-4875-9a36-4d65387f9c68#8-siagian-e-suendri-2025--periodic-review-system-em-pwa)](#8-siagian-e-suendri-2025--periodic-review-system-em-pwa)

---

## 1. Atieh et al. (2016) — Sistema automatizado de gestão de armazém

| Campo | Informação |
|---|---|
| **Título** | Performance Improvement of Inventory Management System Processes by an Automated Warehouse Management System |
| **Autores** | Anas M. Atieh; Hazem Kaylani; Yousef Al-abdallat; Abeer Qaderi; Luma Ghoul; Lina Jaradat; Iman Hdairis |
| **Instituição** | German Jordanian University (Jordânia) |
| **Ano** | 2016 |
| **Publicação** | *Procedia CIRP*, v. 41, p. 568–572 (48th CIRP Conference on Manufacturing Systems) |
| **DOI** | [[10.1016/j.procir.2015.12.122](https://doi.org/10.1016/j.procir.2015.12.122)](https://doi.org/10.1016/j.procir.2015.12.122) |
| **Link** | [[ScienceDirect](https://www.sciencedirect.com/science/article/pii/S2212827115012019)](https://www.sciencedirect.com/science/article/pii/S2212827115012019) |
| **Acesso** | Aberto — CC BY-NC-ND 4.0 |
| **Status** | ✅ |

### Resumo

O estudo trata do armazém de uma operadora de telecomunicações da Jordânia, cujo controle era feito manualmente em planilhas Excel. Os autores primeiro mapearam os processos existentes com BPMN, identificando três fluxos principais (recebimento, ativação por número de série em ordem FIFO e preparação de pedidos). Em seguida, modelaram o banco de dados relacional e, inicialmente pensado como sistema local, o software foi convertido em **aplicação web** com ASP.NET MVC, Entity Framework 6 e SQL Server Express. O sistema passou a registrar número de série, status e localização de cada item, gerando relatórios e eliminando duplicidades em relação ao controle manual.

### Tecnologias

ASP.NET MVC · Entity Framework 6 · SQL Server Express · BPMN (Lucidchart) · código de barras

### Relevância para o SGCB

- Mostra a sequência recomendada: **mapear processos (BPMN) → modelar banco → desenvolver**.
- Cada item tem **identificador único, status e localização** — mesmo princípio necessário para controlar cada contêiner.
- Registra na literatura que cerca de 66% a 70% das implantações de ERP não atingem seus objetivos, argumento para um sistema sob medida em vez de um ERP genérico.
- Stack .NET compatível com o conhecimento da equipe.

### Snowballing

#### Para trás

| Trabalho | Relação com o projeto | Link | Status |
|---|---|---|---|
| ALI, M.; CULLINANE, J. (2014). A Study to Evaluate the Effectiveness of Simulation based Decision Support System in ERP Implementation in SMEs. *Procedia Technology*, 16, 542–552 | Implantação de sistemas de gestão em pequenas e médias empresas | [[Google Acadêmico](https://scholar.google.com/scholar?q=A+Study+to+Evaluate+the+Effectiveness+of+Simulation+based+Decision+Support+System+in+ERP+Implementation+in+SMEs)](https://scholar.google.com/scholar?q=A+Study+to+Evaluate+the+Effectiveness+of+Simulation+based+Decision+Support+System+in+ERP+Implementation+in+SMEs) | ✅ |
| HADDARA, M. (2014). ERP Selection: The SMART Way. *Procedia Technology*, 16, 394–403 | Critérios de seleção de sistema de gestão — útil para justificar desenvolvimento próprio | [[Google Acadêmico](https://scholar.google.com/scholar?q=ERP+Selection%3A+The+SMART+Way+Haddara)](https://scholar.google.com/scholar?q=ERP+Selection%3A+The+SMART+Way+Haddara) | ✅ |
| KILIC, H. S.; ZAIM, S.; DELEN, D. (2015). Selecting "The Best" ERP system for SMEs using a combination of ANP and PROMETHEE methods. *Expert Systems with Applications*, 42(5), 2343–2352 | Seleção de sistemas para PMEs | [[Google Acadêmico](https://scholar.google.com/scholar?q=Selecting+The+Best+ERP+system+for+SMEs+using+a+combination+of+ANP+and+PROMETHEE+methods)](https://scholar.google.com/scholar?q=Selecting+The+Best+ERP+system+for+SMEs+using+a+combination+of+ANP+and+PROMETHEE+methods) | ✅ |

#### Para frente

| Trabalho | Relação com o projeto | Link | Status |
|---|---|---|---|
| MASHAYEKHY, Y. et al. (2022). Impact of Internet of Things (IoT) on Inventory Management: A Literature Survey. *Logistics*, 6(2), 33 | Revisão sistemática que analisa este artigo; útil como modelo de protocolo de revisão | [[DOI 10.3390/logistics6020033](https://doi.org/10.3390/logistics6020033)](https://doi.org/10.3390/logistics6020033) | ✅ |

---

## 2. Kelana et al. (2024) — Sistema web de locação de ativos

| Campo | Informação |
|---|---|
| **Título** | Development of a Web-Based Asset Rental Information System in the Inland Water and Ferries Transport Polytechnic of Palembang |
| **Autores** | Sri Kelana; Sri Kartini; Raden Muhamad Firzatullah; Desti Yuvita Sari |
| **Ano** | 2024 |
| **Publicação** | *Proceedings of IWPOSPA-T&E 2023*, Advances in Engineering Research, v. 236, p. 31–45. Atlantis Press |
| **DOI** | [[10.2991/978-94-6463-484-6_4](https://doi.org/10.2991/978-94-6463-484-6_4)](https://doi.org/10.2991/978-94-6463-484-6_4) |
| **Link** | [[Atlantis Press](https://www.atlantis-press.com/proceedings/iwpospa-te-23/126003309)](https://www.atlantis-press.com/proceedings/iwpospa-te-23/126003309) · [[PDF](https://www.atlantis-press.com/article/126003309.pdf)](https://www.atlantis-press.com/article/126003309.pdf) |
| **Acesso** | Aberto — CC BY-NC 4.0 |
| **Status** | ✅ |

### Resumo

Kelana et al. (2024) desenvolveram, pelo método cascata, um sistema de informação web para a locação de ativos de um politécnico público indonésio, substituindo um processo manual em papel que gerava perda de dados e relatórios imprecisos. O sistema contempla catálogo de ativos, formulário de locação, cálculo de tarifa, integração com pagamento e dashboard gerencial, e foi aprovado em todos os cinco casos de teste funcional de caixa-preta aplicados.

### Tecnologias

PHP · MySQL · XAMPP · Rational Rose (UML) · Dreamweaver MX 2004

### Relevância para o SGCB

- Caracteriza bem o problema do controle manual de locação (caderno, papel, dados dispersos).
- Modelo de dados com entidades de ativo, usuário, locação, transação e reclamação — base de comparação para o DER do SGCB.
- Quatro atores (cliente, administrador, provedor de pagamento, gestão).

### Snowballing

#### Para trás

| Trabalho | Relação com o projeto | Status |
|---|---|---|
| PUTRI, N. A.; AMALIYAH, A. (2023). Rancang Bangun Sistem Reservasi Ruang Rapat Berbasis Website. *IKRAITH-Teknologi*, 7(2), 22–34 | **Alta** — reserva por período (disponibilidade) | ✅ |
| SURYANI, D.; LINDA, M. J.; YUWAN, J. Analisis Dan Perancangan Sistem Informasi Manajemen Aset Tetap Pada PT. Metis Teknologi Corporindo. *JUST IT*, 9(1), 81–91 | Média-alta — gestão de ativos fixos | ✅ |
| SARI, D. Y. Analysis of Car Rental Information System at CV. BCD. *Jurnal Mantik*, 6(3) | Alta — locação de veículos | ✅ |
| NASUTION, N.; HASAN, M. A. (2017). Aplikasi Sistem Informasi Penyewaan Fasilitas Di Universitas Lancang Kuning Berbasis Online. *INOVTEK Polbeng — Seri Informatika*, 2(2), 198–204 | **Alta** — locação online de instalações | ✅ |
| GEMINO, A. et al. (2009). Systems Analysis and Design Research: Past, Present and Future. *AMCIS 2009 Proceedings*, 88 | Alta — justificativa do uso de casos de uso | ✅ |

#### Para frente

Nenhum trabalho que cite este artigo foi localizado até a data da coleta.

---

## 3. Leonardo e Oliveira (2021) — They>Tools: locação de ferramentas

| Campo | Informação |
|---|---|
| **Título** | They>Tools: locação de ferramentas |
| **Autores** | Ester André do Nascimento Leonardo; Jefferson Teixeira de Oliveira |
| **Orientadora** | Profa. Vilma Cardoso dos Santos |
| **Ano** | 2021 |
| **Tipo** | Trabalho de Conclusão de Curso — Técnico em Desenvolvimento de Sistemas (AMS), Etec Zona Leste, Centro Paula Souza |
| **Link** | [[Repositório RIC-CPS](https://ric.cps.sp.gov.br/handle/123456789/10617)](https://ric.cps.sp.gov.br/handle/123456789/10617) |
| **Acesso** | Aberto |
| **Status** | ✅ |

### Resumo

O trabalho desenvolve um website para locação de ferramentas da construção civil na cidade de São Paulo, no qual qualquer usuário pode atuar como locador ou locatário (pessoa física ou jurídica). Os autores fizeram um estudo comparativo de três sites de locação existentes (Casa do Construtor, Locfer e Locação de Ferramentas), constatando que nenhum oferecia avaliação pós-locação. O sistema inclui busca por região e categoria, chat entre locador e locatário, histórico de locações e contrato, com regras de negócio documentadas (cadastro único por CPF/CNPJ, bloqueio de locação quando a ferramenta não está disponível no estoque).

### Tecnologias

Vue.js · BootstrapVue · SASS · PHP (Lumen/Laravel) · MySQL · Scrum · UML (Lucidchart) · Figma

### Relevância para o SGCB

- **Análise comparativa de concorrentes** é um bom modelo para o levantamento de requisitos.
- Regra de negócio explícita de **impedir locação de item indisponível**.
- Estimativa de custo por **Pontos de Função** — referência para a seção de custos do projeto.
- Mesmo contexto institucional (Centro Paula Souza) e stack PHP/MySQL.

### Snowballing

#### Para trás

| Trabalho | Relação com o projeto | Link | Status |
|---|---|---|---|
| PEREIRA, G. H.; LONGEN, J. V. D. P.; RYBA, A. (2018). Aplicação de Economia Colaborativa em Equipamentos de Construção. *Anais do 1º Simpósio de Transportes do Paraná (STPR)*, p. 23–30. UFPR | **Alta** — aponta a locação de equipamentos como área carente de inovação na construção civil | [[PDF (p. 23)](http://www.stpr.ufpr.br/portal/wp-content/uploads/2021/02/Anais-STPR-2018-v2.pdf#page=23)](http://www.stpr.ufpr.br/portal/wp-content/uploads/2021/02/Anais-STPR-2018-v2.pdf#page=23) | ✅ |
| A Aplicação do QFD no Desenvolvimento de Software: Um Estudo de Caso. *Revista Produção* ([SciELO](https://www.scielo.br/j/prod/a/tYTdfkT7gDKJKQK4nm6xfCt/?format=pdf&lang=pt)) | Média — técnica para traduzir necessidades do cliente em requisitos | [SciELO](https://www.scielo.br/j/prod/a/tYTdfkT7gDKJKQK4nm6xfCt/?format=pdf&lang=pt) | ✅ |

#### Para frente

Nenhum trabalho que cite este TCC foi localizado até a data da coleta.

---

## 4. Documento Academia.edu (pendente)

| Campo | Informação |
|---|---|
| **Link** | [[academia.edu/download/33772667/53350.pdf](https://www.academia.edu/download/33772667/53350.pdf)](https://www.academia.edu/download/33772667/53350.pdf) |
| **Título** | _a preencher_ |
| **Autores** | _a preencher_ |
| **Ano** | _a preencher_ |
| **Publicação** | _a preencher_ |
| **DOI** | _a preencher_ |
| **Status** | ❌ |

### Resumo

_a preencher_

### Snowballing

#### Para trás

_a preencher_

#### Para frente

_a preencher_

---

## 5. Oliveira e Barra (2019) — Sistema de informação para microempresas

| Campo | Informação |
|---|---|
| **Título** | Sistema de Informação para Automação de Processos Administrativos na Gestão de Microempresas |
| **Autores** | James Carlos Santana de Oliveira; Victor Alexandre Barra |
| **Instituição** | Fatec Tatuí |
| **Ano** | 2019 |
| **Publicação** | 8ª Jornada Científica e Tecnológica da Fatec de Botucatu (JORNACITEC), 29 out. a 1 nov. 2019, Botucatu — SP |
| **Link** | [[PDF](http://www.jornacitec.fatecbt.edu.br/index.php/VIIIJTC/VIIIJTC/paper/viewFile/1751/2590)](http://www.jornacitec.fatecbt.edu.br/index.php/VIIIJTC/VIIIJTC/paper/viewFile/1751/2590) |
| **Acesso** | Aberto |
| **Status** | ✅ |

### Resumo

O artigo parte do diagnóstico de que, na maioria das microempresas, cadastros de clientes e fornecedores, vendas e fluxo de caixa ainda são registrados em papel, o que deixa as informações sujeitas a erros, extravio e deterioração. Por meio de pesquisa bibliográfica, os autores revisam a evolução dos sistemas de gestão (BOMP, PICS, COPICS, MRP, MRP II, ERP, SAD e BI) e os conceitos de requisitos funcionais e não funcionais. Em seguida, comparam dois softwares de gestão em nuvem disponíveis no mercado (SIGE Cloud e VHSYS), que apresentam funções semelhantes e se diferenciam principalmente na emissão de nota fiscal. O trabalho conclui com um quadro comparativo entre o controle tradicional e o controle com software, apontando ganhos de integração entre setores, controle constante de estoque, agilidade e segurança da informação.

### Tecnologias

Não se aplica — trabalho teórico, sem desenvolvimento de sistema. Softwares analisados: SIGE Cloud e VHSYS (SaaS).

### Relevância para o SGCB

- Descreve o mesmo ponto de partida da Casas Barreto: **processos administrativos manuais e vulneráveis à perda de dados**.
- O **quadro "controle tradicional × controle com software"** serve de base para a justificativa do projeto.
- A comparação de soluções prontas ajuda a fundamentar a decisão de **desenvolver um sistema próprio** em vez de adotar um SaaS genérico de gestão, que não trata locação e disponibilidade de ativos.
- Revisa a distinção entre requisitos funcionais e não funcionais, útil para a seção de requisitos.

### Snowballing

#### Para trás

| Trabalho | Relação com o projeto | Link | Status |
|---|---|---|---|
| LOPES, C. B.; DA SILVA, R. H.; ROCHA, W. A. (2014). Sistemas de produção MRP & MRP II. *[REGRAD](http://www.revista.univem.edu.br/index.php/REGRAD/article/view/440) — Revista Eletrônica de Graduação do UNIVEM*, 6(1) | Evolução dos sistemas integrados de gestão até o ERP | [REGRAD](http://www.revista.univem.edu.br/index.php/REGRAD/article/view/440) | ✅ |
| RICCIO, E. L. (2001). *Efeitos da Tecnologia de Informação na Contabilidade: estudo de casos de implementação de sistemas empresariais integrados — ERP*. FEA/USP | Estudos de caso de implantação de sistemas integrados | [[Google Acadêmico](https://scholar.google.com/scholar?q=Efeitos+da+Tecnologia+de+Informa%C3%A7%C3%A3o+na+Contabilidade+Riccio)](https://scholar.google.com/scholar?q=Efeitos+da+Tecnologia+de+Informa%C3%A7%C3%A3o+na+Contabilidade+Riccio) | ✅ |
| TAVARES, R. (2008). *Proposta de um sistema de apoio à decisão para controle e gerenciamento agrícola em usinas de açúcar e álcool*. Tese (Doutorado) — USP | Sistema de apoio à decisão aplicado a controle operacional | [[Google Acadêmico](https://scholar.google.com/scholar?q=Proposta+de+um+sistema+de+apoio+%C3%A0+decis%C3%A3o+para+controle+e+gerenciamento+agr%C3%ADcola+em+usinas+de+a%C3%A7%C3%BAcar+e+%C3%A1lcool)](https://scholar.google.com/scholar?q=Proposta+de+um+sistema+de+apoio+%C3%A0+decis%C3%A3o+para+controle+e+gerenciamento+agr%C3%ADcola+em+usinas+de+a%C3%A7%C3%BAcar+e+%C3%A1lcool) | ✅ |

#### Para frente

| Trabalho | Relação com o projeto | Link | Status |
|---|---|---|---|
| Uso de sistemas ERP para a automação de processos administrativos no setor de reformas de máquinas de mineração (Revista Visão — UNIARP) | Aplicação de sistema de gestão na automação de processos administrativos | [[Artigo](https://www.periodicos.uniarp.edu.br/index.php/visao/article/view/3841/1896)](https://www.periodicos.uniarp.edu.br/index.php/visao/article/view/3841/1896) | ⚠️ |

---

## 6. Balena (2019) — Sistema web para gestão imobiliária

| Campo | Informação |
|---|---|
| **Título** | Sistema web para gestão imobiliária |
| **Autor** | Vomislei Mateus Balena |
| **Orientador** | Prof. Vinicius Pegorini |
| **Ano** | 2019 |
| **Tipo** | Trabalho de Conclusão de Curso — Tecnologia em Análise e Desenvolvimento de Sistemas, UTFPR, Câmpus Pato Branco |
| **Link** | [[PDF — Repositório UTFPR](https://repositorio.utfpr.edu.br/jspui/bitstream/1/24608/5/PB_COADS_2019_1_04.pdf)](https://repositorio.utfpr.edu.br/jspui/bitstream/1/24608/5/PB_COADS_2019_1_04.pdf) |
| **Acesso** | Aberto |
| **Status** | ✅ |

### Resumo

O trabalho desenvolve um sistema web para imobiliárias que centraliza clientes, imóveis, negociações de venda e locação e controle financeiro, além de um site público de consulta de imóveis disponíveis. Ao finalizar uma negociação de locação, o sistema gera automaticamente as parcelas de contas a pagar e a receber e inativa o imóvel para novas negociações. O acesso é controlado por perfis de permissão, e o levantamento de requisitos foi feito com base em sites de concorrentes e entrevistas com funcionários do ramo.

### Tecnologias

Angular · PrimeNG · Java · Spring Boot · Spring Security (OAuth2) · Spring Data JPA · PostgreSQL · API REST

### Relevância para o SGCB

- **O mais próximo do SGCB em regras de negócio:** negociação de locação vinculada ao ativo, com mudança de status do ativo ao finalizar.
- **Geração automática de parcelas** a partir do contrato — referência direta para o módulo de faturamento.
- **Controle de acesso por perfil** (RBAC) com permissões de criar, editar e remover por módulo.
- O autor observa que o modelo é adaptável a outros negócios de locação, como locadoras de veículos.

### Snowballing

#### Para trás

| Trabalho | Relação com o projeto | Link | Status |
|---|---|---|---|
| CASTELEYN, S.; GARRIGÓS, I.; MAZÓN, J.-N. (2014). Ten years of rich internet applications: a systematic mapping study, and beyond. *ACM Transactions on the Web*, 8(3), art. 18 | Fundamentação das aplicações web ricas (SPA) usadas no front-end | [[PDF](https://core.ac.uk/download/pdf/32324020.pdf)](https://core.ac.uk/download/pdf/32324020.pdf) | ✅ |
| FIELDING, R. T. (2000). *Architectural Styles and the Design of Network-based Software Architectures*. Tese (Doutorado) — University of California, Irvine | Tese que define o estilo REST, base da API do sistema | [[Online](https://www.ics.uci.edu/~fielding/pubs/dissertation/top.htm)](https://www.ics.uci.edu/~fielding/pubs/dissertation/top.htm) | ✅ |

#### Para frente

| Trabalho | Relação com o projeto | Link | Status |
|---|---|---|---|
| Protótipo de uma plataforma web para locação de imóveis (UFPA) | Plataforma web de locação | [[PDF](https://bdm.ufpa.br/server/api/core/bitstreams/7de3003c-c785-4b2a-ba28-098b5c7f30a4/content)](https://bdm.ufpa.br/server/api/core/bitstreams/7de3003c-c785-4b2a-ba28-098b5c7f30a4/content) | ⚠️ |

---

## 7. Jiu e Tony (2025) — Aplicação web com controle de estoque em tempo real

| Campo | Informação |
|---|---|
| **Título** | Design of an Online Sales Application with Real-Time Stock Control Features |
| **Autores** | Andres Malvin Jiu; Tony Tony |
| **Instituição** | Faculty of Information Technology, Tarumanagara University (Indonésia) |
| **Ano** | 2025 |
| **Publicação** | *Iota Journal* (ASCEE), v. 5, n. 4 |
| **DOI** | [[10.31763/iota.v5i4.1055](https://doi.org/10.31763/iota.v5i4.1055)](https://doi.org/10.31763/iota.v5i4.1055) |
| **Link** | [[Artigo](https://pubs.ascee.org/index.php/iota/article/view/1055)](https://pubs.ascee.org/index.php/iota/article/view/1055) |
| **Acesso** | Aberto — CC BY-SA 4.0 |
| **Status** | ✅ |

### Resumo

O estudo parte de uma microempresa de produtos personalizados que registrava estoque e pedidos manualmente, o que atrasava a reposição e a produção e dificultava saber a disponibilidade real dos itens. Os autores desenvolveram, pelo modelo cascata, uma aplicação web com loja virtual e painel administrativo, na qual cada transação atualiza automaticamente o estoque no banco de dados e o sistema emite alertas quando a quantidade atinge um limite mínimo definido. A modelagem usou UML (casos de uso, atividades, sequência e classes), com o estoque mantido em tabela própria, separada do cadastro de produtos, e uma tabela de notificações para os alertas. Os testes envolveram teste unitário, de integração e de aceitação, além de avaliação de usabilidade pelo questionário SUS com 30 respondentes.

### Tecnologias

PHP · Laravel (MVC, Blade, migrations) · HTML · Tailwind CSS · JavaScript · Laragon · UML

### Relevância para o SGCB

- **Atualização automática da disponibilidade a partir das transações**, sem lançamento manual — no SGCB, cada contrato de locação e devolução deve alterar a disponibilidade do contêiner.
- **Estoque separado do cadastro do produto**, com data da última atualização e histórico — mesmo princípio de separar o cadastro do contêiner dos seus eventos de movimentação.
- **Alertas automáticos por limite** — adaptável para avisar quando restarem poucos contêineres disponíveis de um tipo ou quando uma locação estiver vencendo.
- **Dashboard administrativo** com indicadores e notificações.
- Stack Laravel compatível com o conhecimento da equipe em PHP.
- Avaliação de usabilidade com **SUS**, método replicável na validação do SGCB.

### Snowballing

#### Para trás

| Trabalho | Relação com o projeto | Link | Status |
|---|---|---|---|
| LUKAS, K.; ARISANDI, D.; BENG, J. T. (2024). Perancangan Aplikasi Promosi dan Penjualan Produk Berbasis Website pada Toko Baju Wearsarey. *Jurnal Ilmu Komputer dan Sistem Informasi*, 12(1), 1–5 | Aplicação web com gestão de estoque integrada | [[ResearchGate](https://www.researchgate.net/publication/391254673_PERANCANGAN_APLIKASI_PROMOSI_DAN_PENJUALAN_PRODUK_BERBASIS_WEBSITE_PADA_TOKO_BAJU_WEARSAREY)](https://www.researchgate.net/publication/391254673_PERANCANGAN_APLIKASI_PROMOSI_DAN_PENJUALAN_PRODUK_BERBASIS_WEBSITE_PADA_TOKO_BAJU_WEARSAREY) | ✅ |
| IGNATIUS S., M. et al. (2025). Smart Canteen Management System with Real Time – Order Handling with Load Balancing. *Research Square* (preprint) | Processamento de pedidos em tempo real | [[ResearchGate](https://www.researchgate.net/publication/398321209_Smart_Canteen_Management_System_with_Real_Time_-_Order_Handling_with_Load_Balancing)](https://www.researchgate.net/publication/398321209_Smart_Canteen_Management_System_with_Real_Time_-_Order_Handling_with_Load_Balancing) · [[DOI 10.21203/rs.3.rs-8268462/v1](https://doi.org/10.21203/rs.3.rs-8268462/v1)](https://doi.org/10.21203/rs.3.rs-8268462/v1) | ✅ |
| WIDIYANTO, D. (2022). Perancangan Sistem Informasi Manajemen Inventori Berbasis Web (Studi Kasus: SMK YPT Purworejo). *Jurnal Ekonomi dan Teknik Informatika*, 10(1), 23–31 | Sistema web de gestão de inventário | [[Google Acadêmico](https://scholar.google.com/scholar?q=Perancangan+Sistem+Informasi+Manajemen+Inventori+Berbasis+Web+SMK+YPT+Purworejo)](https://scholar.google.com/scholar?q=Perancangan+Sistem+Informasi+Manajemen+Inventori+Berbasis+Web+SMK+YPT+Purworejo) | ✅ |

#### Para frente

Nenhum trabalho que cite este artigo foi localizado até a data da coleta.

---

## 8. Siagian e Suendri (2025) — Periodic Review System em PWA

| Campo | Informação |
|---|---|
| **Título** | Applying the Periodic Review System Method in Progressive Web Apps for E-Commerce Inventory Management |
| **Autores** | Andika Fadilla Siagian; Suendri Suendri |
| **Instituição** | Universitas Islam Negeri Sumatera Utara (Indonésia) |
| **Ano** | 2025 |
| **Publicação** | *Journal of Information Systems and Informatics*, v. 7, n. 2, p. 1758–1775 (SINTA 2, DOAJ) |
| **DOI** | [[10.51519/journalisi.v7i2.1117](https://doi.org/10.51519/journalisi.v7i2.1117)](https://doi.org/10.51519/journalisi.v7i2.1117) |
| **Link** | [[Artigo](https://journal-isi.org/index.php/isi/article/view/1117)](https://journal-isi.org/index.php/isi/article/view/1117) · [[PDF](https://journal-isi.org/index.php/isi/article/download/1117/574/)](https://journal-isi.org/index.php/isi/article/download/1117/574/) |
| **Acesso** | Aberto — CC BY 4.0 |
| **Status** | ✅ |

### Resumo

O estudo propõe um sistema web de gestão de pedidos para uma loja de materiais de construção, desenvolvido como Progressive Web App (PWA) com Next.js, para resolver atrasos de entrega, imprecisão no controle de estoque e falta de transparência. O método Periodic Review System calcula o ponto de reposição com base na demanda real e no estoque de segurança. O desenvolvimento seguiu o modelo cascata, com coleta de dados por observação, entrevistas semiestruturadas e revisão de literatura; os testes indicaram maior acurácia de estoque, acesso offline e bom desempenho.

### Tecnologias

Next.js · Progressive Web App (PWA) · modelo cascata

### Relevância para o SGCB

- **PWA com acesso offline** é diretamente útil para registrar entradas e saídas de contêineres no pátio, onde a conexão pode ser instável.
- Método de levantamento (observação + entrevista semiestruturada) replicável com a Casas Barreto.

### Snowballing

#### Para trás

| Trabalho | Relação com o projeto | Link | Status |
|---|---|---|---|
| ALIM, I. F. H.; ISNANTO, R. R. (2023). Design of Inventory Management Information System Using Periodic Review Method. *E3S Web of Conferences*, 448, 02010 | Sistema de informação de estoque com o mesmo método | [[DOI 10.1051/e3sconf/202344802010](https://doi.org/10.1051/e3sconf/202344802010)](https://doi.org/10.1051/e3sconf/202344802010) · [[Página UNDIP](https://scholar.undip.ac.id/en/publications/design-of-inventory-management-information-system-using-periodic-/)](https://scholar.undip.ac.id/en/publications/design-of-inventory-management-information-system-using-periodic-/) | ✅ |
| KHOLIL, M. (2022). Inventory Control of Vegetable Oil Products Using Continuous Review System (Q) Approach and Periodic Review System (P) Methods in Retail Companies: A Case Study of Indonesia. *International Journal of Science and Academic Research*, 2(4), 11–16 | Base teórica dos métodos de revisão de estoque (Q e P) | [[DOI 10.54756/ijsar.2022.v2.i4.2](https://doi.org/10.54756/ijsar.2022.v2.i4.2)](https://doi.org/10.54756/ijsar.2022.v2.i4.2) | ✅ |
| MUAWWAL, A. (2024). The Implementation of PWA (Progressive Web App) Technology in Enhancing Website Performance & Mobile Accessibility. *Buletin Pos dan Telekomunikasi*, 22(1), 25–36 | Fundamenta a escolha de PWA | [[DOI 10.17933/bpostel.v22i1.395](https://doi.org/10.17933/bpostel.v22i1.395)](https://doi.org/10.17933/bpostel.v22i1.395) | ✅ |

#### Para frente
 
Pendente de consulta.
 
---
 
## 9. Yang et al. (2022) — Política ótima de racionamento de capacidade para locação de contêineres
 
| Campo | Informação |
|---|---|
| **Título** | Optimal Capacity Rationing Policy for a Container Leasing System with Multiple Kinds of Customers and Substitutable Containers |
| **Autores** | Xufeng Yang; Juliang Zhang; Wen Jiao; Hong Yan |
| **Instituição** | Beijing Jiaotong University (China); University of Exeter Business School (Reino Unido); Zhejiang Shuren University (China) |
| **Ano** | 2022 (publicado online em 19 mai. 2022); versão impressa: 2023 |
| **Publicação** | *Management Science*, v. 69, n. 3, p. 1468–1485 |
| **DOI** | [10.1287/mnsc.2022.4425](https://doi.org/10.1287/mnsc.2022.4425) |
| **Link** | [pubsonline.informs.org](https://pubsonline.informs.org/doi/epdf/10.1287/mnsc.2022.4425) (acesso institucional/pago) · [PDF gratuito — repositório da University of Exeter](https://ore.exeter.ac.uk/repository/bitstream/10871/129685/1/mnsc.2022.4425.pdf) |
| **Acesso** | Restrito na Informs (assinatura); cópia de acesso aberto disponível no repositório institucional da Universidade de Exeter |
| **Status** | ✅ |
 
### Resumo
 
Os autores estudam uma empresa de locação de contêineres que possui dois tipos de unidade — elementar e premium —, substituíveis apenas no sentido descendente (um contêiner premium pode atender quem pediu um elementar, mas não o contrário), atendendo três perfis de cliente: clientes contratuais que preferem contêineres elementares, clientes contratuais que exigem contêineres premium e clientes avulsos, que aceitam qualquer um dos dois tipos. O problema é modelado como um Processo de Decisão de Markov, e os autores provam que a política ótima de alocação de capacidade tem estrutura de limiares — de racionamento, de substituição e de prioridade —, todos dependentes de quantos contêineres de cada tipo já estão locados no momento da decisão. Testes numéricos com dados de uma locadora real em Tianjin (China) e de relatórios do setor (Drewry) mostram que permitir a substituição eleva a receita entre 3% e 8% em relação a gerir os dois tipos separadamente, e que a política ótima supera tanto uma política "míope" (alocar sempre que possível) em 3% a 12% quanto uma política de alocação aleatória em 3% a 8%.
 
### Abordagem metodológica
 
Pesquisa Operacional / Processo de Decisão de Markov (MDP) — não há desenvolvimento de software; é um modelo matemático de gestão de capacidade e precificação, publicado em periódico de primeira linha da área (Management Science, INFORMS).
 
### Relevância para o SGCB
 
- É o estudo mais diretamente aplicável a contêineres localizado em toda a revisão: mesma distinção elementar/premium, mesmos três perfis de cliente (contratual x avulso) e mesmo problema central — decidir se aceita, recusa ou substitui um pedido conforme a disponibilidade de cada tipo.
- Confirma, com dados reais, que permitir substituição entre tipos de contêiner aumenta a receita — argumento direto para o SGCB permitir que um contêiner de categoria superior atenda um pedido de categoria inferior quando não há unidade exata disponível (nunca o contrário).
- Mostra que uma política de alocação "míope" (entregar o contêiner assim que alguém pede, sem considerar clientes futuros) perde receita significativa frente a uma política que raciona a capacidade — argumento acadêmico para o SGCB registrar a categoria/prioridade do cliente, e não apenas "primeiro que pediu, primeiro que leva".
- Confirma que contêineres de categoria superior têm custo de manutenção/armazenagem maior que os elementares, alinhado a outros artigos já revisados sobre grau de conservação e custo de pátio.
- **Ressalva de escopo:** o modelo matemático completo (MDP com limiares dependentes do estado) é uma sofisticação de pesquisa operacional, não uma funcionalidade a implementar literalmente no SGCB nesta fase — a Casas Barreto não precisa calcular limiares ótimos por programação dinâmica. O valor do artigo é conceitual: fundamenta, com o periódico mais bem avaliado de toda a revisão, a lógica de aceitar/recusar/substituir pedidos e de tratar contêineres de tipos diferentes como recurso escasso e substituível.
### Snowballing
 
#### Para trás
 
| Trabalho | Relação com o projeto | Link | Status |
|---|---|---|---|
| GANS, N.; SAVIN, S. (2007). Pricing and capacity rationing for rentals with uncertain durations. *Management Science*, 53(3), 390–407 | Base direta do modelo: racionamento de capacidade em locação com duração incerta, generalizada neste artigo para dois tipos substituíveis | [Google Acadêmico](https://scholar.google.com/scholar?q=Pricing+and+capacity+rationing+for+rentals+with+uncertain+durations) | ✅ |
| MILLER, B. L. (1969). A queueing reward system with several customer classes. *Management Science*, 16(3), 234–245 | Trabalho seminal sobre controle de admissão por classe de cliente | [Google Acadêmico](https://scholar.google.com/scholar?q=A+queueing+reward+system+with+several+customer+classes+Miller) | ✅ |
| SAVIN, S. V.; COHEN, M. A.; GANS, N.; KATALAN, Z. (2005). Capacity management in rental businesses with two customer bases. *Operations Research*, 53(4), 617–631 | Gestão de capacidade de locação com duas bases de clientes — análogo direto de ECC/PCC | [Google Acadêmico](https://scholar.google.com/scholar?q=Capacity+management+in+rental+businesses+with+two+customer+bases) | ✅ |
| BENIGNO, S.; GUERRIERO, F.; MIGLIONICO, G. (2012). A revenue management approach to address a truck rental problem. *Journal of the Operational Research Society*, 63(10), 1421–1433 | Locação de caminhões (ativo pesado), análogo direto ao contêiner | [Google Acadêmico](https://scholar.google.com/scholar?q=A+revenue+management+approach+to+address+a+truck+rental+problem) | ✅ |
| RAO, U. S.; SWAMINATHAN, J. M.; ZHANG, J. (2004). Multi-product inventory planning with downward substitution, stochastic demand and setup costs. *IIE Transactions*, 36(1), 59–71 | Substituição descendente entre produtos — mesma lógica elementar/premium do SGCB | [Google Acadêmico](https://scholar.google.com/scholar?q=Multi-product+inventory+planning+with+downward+substitution+stochastic+demand+and+setup+costs) | ✅ |
| JIAO, W.; YAN, H.; PANG, K. W. (2016). Nonlinear pricing for stochastic container leasing system. *Transportation Research Part B: Methodological*, 89, 1–18 | Precificação de locação de contêineres pelo mesmo grupo de pesquisa | [DOI 10.1016/j.trb.2016.05.001](https://doi.org/10.1016/j.trb.2016.05.001) | ✅ |
 
#### Para frente
 
| Trabalho | Relação com o projeto | Link | Status |
|---|---|---|---|
| PARK, J.; MOON, I. (2025). Rental pricing and empty container repositioning strategy for a one-way container rental service. *Ocean & Coastal Management*, v. 267, art. 107684 | Já identificado em rodada anterior desta revisão como o único estudo recente específico sobre locação de contêineres; confirmado aqui como citante direto | [Google Acadêmico](https://scholar.google.com/scholar?q=Rental+pricing+and+empty+container+repositioning+strategy+for+a+one-way+container+rental+service) | ✅ |
| YANG, X.; JIAO, W.; ZHANG, J.; YAN, H. (2022). Capacity management for a leasing system with different equipment and batch demands. *Production and Operations Management*, 31(7), 3004–3020 | Artigo companheiro dos mesmos autores, generaliza o modelo para pedidos em lote | [IDEAS/RePEc](https://ideas.repec.org/a/bla/popmgt/v31y2022i7p3004-3020.html) | ✅ |
| Artigo em *Quality Technology & Quantitative Management* (12 jan. 2026) e artigo em *IISE Transactions*, v. 57, n. 10 (15 out. 2024) | Citações registradas na própria página do periódico; títulos não confirmados nesta consulta | [Lista de citações — pubsonline.informs.org](https://pubsonline.informs.org/doi/suppl/10.1287/mnsc.2022.4425) | ⚠️ |
 
---
 
## 10. Aini e Mulyono (2022) — Sistema web de locação de equipamentos pesados (PT. Akta Trisad)
 
| Campo | Informação |
|---|---|
| **Título** | Sistem Informasi Penyewaan Alat Berat Berbasis Web Pada PT. Akta Trisad |
| **Autores** | Syarifah Aini; Herry Mulyono |
| **Instituição** | Pascasarjana, Magister Sistem Informasi, Universitas Dinamika Bangsa, Jambi |
| **Ano** | 2022 |
| **Publicação** | *Jurnal Manajemen Sistem Informasi*, v. 7, n. 2, p. 248–260. ISSN 2528-0082 |
| **DOI** | [10.33998/jurnalmanajemensisteminformasi.2022.7.2.1244](https://doi.org/10.33998/jurnalmanajemensisteminformasi.2022.7.2.1244) |
| **Link** | [ejournal.unama.ac.id](https://ejournal.unama.ac.id/index.php/jurnalmsi/article/view/1061) |
| **Acesso** | Aberto |
| **Status** | ✅ |
 
### Resumo
 
A PT. Akta Trisad é uma empresa de locação de equipamentos pesados (23 unidades, entre escavadeiras, tratores, rolos compactadores e outros) que registrava clientes e transações em Word e Excel, sem integração com banco de dados — o que causava locações duplicadas do mesmo equipamento, dificuldade de busca de dados e divulgação apenas boca a boca. O contato para locação era feito só por telefone, sem visibilidade de disponibilidade, o que agravava o problema de reservas duplicadas. Os autores desenvolveram, pelo método de prototipação, um sistema web com três atores (administrador, visitante e cliente), modelado com diagrama de casos de uso, diagrama de atividades e diagrama de classes. O protótipo cobre cadastro de equipamentos, cadastro e login de clientes, processo de locação online com envio de comprovante de pagamento e contrato assinado, confirmação de status da transação pelo administrador e um módulo de monitoramento que mostra onde cada equipamento está durante a locação.
 
### Tecnologias
 
PHP · MySQL · Prototipação · UML (caso de uso, atividade, classe)
 
### Relevância para o SGCB
 
- Documenta com precisão o risco central do SGCB: **locação duplicada do mesmo ativo por falta de visibilidade de disponibilidade em tempo real**.
- O **módulo de monitoramento** (mostrar onde o equipamento está e os dados de quem está com ele) é diretamente aplicável ao rastreamento de localização dos contêineres da Casas Barreto.
- O fluxo de **contrato assinado + comprovante de pagamento** enviados pelo cliente antes da confirmação da locação é um modelo de processo replicável para o módulo de contratos do SGCB.
- Estrutura de três atores e uso de **status de transação** é compatível com o modelo de eventos recomendado para o SGCB.
**Ressalva:** rigor moderado — trabalho de mestrado profissional publicado em periódico regional, sem teste de usabilidade ou validação formal reportada; usar como referência de processo e de problema, não como evidência de eficácia.
 
### Snowballing
 
#### Para trás
 
| Trabalho | Relação com o projeto | Status |
|---|---|---|
| WIRASTA, W.; FEBRIANSYAH, I. (2014). Perancangan Sistem Informasi Penyewaan Alat-Alat Pesta Berbasis Web Di Narda Pesta. *Jurnal Sistem Informasi*. Jakarta: STMIK LPKIA | Sistema web de locação de equipamentos (festas) — mesmo domínio de locação de ativos físicos | ✅ |
| SETIAWATI, D. N.; MADDEPPUNGENG, A. Analisis Produktivitas Alat Berat Pada Proyek Pembangunan Pabrik Krakatau Posco Zone IV Di Cilegon | Produtividade de equipamentos pesados em obra — contexto de uso do ativo locado | ✅ |
 
> As demais referências da lista formal do artigo são livros-texto de sistemas de informação (Laudon & Laudon, Pressman, Kendall & Kendall, Marakas & O'Brien, Anggraeni & Irviani) e trabalhos sobre usabilidade e sistemas de biblioteca sem relação direta com locação — não entram no snowballing.
>
> Dois trabalhos citados no corpo do texto (seção "Penelitian Sejenis") não aparecem na lista formal de referências do artigo — falha do próprio trabalho, já observada em outros artigos desta revisão. Registrados aqui por completude, sem tratá-los como snowballing formal: SEPTIANI, M.; AFNI, N.; ANDHARSAPUTRI, R. L. (2019), *Perancangan Sistem Informasi Penyewaan Alat Berat*; e ISKANDAR, F.; ASTRI, L. Y.; KISBIANTY, D. (2017), *Perancangan Aplikasi Penyewaan Alat Berat berbasis Web pada PT. Indotruck Citra Pramata Jambi*.
 
#### Para frente
 
| Trabalho | Relação com o projeto | Link | Status |
|---|---|---|---|
| Trabalho de conclusão de curso, Universitas Pelita Bangsa | Cita "Pt & Trisad, 2022" ao descrever trabalhos relacionados sobre locação de veículos | [PDF](https://repository.pelitabangsa.ac.id/165/9/Jurnal.pdf) | ✅ |
| Trabalho de conclusão de curso, Universitas Islam As-Syafi'iyah | Cita explicitamente "Aini & Mulyono (2022)" ao destacar a importância da divulgação rápida e precisa da disponibilidade de equipamentos | [PDF](https://repo.unias.ac.id/files/2025/3526/bab-i.pdf) | ✅ |
 