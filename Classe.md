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

# 📖 Dicionário de Dados — pharmSync (Diagrama de Classes)

---

## Classe: USUARIO
| Atributo / Método            | Tipo     | Descrição |
|-------------------------------|----------|-----------|
| id                            | int      | Identificador único do usuário. |
| nome                          | string   | Nome do usuário. |
| sobrenome                     | string   | Sobrenome do usuário. |
| sexo                          | enum     | Sexo do usuário (`masculino`, `feminino`, `outro`). |
| pin                           | string   | PIN usado apenas para autenticação ao excluir perfil. |
| nomeCompleto()                | string   | Retorna o nome completo do usuário. |
| autenticarParaExclusao(pin)   | bool     | Verifica o PIN para permitir exclusão do perfil. |

---

## Classe: MEDICAMENTO
| Atributo / Método              | Tipo       | Descrição |
|--------------------------------|------------|-----------|
| id                             | int        | Identificador único do medicamento. |
| usuarioId                      | int        | Identificador do usuário associado. |
| nome                           | string     | Nome do medicamento. |
| tipo                           | string     | Tipo de medicamento (ex.: comprimido, xarope). |
| dose                           | string     | Dose prescrita (ex.: 10ml, 1cp). |
| dataHoraAgendamento            | datetime   | Data e hora agendadas para a dose. |
| dataInicio                     | date       | Data de início do tratamento. |
| dataFim                        | date       | Data de fim do tratamento. |
| isTaken                        | bool       | Indica se a dose foi tomada. |
| isIgnored                      | bool       | Indica se a dose foi ignorada. |
| isPendente                     | bool       | Indica se a dose está pendente. |
| getScheduledDateTime()         | DateTime   | Retorna a data/hora agendada da dose. |
| getScheduledTimeOfDay()        | TimeOfDay  | Retorna apenas a hora agendada da dose. |
| marcarTomado()                 | void       | Marca o medicamento como tomado. |
| marcarEsquecido()              | void       | Marca o medicamento como esquecido. |
| marcarPendenteAutomaticoAgora()| void       | Atualiza automaticamente para pendente. |

---

## Classe: HISTORICO
| Atributo / Método    | Tipo       | Descrição |
|-----------------------|------------|-----------|
| id                    | int        | Identificador único do histórico. |
| usuarioId             | int        | Usuário ao qual o histórico pertence. |
| criadoEm              | datetime   | Data e hora da criação do histórico. |
| adicionarEvento(dose) | void       | Adiciona uma dose confirmada ao histórico. |
| obterEventos()        | list       | Retorna as doses confirmadas associadas. |

---

## Classe: DOSE_CONFIRMADA
| Atributo / Método    | Tipo       | Descrição |
|-----------------------|------------|-----------|
| id                    | int        | Identificador único da confirmação de dose. |
| medicamentoId         | int        | Medicamento ao qual a dose está vinculada. |
| historicoId           | int        | Histórico ao qual a confirmação pertence. |
| horarioConfirmacao    | datetime   | Data/hora da confirmação ou reagendamento. |
| status                | enum       | Status da dose (`Tomado`, `Esquecido`, `Pendente`). |

---

## Classe: PERFILSERVICE
| Atributo / Método             | Tipo     | Descrição |
|--------------------------------|----------|-----------|
| perfilAtivo                    | Usuario  | Perfil de usuário atualmente ativo no sistema. |
| selecionarPerfil(u)            | void     | Define um usuário como perfil ativo. |
| trocarPerfil(u)                | void     | Troca para outro perfil de usuário. |
| removerPerfilComPin(u, pin)    | bool     | Remove o perfil se o PIN informado for válido. |

---

## Enum: SEXO
| Valor       | Descrição |
|-------------|-----------|
| masculino   | Usuário do sexo masculino. |
| feminino    | Usuário do sexo feminino. |
| outro       | Usuário que não se identifica como masculino ou feminino. |

---

## Enum: STATUSDOSE
| Valor     | Descrição |
|-----------|-----------|
| Tomado    | Dose foi confirmada como tomada. |
| Esquecido | Dose foi marcada como esquecida. |
| Pendente  | Dose ainda está pendente. |
