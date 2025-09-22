> # Diagrama Entidade Relacionamento  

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

<img width="980" height="425" alt="image" src="https://github.com/user-attachments/assets/7edce5bc-c67e-4c40-89fd-7757225e56b3" />
