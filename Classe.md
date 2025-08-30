##  Diagrama de Classe


```mermaid

classDiagram
    class Usuario {
        +id_usuario: int
        }

    class Medicamento {
        +id: int
        +nome: string
        +dosagem: string
        +dataInicio: date
        +horario: time
        +dias: array
    }
    class AgendaDiaria {
        +id: int
        +data: date
    }
    class Historico {
        +id: int
    }
    class DoseConfirmada {
        +id: int
        +idMedicamento: int
        +horarioConfirmacao: datetime
    }

    Usuario "1" -- "1" AgendaDiaria: 
    Usuario "1" -- "1" Historico: t
    Usuario "1" -- "0..*" Medicamento: 
    Medicamento "1" -- "1..*" AgendaDiaria: 
    AgendaDiaria "1" -- "1..*" Medicamento: 
    Historico "1" -- "1..*" DoseConfirmada: 

````
***

### Dicionário de Dados

<img width="1015" height="558" alt="image" src="https://github.com/user-attachments/assets/23f95b7e-307c-4632-b598-b421d418c761" />
