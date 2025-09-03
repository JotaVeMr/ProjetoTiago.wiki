> # Diagrama Entidade Relacionamento  

### Um Diagrama de Entidade-Relacionamento (DER) é uma representação visual de um banco de dados. Ele usa entidades , atributos  e relacionamentos.
### O DER também define a cardinalidade, que mostra como as entidades se conectam, como um-para-um, um-para-muitos ou muitos-para-muitos. Em essência, ele é um mapa que simplifica a estrutura de um banco de dados, tornando mais fácil entender as conexões entre os dados antes de começar a construir o sistema.

***

```mermaid

erDiagram
    USUARIO {
        int id_usuario PK
    }

    MEDICAMENTO {
        int id PK
        string nome
        string dosagem
        date dataInicio
        time horario
    }

    DIA_MEDICAMENTO {
        int id PK
        int idMedicamento FK
        string diaSemana
    }

    

    HISTORICO {
        int id PK
        
    }

    DOSE_CONFIRMADA {
        int id PK
        int idMedicamento FK
        datetime horarioConfirmacao
        int idHistorico FK
    }

    %% RELACIONAMENTOS
    USUARIO ||--o{ MEDICAMENTO : "tem"
    MEDICAMENTO ||--o{ DIA_MEDICAMENTO : "ocorre_em"
    USUARIO ||--o{ HISTORICO : "possui"
    HISTORICO ||--o{ DOSE_CONFIRMADA : "registra"
    MEDICAMENTO ||--o{ DOSE_CONFIRMADA : "confirmado"


````
***
> ## Dicionário de Dados

<img width="980" height="425" alt="image" src="https://github.com/user-attachments/assets/7edce5bc-c67e-4c40-89fd-7757225e56b3" />
