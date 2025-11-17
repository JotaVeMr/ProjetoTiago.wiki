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

##  Classe: USUARIO  
> **Representa o usuário do aplicativo**, contendo suas informações pessoais e credenciais básicas.

| Atributo / Método            | Tipo     | Descrição |
|-------------------------------|----------|-----------|
| id                            | int      | Identificador único do usuário. |
| nome                          | string   | Nome do usuário. |
| sobrenome                     | string   | Sobrenome do usuário. |
| sexo                          | enum     | Sexo do usuário (`masculino`, `feminino`, `outro`). |
| pin                           | string   | PIN usado para autenticação em ações sensíveis. |
| nomeCompleto()                | string   | Retorna o nome completo do usuário. |
| autenticarParaExclusao(pin)   | bool     | Verifica o PIN antes de excluir um perfil. |

---

##  Classe: MEDICAMENTO  
> **Representa um medicamento cadastrado** pelo usuário, com informações de prescrição, horários e status.

| Atributo / Método              | Tipo       | Descrição |
|--------------------------------|------------|-----------|
| id                             | int        | Identificador único do medicamento. |
| usuarioId                      | int        | ID do usuário dono do medicamento. |
| nome                           | string     | Nome do medicamento. |
| tipo                           | string     | Tipo (comprimido, xarope etc.). |
| dose                           | string     | Dose prescrita (ex.: 1cp, 10ml). |
| dataHoraAgendamento            | datetime   | Horário agendado da dose. |
| dataInicio                     | date       | Data de início do tratamento. |
| dataFim                        | date       | Data de fim do tratamento. |
| isTaken                        | bool       | Dose foi tomada. |
| isIgnored                      | bool       | Dose foi ignorada. |
| isPendente                     | bool       | Dose ainda está pendente. |
| getScheduledDateTime()         | DateTime   | Retorna o DateTime completo. |
| getScheduledTimeOfDay()        | TimeOfDay  | Retorna apenas o horário. |
| marcarTomado()                 | void       | Marca dose como tomada. |
| marcarEsquecido()              | void       | Marca dose como esquecida. |
| marcarPendenteAutomaticoAgora()| void       | Marca automaticamente como pendente. |

---

##  Classe: HISTORICO  
> **Armazena o histórico completo de doses confirmadas**, associadas por usuário.

| Atributo / Método    | Tipo       | Descrição |
|-----------------------|------------|-----------|
| id                    | int        | Identificador do histórico. |
| usuarioId             | int        | ID do usuário dono do histórico. |
| criadoEm              | datetime   | Data de criação do histórico. |
| adicionarEvento(dose) | void       | Adiciona uma dose ao histórico. |
| obterEventos()        | list       | Retorna a lista de doses confirmadas. |

---

##  Classe: DOSE_CONFIRMADA  
> **Representa cada registro de dose tomada, pendente ou perdida.**

| Atributo / Método    | Tipo       | Descrição |
|-----------------------|------------|-----------|
| id                    | int        | Identificador da dose registrada. |
| medicamentoId         | int        | ID do medicamento relacionado. |
| historicoId           | int        | ID do histórico correspondente. |
| horarioConfirmacao    | datetime   | Data/hora de confirmação. |
| status                | enum       | TOMADO, ESQUECIDO ou PENDENTE. |

---

##  Classe: PERFILSERVICE  
> **Gerencia o perfil ativo**, autenticação por PIN e troca de perfis.

| Atributo / Método             | Tipo     | Descrição |
|--------------------------------|----------|-----------|
| perfilAtivo                    | Usuario  | Perfil atualmente selecionado. |
| selecionarPerfil(u)            | void     | Define o perfil ativo. |
| trocarPerfil(u)                | void     | Alterna entre perfis. |
| removerPerfilComPin(u, pin)    | bool     | Remove o perfil após validar PIN. |

---

##  Classificação: SEXO (Enum)

| Valor     | Descrição |
|-----------|-----------|
| masculino | Usuário do sexo masculino. |
| feminino  | Usuário do sexo feminino. |
| outro     | Outro / não informado. |

---

##  Classificação: STATUSDOSE (Enum)

| Valor     | Descrição |
|-----------|-----------|
| Tomado    | Dose confirmada como tomada. |
| Esquecido | Dose esquecida. |
| Pendente  | Dose ainda não tomada. |

---

##  Classe: ONBOARDINGSERVICE  
> Controla a **primeira execução**, exibe telas introdutórias e garante que o usuário tenha um perfil configurado.

| Atributo / Método        | Tipo  | Descrição |
|--------------------------|-------|-----------|
| primeiraVez              | bool  | Indica primeira execução. |
| exibirBoasVindas()       | void  | Mostra tela de boas-vindas. |
| verificarCadastroInicial()| bool | Verifica se existe perfil cadastrado. |

---

##  Classe: TemaService  
> **Gerencia tema claro/escuro**, salvando e carregando preferências.

| Atributo / Método        | Tipo    | Descrição |
|--------------------------|---------|-----------|
| temaAtual                | Tema    | Tema atual aplicado. |
| alternarTema()           | void    | Troca o tema ativo. |
| salvarPreferencia()      | void    | Persiste o tema escolhido. |
| carregarPreferencia()    | Tema    | Carrega o tema salvo. |

---

##  Enum: Tema

| Valor    | Descrição |
|----------|-----------|
| CLARO    | Tema claro. |
| ESCURO   | Tema escuro. |
| SISTEMA  | Segue o tema do sistema. |

---

##  Classe: CompartilhamentoService  
> **Gera relatórios em texto**, copia para área de transferência e compartilha com outros apps.

| Atributo / Método                                 | Tipo   | Descrição |
|---------------------------------------------------|--------|-----------|
| gerarResumoMedicamentos()                          | string | Gera resumo textual. |
| copiarParaClipboard(texto)                         | void   | Copia para área de transferência. |
| compartilhar(texto)                                | void   | Compartilha via apps. |

---

##  Classe: NotificationService  
> **Gerencia lembretes**, reagendamentos e ações realizadas pelo usuário na notificação.

| Atributo / Método               | Tipo  | Descrição |
|---------------------------------|-------|-----------|
| init()                          | bool  | Inicializa canal de notificação. |
| scheduleNotification()          | void  | Agenda notificação. |
| cancelNotification()            | void  | Cancela lembrete específico. |
| cancelAllNotifications()        | void  | Cancela todas. |
| showInstantNotification()       | void  | Notificação imediata. |

---

##  Classe: NotificacaoAgendada  
> **Representa lembretes criados para medicamentos**.

| Atributo / Método     | Tipo                     | Descrição |
|-----------------------|--------------------------|-----------|
| id                    | int                      | ID único. |
| medicamentoId         | int                      | Medicamento vinculado. |
| horarioDisparo        | datetime                 | Horário do lembrete. |
| statusEnvio           | StatusEnvioNotificacao   | Estado atual do lembrete. |

---

##  Enum: StatusEnvioNotificacao

| Valor      | Descrição |
|------------|-----------|
| AGENDADA   | Lembrete programado. |
| DISPARADA  | Já exibido. |
| CANCELADA  | Cancelado. |



##  Classe: BackupService  
> **Responsável por exportar os dados do aplicativo** em formato  `.bak`.

| Atributo / Método       | Tipo   | Descrição |
|--------------------------|--------|-----------|
| exportarBackup()         | string | Gera o arquivo `.bak` contendo usuários, medicamentos e histórico. |
| coletarDados()           | map    | Monta o objeto JSON para exportação. |

---

##  Classe: RestauracaoService  
> **Importa um arquivo de backup**, valida conteúdo e restaura dados no banco.

| Atributo / Método         | Tipo | Descrição |
|----------------------------|------|-----------|
| importarBackup(caminho)    | bool | Lê arquivo, valida JSON e restaura dados. |
| validarEstrutura(json)     | bool | Verifica se o arquivo possui formato válido. |

---

##  Classe: ReinicializacaoService  
> **Responsável por apagar todos os dados**, limpar SharedPreferences e retornar ao onboarding.

| Atributo / Método   | Tipo | Descrição |
|----------------------|------|-----------|
| resetDatabase()      | void | Apaga tabelas e dados do usuário. |
| limparPreferencias() | void | Zera SharedPreferences. |
| reiniciarAplicativo()| void | Redireciona para onboarding. |

---

##  Classe: RelatorioService  
> **Gera relatórios estatísticos**, utilizados na tela de Relatórios + gráficos de pizza.

| Atributo / Método              | Tipo  | Descrição |
|--------------------------------|--------|-----------|
| gerarRelatorio(usuarioId)      | list   | Retorna lista de doses confirmadas no período. |
| contarTomados()                | int    | Conta doses Tomadas. |
| contarNaoTomados()             | int    | Conta doses Não Tomadas. |
| carregarUsuarios()             | list   | Retorna todos os perfis cadastrados. |


---

