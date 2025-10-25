> ##  Diagrama de Classe

### O diagrama de classes é um diagrama estático de estrutura UML que apresenta a organização do sistema projetado no nível de classes e interfaces, mostra seus recursos, restrições e relacionamentos - associações, generalizações, dependências, etc[1](https://2019-2-arquitetura-desenho.github.io/wiki/dinamica_seminario_III/diagrama_classes/#fn:1). Nesse diagrama, procura-se formular as classes, seus atributos (propriedades) e métodos.

***

````mermaid

classDiagram

%% ================== CLASSES DE DOMÍNIO PRINCIPAIS ==================

class Usuario {
  +id: int?
  +nome: String
  +sobrenome: String
  +sexo: Sexo
  +pin: String
  +nomeCompleto(): String
  +autenticarParaExclusao(pin: String): bool
}

class Medicamento {
  +id: int?
  +usuarioId: int
  +nome: String
  +tipo: String
  +dose: String
  +dataHoraAgendamento: String
  +dataInicio: String
  +dataFim: String
  +isTaken: bool
  +isIgnored: bool
  +isPendente: bool
  +scheduledDateTime(): DateTime
  +scheduledTimeOfDay(): TimeOfDay
  +marcarTomado(): void
  +marcarEsquecido(): void
  +marcarPendenteAutomatico(agora: DateTime): void
  +pertenceAoDia(dia: DateTime): bool
}

class Historico {
  +id: int?
  +usuarioId: int
  +criadoEm: DateTime
  +adicionarEventoDose(ev: DoseConfirmada): void
  +obterEventos(): List~DoseConfirmada~
}

class DoseConfirmada {
  +id: int?
  +medicamentoId: int
  +historicoId: int
  +horarioConfirmacao: DateTime
  +status: StatusDose
}

%% ================== FUNCIONALIDADES NOVAS ==================

class Onboarding {
  +PrimeiraVez: bool
  +PerfilCadastrado: bool
  +exibirBoasVindas(): void
  +exigirCadastroPerfil(): void
}

class Tema  {
  +temaAtual: Tema 
  +aplicarTema(modo: Tema ): void
  +salvarPreferencia(modo: Tema ): void
  +carregarPreferencia(): Tema 
}

class CompartilhamentoService {
  +gerarResumoMedicamentos(u: Usuario, meds: List~Medicamento~, dia: DateTime?, inicio: DateTime?, fim: DateTime?): String
  +copiarParaAreaDeTransferencia(texto: String): void
  +compartilharViaApps(texto: String): void
}

class NotificacaoService {
  +agendarLembrete(med: Medicamento, quando: DateTime): void
  +reagendarDepoisEdicao(med: Medicamento): void
  +cancelarLembrete(medicamentoId: int): void
  +dispararNotificacaoAgora(med: Medicamento): void
  +registrarAcaoUsuario(medicamentoId: int, acao: AcaoNotificacao): void
}

class NotificacaoAgendada {
  +id: int?
  +medicamentoId: int
  +horarioDisparo: DateTime
  +statusEnvio: StatusEnvioNotificacao
  +acaoPadrao: AcaoDefaultNotificacao
}

class PerfilService {
  +perfilAtivo: Usuario?
  +selecionarPerfil(u: Usuario): void
  +trocarPerfil(u: Usuario): void
  +removerPerfilComPin(u: Usuario, pin: String): bool
}

%% ================== ENUMS ==================

class Sexo {
  <<enumeration>>
  masculino
  feminino
  outro
}

class StatusDose {
  <<enumeration>>
  TOMADO
  ESQUECIDO
  PENDENTE
}

class Tema {
  <<enumeration>>
  CLARO
  ESCURO
  SISTEMA
}

class AcaoNotificacao {
  <<enumeration>>
  TOMAR_AGORA
  ADIAR
  ESQUECIDO
}

class StatusEnvioNotificacao {
  <<enumeration>>
  AGENDADA
  DISPARADA
  CANCELADA
}

class AcaotNotificacao {
  <<enumeration>>
  TOMAR
  ADIAR
  IGNORAR
}

%% ================== RELACIONAMENTOS ==================

Usuario "1" o-- "0..*" Medicamento : possui
Usuario "1" o-- "0..1" Historico : tem

Historico "1" --> "0..*" DoseConfirmada : agrega
Medicamento "1" --> "0..*" DoseConfirmada : gera

Medicamento "1" --> "0..*" NotificacaoAgendada : agenda

PerfilService ..> Usuario : gerencia
Onboarding ..> Usuario : exige cadastro inicial
Tema..> Usuario : aplica tema
CompartilhamentoService ..> Medicamento : gera resumo
NotificacaoService ..> Medicamento : agenda lembrete
NotificacaoService ..> NotificacaoAgendada : controla envio

````

***

>## Dicionário de Dados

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

## Classe: ONBOARDING
| Atributo / Método        | Tipo  | Descrição |
|--------------------------|-------|-----------|
| PrimeiroAcesso           | bool  | Indica se é a primeira vez que o aplicativo está sendo aberto. |
| PerfilCadastrado         | bool  | Indica se já existe pelo menos um perfil de usuário cadastrado. |
| exibirBoasVindas()       | void  | Exibe mensagens/telas de introdução e instruções de uso no primeiro acesso. |
| exigirCadastroPerfil()   | void  | Obriga o usuário a cadastrar um perfil antes de continuar usando o app. |

---

## Classe: Tema
| Atributo / Método        | Tipo           | Descrição |
|--------------------------|----------------|-----------|
| temaAtual                | Tema           | Tema visual atual aplicado no app. |
| aplicarTema(modo)        | void           | Aplica o tema escolhido (claro, escuro ou seguir sistema). |
| salvarPreferencia(modo)  | void           | Salva a preferência de tema para uso futuro. |
| carregarPreferencia()    | Tema           | Retorna a preferência de tema salva anteriormente. |

---

## Enum: Tema
| Valor    | Descrição |
|----------|-----------|
| CLARO    | Força o aplicativo a usar o modo claro. |
| ESCURO   | Força o aplicativo a usar o modo escuro. |
| SISTEMA  | Faz o aplicativo seguir automaticamente o tema definido no sistema operacional do dispositivo. |

---

## Classe: COMPARTILHAMENTOSERVICE
| Atributo / Método                                                 | Tipo    | Descrição |
|-------------------------------------------------------------------|---------|-----------|
| gerarResumoMedicamentos(u, meds, dia, inicio, fim)                | string  | Gera um texto formatado com os dados do paciente e dos medicamentos (nome, dose, horário, período de tratamento). |
| copiarParaAreaDeTransferencia(texto)                              | void    | Copia o texto gerado para a área de transferência do dispositivo. |
| compartilharViaApps(texto)                                        | void    | Abre o compartilhamento nativo (WhatsApp, e-mail, SMS etc.) com o texto pronto. |

---

## Classe: NOTIFICACAOSERVICE
| Atributo / Método                             | Tipo  | Descrição |
|-----------------------------------------------|-------|-----------|
| agendarLembrete(med, quando)                  | void  | Agenda uma notificação para lembrar o usuário de tomar um medicamento em uma data e hora específicas. |
| reagendarDepoisEdicao(med)                    | void  | Atualiza o agendamento da notificação após o usuário alterar o horário do medicamento. |
| cancelarLembrete(medicamentoId)               | void  | Cancela notificações pendentes ligadas a um determinado medicamento. |
| dispararNotificacaoAgora(med)                 | void  | Dispara imediatamente uma notificação (por exemplo, para teste). |
| registrarAcaoUsuario(medicamentoId, acao)     | void  | Registra a ação escolhida pelo usuário diretamente na notificação (Tomar agora, Adiar, Marcar como esquecido) e atualiza o status da dose. |

---

## Classe: NOTIFICACAOAGENDADA
| Atributo / Método     | Tipo                     | Descrição |
|-----------------------|--------------------------|-----------|
| id                    | int                      | Identificador único da notificação agendada. |
| medicamentoId         | int                      | Identificador do medicamento ao qual essa notificação está associada. |
| horarioDisparo        | datetime                 | Data e hora em que a notificação deve ser exibida. |
| statusEnvio           | StatusEnvioNotificacao   | Situação atual do lembrete (agendado, disparado ou cancelado). |
| acaoPadrao            | AcaoDefaultNotificacao   | Ação principal sugerida ao usuário quando a notificação toca (por exemplo: Tomar agora). |

---

## Enum: STATUSENVIONOTIFICACAO
| Valor      | Descrição |
|------------|-----------|
| AGENDADA   | A notificação foi criada e está programada para disparar no horário definido. |
| DISPARADA  | A notificação já foi exibida para o usuário. |
| CANCELADA  | A notificação foi cancelada e não será exibida. |

---

## Enum: ACAODEFAULTNOTIFICACAO
| Valor   | Descrição |
|---------|-----------|
| TOMAR   | Define "Tomar agora" como ação principal sugerida ao usuário. |
| ADIAR   | Sugere adiar o lembrete para mais tarde. |
| IGNORAR | Sugere ignorar aquela dose específica. |

---

## Enum: ACAONOTIFICACAO
| Valor            | Descrição |
|------------------|-----------|
| TOMAR_AGORA      | Usuário confirmou que tomou o medicamento agora através da própria notificação. |
| ADIAR            | Usuário pediu para ser lembrado novamente mais tarde. |
| MARCAR_ESQUECIDO | Usuário marcou aquela dose como esquecida diretamente pela notificação. |
