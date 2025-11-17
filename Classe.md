> ##  Diagrama de Classe

### O diagrama de classes é um diagrama estático de estrutura UML que apresenta a organização do sistema projetado no nível de classes e interfaces, mostra seus recursos, restrições e relacionamentos - associações, generalizações, dependências, etc. Nesse diagrama, procura-se formular as classes, seus atributos (propriedades) e métodos.

***

````mermaid

classDiagram

%% ============================
%%        CLASSES DE DOMÍNIO
%% ============================

class Usuario {
  +id: int?
  +nome: String
  +sobrenome: String
  +sexo: String
  +pin: String?
  +getNomeCompleto(): String
}
%% Representa o usuário principal do aplicativo, contendo dados pessoais e segurança (PIN).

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
  +scheduledTimeOfDay(): TimeOfDay
  +pertenceAoDia(dia: DateTime): bool
}
%% Representa um medicamento cadastrado, suas informações e status das doses.

class Historico {
  +id: int?
  +usuarioId: int
  +criadoEm: DateTime
  +adicionarEvento(): void
  +obterEventos(): List~DoseConfirmada~
}
%% Registra o histórico de doses tomadas, não tomadas ou pendentes.

class DoseConfirmada {
  +id: int?
  +medicamentoId: int
  +historicoId: int
  +horarioConfirmacao: DateTime
  +status: StatusDose
}
%% Cada registro de dose efetivamente armazenado.


%% ============================
%%     NOVAS FUNCIONALIDADES
%% ============================

class BackupService {
  +exportarBackup(): String
}
%% Exporta os dados completos do app em arquivo JSON/.bak.

class RestauracaoService {
  +importarBackup(path: String): bool
}
%% Lê um arquivo de backup e restaura os dados no banco local.

class ReinicializacaoService {
  +resetarAplicativo(): bool
}
%% Remove todos os dados do app e volta ao estado inicial (onboarding).

class RelatorioService {
  +gerarEstatisticas(usuarioId: int): Map
  +calcularTomados(): int
  +calcularNaoTomados(): int
}
%% Processa informações e cálculos para o relatório e gráfico.


%% ============================
%%         SERVIÇOS DO APP
%% ============================

class OnboardingService {
  +primeiraVez: bool
  +exibirBoasVindas(): void
  +verificarCadastroInicial(): bool
}
%% Controla a primeira execução do aplicativo.

class TemaService {
  +temaAtual: Tema
  +alternarTema(modo: Tema): void
  +salvarPreferencia(): void
  +carregarPreferencia(): Tema
}
%% Controla o tema (claro/escuro).

class CompartilhamentoService {
  +gerarResumoMedicamentos(u: Usuario, meds: List~Medicamento~): String
  +copiarParaClipboard(texto: String): void
  +compartilhar(texto: String): void
}
%% Gera textos e resumos para compartilhamento.

class NotificationService {
  +init(): Future~bool~
  +scheduleNotification(id: int, title: String, body: String, data: DateTime): void
  +cancelNotification(id: int): void
  +cancelAllNotifications(): void
  +showInstantNotification(title: String, body: String): void
}
%% Agendamento e envio de notificações.

class PerfilService {
  +perfilAtivo: Usuario?
  +selecionarPerfil(u: Usuario): void
  +removerPerfilAutenticado(u: Usuario): bool
}
%% Manipula o perfil ativo do usuário.


%% ============================
%%   ENTIDADES COMPLEMENTARES
%% ============================

class NotificacaoAgendada {
  +id: int?
  +medicamentoId: int
  +horarioDisparo: DateTime
  +status: StatusEnvioNotificacao
}
%% Notificações programadas vinculadas a um medicamento.


%% ============================
%%       ENUMERAÇÕES
%% ============================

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

class StatusEnvioNotificacao {
  <<enumeration>>
  AGENDADA
  DISPARADA
  CANCELADA
}


%% ============================
%%      RELACIONAMENTOS
%% ============================

Usuario "1" o-- "0..*" Medicamento : possui
Usuario "1" o-- "0..1" Historico : tem
Medicamento "1" --> "0..*" DoseConfirmada : gera
Historico "1" --> "0..*" DoseConfirmada : armazena
Medicamento "1" --> "0..*" NotificacaoAgendada : agenda

BackupService ..> Usuario : exporta dados
RestauracaoService ..> Usuario : restaura dados
ReinicializacaoService ..> Usuario : remove tudo
RelatorioService ..> DoseConfirmada : processa dados

TemaService ..> Usuario
OnboardingService ..> Usuario
PerfilService ..> Usuario
NotificationService ..> Medicamento
CompartilhamentoService ..> Medicamento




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

