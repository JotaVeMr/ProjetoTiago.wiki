##  Diagrama de Classe

### O diagrama de classes é um diagrama estático de estrutura UML que apresenta a organização do sistema projetado no nível de classes e interfaces, mostra seus recursos, restrições e relacionamentos - associações, generalizações, dependências, etc[1](https://2019-2-arquitetura-desenho.github.io/wiki/dinamica_seminario_III/diagrama_classes/#fn:1). Nesse diagrama, procura-se formular as classes, seus atributos (propriedades) e métodos.

***

```mermaid

classDiagram

class Usuario {
  +int? id
  +String nome
  +String sobrenome
  +Sexo sexo
  +String pin  
  +String get nomeCompleto()
  +autenticarParaExclusao(pin: String) bool
}

class Medicamento {
  +int? id
  +int? usuarioId
  +String nome
  +String tipo
  +String dose
  +String dataHoraAgendamento 
  +String dataInicio          
  +String dataFim             
  +bool isTaken               
  +bool isIgnored             
  +bool isPendente            
  +DateTime get scheduledDateTime()
  +TimeOfDay get scheduledTimeOfDay()
  +marcarTomado()
  +marcarEsquecido()
  +marcarPendenteAutomatico(agora: DateTime)
  +pertenceAoDia(dia: DateTime) bool  
}

class Historico {
  +int? id
  +DateTime criadoEm
  +adicionarEventoDose(ev: DoseConfirmada)
  +List~DoseConfirmada~ obterEventos()
}

class DoseConfirmada {
  +int? id
  +int medicamentoId
  +DateTime horarioConfirmacao
  +StatusDose status  // TOMADO | ESQUECIDO
}

%% ========= Serviços / Orquestração de caso de uso =========
class PerfilService {
  +Usuario? perfilAtivo
  +selecionarPerfil(u: Usuario)
  +trocarPerfil(u: Usuario)
  +removerPerfilComPin(u: Usuario, pin: String) bool
}



%% ========= Relacionamentos =========
Usuario "1" o-- "0..*" Medicamento : possui
Medicamento "1" --> "0..*" DoseConfirmada : gera
Usuario "1" ..> PerfilService : utiliza
Historico "1" --> "0..*" DoseConfirmada : agrega

%% ========= Enumerações (conceituais) =========
class Sexo {
  
  masculino
  feminino
  outro
}

class StatusDose {
  TOMADO
  ESQUECIDO
  PENDENTE

}



````
***

### Dicionário de Dados

<img width="760" height="545" alt="image" src="https://github.com/user-attachments/assets/542ab1a1-596a-424c-b25e-5b86cc578f09" />