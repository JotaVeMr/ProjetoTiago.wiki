> ## Diagrama Entidade Relacionamento  

### Um Diagrama de Entidade-Relacionamento (DER) é uma representação visual de um banco de dados. Ele usa entidades , atributos  e relacionamentos.
### O DER também define a cardinalidade, que mostra como as entidades se conectam, como um-para-um, um-para-muitos ou muitos-para-muitos. Em essência, ele é um mapa que simplifica a estrutura de um banco de dados, tornando mais fácil entender as conexões entre os dados antes de começar a construir o sistema.

***

```mermaid

erDiagram

    %% ===========================
    %% TABELA USUÁRIOS
    %% ===========================
    USUARIOS {
        int id PK "Identificador único do usuário"
        string nome "Nome do usuário"
        string sobrenome "Sobrenome do usuário"
        string sexo "masculino|feminino|outro"
        string pin "PIN para autenticação de ações sensíveis"
    }

    %% ===========================
    %% TABELA MEDICAMENTOS
    %% ===========================
    MEDICAMENTOS {
        int id PK
        int usuarioId FK "FK → USUARIOS.id"
        string nome
        string tipo "Comprimido|Xarope|Cápsula etc."
        string dose
        text dataHoraAgendamento
        text dataInicio
        text dataFim
        bool isTaken "1 = tomado"
        bool isIgnored "1 = ignorado"
        bool isPendente "1 = pendente"
    }

    %% ===========================
    %% TABELA TRATAMENTOS
    %% ===========================
    TRATAMENTOS {
        int id PK
        int medicamentoId FK "FK → MEDICAMENTOS.id"
        text inicio
        text fim
        text repeticao "ex.: de 8 em 8 horas"
    }

    %% ===========================
    %% TABELA DOSE_CONFIRMADA
    %% ===========================
    DOSE_CONFIRMADA {
        int id PK
        int medicamentoId FK "FK → MEDICAMENTOS.id"
        int usuarioId FK "FK → USUARIOS.id"
        datetime horarioConfirmacao "Data/Hora da ação"
        string status "TOMADO|ESQUECIDO|NÃO TOMADO"
    }

    %% ===========================
    %% TABELA NOTIFICACAO
    %% ===========================
    NOTIFICACAO {
        int id PK
        int medicamentoId FK "FK → MEDICAMENTOS.id"
        datetime horarioDisparo
        string tipo "NO_HORARIO|NAO_NOTIFICAR"
    }

    %% ===========================
    %% TABELA CONFIG_APP
    %% ===========================
    CONFIG_APP {
        int id PK
        bool primeiroAcesso "Flag para onboarding"
        bool perfilCadastrado "Flag de cadastro concluído"
        datetime ultimaAtualizacao
    }

    %% ===========================
    %% RELACIONAMENTOS
    %% ===========================
    USUARIOS ||--o{ MEDICAMENTOS : "possui"
    USUARIOS ||--o{ DOSE_CONFIRMADA : "registra"
    MEDICAMENTOS ||--o{ DOSE_CONFIRMADA : "gera"
    MEDICAMENTOS ||--o{ TRATAMENTOS : "configura"
    MEDICAMENTOS ||--o{ NOTIFICACAO : "agenda lembrete"
    CONFIG_APP ||--|| USUARIOS : "controla preferências"


````
***
## Dicionário de Dados

---

## Tabela: USUARIOS

> **Papel da tabela:** Armazena os perfis cadastrados no aplicativo, representando cada pessoa que utiliza o PharmSync (nome, sexo e PIN para proteção de ações sensíveis).

| Coluna  | Tipo    | Restrição / Regra                  | Descrição                                                                 |
|---------|---------|-------------------------------------|---------------------------------------------------------------------------|
| id      | INTEGER | PK, AUTOINCREMENT, NOT NULL        | Identificador único do usuário.                                          |
| nome    | TEXT    | NOT NULL                           | Nome do usuário.                                                          |
| sobrenome | TEXT  | DEFAULT ''                         | Sobrenome do usuário.                                                     |
| sexo    | TEXT    | DEFAULT 'outro'                    | Sexo do usuário (`masculino`, `feminino`, `outro`).                       |
| pin     | TEXT    | DEFAULT ''                         | PIN usado para autenticação em ações críticas (ex.: exclusão de perfil). |



---

## Tabela: MEDICAMENTOS

> **Papel da tabela:** Registra os medicamentos de cada usuário, com suas informações de dose, período de tratamento e status de tomada (tomado, ignorado, pendente).

| Coluna             | Tipo    | Restrição / Regra                                | Descrição                                                                                 |
|--------------------|---------|--------------------------------------------------|-------------------------------------------------------------------------------------------|
| id                 | INTEGER | PK, AUTOINCREMENT, NOT NULL                      | Identificador único do medicamento.                                                       |
| usuarioId          | INTEGER | FK → `usuarios(id)`, ON DELETE CASCADE           | Identificador do usuário ao qual o medicamento está associado.                            |
| nome               | TEXT    | NOT NULL                                         | Nome do medicamento (ex.: "Dipirona", "Ibuprofeno").                                     |
| tipo               | TEXT    | NULLABLE                                         | Tipo do medicamento (ex.: comprimido, cápsula, xarope).                                   |
| dose               | TEXT    | NULLABLE                                         | Dose prescrita (ex.: "10 ml", "1 cp").                                                   |
| dataHoraAgendamento| TEXT    | NULLABLE, formato ISO 8601                       | Data e hora agendadas para a dose (`yyyy-MM-ddTHH:mm:ss`).                                |
| dataInicio         | TEXT    | NULLABLE, formato `yyyy-MM-dd`                   | Data de início do tratamento.                                                             |
| dataFim            | TEXT    | NULLABLE, formato `yyyy-MM-dd`                   | Data de fim do tratamento.                                                                |
| isTaken            | INTEGER | DEFAULT 0 (0 = false, 1 = true)                  | Indica se a dose foi tomada.                                                             |
| isIgnored          | INTEGER | DEFAULT 0 (0 = false, 1 = true)                  | Indica se a dose foi ignorada.                                                           |
| isPendente         | INTEGER | DEFAULT 0 (0 = false, 1 = true)                  | Indica se a dose está pendente (passou do horário e não foi tomada nem ignorada).        |


---

## Tabela: TRATAMENTOS

> **Papel da tabela:** Representa a configuração de tratamento vinculada a um medicamento (período e padrão de repetição), permitindo gerenciar a recorrência de doses.

| Coluna        | Tipo    | Restrição / Regra                                | Descrição                                                            |
|---------------|---------|--------------------------------------------------|----------------------------------------------------------------------|
| id            | INTEGER | PK, AUTOINCREMENT, NOT NULL                      | Identificador único do tratamento.                                   |
| medicamentoId | INTEGER | FK → `medicamentos(id)`, ON DELETE CASCADE       | Medicamento ao qual este tratamento está vinculado.                  |
| inicio        | TEXT    | NULLABLE, formato `yyyy-MM-dd`                   | Data de início prevista para o tratamento.                           |
| fim           | TEXT    | NULLABLE, formato `yyyy-MM-dd`                   | Data de término prevista para o tratamento.                          |
| repeticao     | TEXT    | NULLABLE                                         | Padrão de repetição (ex.: "1x ao dia", "a cada 8h", "personalizado"). |



---

## Tabela: DOSE_CONFIRMADA

> **Papel da tabela:** Armazena o histórico de confirmações de dose para cada medicamento, indicando quando o usuário marcou a dose como tomada, não tomada ou outro status.

| Coluna            | Tipo    | Restrição / Regra                                | Descrição                                                                                          |
|-------------------|---------|--------------------------------------------------|----------------------------------------------------------------------------------------------------|
| id                | INTEGER | PK, AUTOINCREMENT, NOT NULL                      | Identificador único da confirmação de dose.                                                        |
| medicamentoId     | INTEGER | FK → `medicamentos(id)`, ON DELETE CASCADE       | Medicamento ao qual a confirmação está vinculada.                                                  |
| usuarioId         | INTEGER | FK → `usuarios(id)`, ON DELETE CASCADE           | Usuário responsável pela confirmação da dose.                                                      |
| horarioConfirmacao| TEXT    | NOT NULL, formato ISO 8601                       | Data e hora em que a dose foi confirmada ou registrada (`yyyy-MM-ddTHH:mm:ss`).                    |
| status            | TEXT    | NOT NULL                                         | Status da dose (ex.: `TOMADO`, `NÃO TOMADO`, `PENDENTE`).                                          |


---

##  Tabela: NOTIFICACAO
**Descrição:**  
Tabela responsável por armazenar os lembretes agendados para disparo via NotificationService.

| Campo           | Tipo     | Chave | Descrição |
|-----------------|----------|-------|-----------|
| id              | int      | PK    | Identificador da notificação. |
| medicamentoId   | int      | FK    | Medicamento relacionado ao lembrete. |
| horarioDisparo  | datetime | —     | Momento exato em que a notificação deve ser disparada. |
| tipo            | text     | —     | Tipo de alerta (`NO_HORARIO` ou `NAO_NOTIFICAR`). |

---

## 🟦 Tabela: CONFIG_APP
**Descrição:**  
Armazena preferências gerais do aplicativo (não pertencem a nenhum usuário específico).

| Campo             | Tipo     | Chave | Descrição |
|-------------------|----------|-------|-----------|
| id                | int      | PK    | Identificador da configuração global. |
| primeiroAcesso    | bool     | —     | Se é a primeira vez que o app é aberto. |
| perfilCadastrado  | bool     | —     | Indica se já existe um perfil registrado. |
| ultimaAtualizacao | datetime | —     | Data/hora da última modificação. |

---

## Repositório lógico: SHARED_PREFERENCES

> **Papel:** Não é uma tabela SQL, mas um repositório de pares chave–valor usado para armazenar configurações e estado do app (tema escolhido, flags de onboarding, último perfil ativo etc.).  
> Esses dados são incluídos nas operações de **backup** e **restauração** junto com as tabelas do banco.

| Chave (exemplos)          | Tipo        | Descrição                                                                 |
|---------------------------|-------------|---------------------------------------------------------------------------|
| `tema`                    | String      | Tema selecionado pelo usuário (`CLARO`, `ESCURO` ou seguir sistema).     |
| `onboarding_concluido`    | bool        | Indica se o usuário já passou pelo fluxo inicial de onboarding.          |
| `perfil_ativo_id`         | int         | Id do usuário atualmente selecionado no app.                              |
| outras chaves             | variado     | Demais preferências e flags de uso do aplicativo.                         |



---
