##  Diagrama de Classe

### O diagrama de classes é um diagrama estático de estrutura UML que apresenta a organização do sistema projetado no nível de classes e interfaces, mostra seus recursos, restrições e relacionamentos - associações, generalizações, dependências, etc[1](https://2019-2-arquitetura-desenho.github.io/wiki/dinamica_seminario_III/diagrama_classes/#fn:1). Nesse diagrama, procura-se formular as classes, seus atributos (propriedades) e métodos.

***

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
    Usuario "1" -- "1" Historico: 
    Usuario "1" -- "0..*" Medicamento: 
    Medicamento "1" -- "1..*" AgendaDiaria: 
    AgendaDiaria "1" -- "1..*" Medicamento: 
    Historico "1" -- "1..*" DoseConfirmada: 

````
***

### Dicionário de Dados

<img width="1015" height="558" alt="image" src="https://github.com/user-attachments/assets/23f95b7e-307c-4632-b598-b421d418c761" />
