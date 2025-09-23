> ## Diagrama Entidade Relacionamento  

### Um Diagrama de Entidade-Relacionamento (DER) é uma representação visual de um banco de dados. Ele usa entidades , atributos  e relacionamentos.
### O DER também define a cardinalidade, que mostra como as entidades se conectam, como um-para-um, um-para-muitos ou muitos-para-muitos. Em essência, ele é um mapa que simplifica a estrutura de um banco de dados, tornando mais fácil entender as conexões entre os dados antes de começar a construir o sistema.

***

```mermaid

erDiagram
    USUARIO {
        int     id            PK
        string  nome
        string  sobrenome
        string  sexo
        string  pin
    }

    MEDICAMENTO {
        int     id            PK
        int     usuarioId     FK
        string  nome
        string  tipo
        string  dose
        datetime dataHoraAgendamento
        date    dataInicio
        date    dataFim
        bool    isTaken
        bool    isIgnored
        bool    isPendente
    }

    HISTORICO {
        int     id            PK
        int     usuarioId     FK
        datetime criadoEm
        string  observacao
    }

    DOSE_CONFIRMADA {
        int     id            PK
        int     medicamentoId FK
        int     historicoId   FK
        datetime horarioConfirmacao
        string  status
    }

    USUARIO       ||--o{ MEDICAMENTO     : possui
    USUARIO       ||--o{ HISTORICO       : possui
    HISTORICO     ||--o{ DOSE_CONFIRMADA : registra
    MEDICAMENTO   ||--o{ DOSE_CONFIRMADA : confirma


````
***
> ## Dicionário de Dados

## Tabela: USUARIO
| Atributo   | Tipo   | Descrição |
|------------|--------|-----------|
| id         | int    | Identificador único do usuário (PK). |
| nome       | string | Nome do usuário. |
| sobrenome  | string | Sobrenome do usuário. |
| sexo       | string | Sexo do usuário (`masculino`, `feminino`, `outro`). |
| pin        | string | PIN usado apenas para autenticação ao excluir perfil. |

---

## Tabela: MEDICAMENTO
| Atributo            | Tipo     | Descrição |
|----------------------|----------|-----------|
| id                   | int      | Identificador único do medicamento (PK). |
| usuarioId            | int      | Identificador do usuário associado (FK). |
| nome                 | string   | Nome do medicamento. |
| tipo                 | string   | Tipo de medicamento (ex.: comprimido, xarope, etc.). |
| dose                 | string   | Dosagem do medicamento (ex.: 10ml, 1cp, etc.). |
| dataHoraAgendamento  | datetime | Data e hora agendada para o uso do medicamento. |
| dataInicio           | date     | Data de início do tratamento. |
| dataFim              | date     | Data de fim do tratamento. |
| isTaken              | bool     | Indica se a dose foi tomada. |
| isIgnored            | bool     | Indica se a dose foi marcada como esquecida. |
| isPendente           | bool     | Indica se a dose está pendente. |

---

## Tabela: HISTORICO
| Atributo   | Tipo     | Descrição |
|------------|----------|-----------|
| id         | int      | Identificador único do histórico (PK). |
| usuarioId  | int      | Identificador do usuário relacionado (FK). |
| criadoEm   | datetime | Data e hora em que o histórico foi criado. |
| observacao | string   | Observações adicionais relacionadas ao histórico. |

---

## Tabela: DOSE_CONFIRMADA
| Atributo          | Tipo     | Descrição |
|-------------------|----------|-----------|
| id                | int      | Identificador único da confirmação (PK). |
| medicamentoId     | int      | Identificador do medicamento relacionado (FK). |
| historicoId       | int      | Registro do histórico associado (FK). |
| horarioConfirmacao| datetime | Data e hora em que a dose foi confirmada/reagendada. |
| status            | string   | Status da dose (`Tomado`, `Esquecido`, `Pendente`). |
