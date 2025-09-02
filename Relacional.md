> # Diagrama Entidade Relacionamento  

### Um Diagrama de Entidade-Relacionamento (DER) é uma representação visual de um banco de dados. Ele usa entidades , atributos  e relacionamentos.
### O DER também define a cardinalidade, que mostra como as entidades se conectam, como um-para-um, um-para-muitos ou muitos-para-muitos. Em essência, ele é um mapa que simplifica a estrutura de um banco de dados, tornando mais fácil entender as conexões entre os dados antes de começar a construir o sistema.

***

```mermaid

erDiagram
    Usuario {
        int id_usuario PK
    }
    Medicamento {
        int id PK
        string nome
        string dosagem
        date dataInicio
        time horario
        array dias
    }
    AgendaDiaria {
        int id PK
        date data
    }
    Historico {
        int id PK
    }
    DoseConfirmada {
        int id PK
        int idMedicamento FK
        datetime horarioConfirmacao
    }

    Usuario ||--|{ Medicamento : gerencia
    Usuario ||--|| AgendaDiaria : tem
    Usuario ||--|| Historico : tem
    Medicamento ||--|{ AgendaDiaria : agendado_em
    AgendaDiaria ||--|{ Medicamento : contem
    Historico ||--|{ DoseConfirmada : registra

````
***
> ## Dicionário de Dados

<img width="1179" height="514" alt="image" src="https://github.com/user-attachments/assets/6376fd6a-1fe9-4bd4-8fe5-f794b5dc1750" />
