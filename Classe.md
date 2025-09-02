##  Diagrama de Classe

### O diagrama de classes é um diagrama estático de estrutura UML que apresenta a organização do sistema projetado no nível de classes e interfaces, mostra seus recursos, restrições e relacionamentos - associações, generalizações, dependências, etc[1](https://2019-2-arquitetura-desenho.github.io/wiki/dinamica_seminario_III/diagrama_classes/#fn:1). Nesse diagrama, procura-se formular as classes, seus atributos (propriedades) e métodos.

***

```mermaid

classDiagram
    class Usuario {
        +id_usuario: int
        --
        +gerenciarMedicamentos()
    }

    class Medicamento {
        +id: int
        +nome: string
        +dosagem: string
        +dataInicio: date
        +horario: time
        +dias: array
        --
        +editar()
        +excluir()
    }

    class AgendaDiaria {
        +id: int
        +data: date
        --
        +obterMedicamentosPorData()
    }

    class Historico {
        +id: int
        --
        +registrarDose()
        +obterHistorico()
    }

    class DoseConfirmada {
        +id: int
        +idMedicamento: int
        +horarioConfirmacao: datetime
        --
        +confirmarDose()
    }

    Usuario "1" -- "1" AgendaDiaria: 
    Usuario "1" -- "1" Historico: 
    Usuario "1" -- "0..*" Medicamento: 
    Medicamento "1" -- "1..*" AgendaDiaria: 
    AgendaDiaria "1" -- "1..*" Medicamento: 
    Historico "1" -- "1..*" DoseConfirmada: 
````
***

### Dicionário de Dados

<img width="675" height="491" alt="image" src="https://github.com/user-attachments/assets/a6d7b154-705d-4b5b-9d40-b18eb743b355" />