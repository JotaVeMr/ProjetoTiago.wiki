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

     
    Usuario "1" -- "1" Historico: 
    Usuario "1" -- "0..*" Medicamento: 
    Historico "1" -- "1..*" DoseConfirmada: 
````
***

### Dicionário de Dados

<img width="684" height="481" alt="image" src="https://github.com/user-attachments/assets/7cf57c99-fc1f-459c-bc95-91d3fae76100" />