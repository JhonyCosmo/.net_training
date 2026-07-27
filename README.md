# Análise Técnica & Ementa Integrada de Treinamento: Ecossistema Comercial & Fiscal .NET

> [!IMPORTANT]
> **OBJETIVO DO TREINAMENTO**
> Documento de capacitação e nivelamento técnico para engenheiros de software e analistas de sustentação responsáveis pelo ecossistema **Softshop Frente de Loja (PDV)** e **Meu Fiscal (Saneamento & Inteligência Fiscal)**. A ementa aborda conceitos globais e transversais de engenharia de software em .NET, capacitando a equipe a evoluir e dar manutenção em ambos os projetos de forma integrada.

---

## 1. Diagnóstico e Arquitetura Global do Ecossistema

O ecossistema comercial é composto por duas aplicações complementares de alta relevância operacional:

* **Frente de Loja & Cozinha (PDV App / SoftcomChefApp)**: Solução de Ponto de Venda de alta criticidade operando em modelo **Offline-First** para Varejo e Food Service (comanda, KDS, TEF, emissão SEFAZ/SAT e integração com delivery).
* **Saneador & Auditor Fiscal (Meu Fiscal)**: Aplicação Desktop moderna focada em auditoria, parametrização e saneamento tributário de cadastros de mercadorias (NCM, CEST, CST, PIS/COFINS, ICMS e regras fiscais) com inteligência tributária externa.

```mermaid
graph TD
    subgraph UI & Camada de Apresentação
        A[Softshop PDV - WinForms / VB.NET] -->|Vendas / Operação de Caixa| B[DataManager & DB Local]
        C[SoftcomChefApp - Avalonia UI / C#] -->|KDS Cozinha / Delivery| B
        D[Meu Fiscal Desktop - Avalonia UI / C#] -->|Auditoria & Saneamento| E[EF Core 8 / DbContext]
    end

    subgraph Serviços, Regras & Persistência
        B -->|Vendas Pendentes| F[Sincronizador Cloud]
        E -->|Atualização Tributária| B
        E -->|PostgreSQL / SQL Server / MySQL| G[(Bancos de Dados Corporativos)]
    end

    subgraph Integrações Externas & Hardware
        A -->|PinPad / Cartão| H[TEFManager - SiTef/Cappta/Stone]
        A -->|Impressão Cupom| I[PrintManager - EscPos / Spooler]
        A -->|Transmissão XML| J[SEFAZ / SAT - NFC-e / NF-e]
        D -->|Consulta Fiscal API / Resiliência HTTP| K[Serviço de Inteligência Fiscal - iMendes]
        C -->|Webhooks / Polling| L[Plataformas Delivery - 99Food / iFood]
    end
```

---

### 1.1. Matriz Transversal de Tecnologias e Frameworks

| Domínio / Tecnologia | Projetos Impactados | Conceitos Chave & Componentes Envolvidos |
| :--- | :--- | :--- |
| **Plataforma & Engenharia** | PDV / Meu Fiscal | **Fundamentos de POO**, **Princípios SOLID**, **Clean Code**, Coexistência do **.NET Framework 4.x** com **.NET 8.0**, compilação SDK-style. |
| **Frameworks de UI** | PDV / ChefApp / Meu Fiscal | WinForms (event-driven legacy com Code-Behind) e **Avalonia UI 11** (XAML cross-platform, Fluent theme, Styles, Templates). |
| **Padrões de Apresentação** | ChefApp / Meu Fiscal | Code-Behind (eventos diretos no WinForms) vs. MVVM (Model-View-ViewModel), Programação Reativa (**ReactiveUI**), `System.Reactive` (Rx) e `CommunityToolkit.Mvvm`. |
| **Acesso a Dados & ORM** | PDV / Meu Fiscal | **ORM Moderno com Entity Framework Core 8** (SQL Server, PostgreSQL, MySQL) vs. **ORM Proprietário Legado DataManager** (`ControleFactory<T>`, Access + SQL Server). |
| **APIs HTTP & Resiliência** | Meu Fiscal / ChefApp | Consumo de Web Services REST, `HttpClientFactory`, **Conceitos de Resiliência HTTP** (Retry, Circuit Breaker, Backoff), Bearer Auth, **Vinculação de Dispositivos SoftcomShop API v2**. |
| **Async & Threading UI** | PDV / ChefApp / Meu Fiscal | Programação assíncrona (`async`/`await`), `Task`, `CancellationToken`, prevenção de deadlocks (`.Result`/`.Wait()`), `SynchronizationContext`. |
| **Automação Comercial & Native** | PDV | Integração TEF (SiTef, Cappta, Stone), impressão térmica ESC/POS e P/Invoke com DLLs nativas C/C++ em **x86**. |
| **Arquitetura & DevOps** | Meu Fiscal / PDV | Clean Architecture, Dependency Injection, MSBuild, Azure Pipelines CI/CD, Instaladores MSI (`.vdproj`). |
| **Engenharia & Emissão Fiscal** | PDV / Meu Fiscal | NFC-e / NF-e / SAT, schemas XSD, SEFAZ XML, A1/A3 e Auditoria Tributária (NCM, CEST, CST, CSOSN, ICMS, PIS/COFINS). |

---

## 2. Ementa Integrada do Treinamento (Conceitos Globais)

* **Público-Alvo**: Engenheiros de Software (C# / VB.NET / Avalonia / WinForms), Arquitetos, Analistas de QA e Especialistas de Sustentação N3.
* **Periodicidade & Horário**: Aulas ministradas exclusivamente aos **SÁBADOS**.
* **Duração dos Encontros**: Sessões com **tamanho máximo de 4 horas por Sábado** (organizadas em módulos práticos de 4h).
* **Pré-requisitos**: Conhecimento básico em C# ou VB.NET e lógica de programação.

---

### Módulo 1: Fundamentos de Engenharia, POO, SOLID, Clean Code & Arquitetura .NET (4h) `GLOBAL`

#### Objetivos de Aprendizagem
- Dominar os pilares fundamentais da Programação Orientada a Objetos (POO), os princípios SOLID e as boas práticas de Clean Code como base para todo o ecossistema.
- Compreender a evolução técnica do runtime .NET (.NET Framework 4.x ao .NET 8+) e os padrões de arquitetura de software modernos e legados.

#### Tópicos Teóricos & Práticos
1. **Fundamentos de POO, SOLID & Clean Code (Código Limpo)**:
   - **Pilares da POO**: Abstração, Encapsulamento, Herança, Polimorfismo e uso correto de Interfaces vs. Classes Abstratas em C# / VB.NET.
   - **Princípios SOLID**:
     - **S** (Single Responsibility Principle): Responsabilidade única por classe/módulo.
     - **O** (Open/Closed Principle): Aberto para extensão, fechado para modificação.
     - **L** (Liskov Substitution Principle): Subtipos substituíveis por seus tipos base.
     - **I** (Interface Segregation Principle): Interfaces específicas e enxutas.
     - **D** (Dependency Inversion Principle): Depender de abstrações, não de implementações concretas.
   - **Boas Práticas de Clean Code**: Nomenclatura expressiva e reveladora de intenção, métodos pequenos e focados, eliminação de duplicidade (DRY), tratamento limpo de exceções e técnicas de refatoração contínua sem quebrar contratos existentes.
2. **Evolução do Runtime .NET e Raciocínio de Migração**:
   - Diferenças fundamentais entre .NET Framework 4.x (Mono/CLR legado) e .NET 8.0 (Modern Cross-Platform CLR).
   - Gerenciamento de dependências e coexistência de projetos no mesmo ecossistema.
3. **Desenvolvimento com Windows Forms & Code-Behind**:
   - Arquitetura de Formulários WinForms (`Form`, `Control`), manipulação de eventos de UI (`Click`, `KeyDown`, `TextChanged`) e gerenciamento de estado direto na tela via Code-Behind.
   - Padrões de código legado e identificação de forte acoplamento entre UI e regras de negócio.
4. **Inversão de Controle & Injeção de Dependência (IoC/DI)**:
   - Container nativo `Microsoft.Extensions.DependencyInjection`.
   - Ciclos de vida de serviços: `Transient`, `Scoped` e `Singleton`.
5. **Padrões de Projeto (Design Patterns) Essenciais**:
   - Repository, Unit of Work, Factory Pattern (`ControleFactory<T>`), Strategy Pattern para regras fiscais e DTOs.

> [!TIP]
> **EXERCÍCIO PRÁTICO 1**: Criar uma **Tela de Vendas legada utilizando Windows Forms (WinForms)** estruturada com **Code-Behind** (`Form` com manipuladores de eventos diretos), aplicando os conceitos de POO e Clean Code para organizar o código visual, a inserção de produtos, cálculo de subototais/descontos e validações antes de evoluir o sistema para arquiteturas mais avançadas nas aulas seguintes.

---

### Módulo 2: Interfaces Desktop — WinForms, Avalonia UI & Programação Reativa (4h) `GLOBAL`

#### Objetivos de Aprendizagem
- Evoluir da arquitetura legada com Code-Behind para o desenvolvimento desktop moderno com Avalonia UI 11.
- Dominar o padrão MVVM (Model-View-ViewModel) e a Programação Reativa aplicada a UIs Desktop.

#### Tópicos Teóricos & Práticos
1. **Migração do Code-Behind para o Padrão MVVM**:
   - Comparativo prático entre a manipulação direta de UI em WinForms vs. desacoplamento reativo com MVVM.
2. **Desenvolvimento Desktop Moderno com Avalonia UI 11**:
   - Sintaxe XAML, Layout Controls (`Grid`, `StackPanel`, `DockPanel`), Styles, ControlTemplates e Temas Fluent.
   - Data Binding em Avalonia: Compiled Bindings (`x:DataType`), Value Converters e DataTemplates dinâmicos.
3. **O Padrão MVVM (Model-View-ViewModel)**:
   - Desacoplamento total entre View (XAML) e ViewModel (Lógica de Apresentação).
   - Comandos (`ICommand` / `RelayCommand`) e Notificação de Propriedades (`INotifyPropertyChanged`).
4. **Programação Reativa na UI com ReactiveUI**:
   - Fundamentos do framework **ReactiveUI**: `ReactiveObject`, `ReactiveCommand`, `this.RaiseAndSetIfChanged`.
   - Propriedades derivadas reativas com `ObservableAsPropertyHelper` e fluxos de dados com `System.Reactive` (Rx.NET).

> [!IMPORTANT]
> **EXERCÍCIO PRÁTICO 2**: Criar uma **Tela de Vendas moderna** (View/ViewModel em Avalonia UI) utilizando **ReactiveUI**, evoluindo a versão legada do Módulo 1 para o padrão MVVM com busca reativa e filtrada de produtos em tempo real à medida que o operador digita na caixa de texto (com debounce e throttling via Rx).

---

### Módulo 3: Persistência de Dados, ORMs e Estratégias Offline-First (4h) `GLOBAL`

#### Objetivos de Aprendizagem
- Compreender a estratégia **Offline-First** para aplicações Desktop de missão crítica.
- Dominar o ORM moderno com **Entity Framework Core 8** e conhecer a arquitetura do **ORM Legado Proprietário DataManager**.

#### Tópicos Teóricos & Práticos
1. **Conceito e Estratégia Offline-First**:
   - Operação resiliente sem conexão com a internet, persistência local imediata e sincronização assíncrona com a nuvem/retaguarda.
   - Controle de estados de sincronização (flags de status `VendaLog = False`, tabelas de controle de lote e filas locais).
2. **ORM Moderno com Entity Framework Core 8**:
   - Arquitetura do `DbContext`, mapeamento de entidades via Fluent API e Data Annotations.
   - Gerenciamento de Migrações (`ef migrations`), controle de esquemas e atualização de bancos de dados.
   - Consultas de alta performance com LINQ (`AsNoTracking`, `Include`, projections com `Select`).
3. **Estratégia Multi-Database Engine no EF Core 8**:
   - Abstração do EF Core para suporte simultâneo a SQL Server (`Microsoft.EntityFrameworkCore.SqlServer`), PostgreSQL (`Npgsql`) e MySQL (`Pomelo`).
4. **Estudo de Caso & Análise de Legado — O ORM Proprietário DataManager**:
   - **Nome Oficial & Escopo**: **DataManager** (`Softshop.DataManager`, `ControleFactory<T>`, `ControleBase`).
   - **Contexto Histórico & Motivação**: Criado internamente pela empresa no passado devido à ausência de ORMs comerciais que oferecessem suporte nativo, simultâneo e transparente para **Microsoft Access (.mdb/.accdb)** e **SQL Server (.mdf/SQL)**.
   - **Arquitetura Interna**: Padrão Factory (`ControleFactory<T>.GetLocal()`), `StringConexaoFactory` e operações CRUD diretas (`.Inserir()`, `.Atualizar()`, `.Deletar()`, `.BuscarTodos()`).
   - **Convivência e Manutenção**: Mapeamento de onde o **DataManager** ainda é utilizado em produção no PDV e diretrizes de convivência harmônica durante a migração para o EF Core 8.

> [!TIP]
> **EXERCÍCIO PRÁTICO 3**: 
> 1. Mapear as entidades de domínio da **Tela de Vendas** (`Pedido`, `ItemPedido` e `LogAuditoria`) no **EF Core 8**, criar a Migration e executar a persistência transacional completa da venda (`BeginTransactionAsync`).
> 2. **Estudo Comparativo Prático de Legado**: Manipular os mesmos registros utilizando o ORM legado **DataManager** (`ControleFactory<Pedido>.GetLocal()`), comparando o modelo de persistência direta via ADO.NET contra o Change Tracking do EF Core 8.

---

### Módulo 4: Comunicação HTTP, APIs REST, Resiliência & Autenticação de Dispositivos (4h) `GLOBAL`

#### Objetivos de Aprendizagem
- Consumir APIs REST e Web Services externos seguindo as melhores práticas de gerenciamento de conexões e autenticação via Bearer Token.
- Dominar os **conceitos puramente arquiteturais de Resiliência HTTP** e o **fluxo de vinculação/autenticação de dispositivos** no ecossistema SoftcomShop.

#### Tópicos Teóricos & Práticos
1. **Consumo Profissional de Web APIs REST**:
   - Arquitetura Client/Server em APIs RESTful, cabeçalhos HTTP (`Api-Version: v2`), Autenticação Bearer Token (`Authorization: Bearer <token>`) e conversão de payloads JSON.
   - Uso correto de `HttpClient` e prevenção de exaustão de sockets via `IHttpClientFactory`.
2. **Dinâmica de Autenticação & Vinculação de Dispositivos (SoftcomShop API v2)**:
   - Entendendo a dinâmica de pairing/vinculação de dispositivos no ecossistema SoftcomShop.
   - Endpoint de Vincular Dispositivo (`/api/v2/configuracao/dispositivo/vincular`): Troca de parâmetros de dispositivo (`client_id`, `client_secret`, `device_id`, `device_name`).
   - Fluxo de autenticação, geração do Bearer Token e tratamento do ciclo de vida dos tokens de acesso (`401 - Access Token expired`).
3. **Conceitos de Resiliência HTTP & Tolerância a Falhas**:
   - Compreendendo os **conceitos de resiliência** de forma agnóstica a bibliotecas específicas:
     - **Retry Pattern**: Tentativas automáticas com estratégia de Backoff Exponencial para falhas transitórias de rede.
     - **Circuit Breaker**: Interrupção temporária de chamadas para endpoints instáveis evitando sobrecarga no servidor.
     - **Timeout, Fallback e Rate Limiting**: Definição de limites de tempo e estratégias de contingência.
   - Implementação de handlers customizados em C# (`DelegatingHandler`) para encapsular lógicas de resiliência.
4. **Estudo de Caso Prático — Integrando a API do TheMovieDB & SoftcomShop REST API v2**:
   - Configuração de requisições autenticadas usando Bearer Token e cabeçalho `Api-Version: v2`.
   - Navegação por endpoints REST (pesquisa, detalhes, listagem de clientes/produtos), deserialização para DTOs e mapeamento para o banco local.

> [!TIP]
> **EXERCÍCIO PRÁTICO 4**: 
> 1. Configurar o consumo de APIs HTTP REST utilizando `IHttpClientFactory` para integração com a API do **TheMovieDB** e/ou a **API v2 do SoftcomShop** (OpenAPI 3.0).
> 2. Implementar a **dinâmica de vinculação e autenticação de dispositivo** (`/api/v2/configuracao/dispositivo/vincular`) obtendo o `client_id` / `client_secret` e gerando o `Bearer` token de autorização.
> 3. Aplicar conceitualmente a **resiliência HTTP** (tratamento de falhas transitórias com Retry e Backoff Exponencial via `DelegatingHandler` ou controle de tentativas) na consulta de recursos (ex: `/api/v2/clientes/clientes` ou `/api/v2/produtos/produtos`), efetuando a deserialização e a persistência local dos dados no banco de dados via EF Core 8.

---

### Módulo 5: Programação Concorrente, Assíncrona & Threading de UI (4h) `GLOBAL`

#### Objetivos de Aprendizagem
- Dominar a programação assíncrona em C# (`async`/`await`) e o gerenciamento de threads como pré-requisito indispensável para operações não-bloqueantes.
- Garantir a responsividade da interface gráfica evitando o travamento da Thread de UI (UI Thread blocking).

#### Tópicos Teóricos & Práticos
1. **Fundamentos da Programação Assíncrona em .NET**:
   - Entendendo `async`, `await`, `Task`, `Task<T>` e `ValueTask`.
   - Cancelamento cooperativo de tarefas com `CancellationToken` e `CancellationTokenSource`.
   - Perigos do antipadrão `.Result` e `.Wait()` (risco real de Deadlock em UIs Desktop).
2. **Gerenciamento de Thread de UI (UI Thread vs. Background Threads)**:
   - Papel do `SynchronizationContext` no Windows Forms e Avalonia UI.
   - Atualização segura da interface a partir de threads secundárias (`Dispatcher.UIThread.InvokeAsync` em Avalonia / `Control.Invoke` em WinForms).
3. **Processamento Assíncrono em Background**:
   - Uso de `BackgroundWorker` em código legado e `Task.Run` / Workers periódicos em código moderno.
4. **Comunicação Desacoplada por Eventos / Mensagens**:
   - Padrão Event Aggregator / Message Bus com `WeakReferenceMessenger` (do CommunityToolkit) para comunicação entre componentes sem acoplamento de memória.

> [!IMPORTANT]
> **EXERCÍCIO PRÁTICO 5**: Identificar e corrigir um travamento de UI causado por bloqueio síncrono (`.Result`), convertendo a chamada para `async`/`await` com suporte a cancelamento por `CancellationToken`.

---

### Módulo 6: Automação Comercial — Hardware, TEF & Drivers de Impressão (4h) `PDV / GLOBAL`

#### Objetivos de Aprendizagem
- Compreender a integração do ecossistema de PDV com dispositivos periféricos de automação comercial.
- Dominar a comunicação com PinPads (TEF), impressoras térmicas e chamadas a DLLs nativas via P/Invoke.

#### Tópicos Teóricos & Práticos
1. **Transferência Eletrônica de Fundos (TEF)**:
   - Arquitetura da integração TEF em frentes de caixa.
   - Provedores TEF: SiTef (CliSiTef), Cappta, Stone, PayGo.
   - Fluxo de mensagens da transação: Solicitação de Pagamento → Interação no PinPad (Senha/Contactless) → Confirmação (NVK/CNF) ou Desfazimento (ATN).
   - Modalidade Troca de Arquivos (`IntPos.001` / `IntPos.sts`) vs. Integração direta via API/DLL.
2. **Subsistema de Impressão Térmica**:
   - Protocolo de comandos nativos **ESC/POS** (alimentação de papel, guilhotina, negrito, QR Code).
   - Drivers de fabricantes: Bematech (`MP2032.dll`), Daruma (`DarumaFrameWork.dll`), Elgin, Epson.
   - Impressão via Spooler do Windows vs. Comunicação Direta pela Porta Serial/COM/USB.
3. **Interop de Código Nativo (P/Invoke) & Arquitetura x86**:
   - Declaração de funções unmanaged em C/C++ via `[DllImport]` no C#/VB.NET.
   - Diferença entre plataformas de compilação: `AnyCPU` vs `x86` (obrigatório para interop com DLLs nativas de 32 bits).

> [!NOTE]
> **EXERCÍCIO PRÁTICO 6**: Configurar o ambiente em modo TEF Simulado/Demonstração, efetuar uma transação de teste com confirmação e gerar o layout do comprovante de cartão formatado para impressora térmica.

---

### Módulo 7: Engenharia de Software, DevOps, Build & Deploy (4h) `GLOBAL`

#### Objetivos de Aprendizagem
- Dominar o fluxo de gerenciamento de dependências, compilação de soluções complexas e esteiras CI/CD.
- Aprender os procedimentos de geração de instaladores Windows e boas práticas de qualidade de código da equipe.

#### Tópicos Teóricos & Práticos
1. **Gerenciamento de Pacotes e Feeds Privados**:
   - Configuração de Feeds NuGet privados do Azure DevOps (`SoftcomFeed`, `PedFeed`).
   - Gerenciamento da pasta local `libs/` para DLLs proprietárias ou não empacotadas no NuGet.
2. **Compilação e Automation Build (MSBuild & Azure Pipelines)**:
   - Entendendo arquivos `.csproj` / `.vbproj`, propriedades `Directory.Build.props` e aliasing de assemblies.
   - Análise de pipelines de CI/CD: [azure-pipelines.yml](file:///d:/SOFTCOM/pdv-app/azure-pipelines.yml) e `azure-pipelines-installer.yml`.
3. **Empacotamento e Distribuição Windows (Setup / MSI)**:
   - Visual Studio Installer Projects (`.vdproj`): Estrutura de arquivos, dependências de saída e atalhos.
   - Atenção ao encoding de arquivos de projeto (Windows-1252 vs. UTF-8 com BOM) para evitar corrupção de caracteres.
4. **Observabilidade, Telemetria e Standard Guidelines**:
   - Tratamento global de exceções e log estruturado via `LogException`.
   - Telemetria de erros em tempo de execução via Sentry (`softcom.insights`).
   - Diretrizes de código da equipe (encoding UTF-8 com BOM, mensagens de commit vinculadas a chamados: `#[NÚMERO] - [Descrição]`).

> [!TIP]
> **EXERCÍCIO PRÁTICO 7**: Adicionar uma nova flag de funcionalidade centralizada, consumi-la em runtime no sistema e compilar com sucesso o pacote de instalação MSI final.

---

### Módulo 8: Domínio Fiscal Brasileiro — Emissão, Tributação & Saneamento (4h) `GLOBAL`

#### Objetivos de Aprendizagem
- Dominar as regras fiscais do varejo brasileiro para emissão de documentos (NFC-e, NF-e, SAT) como encerramento consolidado do treinamento.
- Compreender os conceitos de auditoria, parametrização e saneamento tributário de cadastros de mercadorias aplicando de forma combinada a comunicação HTTP, resiliência, programação assíncrona (`async`/`await`), persistência e integração de hardware aprendidos ao longo do curso.

#### Tópicos Teóricos & Práticos
1. **Documentos Fiscais Eletrônicos de Emissão**:
   - Estrutura técnica da NFC-e (Modelo 65), NF-e (Modelo 55) e SAT Cupom Fiscal Eletrônico (SP).
   - Validação de XML via Schemas XSD, assinatura digital (Certificados A1 / A3 / Certificados em Nuvem).
   - Transmissão assíncrona para a SEFAZ, tratamento de rejeições, cancelamento extemporâneo e contingência offline.
2. **Engenharia e Tributação Fiscal do Varejo**:
   - Classificação Fiscal: NCM (Nomenclatura Comum do Mercosul) e CEST (Código Especificador da Substituição Tributária).
   - Regimes Tributários: Simples Nacional, Lucro Presumido e Lucro Real.
   - Tributos e Regras: ICMS (CST / CSOSN, alíquota interna, MVA, Redução de Base de Cálculo, Benefícios Fiscais), PIS e COFINS (Incidência Cumulativa vs. Não Cumulativa, Monofásico) e carga aproximada de tributos (IBPT).
3. **Saneamento e Auditoria Tributária de Cadastros**:
   - Diferença entre Tributação de Entrada (compras/fornecedores) e Tributação de Saída (venda no PDV).
   - Identificação de divergências de NCM, CSTs incompatíveis e alíquotas desatualizadas.
   - Automação do saneamento fiscal utilizando barramentos de dados fiscais atualizados e consulta por código de barras (GTIN/EAN).

> [!WARNING]
> **EXERCÍCIO PRÁTICO 8**: Dado um produto com cadastro fiscal inconsistente (ex: NCM inexistente e CST de ICMS incompatível com Simples Nacional), utilizar um serviço de auditoria fiscal via API REST assíncrona (`async`/`await`) com tratamento resiliente de tentativas para detectar as falhas, aplicar as correções sugeridas e simular a emissão homologada da NFC-e sem travar a interface do operador.

---

## 3. Matriz Integrada de Avaliação de Prontidão

Para atestar que os desenvolvedores estão capacitados a dar manutenção e evoluir com segurança ambos os sistemas, recomenda-se realizar um desafio prático de onboarding (Hackathon Interno) baseado na seguinte matriz:

| Competência Avaliada | Critério Prático de Sucesso | Método de Avaliação |
| :--- | :--- | :--- |
| **POO, SOLID, Clean Code & WinForms** | Criar uma Tela de Vendas legada em Windows Forms aplicando POO, SOLID e Clean Code via Code-Behind e compilar a solução [SoftshopFrenteDeLoja.sln](file:///d:/SOFTCOM/pdv-app/SoftshopFrenteDeLoja.sln). | Demonstração prática do Form WinForms e revisão do evento dos botões/controles. |
| **Desenvolvimento MVVM / Avalonia UI** | Evoluir a Tela de Vendas para Avalonia UI 11 utilizando ReactiveUI com busca reativa em tempo real. | Demonstração prática da interface e inspeção de código da ViewModel. |
| **Persistência (ORM DataManager vs EF Core 8)** | Criar modelagem no EF Core 8 com Migration para a Tela de Vendas e realizar estudo comparativo manipulando registros via o ORM proprietário legado **DataManager** (`ControleFactory<T>`). | Inspeção do código das entidades, script SQL gerado e execução com o DataManager. |
| **Resiliência HTTP & Autenticação de Dispositivo** | Integrar o consumo da API REST do TheMovieDB / SoftcomShop API v2 utilizando `HttpClientFactory`, autenticação/vinculação de dispositivo (`/api/v2/configuracao/dispositivo/vincular`), cabeçalho `Api-Version: v2` e estratégias conceituais de resiliência (Retry com Backoff Exponencial). | Simulação de chamadas na API do TheMovieDB / SoftcomShop REST e validação da persistência no banco local via EF Core. |
| **Async & Responsividade de UI** | Refatorar chamadas bloqueantes (`.Result`) para `async`/`await` com suporte a `CancellationToken` garantindo zero travamento da UI Thread. | Code Review e testes de estresse em chamadas assíncronas concorrentes. |
| **Deploy & Empacotamento** | Gerar o executável e o instalador MSI de release pronto para distribuição aos clientes. | Instalação bem-sucedida do MSI em um ambiente homologado. |
| **Saneamento & Emissão Fiscal** | Dado um produto desatualizado, saneá-lo via regra fiscal e simular a emissão de uma NFC-e/XML homologado. | Validação da transmissão XML e integridade das alíquotas fiscais no módulo final. |

---

## 4. Próximos Passos & Recomendações de Treinamento

1. **Mentoria Pair-Programming**: Parear desenvolvedores mais experientes com os novos membros durante as semanas de onboarding.
2. **Ambiente de Sandbox / Homologação Local**: Garantir acesso de teste aos feeds NuGet, chaves de API da iMendes, Bearer Token do TheMovieDB, credenciais de homologação da API REST SoftcomShop v2 (`/api/v2/...`), Delivery (99Food/iFood) e Certificado A1 de Homologação SEFAZ.
3. **Leitura Complementar Obrigatória**: Consultar a documentação interna mantida nos repositórios ([README.MD](file:///d:/SOFTCOM/pdv-app/README.MD), [claude.md](file:///d:/SOFTCOM/pdv-app/claude.md) e [DOCUMENTACAO_99FOOD_API.md](file:///d:/SOFTCOM/pdv-app/DOCUMENTACAO_99FOOD_API.md)).
