<div align="center">

# 🚀 Full Stack | Angular 22 & .NET 10

**Arquitetura de software, modelagem de domínio e boas práticas de engenharia.**

Projeto com proposta de desenvolvimento full stack orientado à separação de responsabilidades, baixo acoplamento, alta coesão e evolução sustentável do código.

![Angular](https://img.shields.io/badge/Angular-22-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-10-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![C%23](https://img.shields.io/badge/C%23-239120?style=for-the-badge)
![Clean Architecture](https://img.shields.io/badge/Architecture-Clean-0891B2?style=for-the-badge)
![DDD](https://img.shields.io/badge/Design-DDD-7C3AED?style=for-the-badge)
![SOLID](https://img.shields.io/badge/Principles-SOLID-2563EB?style=for-the-badge)
![Design Patterns](https://img.shields.io/badge/Design-Patterns-EA580C?style=for-the-badge)

[Sobre](#-sobre-o-projeto) • [Tecnologias](#-tecnologias-e-recursos) • [Arquitetura](#-arquitetura) • [DDD](#-domain-driven-design-ddd) • [SOLID](#-princípios-solid) • [Design Patterns](#-design-patterns) • [Executar](#-como-executar)

[![Visualizar apresentação](https://img.shields.io/badge/Visualizar-Apresentação-111827?style=for-the-badge)](https://claude.ai/public/artifacts/7b17ab07-8c27-452c-90c1-a7cd428d3a3b)

</div>

---

## 📌 Sobre o projeto

A proposta deste projeto é explorar a construção de uma aplicação full stack utilizando **Angular no front-end** e **ASP.NET Core Web API no back-end**, com foco na organização arquitetural e na aplicação de conceitos de engenharia de software.

Mais do que disponibilizar uma interface e uma API, o objetivo é estruturar o sistema de modo que as regras de negócio sejam independentes de frameworks, mecanismos de persistência e detalhes de apresentação.

A abordagem arquitetural de referência combina **Clean Architecture**, **Domain-Driven Design (DDD)**, princípios **SOLID** e **Design Patterns**, favorecendo manutenção, extensibilidade e testabilidade.

> **Escopo desta documentação:** Angular 22 foi adotado como referência a partir do README de exemplo; .NET 10 é a versão sugerida para o back-end. As versões, camadas, padrões e exemplos abaixo descrevem a arquitetura de referência e devem ser validados no código-fonte antes de serem considerados implementados. O link acima aponta para a apresentação do projeto.

## 🛠️ Tecnologias e recursos

| Tecnologia / recurso | Versão de referência | Responsabilidade |
| --- | --- | --- |
| **Angular** | **22** | Framework front-end e composição da interface. |
| **TypeScript** | Compatível com Angular 22 | Tipagem e contratos do front-end. |
| **HTML5 e CSS3** | — | Estrutura e estilização da interface. |
| **ASP.NET Core Web API** | **10** | Exposição de endpoints HTTP e integração com a aplicação. |
| **.NET SDK** | **10** | Plataforma de execução e desenvolvimento do back-end. |
| **C#** | **14 (referência do .NET 10)** | Implementação do domínio e dos casos de uso. |
| **Angular Signals** | Recurso do Angular | Gerenciamento reativo de estado, quando aplicável. |
| **Standalone Components** | Recurso do Angular | Composição de componentes e dependências. |
| **Dependency Injection** | Angular / ASP.NET Core | Gerenciamento e desacoplamento de dependências. |
| **REST / JSON** | — | Comunicação entre front-end e back-end. |

O mecanismo de persistência, banco de dados, biblioteca de testes e autenticação dependem da implementação efetiva e não são especificados neste documento.

## 🏗️ Arquitetura

### Clean Architecture

A arquitetura proposta organiza o back-end em quatro camadas principais: **Domain**, **Application**, **Infrastructure** e **API (Presentation)**. As dependências de código apontam para as camadas internas, preservando o domínio dos detalhes tecnológicos.

```mermaid
flowchart TB
    U[Usuário] --> F[Angular 22]
    F -->|HTTP / JSON| P[API - ASP.NET Core 10]
    P --> A[Application - Use Cases]
    A --> D[Domain - Business Rules]
    P -->|Composition Root / DI| I[Infrastructure]
    I -->|Implementa contratos| A
    I -->|Utiliza tipos do domínio| D
    I --> B[(Persistência / Serviços externos)]
```

> As setas entre camadas do back-end representam dependências de código. A infraestrutura implementa contratos internos; o domínio não depende da infraestrutura. A comunicação HTTP e o acesso à persistência representam interações externas.

| Camada | Responsabilidade |
| --- | --- |
| **Domain** | Entidades, Value Objects, invariantes e regras de negócio. |
| **Application** | Casos de uso, DTOs, orquestração e contratos de serviços externos. |
| **Infrastructure** | Implementações de persistência, repositórios e integrações externas. |
| **API / Presentation** | Endpoints, entrada e saída HTTP, configuração e composição de dependências. |
| **Angular / Front-end** | Apresentação, interações, estado de interface e comunicação HTTP. |

### Arquitetura do front-end

O front-end pode ser organizado por funcionalidades (*feature-based architecture*), mantendo os elementos compartilhados separados das regras específicas de cada funcionalidade.

```mermaid
flowchart LR
    U[Usuário] --> C[Components / Pages]
    C --> S[Feature Service / State]
    S --> H[HTTP Data Access]
    H --> A[ASP.NET Core API]
    A -.->|Response / DTO| H
    H -.-> S
    S -.->|Estado reativo| C
```

| Organização | Responsabilidade |
| --- | --- |
| **Core** | Configurações e serviços transversais da aplicação. |
| **Shared** | Componentes, diretivas, pipes e utilitários reutilizáveis. |
| **Features** | Páginas, componentes, estado e serviços específicos de cada contexto funcional. |
| **Data Access** | Comunicação com a API e contratos de entrada e saída. |

### Estrutura de pastas de referência

```text
project/
├── frontend/
│   ├── src/
│   │   └── app/
│   │       ├── core/
│   │       ├── shared/
│   │       ├── features/
│   │       │   └── feature-name/
│   │       │       ├── pages/
│   │       │       ├── components/
│   │       │       ├── data-access/
│   │       │       └── models/
│   │       ├── app.config.ts
│   │       └── app.routes.ts
│   └── package.json
├── backend/
│   ├── src/
│   │   ├── Project.Domain/
│   │   │   ├── Entities/
│   │   │   ├── ValueObjects/
│   │   │   └── Services/
│   │   ├── Project.Application/
│   │   │   ├── UseCases/
│   │   │   ├── DTOs/
│   │   │   └── Interfaces/
│   │   ├── Project.Infrastructure/
│   │   │   ├── Persistence/
│   │   │   └── Repositories/
│   │   └── Project.API/
│   │       ├── Controllers/
│   │       └── Program.cs
│   └── tests/
│       ├── Project.UnitTests/
│       └── Project.IntegrationTests/
└── README.md
```

Os nomes das pastas e dos projetos são ilustrativos e devem ser ajustados à estrutura real do repositório.

## 🧠 Domain-Driven Design (DDD)

DDD é uma abordagem de desenvolvimento centrada na compreensão e na modelagem do domínio de negócio. Seu objetivo é aproximar o código da linguagem utilizada pelos especialistas do negócio, evitando que regras importantes fiquem dispersas entre controllers, componentes ou mecanismos de persistência.

| Conceito | Aplicação arquitetural proposta |
| --- | --- |
| **Ubiquitous Language** | Utilizar uma linguagem compartilhada entre código, documentação e negócio. |
| **Bounded Context** | Delimitar modelos de domínio quando houver contextos com significados ou regras distintos. |
| **Entity** | Representar objetos com identidade e ciclo de vida próprios. |
| **Value Object** | Representar conceitos definidos por seus valores, preferencialmente imutáveis. |
| **Aggregate / Aggregate Root** | Delimitar consistência e controlar alterações dentro de um conjunto de objetos relacionados. |
| **Domain Service** | Representar regras de domínio que não pertencem naturalmente a uma única entidade. |
| **Repository** | Abstrair a recuperação e persistência de agregados quando necessário. |
| **Domain Event** | Representar acontecimentos relevantes ao domínio quando a modelagem exigir. |

### Encapsulamento das regras de negócio

Exemplo ilustrativo em C#: a entidade protege sua própria invariante, sem depender da API ou de um banco de dados.

```csharp
public sealed class Pedido
{
    public Guid Id { get; } = Guid.NewGuid();
    public bool Confirmado { get; private set; }

    public void Confirmar()
    {
        if (Confirmado)
            throw new InvalidOperationException("Pedido já confirmado.");

        Confirmado = true;
    }
}
```

O exemplo utiliza um pedido apenas para demonstrar o conceito; não implica que pedidos façam parte do domínio real do projeto.

## 🧩 Princípios SOLID

Os cinco princípios SOLID orientam a criação de componentes com responsabilidades bem definidas e dependências explícitas.

| Princípio | Aplicação proposta |
| --- | --- |
| **S — Single Responsibility Principle (SRP)** | Separar motivos de mudança: apresentação, casos de uso, domínio e persistência. |
| **O — Open/Closed Principle (OCP)** | Permitir a extensão de comportamentos por abstrações ou composição, sem modificar desnecessariamente código estável. |
| **L — Liskov Substitution Principle (LSP)** | Garantir que implementações possam substituir seus contratos sem violar o comportamento esperado. |
| **I — Interface Segregation Principle (ISP)** | Definir interfaces coesas, sem obrigar consumidores a depender de operações que não utilizam. |
| **D — Dependency Inversion Principle (DIP)** | Fazer a lógica de alto nível depender de abstrações, e não de detalhes de infraestrutura. |

### Inversão de dependência na prática

Exemplo ilustrativo de um caso de uso dependente de um contrato de persistência:

```csharp
public interface IPedidoRepository
{
    Task SalvarAsync(Pedido pedido, CancellationToken cancellationToken);
}

public sealed class ConfirmarPedido(IPedidoRepository repository)
{
    public async Task ExecutarAsync(
        Pedido pedido,
        CancellationToken cancellationToken)
    {
        pedido.Confirmar();
        await repository.SalvarAsync(pedido, cancellationToken);
    }
}
```

A implementação concreta do repositório pode ser definida na infraestrutura e registrada no ponto de composição da API por meio do mecanismo de injeção de dependências.

## 🎨 Design Patterns

Design Patterns são soluções recorrentes para problemas de design de software. A proposta é utilizá-los conforme a necessidade do domínio, evitando abstrações sem benefício concreto.

| Padrão / abordagem | Categoria | Aplicação proposta |
| --- | --- | --- |
| **Repository** | Padrão de arquitetura de dados | Isolar a aplicação dos detalhes de persistência. |
| **Factory Method** | Criacional (GoF) | Delegar a criação de objetos quando existirem variações de implementação. |
| **Strategy** | Comportamental (GoF) | Encapsular algoritmos ou regras intercambiáveis. |
| **Adapter** | Estrutural (GoF) | Adaptar serviços externos aos contratos internos da aplicação. |
| **Mediator** | Comportamental (GoF) | Centralizar a comunicação entre participantes, quando a complexidade justificar. |
| **Observer** | Comportamental (GoF) | Propagar notificações de mudanças para consumidores interessados. |
| **Facade** | Estrutural (GoF) | Oferecer uma interface simplificada para um subsistema complexo. |
| **Dependency Injection** | Técnica de design | Fornecer dependências externamente e apoiar o DIP. |
| **DTO** | Padrão de transferência de dados | Transportar dados entre fronteiras sem expor entidades diretamente. |

Esses padrões constituem um catálogo de referência. Sua adoção individual depende da necessidade e da implementação real; não é necessário utilizar todos em uma mesma aplicação.

## 🔄 Fluxo de uma requisição

Exemplo de fluxo para uma operação de escrita:

```mermaid
sequenceDiagram
    actor U as Usuário
    participant F as Angular
    participant API as ASP.NET Core API
    participant A as Application / Use Case
    participant D as Domain
    participant I as Repository / Infrastructure
    participant DB as Persistência
    U->>F: Executa uma ação
    F->>API: Requisição HTTP
    API->>A: Executa caso de uso
    A->>D: Aplica regra de negócio
    D-->>A: Estado válido / resultado
    A->>I: Persiste por contrato
    I->>DB: Operação de persistência
    DB-->>I: Resultado
    I-->>A: Retorno
    A-->>API: Resultado do caso de uso
    API-->>F: Resposta HTTP / JSON
    F-->>U: Atualiza interface
```

## ⚡ Boas práticas de engenharia

| Conceito | Objetivo |
| --- | --- |
| **Separation of Concerns (SoC)** | Distribuir responsabilidades entre partes distintas do sistema. |
| **Encapsulation** | Proteger estado e invariantes do domínio. |
| **Low Coupling / High Cohesion** | Reduzir dependências desnecessárias e agrupar responsabilidades relacionadas. |
| **DRY** | Evitar duplicação de conhecimento e regras de negócio. |
| **KISS** | Privilegiar soluções simples e compreensíveis. |
| **YAGNI** | Evitar funcionalidades e abstrações especulativas. |
| **Composition over Inheritance** | Favorecer composição de comportamentos quando adequada. |
| **Testability** | Permitir testes isolados de regras e casos de uso. |
| **Async/Await** | Evitar bloqueio desnecessário em operações de entrada e saída. |

## 🧪 Estratégia de testes

- **Testes unitários:** invariantes, entidades, Value Objects e casos de uso isolados.
- **Testes de integração:** endpoints HTTP, persistência e integrações.
- **Testes de componentes:** comportamento da interface e gerenciamento de estado.
- **Testes end-to-end:** fluxos críticos do usuário, quando necessário.

A estrutura favorece a testabilidade, mas não representa uma afirmação de cobertura ou de testes já implementados.

## 💻 Como executar

### Pré-requisitos de referência

- Git.
- Node.js e npm em versões compatíveis com Angular 22.
- .NET SDK 10.

### Front-end — Angular 22

Na pasta que contém o `package.json` da aplicação Angular:

```bash
npm install
npx ng serve
```

Endereço padrão: [http://localhost:4200](http://localhost:4200).

### Back-end — .NET 10

Na pasta que contém o projeto executável da API (`.csproj`):

```bash
dotnet restore
dotnet build
dotnet run
```

A URL da API será exibida no terminal conforme as configurações do projeto. Configure as variáveis de ambiente, a URL do back-end no Angular e eventuais serviços de persistência de acordo com os arquivos reais do repositório.

### Verificação das versões

```bash
npx ng version
dotnet --version
```

A versão efetiva do Angular deve ser conferida em `package.json` (`@angular/core`), e o framework alvo do back-end em `TargetFramework` no `.csproj` (por exemplo, `net10.0`). O comando `dotnet --version` informa a versão do SDK selecionado, não necessariamente o framework alvo do projeto.

> Os comandos são genéricos para essa stack e não foram executados no repositório.

## 📈 Evoluções arquiteturais possíveis

- [ ] Validar a aplicação dos princípios SOLID nas classes e contratos existentes.
- [ ] Refinar a modelagem de domínio conforme as regras reais do negócio.
- [ ] Avaliar CQRS quando houver necessidade de separar modelos de leitura e escrita.
- [ ] Adicionar ou ampliar testes automatizados.
- [ ] Documentar os contratos HTTP com OpenAPI.
- [ ] Avaliar observabilidade, autenticação, autorização e pipelines de CI/CD conforme os requisitos.

## 🎯 Objetivos de aprendizado

Consolidar conhecimentos em desenvolvimento full stack, arquitetura de software, orientação a objetos, modelagem de domínio, inversão de dependências, padrões de projeto e organização de aplicações modernas.

---

<div align="center">

**Angular 22 • .NET 10 • Clean Architecture • DDD • SOLID • Design Patterns**

Arquitetura orientada ao domínio, simplicidade e evolução sustentável.

</div>
