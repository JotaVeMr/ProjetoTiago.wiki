> ## Diagrama Entidade Relacionamento  

### Um Diagrama de Entidade-Relacionamento (DER) é uma representação visual de um banco de dados. Ele usa entidades , atributos  e relacionamentos.
### O DER também define a cardinalidade, que mostra como as entidades se conectam, como um-para-um, um-para-muitos ou muitos-para-muitos. Em essência, ele é um mapa que simplifica a estrutura de um banco de dados, tornando mais fácil entender as conexões entre os dados antes de começar a construir o sistema.

***

```mermaid

erDiagram
    USUARIO {
        int      id                   PK
        string   nome
        string   sobrenome
        string   sexo                 "masculino|feminino|outro"
        string   pin                  "pode ser vazio"
        string   temaPreferido        "CLARO|ESCURO|SISTEMA"
    }

    MEDICAMENTO {
        int      id                   PK
        int      usuarioId            FK
        string   nome
        string   tipo
        string   dose
        text     dataHoraAgendamento  "ISO8601"
        text     dataInicio           "yyyy-MM-dd"
        text     dataFim              "yyyy-MM-dd"
        bool     isTaken              "0|1"
        bool     isIgnored            "0|1"
        bool     isPendente           "0|1"
    }

    TRATAMENTOS {
        int      id                   PK
        int      medicamentoId        FK
        text     inicio
        text     fim
        text     repeticao
    }

    HISTORICO {
        int      id                   PK
        int      usuarioId            FK
        datetime criadoEm
        string   observacao           "pode ser nulo"
    }

    DOSE_CONFIRMADA {
        int      id                   PK
        int      medicamentoId        FK
        int      historicoId          FK
        datetime horarioConfirmacao
        string   status               "TOMADO|ESQUECIDO|PENDENTE"
    }

    NOTIFICACAO_AGENDADA {
        int      id                   PK
        int      medicamentoId        FK
        datetime horarioDisparo
        string   statusEnvio          "AGENDADA|DISPARADA|CANCELADA"
        string   acaoPadrao           "TOMAR|ADIAR|IGNORAR"
    }

    CONFIG_APP {
        int      id                   PK
        bool     PrimeiroAcesso "true/false"
        bool     PerfilCadastrado  "true/false"
    }

    %% RELACIONAMENTOS
    USUARIO           ||--o{ MEDICAMENTO          : possui
    USUARIO           ||--o{ HISTORICO            : possui
    MEDICAMENTO       ||--o{ TRATAMENTOS          : define
    HISTORICO         ||--o{ DOSE_CONFIRMADA      : registra
    MEDICAMENTO       ||--o{ DOSE_CONFIRMADA      : confirma
    MEDICAMENTO       ||--o{ NOTIFICACAO_AGENDADA : agenda

````
***
> ## Dicionário de Dados

## Tabela: USUARIO
Representa um perfil cadastrado no aplicativo (por exemplo, "João", "Minha mãe"). Cada perfil tem PIN próprio, preferência de tema própria e seus próprios medicamentos e histórico.

| Atributo        | Tipo    | Descrição |
|-----------------|---------|-----------|
| id              | int     | Identificador único do usuário (PK). |
| nome            | string  | Nome do usuário. |
| sobrenome       | string  | Sobrenome do usuário. |
| sexo            | string  | Sexo do usuário (`masculino`, `feminino`, `outro`). |
| pin             | string  | PIN usado apenas para autenticação ao excluir perfil / ações sensíveis. |
| temaPreferido   | string  | Preferência de tema visual do aplicativo para este usuário (`CLARO`, `ESCURO`, `SISTEMA`). |

---

## Tabela: MEDICAMENTO
Representa um medicamento agendado para um usuário, incluindo dose, horário e período ativo do tratamento. É também a base para gerar notificações e lembretes.

| Atributo             | Tipo      | Descrição |
|----------------------|-----------|-----------|
| id                   | int       | Identificador único do medicamento (PK). |
| usuarioId            | int       | Identificador do usuário associado (FK → USUARIO.id). |
| nome                 | string    | Nome do medicamento. |
| tipo                 | string    | Tipo de medicamento (ex.: comprimido, cápsula, xarope, spray nasal etc.). |
| dose                 | string    | Dosagem do medicamento (ex.: `10 ml`, `1 comprimido`). |
| dataHoraAgendamento  | datetime  | Data e hora agendada para tomar a dose. |
| dataInicio           | date      | Data de início do tratamento. |
| dataFim              | date      | Data de fim do tratamento. |
| isTaken              | bool      | Indica se a dose foi marcada como "tomada". |
| isIgnored            | bool      | Indica se a dose foi marcada como "esquecida". |
| isPendente           | bool      | Indica se a dose está pendente/atrasada (passou do horário e ainda não foi confirmada). |

---

## Tabela: TRATAMENTOS
Armazena padrões de repetição / recorrência associados a um medicamento (por exemplo: "3x ao dia por 7 dias"). É útil para reconstruir agendamentos futuros.

| Atributo        | Tipo   | Descrição |
|-----------------|--------|-----------|
| id              | int    | Identificador único do tratamento (PK). |
| medicamentoId   | int    | Identificador do medicamento associado (FK → MEDICAMENTO.id). |
| inicio          | string | Início planejado do ciclo de repetição (pode representar data/hora). |
| fim             | string | Fim planejado do ciclo de repetição. |
| repeticao       | string | Regra de repetição (ex.: "a cada 8h", "1x/dia", "toda noite"). |

---

## Tabela: HISTORICO
Representa um agrupador de eventos clínicos relacionados ao uso de medicamentos de um usuário (tomas realizadas, doses esquecidas, etc.). Serve para gerar relatórios de adesão.

| Atributo    | Tipo      | Descrição |
|-------------|-----------|-----------|
| id          | int       | Identificador único do histórico (PK). |
| usuarioId   | int       | Identificador do usuário relacionado (FK → USUARIO.id). |
| criadoEm    | datetime  | Data e hora em que o histórico foi criado. |
| observacao  | string    | Observações adicionais registradas no histórico (ex.: "médico alterou dose", "relatou enjoo"). |

---

## Tabela: DOSE_CONFIRMADA
Registra cada evento de confirmação de dose. Cada linha representa um momento específico em que o usuário marcou uma dose como "tomada", "esquecida" ou deixou "pendente". Essas informações podem ser usadas depois para relatórios clínicos ou acompanhamento familiar.

| Atributo            | Tipo      | Descrição |
|---------------------|-----------|-----------|
| id                  | int       | Identificador único da confirmação (PK). |
| medicamentoId       | int       | Identificador do medicamento relacionado (FK → MEDICAMENTO.id). |
| historicoId         | int       | Identificador do histórico associado (FK → HISTORICO.id). |
| horarioConfirmacao  | datetime  | Data e hora em que a dose foi confirmada, adiada ou marcada. |
| status              | string    | Status registrado para a dose naquele momento (`Tomado`, `Esquecido`, `Pendente`). |

---

## Tabela: NOTIFICACAO_AGENDADA
Registra um lembrete que o app agenda para avisar o usuário de tomar um medicamento em um determinado horário. Também guarda o estado dessa notificação para saber se ela já disparou, foi cancelada, etc.

| Atributo         | Tipo      | Descrição |
|------------------|-----------|-----------|
| id               | int       | Identificador único da notificação (PK). |
| medicamentoId    | int       | Medicamento associado a esse lembrete (FK → MEDICAMENTO.id). |
| horarioDisparo   | datetime  | Data e hora em que a notificação deve ser disparada no dispositivo. |
| statusEnvio      | string    | Situação atual da notificação: `AGENDADA`, `DISPARADA`, `CANCELADA`. |
| acaoPadrao       | string    | Ação sugerida ao usuário quando a notificação dispara: `TOMAR`, `ADIAR`, `IGNORAR`. |

---

## Tabela: CONFIG_APP
Guarda informações globais de execução do aplicativo. Ela existe para implementar o onboarding (primeiro acesso / boas-vindas) e o bloqueio de "você precisa cadastrar um perfil antes de usar".

| Atributo             | Tipo  | Descrição |
|----------------------|-------|-----------|
| id                   | int   | Identificador único da configuração (PK). Geralmente haverá apenas um registro. |
| firstRun             | bool  | Indica se é a primeira vez que o aplicativo está sendo executado (`true` na primeira abertura). |
| hasPerfilCadastrado  | bool  | Indica se já existe pelo menos um usuário cadastrado. Se `false`, o app exige o cadastro imediato de perfil. |
