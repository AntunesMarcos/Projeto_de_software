# 💇 BeautyFlow — Sistema de Gestão para Salões de Beleza 👨‍💻
 
[![Versão](https://img.shields.io/badge/Versão-v1.0.0-blue?style=for-the-badge)](https://github.com/seu-usuario/beautyflow/releases)
[![Java](https://img.shields.io/badge/Java-17-007ec6?style=for-the-badge&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.3.5-007ec6?style=for-the-badge&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![React](https://img.shields.io/badge/React-19.1.0-007ec6?style=for-the-badge&logo=react&logoColor=white)](https://react.dev/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-007ec6?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Docker](https://img.shields.io/badge/Docker-Compose-007ec6?style=for-the-badge&logo=docker&logoColor=white)](https://docs.docker.com/)
[![Licença](https://img.shields.io/badge/Licença-MIT-007ec6?style=for-the-badge&logo=opensourceinitiative&logoColor=white)](#licença)
 
> **BeautyFlow** é uma plataforma web completa de gestão para salões de beleza, permitindo agendamento online de serviços, controle de caixa, gestão de profissionais e fidelização de clientes — tudo em um único painel intuitivo.
 
---
 
## 📚 Índice
 
- [Links Úteis](#-links-úteis)
- [Sobre o Projeto](#-sobre-o-projeto)
- [Funcionalidades Principais](#-funcionalidades-principais)
- [Tecnologias Utilizadas](#-tecnologias-utilizadas)
- [Arquitetura](#-arquitetura)
- [Instalação e Execução](#-instalação-e-execução)
  - [Pré-requisitos](#pré-requisitos)
  - [Variáveis de Ambiente](#-variáveis-de-ambiente)
  - [Instalação de Dependências](#-instalação-de-dependências)
  - [Inicialização do Banco de Dados](#-inicialização-do-banco-de-dados-postgresql)
  - [Como Executar a Aplicação](#-como-executar-a-aplicação)
  - [Execução com Docker Compose](#-execução-local-completa-com-docker-compose)
- [Deploy](#-deploy)
- [Estrutura de Pastas](#-estrutura-de-pastas)
- [Demonstração](#-demonstração)
- [Testes](#-testes)
- [Documentações utilizadas](#-documentações-utilizadas)
- [Autores](#-autores)
- [Contribuição](#-contribuição)
- [Agradecimentos](#-agradecimentos)
- [Licença](#-licença)
---
 
## 🔗 Links Úteis
 
- 🌐 **Demo Online:** [Acesse a Aplicação Web](https://beautyflow.vercel.app)
> 💻 Front-end hospedado na Vercel; back-end na Railway com banco PostgreSQL gerenciado.
 
- 📖 **Documentação da API (Swagger):** [Acesse o Swagger UI](https://beautyflow-api.railway.app/swagger-ui.html)
> 📚 Documentação interativa de todos os endpoints REST da aplicação.
 
---
 
## 📝 Sobre o Projeto
 
O **BeautyFlow** nasceu da necessidade real de pequenos salões de beleza de terem controle sobre sua operação sem depender de planilhas, anotações em papel ou WhatsApp para gerenciar agendamentos.
 
O sistema resolve três problemas centrais:
 
1. **Agendamento caótico:** clientes ligam ou mandam mensagem para marcar horário, profissionais ficam confusos com sobreposição de agenda.
2. **Falta de controle financeiro:** donos não sabem ao final do dia quanto entraram por serviço, por profissional ou por período.
3. **Sem fidelização:** não há histórico do cliente, nenhum registro de preferências ou frequência de visitas.
O BeautyFlow entrega um painel administrativo completo para o dono do salão e um portal público para o cliente agendar online, tudo integrado com notificações automáticas via e-mail.
 
---
 
## ✨ Funcionalidades Principais
 
- 📅 **Agendamento Online:** Cliente agenda pelo portal público escolhendo serviço, profissional e horário disponível.
- 🔐 **Autenticação Segura:** Cadastro, login e recuperação de senha com JWT para clientes e administradores.
- 👩‍💼 **Gestão de Profissionais:** Cadastro de colaboradores com agenda individualizada, comissão e serviços vinculados.
- ✂️ **Catálogo de Serviços:** Registro de serviços com nome, descrição, duração estimada e valor.
- 💰 **Controle de Caixa:** Registro automático de receitas por atendimento, relatório diário/mensal por profissional.
- 🏆 **Programa de Fidelidade:** Acúmulo de pontos por atendimento com resgate em descontos.
- 📨 **Notificações por E-mail:** Confirmação de agendamento, lembrete 24h antes e notificação de cancelamento.
- 📊 **Dashboard Analítico:** Gráficos de atendimentos por período, serviços mais realizados e ticket médio.
- 🔄 **Gestão de Status:** Fluxo completo de agendamento: `Pendente → Confirmado → Concluído / Cancelado`.
---
 
## 🛠 Tecnologias Utilizadas
 
### 💻 Front-end
 
- **Biblioteca:** React 19.1.1
- **Linguagem:** TypeScript 5.x
- **Estilização:** Tailwind CSS 3.x + shadcn/ui
- **Gerenciamento de Estado:** Zustand
- **Build Tool:** Vite 7.x
- **HTTP Client:** Axios
- **Formulários:** React Hook Form + Zod
### 🖥️ Back-end
 
- **Linguagem/Runtime:** Java 17 (JDK)
- **Framework:** Spring Boot 3.3.5
- **Banco de Dados:** PostgreSQL 16
- **ORM:** Hibernate / Spring Data JPA
- **Autenticação:** Spring Security + JWT (jjwt 0.12.x)
- **Documentação:** Springdoc OpenAPI (Swagger UI)
- **Envio de E-mail:** Spring Mail + Thymeleaf (templates HTML)
- **Migrações:** Flyway
### ⚙️ Infraestrutura & DevOps
 
- **Containerização:** Docker + Docker Compose
- **Cloud Front-end:** Vercel
- **Cloud Back-end + BD:** Railway
- **CI/CD:** GitHub Actions
---
 
## 🏗 Arquitetura
 
O BeautyFlow adota arquitetura **MVC em camadas** no back-end (Controller → Service → Repository) com separação clara de responsabilidades, e no front-end segue o padrão de **Feature-based Architecture** — cada domínio (agendamentos, profissionais, serviços) tem seus próprios componentes, hooks e serviços isolados.
 
**Decisões arquiteturais importantes:**
 
- DTOs para desacoplamento entre a camada de apresentação e o domínio.
- Repository Pattern via Spring Data JPA para abstração total do banco.
- JWT stateless: sem sessão no servidor, escalável horizontalmente.
- Flyway para versionamento do schema do banco, garantindo reprodutibilidade.
---
 
### 📊 Diagramas — PlantUML
 
> Cole os blocos abaixo em [plantuml.com/plantuml/uml](https://www.plantuml.com/plantuml/uml/) ou use a extensão PlantUML no VS Code para visualizar.
 
---
 
#### 1. Diagrama de Casos de Uso
 
```plantuml
@startuml
left to right direction
skinparam packageStyle rectangle
skinparam actorStyle awesome
skinparam backgroundColor #FAFAFA
skinparam usecase {
  BackgroundColor #EAF4FB
  BorderColor #2980B9
}
 
actor "Cliente" as C
actor "Administrador" as A
actor "Profissional" as P
 
rectangle "BeautyFlow" {
  usecase "Cadastrar-se" as UC1
  usecase "Fazer Login" as UC2
  usecase "Visualizar Serviços" as UC3
  usecase "Agendar Horário" as UC4
  usecase "Cancelar Agendamento" as UC5
  usecase "Visualizar Histórico" as UC6
 
  usecase "Gerenciar Profissionais" as UC7
  usecase "Gerenciar Serviços" as UC8
  usecase "Visualizar Dashboard" as UC9
  usecase "Gerar Relatório Financeiro" as UC10
  usecase "Gerenciar Agenda" as UC11
 
  usecase "Visualizar Agenda do Dia" as UC12
  usecase "Registrar Atendimento" as UC13
  usecase "Receber Notificação" as UC14
}
 
C --> UC1
C --> UC2
C --> UC3
C --> UC4
C --> UC5
C --> UC6
C --> UC14
 
A --> UC2
A --> UC7
A --> UC8
A --> UC9
A --> UC10
A --> UC11
 
P --> UC2
P --> UC12
P --> UC13
P --> UC14
 
UC4 ..> UC2 : <<include>>
UC5 ..> UC2 : <<include>>
UC4 ..> UC14 : <<extend>>
@enduml
```
 
---
 
#### 2. Diagrama de Classes
 
```plantuml
@startuml
skinparam classAttributeIconSize 0
skinparam backgroundColor #FAFAFA
skinparam class {
  BackgroundColor #EAF4FB
  BorderColor #2980B9
  HeaderBackgroundColor #2980B9
  HeaderFontColor #FFFFFF
}
 
class Usuario {
  - Long id
  - String nome
  - String email
  - String senhaHash
  - String telefone
  - TipoUsuario tipo
  - LocalDateTime criadoEm
  + autenticar(String senha): boolean
  + atualizarPerfil(): void
}
 
class Cliente {
  - Long id
  - Integer pontosAcumulados
  - String preferencias
  + acumularPontos(Integer pontos): void
  + resgatarDesconto(): BigDecimal
}
 
class Profissional {
  - Long id
  - String especialidade
  - BigDecimal comissaoPercentual
  - Boolean ativo
  + calcularComissao(BigDecimal valor): BigDecimal
  + getAgendaDisponivel(LocalDate data): List<HorarioDisponivel>
}
 
class Servico {
  - Long id
  - String nome
  - String descricao
  - Integer duracaoMinutos
  - BigDecimal preco
  - Boolean ativo
  + isDisponivel(): boolean
}
 
class Agendamento {
  - Long id
  - LocalDateTime dataHora
  - StatusAgendamento status
  - String observacoes
  - LocalDateTime criadoEm
  + confirmar(): void
  + cancelar(): void
  + concluir(): void
}
 
class Pagamento {
  - Long id
  - BigDecimal valor
  - FormaPagamento forma
  - LocalDateTime pago em
  - String transacaoId
  + processar(): boolean
  + estornar(): boolean
}
 
class Notificacao {
  - Long id
  - TipoNotificacao tipo
  - String destinatario
  - String conteudo
  - Boolean enviada
  - LocalDateTime enviadaEm
  + enviar(): void
}
 
enum StatusAgendamento {
  PENDENTE
  CONFIRMADO
  CONCLUIDO
  CANCELADO
  NAO_COMPARECEU
}
 
enum FormaPagamento {
  DINHEIRO
  CARTAO_CREDITO
  CARTAO_DEBITO
  PIX
}
 
enum TipoUsuario {
  ADMIN
  PROFISSIONAL
  CLIENTE
}
 
Usuario <|-- Cliente
Usuario <|-- Profissional
 
Agendamento "N" --> "1" Cliente : feito por
Agendamento "N" --> "1" Profissional : atendido por
Agendamento "N" --> "1" Servico : contém
Agendamento "1" --> "0..1" Pagamento : gera
Agendamento "1" --> "N" Notificacao : dispara
Agendamento --> StatusAgendamento
Pagamento --> FormaPagamento
Usuario --> TipoUsuario
@enduml
```
 
---
 
#### 3. Diagrama de Sequência — Fluxo de Agendamento
 
```plantuml
@startuml
skinparam backgroundColor #FAFAFA
skinparam sequenceArrowThickness 2
skinparam sequenceParticipant underline
skinparam participant {
  BackgroundColor #EAF4FB
  BorderColor #2980B9
}
skinparam actor {
  BackgroundColor #EAF4FB
  BorderColor #2980B9
}
 
actor Cliente
participant "Portal Web\n(React)" as UI
participant "AgendamentoController\n(Spring)" as AC
participant "AgendamentoService" as AS
participant "ProfissionalService" as PS
participant "AgendamentoRepository\n(JPA)" as AR
participant "NotificacaoService" as NS
database "PostgreSQL" as DB
 
Cliente -> UI: Seleciona serviço e profissional
UI -> AC: GET /api/profissionais/{id}/disponibilidade?data=2025-06-15
AC -> PS: buscarHorariosDisponiveis(profissionalId, data)
PS -> AR: findAgendamentosByProfissionalAndData(id, data)
AR -> DB: SELECT agendamentos WHERE...
DB --> AR: Lista de horários ocupados
AR --> PS: List<Agendamento>
PS --> AC: List<HorarioDisponivelDTO>
AC --> UI: 200 OK + horários disponíveis
 
Cliente -> UI: Escolhe horário e confirma
UI -> AC: POST /api/agendamentos\n{clienteId, profissionalId, servicoId, dataHora}
AC -> AS: criarAgendamento(AgendamentoRequestDTO)
AS -> AS: validarDisponibilidade()
AS -> AR: save(Agendamento)
AR -> DB: INSERT INTO agendamentos...
DB --> AR: Agendamento salvo
AR --> AS: Agendamento (id gerado)
AS -> NS: enviarConfirmacao(agendamento)
NS -> NS: montarTemplateEmail()
NS -->> Cliente: E-mail de confirmação enviado
AS --> AC: AgendamentoResponseDTO
AC --> UI: 201 Created + dados do agendamento
UI --> Cliente: Tela de confirmação com detalhes
@enduml
```
 
---
 
#### 4. Diagrama de Entidade-Relacionamento (DER)
 
```plantuml
@startuml
skinparam backgroundColor #FAFAFA
skinparam entity {
  BackgroundColor #EAF4FB
  BorderColor #2980B9
  HeaderBackgroundColor #2980B9
  HeaderFontColor #FFFFFF
}
 
entity "usuarios" as U {
  * id : BIGSERIAL <<PK>>
  --
  * nome : VARCHAR(100)
  * email : VARCHAR(150) <<UNIQUE>>
  * senha_hash : VARCHAR(255)
  telefone : VARCHAR(20)
  * tipo : VARCHAR(20)
  criado_em : TIMESTAMP
}
 
entity "clientes" as C {
  * id : BIGSERIAL <<PK>>
  --
  * usuario_id : BIGINT <<FK>>
  pontos_acumulados : INTEGER
  preferencias : TEXT
}
 
entity "profissionais" as P {
  * id : BIGSERIAL <<PK>>
  --
  * usuario_id : BIGINT <<FK>>
  especialidade : VARCHAR(100)
  * comissao_percentual : DECIMAL(5,2)
  * ativo : BOOLEAN
}
 
entity "servicos" as S {
  * id : BIGSERIAL <<PK>>
  --
  * nome : VARCHAR(100)
  descricao : TEXT
  * duracao_minutos : INTEGER
  * preco : DECIMAL(10,2)
  * ativo : BOOLEAN
}
 
entity "profissional_servico" as PS {
  * profissional_id : BIGINT <<FK>>
  * servico_id : BIGINT <<FK>>
}
 
entity "agendamentos" as A {
  * id : BIGSERIAL <<PK>>
  --
  * cliente_id : BIGINT <<FK>>
  * profissional_id : BIGINT <<FK>>
  * servico_id : BIGINT <<FK>>
  * data_hora : TIMESTAMP
  * status : VARCHAR(20)
  observacoes : TEXT
  * criado_em : TIMESTAMP
}
 
entity "pagamentos" as PG {
  * id : BIGSERIAL <<PK>>
  --
  * agendamento_id : BIGINT <<FK>> <<UNIQUE>>
  * valor : DECIMAL(10,2)
  * forma_pagamento : VARCHAR(30)
  pago_em : TIMESTAMP
  transacao_id : VARCHAR(100)
}
 
entity "notificacoes" as N {
  * id : BIGSERIAL <<PK>>
  --
  * agendamento_id : BIGINT <<FK>>
  * tipo : VARCHAR(30)
  * destinatario : VARCHAR(150)
  * enviada : BOOLEAN
  enviada_em : TIMESTAMP
}
 
U ||--|| C
U ||--|| P
P }|--|{ PS
S }|--|{ PS
C ||--|{ A
P ||--|{ A
S ||--|{ A
A ||--o| PG
A ||--|{ N
@enduml
```
 
---
 
#### 5. Diagrama de Estados — Agendamento
 
```plantuml
@startuml
skinparam backgroundColor #FAFAFA
skinparam state {
  BackgroundColor #EAF4FB
  BorderColor #2980B9
  StartColor #2980B9
  EndColor #2980B9
}
 
[*] --> PENDENTE : Cliente cria agendamento
 
PENDENTE --> CONFIRMADO : Admin/sistema confirma
PENDENTE --> CANCELADO : Cliente ou admin cancela
 
CONFIRMADO --> CONCLUIDO : Atendimento realizado\n+ pagamento registrado
CONFIRMADO --> CANCELADO : Cancelamento antes do horário
CONFIRMADO --> NAO_COMPARECEU : Cliente não apareceu
 
CONCLUIDO --> [*] : Pontos creditados ao cliente
CANCELADO --> [*]
NAO_COMPARECEU --> [*]
 
PENDENTE : Aguarda confirmação\nNotificação enviada ao cliente
CONFIRMADO : Lembrete 24h antes\npor e-mail
CONCLUIDO : Registro financeiro\nautomático gerado
CANCELADO : Notificação de\ncancelamento enviada
NAO_COMPARECEU : Registrado no histórico\nsem crédito de pontos
@enduml
```
 
---
 
#### 6. Diagrama de Arquitetura (Componentes)
 
```plantuml
@startuml
skinparam backgroundColor #FAFAFA
skinparam component {
  BackgroundColor #EAF4FB
  BorderColor #2980B9
}
skinparam database {
  BackgroundColor #D5E8D4
  BorderColor #82B366
}
skinparam cloud {
  BackgroundColor #DAE8FC
  BorderColor #6C8EBF
}
 
cloud "Cliente (Browser)" as Browser
 
package "Vercel (CDN)" {
  component "React App\n(Vite + TypeScript)" as FE
}
 
package "Railway" {
  component "Spring Boot API\n(Java 17)" as API
  database "PostgreSQL 16" as DB
  component "Flyway\n(Migrações)" as FW
}
 
cloud "Serviços Externos" {
  component "SMTP Server\n(Gmail / SendGrid)" as SMTP
}
 
Browser --> FE : HTTPS
FE --> API : REST/JSON (HTTPS)
API --> DB : JDBC / JPA
API --> SMTP : JavaMail
FW --> DB : DDL migrations
 
note right of API
  Camadas:
  Controller → Service
  → Repository → Entity
end note
@enduml
```
 
---
 
### 📊 Diagramas — Mermaid
 
> Cole os blocos abaixo no [mermaid.live](https://mermaid.live) ou use diretamente em arquivos Markdown no GitHub — ele renderiza nativamente.
 
---
 
#### 1. Diagrama de Casos de Uso (Mermaid)
 
```mermaid
flowchart TD
    C((Cliente))
    A((Administrador))
    P((Profissional))
 
    subgraph BeautyFlow
        UC1[Cadastrar-se]
        UC2[Fazer Login]
        UC3[Visualizar Serviços]
        UC4[Agendar Horário]
        UC5[Cancelar Agendamento]
        UC6[Visualizar Histórico]
        UC7[Gerenciar Profissionais]
        UC8[Gerenciar Serviços]
        UC9[Visualizar Dashboard]
        UC10[Gerar Relatório Financeiro]
        UC11[Visualizar Agenda do Dia]
        UC12[Registrar Atendimento]
        UC13[Receber Notificação]
    end
 
    C --> UC1 & UC2 & UC3 & UC4 & UC5 & UC6 & UC13
    A --> UC2 & UC7 & UC8 & UC9 & UC10
    P --> UC2 & UC11 & UC12 & UC13
 
    UC4 -.->|include| UC2
    UC4 -.->|extend| UC13
```
 
---
 
#### 2. Diagrama de Classes (Mermaid)
 
```mermaid
classDiagram
    class Usuario {
        +Long id
        +String nome
        +String email
        +String senhaHash
        +String telefone
        +TipoUsuario tipo
        +LocalDateTime criadoEm
        +autenticar(String senha) boolean
        +atualizarPerfil() void
    }
 
    class Cliente {
        +Long id
        +Integer pontosAcumulados
        +String preferencias
        +acumularPontos(Integer pontos) void
        +resgatarDesconto() BigDecimal
    }
 
    class Profissional {
        +Long id
        +String especialidade
        +BigDecimal comissaoPercentual
        +Boolean ativo
        +calcularComissao(BigDecimal valor) BigDecimal
        +getAgendaDisponivel(LocalDate data) List
    }
 
    class Servico {
        +Long id
        +String nome
        +String descricao
        +Integer duracaoMinutos
        +BigDecimal preco
        +Boolean ativo
        +isDisponivel() boolean
    }
 
    class Agendamento {
        +Long id
        +LocalDateTime dataHora
        +StatusAgendamento status
        +String observacoes
        +LocalDateTime criadoEm
        +confirmar() void
        +cancelar() void
        +concluir() void
    }
 
    class Pagamento {
        +Long id
        +BigDecimal valor
        +FormaPagamento forma
        +LocalDateTime pagoEm
        +String transacaoId
        +processar() boolean
        +estornar() boolean
    }
 
    class Notificacao {
        +Long id
        +TipoNotificacao tipo
        +String destinatario
        +String conteudo
        +Boolean enviada
        +enviar() void
    }
 
    class StatusAgendamento {
        <<enumeration>>
        PENDENTE
        CONFIRMADO
        CONCLUIDO
        CANCELADO
        NAO_COMPARECEU
    }
 
    class FormaPagamento {
        <<enumeration>>
        DINHEIRO
        CARTAO_CREDITO
        CARTAO_DEBITO
        PIX
    }
 
    Usuario <|-- Cliente
    Usuario <|-- Profissional
    Agendamento "N" --> "1" Cliente : feito por
    Agendamento "N" --> "1" Profissional : atendido por
    Agendamento "N" --> "1" Servico : contém
    Agendamento "1" --> "0..1" Pagamento : gera
    Agendamento "1" --> "N" Notificacao : dispara
    Agendamento --> StatusAgendamento
    Pagamento --> FormaPagamento
```
 
---
 
#### 3. Diagrama de Sequência — Fluxo de Agendamento (Mermaid)
 
```mermaid
sequenceDiagram
    actor Cliente
    participant UI as Portal Web (React)
    participant AC as AgendamentoController
    participant AS as AgendamentoService
    participant PS as ProfissionalService
    participant AR as AgendamentoRepository
    participant NS as NotificacaoService
    participant DB as PostgreSQL
 
    Cliente->>UI: Seleciona serviço e profissional
    UI->>AC: GET /api/profissionais/{id}/disponibilidade?data=2025-06-15
    AC->>PS: buscarHorariosDisponiveis(id, data)
    PS->>AR: findAgendamentosByProfissionalAndData()
    AR->>DB: SELECT agendamentos WHERE...
    DB-->>AR: Lista de horários ocupados
    AR-->>PS: List<Agendamento>
    PS-->>AC: List<HorarioDisponivelDTO>
    AC-->>UI: 200 OK + horários disponíveis
 
    Cliente->>UI: Escolhe horário e confirma
    UI->>AC: POST /api/agendamentos
    AC->>AS: criarAgendamento(AgendamentoRequestDTO)
    AS->>AS: validarDisponibilidade()
    AS->>AR: save(Agendamento)
    AR->>DB: INSERT INTO agendamentos...
    DB-->>AR: Agendamento salvo
    AR-->>AS: Agendamento (id gerado)
    AS->>NS: enviarConfirmacao(agendamento)
    NS-->>Cliente: E-mail de confirmação enviado
    AS-->>AC: AgendamentoResponseDTO
    AC-->>UI: 201 Created
    UI-->>Cliente: Tela de confirmação com detalhes
```
 
---
 
#### 4. Diagrama ER (Mermaid)
 
```mermaid
erDiagram
    USUARIOS {
        bigserial id PK
        varchar nome
        varchar email
        varchar senha_hash
        varchar telefone
        varchar tipo
        timestamp criado_em
    }
 
    CLIENTES {
        bigserial id PK
        bigint usuario_id FK
        integer pontos_acumulados
        text preferencias
    }
 
    PROFISSIONAIS {
        bigserial id PK
        bigint usuario_id FK
        varchar especialidade
        decimal comissao_percentual
        boolean ativo
    }
 
    SERVICOS {
        bigserial id PK
        varchar nome
        text descricao
        integer duracao_minutos
        decimal preco
        boolean ativo
    }
 
    PROFISSIONAL_SERVICO {
        bigint profissional_id FK
        bigint servico_id FK
    }
 
    AGENDAMENTOS {
        bigserial id PK
        bigint cliente_id FK
        bigint profissional_id FK
        bigint servico_id FK
        timestamp data_hora
        varchar status
        text observacoes
        timestamp criado_em
    }
 
    PAGAMENTOS {
        bigserial id PK
        bigint agendamento_id FK
        decimal valor
        varchar forma_pagamento
        timestamp pago_em
        varchar transacao_id
    }
 
    NOTIFICACOES {
        bigserial id PK
        bigint agendamento_id FK
        varchar tipo
        varchar destinatario
        boolean enviada
        timestamp enviada_em
    }
 
    USUARIOS ||--|| CLIENTES : "é um"
    USUARIOS ||--|| PROFISSIONAIS : "é um"
    PROFISSIONAIS }|--|{ PROFISSIONAL_SERVICO : possui
    SERVICOS }|--|{ PROFISSIONAL_SERVICO : possui
    CLIENTES ||--|{ AGENDAMENTOS : realiza
    PROFISSIONAIS ||--|{ AGENDAMENTOS : atende
    SERVICOS ||--|{ AGENDAMENTOS : inclui
    AGENDAMENTOS ||--o| PAGAMENTOS : gera
    AGENDAMENTOS ||--|{ NOTIFICACOES : dispara
```
 
---
 
#### 5. Diagrama de Estados — Agendamento (Mermaid)
 
```mermaid
stateDiagram-v2
    [*] --> PENDENTE : Cliente cria agendamento
 
    PENDENTE --> CONFIRMADO : Admin confirma
    PENDENTE --> CANCELADO : Cancelamento antecipado
 
    CONFIRMADO --> CONCLUIDO : Atendimento realizado
    CONFIRMADO --> CANCELADO : Cancelado antes do horário
    CONFIRMADO --> NAO_COMPARECEU : Cliente não compareceu
 
    CONCLUIDO --> [*] : Pontos creditados
    CANCELADO --> [*]
    NAO_COMPARECEU --> [*]
 
    note right of PENDENTE
        Notificação de confirmação
        enviada ao cliente
    end note
 
    note right of CONFIRMADO
        Lembrete automático
        enviado 24h antes
    end note
 
    note right of CONCLUIDO
        Registro financeiro
        gerado automaticamente
    end note
```
 
---
 
#### 6. Diagrama de Arquitetura (Mermaid)
 
```mermaid
flowchart TB
    Browser["🌐 Cliente (Browser)"]
 
    subgraph Vercel["☁️ Vercel (CDN)"]
        FE["⚛️ React App\nVite + TypeScript"]
    end
 
    subgraph Railway["🚂 Railway"]
        API["☕ Spring Boot API\nJava 17"]
        DB[("🐘 PostgreSQL 16")]
        FW["🔄 Flyway\nMigrações"]
    end
 
    subgraph Externo["📧 Serviços Externos"]
        SMTP["📨 SMTP\nGmail / SendGrid"]
    end
 
    Browser -->|HTTPS| FE
    FE -->|REST/JSON| API
    API -->|JDBC/JPA| DB
    API -->|JavaMail| SMTP
    FW -->|DDL migrations| DB
 
    style Vercel fill:#f0f0ff,stroke:#6666cc
    style Railway fill:#f0fff0,stroke:#66cc66
    style Externo fill:#fff0f0,stroke:#cc6666
```
 
---
 
## 🔧 Instalação e Execução
 
### Pré-requisitos
 
- **Java JDK 17** ou superior
- **Node.js** v18.x ou superior
- **npm** ou **yarn**
- **Docker** (recomendado para o banco de dados)
---
 
### 🔑 Variáveis de Ambiente
 
#### Back-end — `backend/src/main/resources/application.yml`
 
| Variável | Descrição | Exemplo |
|---|---|---|
| `SERVER_PORT` | Porta do back-end | `8080` |
| `SPRING_DATASOURCE_URL` | URL JDBC do PostgreSQL | `jdbc:postgresql://localhost:5432/beautyflow` |
| `SPRING_DATASOURCE_USERNAME` | Usuário do banco | `postgres` |
| `SPRING_DATASOURCE_PASSWORD` | Senha do banco | `senha-segura-123` |
| `JWT_SECRET` | Chave de assinatura JWT | `chave_super_segura_base64` |
| `JWT_EXPIRATION` | Expiração do token (ms) | `86400000` |
| `SPRING_MAIL_HOST` | Host SMTP | `smtp.gmail.com` |
| `SPRING_MAIL_USERNAME` | E-mail remetente | `noreply@beautyflow.com` |
| `SPRING_MAIL_PASSWORD` | Senha do e-mail | `app-password-aqui` |
 
#### Front-end — `frontend/.env.local`
 
| Variável | Descrição | Exemplo |
|---|---|---|
| `VITE_API_URL` | URL base da API | `http://localhost:8080/api` |
 
---
 
### 📦 Instalação de Dependências
 
```bash
git clone https://github.com/seu-usuario/beautyflow.git
cd beautyflow
```
 
#### Front-end (React)
 
```bash
cd frontend
npm install
cd ..
```
 
#### Back-end (Spring Boot)
 
```bash
cd backend
./mvnw clean install
cd ..
```
 
---
 
### 💾 Inicialização do Banco de Dados (PostgreSQL)
 
```bash
docker run --name beautyflow_db \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=senha-segura-123 \
  -e POSTGRES_DB=beautyflow \
  -p 5432:5432 \
  -d postgres:16
```
 
O Flyway executará as migrações automaticamente no startup do back-end.
 
---
 
### ⚡ Como Executar a Aplicação
 
**Terminal 1 — Back-end:**
 
```bash
cd backend
./mvnw spring-boot:run
```
 
🚀 API disponível em `http://localhost:8080`
📖 Swagger em `http://localhost:8080/swagger-ui.html`
 
**Terminal 2 — Front-end:**
 
```bash
cd frontend
npm run dev
```
 
🎨 Aplicação em `http://localhost:5173`
 
---
 
### 🐳 Execução Local Completa com Docker Compose
 
```bash
# Certifique-se que o Docker está rodando
docker-compose up --build -d
 
# Verificar containers
docker ps
 
# Logs do back-end
docker logs beautyflow_api
 
# Parar tudo
docker-compose down
```
 
---
 
## 🚀 Deploy
 
```bash
# Build Front-end
cd frontend
npm run build
 
# Build Back-end
cd ../backend
./mvnw clean package
```
 
**Produção:**
 
```bash
# Executar JAR
java -jar backend/target/beautyflow-1.0.0.jar
 
# Servir front-end estático
npm install -g serve
serve -s frontend/dist
```
 
---
 
## 📂 Estrutura de Pastas
 
```
beautyflow/
├── .github/
│   └── workflows/
│       └── ci.yml                 # 🤖 Pipeline CI/CD GitHub Actions
├── docker-compose.yml             # 🐳 Orquestração dos serviços
├── README.md                      # 📘 Documentação principal
│
├── frontend/                      # ⚛️ Aplicação React
│   ├── .env.local                 # 🔒 Variáveis de ambiente locais
│   ├── .env.example               # 🧩 Exemplo de variáveis
│   ├── Dockerfile
│   ├── vite.config.ts
│   ├── tailwind.config.ts
│   └── src/
│       ├── features/
│       │   ├── agendamentos/      # 📅 Módulo de agendamentos
│       │   │   ├── components/
│       │   │   ├── hooks/
│       │   │   ├── services/
│       │   │   └── types/
│       │   ├── profissionais/     # 👩‍💼 Módulo de profissionais
│       │   ├── servicos/          # ✂️ Módulo de serviços
│       │   ├── clientes/          # 👤 Módulo de clientes
│       │   └── dashboard/         # 📊 Módulo de dashboard
│       ├── components/
│       │   └── ui/                # 🧱 shadcn/ui componentes
│       ├── hooks/                 # 🎣 Hooks globais
│       ├── lib/
│       │   ├── api.ts             # 🔌 Configuração Axios
│       │   └── utils.ts
│       ├── pages/                 # 📄 Páginas/rotas
│       ├── store/                 # 🗃️ Estado global (Zustand)
│       └── styles/
│           └── globals.css
│
└── backend/                       # ☕ Aplicação Spring Boot
    ├── Dockerfile
    ├── pom.xml
    └── src/
        ├── main/
        │   ├── java/com/beautyflow/
        │   │   ├── controller/    # 🎮 Endpoints REST
        │   │   ├── service/       # ⚙️ Regras de negócio
        │   │   ├── repository/    # 🗄️ Spring Data JPA
        │   │   ├── model/         # 🧬 Entidades JPA
        │   │   ├── dto/           # ✉️ DTOs request/response
        │   │   ├── config/        # 🔧 SecurityConfig, SwaggerConfig
        │   │   ├── exception/     # 💥 GlobalExceptionHandler
        │   │   └── security/      # 🛡️ JWT Filter, UserDetails
        │   └── resources/
        │       ├── application.yml
        │       ├── application-dev.yml
        │       ├── application-prod.yml
        │       ├── db/migration/  # 📜 Scripts Flyway (V1__, V2__...)
        │       └── templates/     # 📧 Templates Thymeleaf (e-mails)
        └── test/                  # 🧪 Testes unitários e integração
```
 
---
 
## 🎥 Demonstração
 
### 🌐 Aplicação Web
 
| Tela | Descrição |
|---|---|
| **Página Inicial (Home)** | Portal público com lista de serviços e botão de agendamento |
| **Agendamento Online** | Seleção de serviço → profissional → data/hora → confirmação |
| **Login / Cadastro** | Autenticação JWT com formulário de registro |
| **Dashboard Admin** | Gráficos de atendimentos, receita diária e serviços mais procurados |
| **Gestão de Agenda** | Calendário visual com agendamentos do dia por profissional |
| **Relatório Financeiro** | Extrato de receitas por período, profissional e forma de pagamento |
 
### 💻 Exemplo de Saída no Terminal (API)
 
```bash
# Listar horários disponíveis de um profissional
curl -X GET 'http://localhost:8080/api/profissionais/1/disponibilidade?data=2025-06-15' \
     -H 'Authorization: Bearer <jwt-token>'
```
 
**Saída esperada:**
 
```json
{
  "profissionalId": 1,
  "profissionalNome": "Ana Paula",
  "data": "2025-06-15",
  "horariosDisponiveis": [
    { "hora": "09:00", "disponivel": true },
    { "hora": "09:30", "disponivel": false },
    { "hora": "10:00", "disponivel": true },
    { "hora": "10:30", "disponivel": true }
  ]
}
```
 
---
 
## 🧪 Testes
 
### Testes Unitários e de Integração
 
```bash
# Back-end (JUnit 5 + Mockito)
cd backend
./mvnw test
 
# Front-end (Vitest + Testing Library)
cd frontend
npm run test
```
 
### Testes End-to-End (E2E)
 
```bash
# Cypress
cd frontend
npm run test:e2e
```
 
---
 
## 🔗 Documentações utilizadas
 
- 📖 **React:** [react.dev/reference/react](https://react.dev/reference/react)
- 📖 **Vite:** [vitejs.dev/config](https://vitejs.dev/config/)
- 📖 **Tailwind CSS:** [tailwindcss.com/docs](https://tailwindcss.com/docs)
- 📖 **Spring Boot:** [docs.spring.io/spring-boot](https://docs.spring.io/spring-boot/docs/current/reference/html/)
- 📖 **Spring Security:** [docs.spring.io/spring-security](https://docs.spring.io/spring-security/reference/)
- 📖 **Flyway:** [flywaydb.org/documentation](https://flywaydb.org/documentation/)
- 📖 **Docker:** [docs.docker.com](https://docs.docker.com/)
- 📖 **PlantUML:** [plantuml.com](https://plantuml.com/)
- 📖 **Mermaid:** [mermaid.js.org](https://mermaid.js.org/)
- 📖 **Conventional Commits:** [conventionalcommits.org](https://www.conventionalcommits.org/en/v1.0.0/)
---
 
## 🤝 Contribuição
 
1. Faça um `fork` do projeto.
2. Crie uma branch para sua feature: `git checkout -b feature/minha-feature`
3. Commit suas mudanças: `git commit -m 'feat: Adiciona funcionalidade X'`
4. Push para a branch: `git push origin feature/minha-feature`
5. Abra um **Pull Request**.
> Utilize [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) para as mensagens de commit.
 
---
 
## 🙏 Agradecimentos
 
- [**Prof. Dr. João Paulo Aramuni**](https://github.com/joaopauloaramuni) — Pelos ensinamentos sobre Arquitetura de Software, Padrões de Projeto e pela estrutura deste template de documentação.
- [**PUC Minas — Engenharia de Software**](https://www.instagram.com/engsoftwarepucminas/) — Pelo apoio institucional e fomento às boas práticas de engenharia.
- [**Baeldung**](https://www.baeldung.com/) — Pelos tutoriais detalhados de Spring Boot e Spring Security.
- [**shadcn/ui**](https://ui.shadcn.com/) — Pela biblioteca de componentes React acessível e customizável.
