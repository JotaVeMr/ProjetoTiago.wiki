> ## RF01

## RF – Exibir Agenda

| Campo            | Descrição |
|------------------|-----------|
| **Função**       | Exibir agenda diária de medicamentos |
| **Descrição**    | O sistema deverá exibir ao usuário a agenda diária de medicamentos conforme a data selecionada. |
| **Entradas**     | Data selecionada. |
| **Origem**       | Evento de seleção de data gerado pela interface principal. |
| **Saída**        | Agenda diária de medicamentos. |
| **Destino**      | Componente visual da HomePage responsável pela exibição dos cards de medicamentos. |
| **Ação**         | 1. O usuário seleciona uma data no calendário da tela inicial.<br>2. O sistema consulta o repositório local (SQLite/SharedPreferences) filtrando medicamentos cujo campo data corresponda à data selecionada.<br>3. A lista retornada é processada e os medicamentos são carregados dinamicamente na tela.<br>4. Caso não existam registros para a data, o sistema exibe a mensagem **“Nenhum medicamento para este dia”.** |
| **Pré-condição** | O usuário deve ter medicamentos cadastrados. |
| **Pós-condição** | O usuário visualiza os medicamentos da agenda diária. |
| **Efeitos colaterais** | Nenhum. |




 ## Diagrama de Sequencia

```mermaid

sequenceDiagram
    participant U as Usuário
    participant P as PaginaInicial (UI)
    participant E as EstadoPaginaInicial
    participant A as SharedPreferences (Armazenamento Local)

    Note over U, E: A 'PaginaInicial' é carregada.
    U->>P: Visualiza tela inicial
    P->>E: createState()
    E->>E: initState()
    Note over E: Chama _carregarMedicamentos()
    E->>A: getInstance()
    A-->>E: retorna instância prefs
    E->>A: getStringList('medicamentos')
    A-->>E: retorna dados em JSON ou lista vazia
    E->>E: setState()
    Note over E, P: A lista de 'medicamentos' é atualizada e a interface é renderizada.
    P-->>U: exibe a agenda diária
    alt lista_medicamentos.isEmpty
        P-->>U: exibe "Nenhum medicamento agendado para este dia."
    end
````

***

> ## RF02

## RF – Selecionar Data no Calendário

| Campo            | Descrição |
|------------------|-----------|
| **Função**       | Selecionar data no calendário |
| **Descrição**    | O Aplicativo deverá permitir que o usuário selecione uma data no calendário para visualizar a agenda de medicamentos. |
| **Entradas**     | Data selecionada. |
| **Origem**       | Interação direta do usuário com o widget de calendário da HomePage. |
| **Saída**        | Lista de medicamentos da data selecionada. |
| **Destino**      | Controlador de estado da HomePage, responsável pela atualização da lista de medicamentos. |
| **Ação**         | 1. O usuário toca em uma data no calendário exibido na HomePage.<br>2. O evento onDaySelected é acionado, armazenando a data no estado atual.<br>3. O sistema invoca o método de atualização da lista, filtrando medicamentos vinculados à data escolhida.<br>4. Caso o usuário não selecione manualmente uma data, a data atual do sistema é usada como padrão.<br>5. A interface exibe os medicamentos da data filtrada, atualizando a agenda diária. |
| **Pré-condição** | O calendário deve estar renderizado corretamente na interface principal. |
| **Pós-condição** | A data ativa é atualizada e a lista de medicamentos exibida corresponde à nova seleção. |
| **Efeitos colaterais** | Nenhum. |


##  Diagrama de Sequencia

```mermaid

sequenceDiagram
    participant U as Usuário
    participant C as Calendario (Widget)
    participant E as EstadoPaginaInicial

    U->>C: Clica em uma nova data (onDaySelected)
    C->>E: onDiaSelecionado(diaSelecionado, diaFocado)
    E->>E: setState()
    Note over E: Atualiza _diaSelecionado e _diaFocado
    E->>E: _obterMedicamentosParaDiaSelecionado()
    Note over E,E: Filtra a lista 'medicamentos' localmente.
    E->>E: setState()
    E->>E: renderiza a lista de medicamentos
    E-->>U: exibe os medicamentos da data selecionada
```


***

> ## RF03

## RF – Adicionar Novo Medicamento

| Campo            | Descrição |
|------------------|-----------|
| **Função**       | Adicionar novo medicamento |
| **Descrição**    | O aplicativo deverá permitir ao usuário cadastrar novos medicamentos, incluindo nome, quantidade/dosagem, data e horário. |
| **Entradas**     | Nome, quantidade/dosagem, data e horário do medicamento. |
| **Origem**       | Formulário de cadastro acionado pelo botão “Adicionar Medicamento”. |
| **Saída**        | Dados do novo medicamento registrados. |
| **Destino**      | Banco de dados local (SQLite/SharedPreferences). |
| **Ação**         | 1. O usuário toca no botão “Adicionar Medicamento”.<br>2. O aplicativo abre a tela de formulário (AdicionarMedicamentoPage).<br>3. O usuário insere as informações obrigatórias (nome, dose, data e horário).<br>4. Ao confirmar o cadastro, o sistema valida os campos.<br>5. Em caso de sucesso, cria um objeto Medicamento e o salva em armazenamento local.<br>6. Atualiza a lista de lembretes exibida na HomePage e agenda a notificação para o horário configurado.<br>7. Exibe uma mensagem de confirmação “Medicamento salvo com sucesso!”. |
| **Pré-condição** | O usuário deve acionar o botão “Adicionar medicamento”. |
| **Pós-condição** | O medicamento fica registrado e disponível na agenda. |
| **Efeitos colaterais** | Nenhum. |


##  Diagrama de Sequencia

```mermaid

sequenceDiagram
    participant U as Usuário
    participant PI as PaginaInicial
    participant PA as PaginaAdicionarMedicamento
    participant EPA as EstadoPaginaAdicionar
    participant A as SharedPreferences
    participant N as ServicoNotificacao

    U->>PI: Clica em "Adicionar Medicamento"
    PI->>PA: _navegarParaPaginaAdicionar()
    PA->>EPA: abre formulário
    U->>EPA: Preenche nome, tipo, dose, data e hora
    U->>EPA: Clica em "Adicionar Medicamento"
    EPA->>EPA: _salvarMedicamento()
    alt Campos vazios
        EPA->>EPA: valida campos (ex: nomeController.text.isEmpty)
        EPA-->>U: exibe SnackBar de erro
    else Campos válidos
        EPA->>A: getInstance()
        A-->>EPA: retorna prefs
        EPA->>A: getStringList('medicamentos')
        A-->>EPA: retorna lista_json_atual
        EPA->>EPA: decodifica JSON e adiciona novo Medicamento
        EPA->>A: setStringList('medicamentos', lista_json_atualizada)
        A-->>EPA: confirma salvamento
        EPA->>N: agendarNotificacao(med.id, title, body, fullDateTime)
        N-->>EPA: confirma agendamento
        EPA->>PI: Navigator.pop(true)
        PI->>PI: _carregarMedicamentos() (recarga a lista na PaginaInicial)
        PI-->>U: agenda atualizada
    end

````

***

> ## RF04 

## RF – Confirmar Dose

| Campo            | Descrição |
|------------------|-----------|
| **Função**       | Confirmar dose tomada |
| **Descrição**    | O sistema deverá permitir ao usuário confirmar que uma dose foi tomada. |
| **Entradas**     | Confirmação do usuário. |
| **Origem**       | Interação no card do medicamento (botão ou checkbox “Tomado”). |
| **Saída**        | Registro de dose tomada. |
| **Destino**      | Banco local (SharedPreferences/SQLite) e histórico do medicamento. |
| **Ação**         | 1. O usuário toca no botão “Tomado” em um card de medicamento.<br>2. O sistema valida se a dose ainda está pendente.<br>3. Registra no armazenamento local a data e hora exata da confirmação.<br>4. Atualiza visualmente o card do medicamento, exibindo o status “Tomada”.<br>5. Caso a dose já tenha sido confirmada anteriormente, o sistema exibe a mensagem “Dose já registrada como tomada”. |
| **Pré-condição** | A dose deve estar cadastrada e pendente. |
| **Pós-condição** | A dose passa ao estado “Tomada” e o histórico é atualizado. |
| **Efeitos colaterais** | Nenhum. |


##  Diagrama de Sequencia

```mermaid

sequenceDiagram
    participant U as Usuário
    participant PI as PaginaInicial
    participant EPI as EstadoPaginaInicial
    participant A as SharedPreferences

    U->>PI: Clica em um item da lista
    PI->>EPI: onTap()
    EPI->>EPI: _mostrarAcoesMedicamento()
    EPI-->>U: exibe o modal de ações
    U->>EPI: Clica em "Tomar agora"
    EPI->>EPI: setState()
    Note over EPI: med.isTaken = true
    EPI->>EPI: _salvarMedicamentos()
    EPI->>A: setStringList('medicamentos', lista_json_atualizada)
    A-->>EPI: confirma salvamento
    EPI->>PI: Navigator.pop(context)
    PI-->>U: exibe SnackBar "marcado como tomado"
    U->>PI: visualiza a lista atualizada com status "Tomado"

````

***

>  ## RF05

## RF – Editar Medicamento

| Campo            | Descrição |
|------------------|-----------|
| **Função**       | Editar medicamento existente |
| **Descrição**    | O aplicativo deverá permitir que o usuário edite as informações de um medicamento previamente cadastrado. |
| **Entradas**     | Nome, quantidade/dosagem, data e horário atualizados. |
| **Origem**       | Ação do usuário ao selecionar a opção de editar em um card de medicamento. |
| **Saída**        | Medicamento atualizado com as novas informações registradas. |
| **Destino**      | Banco de dados local (SQLite/SharedPreferences). |
| **Ação**         | 1. O usuário toca na opção “Editar” em um card de medicamento.<br>2. O aplicativo abre a tela de edição preenchida com os dados atuais do medicamento.<br>3. O usuário altera as informações desejadas (nome, dose, data e horário).<br>4. O sistema valida os campos antes de salvar.<br>5. Em caso de sucesso, atualiza o objeto Medicamento no armazenamento local.<br>6. A HomePage é atualizada e reflete os novos dados do medicamento.<br>7. Exibe uma mensagem confirmando “Medicamento atualizado com sucesso!”. |
| **Pré-condição** | O medicamento deve existir no banco local. |
| **Pós-condição** | As novas informações são registradas e exibidas na interface. |
| **Efeitos colaterais** | Nenhum. |


##  Diagrama de Sequencia

```mermaid

sequenceDiagram
    participant U as Usuário
    participant E as EstadoPaginaInicial
    participant A as SharedPreferences

    note over U, A: Ação de 'Tomar' ou 'Ignorar' (Fluxo RF05)
    U->>E: Clica em "Tomar agora" ou "Ignorar" no modal
    E->>E: setState()
    note over E: Define `medicamento.isTaken = true`
    E->>E: _salvarMedicamentos()
    E->>A: setStringList("medicamentos", lista_atualizada)
    A-->>E: retorna sucesso
    E-->>U: exibe SnackBar marcado como "tomado"
    note over A, E: O registro é salvo no JSON no SharedPreferences, dentro do próprio objeto do medicamento.

`````
>  ## RF06

## RF – Cadastro de Perfil

| Campo            | Descrição |
|------------------|-----------|
| **Função**       | Cadastrar novo perfil |
| **Descrição**    | O aplicativo permitirá criar um novo perfil de uso, associando nome, sobrenome e sexo. |
| **Entradas**     | Dados do novo perfil (nome, sobrenome, sexo). |
| **Origem**       | Interação do usuário na tela de “Configurar Perfil”. |
| **Saída**        | Perfil criado e persistido localmente. |
| **Destino**      | Banco de dados local (SQLite). |
| **Ação**         | 1. O usuário acessa a tela “Adicionar Perfil”.<br>2. O sistema exibe o formulário para inserção dos dados (nome, sobrenome, sexo).<br>3. Após o preenchimento, o usuário confirma o cadastro.<br>4. O sistema valida os campos obrigatórios e cria um registro na tabela USUARIO.<br>5. O novo perfil é salvo no banco local e passa a estar disponível para seleção.<br>6. A interface retorna para a tela principal com a lista de perfis atualizada. |
| **Pré-condição** | O aplicativo deve estar em funcionamento normal e com acesso ao banco local. |
| **Pós-condição** | O novo perfil fica disponível na lista de perfis ativos. |
| **Efeitos colaterais** | Nenhum. |


##  Diagrama de Sequencia

````mermaid

sequenceDiagram
    actor Usuario
    participant ConfigurarPerfilPage (UI)
    participant EstadoConfigurarPerfil
    participant DatabaseHelper
    participant BancoDeDados

    Usuario ->> ConfigurarPerfilPage (UI): Preenche dados do perfil<br/>(nome, sobrenome, sexo)
    ConfigurarPerfilPage (UI) ->> EstadoConfigurarPerfil: onSalvarPerfil()
    EstadoConfigurarPerfil ->> DatabaseHelper: insertUsuario(Usuario)
    DatabaseHelper ->> BancoDeDados: INSERT INTO Usuario
    BancoDeDados -->> DatabaseHelper: retorna id
    DatabaseHelper -->> EstadoConfigurarPerfil: id gerado
    EstadoConfigurarPerfil ->> EstadoConfigurarPerfil: adiciona perfil na lista local
    EstadoConfigurarPerfil ->> ConfigurarPerfilPage (UI): setState() atualiza interface
    ConfigurarPerfilPage (UI) -->> Usuario: Exibe mensagem de sucesso "Perfil criado"

````


>  ## RF07

## RF – Alterar Entre Perfil

| Campo            | Descrição |
|------------------|-----------|
| **Função**       | Alternar entre perfis cadastrados |
| **Descrição**    | Permitir que o usuário alterne o perfil ativo sem precisar reiniciar o aplicativo. |
| **Entradas**     | Perfil selecionado pelo usuário. |
| **Origem**       | Menu de seleção de perfis na interface principal. |
| **Saída**        | Perfil ativo atualizado. |
| **Destino**      | SharedPreferences (armazenamento do perfil atualmente em uso). |
| **Ação**         | 1. O usuário acessa o seletor de perfis na parte superior da HomePage.<br>2. Seleciona um perfil diferente do atual.<br>3. O sistema atualiza o estado interno e salva o ID do novo perfil ativo em SharedPreferences.<br>4. Os dados exibidos (agenda, medicamentos, preferências) são recarregados conforme o novo perfil.<br>5. A interface principal é atualizada automaticamente com as informações do perfil selecionado. |
| **Pré-condição** | Deve existir ao menos um perfil cadastrado. |
| **Pós-condição** | O aplicativo passa a operar sob o novo perfil ativo. |
| **Efeitos colaterais** | Nenhum. |


##  Diagrama de Sequencia

````mermaid

sequenceDiagram
    actor Usuario
    participant HomePage (UI)
    participant EstadoHomePage
    participant SharedPreferences

    Usuario ->> HomePage (UI): Seleciona perfil ativo
    HomePage (UI) ->> EstadoHomePage: onTrocarPerfil(usuarioId)
    EstadoHomePage ->> SharedPreferences: setString("perfilAtivo", usuarioId)
    SharedPreferences -->> EstadoHomePage: Confirmação
    EstadoHomePage ->> EstadoHomePage: atualiza perfil ativo local
    EstadoHomePage ->> HomePage (UI): setState() renderiza com novo perfil
    HomePage (UI) -->> Usuario: Exibe perfil ativo atualizado

````

>  ## RF08

## RF – Edição De Perfil

| Campo            | Descrição |
|------------------|-----------|
| **Função**       | Visualizar, editar e remover perfis cadastrados |
| **Descrição**    | Permitir que o usuário gerencie seus perfis, podendo editar informações ou removê-los. |
| **Entradas**     | Ação de gerenciamento escolhida (editar ou remover). |
| **Origem**       | Menu de gerenciamento acessado na tela de “Perfis”. |
| **Saída**        | Lista de perfis atualizada. |
| **Destino**      | Banco de dados local (SQLite). |
| **Ação**         | 1. O usuário acessa a seção “Gerenciar Perfis”.<br>2. O sistema exibe todos os perfis cadastrados com opções de editar e remover.<br>3. Se o usuário optar por editar, o formulário do perfil é exibido com os dados preenchidos.<br>4. Após salvar, o sistema valida e atualiza as informações no banco local.<br>5. Se o usuário optar por remover, o aplicativo inicia o fluxo de autenticação (PIN, padrão ou biometria do dispositivo).<br>6. Após autenticação bem-sucedida, o perfil é removido do banco de dados.<br>7. A lista de perfis exibida na interface é recarregada, refletindo a alteração. |
| **Pré-condição** | Devem existir perfis cadastrados. |
| **Pós-condição** | A lista de perfis é atualizada de acordo com a ação realizada. |
| **Efeitos colaterais** | Nenhum. |
>

##  Diagrama de Sequencia

````mermaid

sequenceDiagram
    actor Usuario
    participant ConfigurarPerfilPage (UI)
    participant EstadoConfigurarPerfil
    participant DatabaseHelper
    participant BancoDeDados

    Usuario ->> ConfigurarPerfilPage (UI): Acessa tela de gerenciamento
    ConfigurarPerfilPage (UI) ->> EstadoConfigurarPerfil: initState()
    EstadoConfigurarPerfil ->> DatabaseHelper: getUsuarios()
    DatabaseHelper ->> BancoDeDados: SELECT * FROM Usuario
    BancoDeDados -->> DatabaseHelper: retorna lista de perfis
    DatabaseHelper -->> EstadoConfigurarPerfil: lista de usuarios
    EstadoConfigurarPerfil ->> ConfigurarPerfilPage (UI): setState() atualiza lista exibida
    ConfigurarPerfilPage (UI) -->> Usuario: Exibe lista de perfis cadastrados


````

>  ## RF09

## RF – Autenticação Dispositivos

| Campo            | Descrição |
|------------------|-----------|
| **Função**       | Remover perfil cadastrado com autenticação local |
| **Descrição**    | O sistema deverá exigir autenticação local (PIN, senha ou biometria do dispositivo) antes de excluir um perfil. |
| **Entradas**     | Solicitação de remoção de perfil. |
| **Origem**       | Ação do usuário na tela de gerenciamento de perfis. |
| **Saída**        | Perfil removido definitivamente. |
| **Destino**      | Banco de dados local (SQLite) e SharedPreferences (caso o perfil removido estivesse ativo). |
| **Ação**         | 1. O usuário acessa “Gerenciar Perfis” e seleciona a opção “Remover” em um perfil.<br>2. O sistema aciona a API de autenticação local do dispositivo (LocalAuth do Flutter).<br>3. O usuário autentica via biometria, PIN ou senha do aparelho.<br>4. Caso a autenticação seja bem-sucedida, o sistema exclui o perfil da tabela USUARIO.<br>5. Se o perfil removido for o ativo, o sistema limpa a referência em SharedPreferences e retorna ao fluxo inicial de criação de perfil.<br>6. O aplicativo exibe a mensagem “Perfil removido com sucesso”.<br>7. Caso a autenticação falhe ou seja cancelada, o sistema aborta a exclusão e exibe “Autenticação Falha”. |
| **Pré-condição** | Devem existir perfis cadastrados. |
| **Pós-condição** | O perfil é removido e a interface atualizada. |
| **Efeitos colaterais** | Nenhum. |


##  Diagrama de Sequencia

````mermaid

sequenceDiagram
    actor Usuario
    participant ConfigurarPerfilPage (UI)
    participant EstadoConfigurarPerfil
    participant LocalAuth as LocalAuthentication
    participant DatabaseHelper
    participant BancoDeDados
    participant SharedPreferences

    Usuario ->> ConfigurarPerfilPage (UI): Solicita exclusão de um perfil
    ConfigurarPerfilPage (UI) ->> EstadoConfigurarPerfil: onExcluirPerfil(usuario)
    EstadoConfigurarPerfil ->> LocalAuth: Solicita autenticação biométrica/PIN do dispositivo
    LocalAuth -->> EstadoConfigurarPerfil: Retorna resultado da autenticação

    alt Autenticação bem-sucedida
        EstadoConfigurarPerfil ->> DatabaseHelper: deleteUsuario(usuario.id)
        DatabaseHelper ->> BancoDeDados: DELETE FROM Usuario WHERE id = usuario.id
        BancoDeDados -->> DatabaseHelper: Confirma exclusão
        DatabaseHelper -->> EstadoConfigurarPerfil: Sucesso
        EstadoConfigurarPerfil ->> SharedPreferences: Remove perfil ativo (se necessário)
        EstadoConfigurarPerfil ->> ConfigurarPerfilPage (UI): setState() atualiza lista de perfis
        ConfigurarPerfilPage (UI) -->> Usuario: Exibe mensagem "Perfil removido com sucesso"
    else Autenticação falhou ou cancelada
        EstadoConfigurarPerfil ->> ConfigurarPerfilPage (UI): Exibe mensagem "Autenticação não confirmada"
    end

`````

>  ## RF10

## RF – Orientações Iniciais

| Campo            | Descrição |
|------------------|-----------|
| **Função**       | Onboarding / Primeiro acesso obrigatório |
| **Descrição**    | Ao abrir o aplicativo pela primeira vez, o sistema deverá exibir mensagens de boas-vindas e orientações iniciais de uso. Antes de liberar o uso normal, o app exigirá que o usuário cadastre pelo menos um perfil (ex.: “João”, “Minha mãe”). Sem perfil cadastrado, o app não avança. |
| **Entradas**     | Nome, sobrenome, sexo e PIN do novo perfil. |
| **Origem**       | Usuário (primeira execução do app). |
| **Saída**        | Perfil inicial cadastrado e definido como perfil ativo no aplicativo. |
| **Destino**      | Os dados do perfil são armazenados no banco local SQLite (usuários) e também referenciados em SharedPreferences como perfil ativo. Isso garante que o app saiba qual perfil está selecionado ao iniciar. |
| **Ação**         | 1. O app detecta que é a primeira execução.<br>2. Exibe mensagens de boas-vindas e breve explicação de uso.<br>3. Solicita o cadastro de um perfil obrigatório.<br>4. Após salvar o perfil, o usuário é redirecionado para a tela principal já com esse perfil ativo. |
| **Pré-condição** | O aplicativo está sendo aberto pela primeira vez **ou** ainda não existe nenhum perfil cadastrado. |
| **Pós-condição** | Pelo menos um perfil válido existe e está ativo. O usuário pode navegar pelo app normalmente (agenda de medicamentos, etc.). |
| **Efeitos colaterais** | Nenhum. |


##  Diagrama de Sequencia

````mermaid

sequenceDiagram
    actor Usuario
    participant Main as Main.dart
    participant Onboarding as OnboardingPage (UI)
    participant ConfigPerfil as ConfigurarPerfilPage (UI)
    participant Estado as EstadoConfigurarPerfil
    participant DBHelper as DatabaseHelper
    participant Banco as BancoDeDados

    Usuario ->> Main: Abre o aplicativo pela primeira vez
    Main ->> SharedPreferences: Verifica flag "onboarding_completed"
    SharedPreferences -->> Main: Retorna false (primeiro acesso)
    Main ->> Onboarding: Exibe mensagens de boas-vindas
    Usuario ->> Onboarding: Clica em "Começar"
    Onboarding ->> ConfigPerfil: Navega para criação do perfil
    Usuario ->> ConfigPerfil: Informa nome, sobrenome, sexo e PIN
    ConfigPerfil ->> Estado: onSalvarPerfil(dadosPerfil)
    Estado ->> DBHelper: insertUsuario(perfil+PIN)
    DBHelper ->> Banco: INSERT INTO Usuario(nome, sobrenome, sexo, pin)
    Banco -->> DBHelper: Retorna id do usuário criado
    DBHelper -->> Estado: Sucesso (id gerado)
    Estado ->> SharedPreferences: Salva usuário selecionado
    Estado ->> ConfigPerfil: setState() atualiza lista de perfis
    ConfigPerfil -->> Usuario: Exibe mensagem "Perfil criado com sucesso"
    Main ->> SharedPreferences: Define onboarding_completed = true
    Main ->> HomePage: Abre tela inicial com perfil ativo


````

>  ## RF11

## RF – Usuário Escolher Temas

| Campo            | Descrição |
|------------------|-----------|
| **Função**       | Selecionar e aplicar o tema visual do aplicativo (Claro, Escuro ou Seguir Sistema). |
| **Descrição**    | O usuário poderá escolher manualmente se quer o app no modo claro, no modo escuro, ou deixar que o app siga automaticamente o modo definido pelo sistema operacional. |
| **Entradas**     | Opção de tema escolhida: CLARO/ESCURO. |
| **Origem**       | Usuário (tela de configurações). |
| **Saída**        | Interface do aplicativo atualizada imediatamente com o tema selecionado. |
| **Destino**      | A preferência de tema é salva localmente. Ela pode ser persistida em:<br>• SQLite, no campo temaPreferido da tabela USUARIO (cada perfil pode ter sua preferência); e/ou<br>• SharedPreferences para aplicação imediata. |
| **Ação**         | 1. Usuário acessa Configurações / Tema.<br>2. Escolhe uma das opções de tema.<br>3. O aplicativo aplica o novo tema sem precisar reiniciar.<br>4. A preferência é salva para ser aplicada automaticamente em futuras aberturas. |
| **Pré-condição** | Deve existir um perfil ativo carregado (para associar a preferência ao usuário atual). |
| **Pós-condição** | O app passa a operar com o tema escolhido. Ao reabrir, o mesmo modo visual é usado sem pedir novamente. |
| **Efeitos colaterais** | Alteração de contraste e cores da interface inteira (inclusive cards de medicamento, calendário, botões). |



##  Diagrama de Sequencia

````mermaid

sequenceDiagram
    actor Usuario
    participant Config as ConfiguracoesPage (UI)
    participant EstadoTema as EstadoTema
    participant Shared as SharedPreferences
    participant App as MaterialApp

    Usuario ->> Config: Acessa tela de configurações
    Config ->> SwitchTema: Exibe botão "Tema escuro"
    Usuario ->> SwitchTema: Alterna o modo (claro/escuro)
    SwitchTema ->> EstadoTema: onThemeChanged(value)
    EstadoTema ->> Shared: Salva tema preferido ("dark" / "light")
    EstadoTema ->> App: Aplica novo ThemeMode
    App -->> TodasPags: Atualiza interface com o novo tema
    Config -->> Usuario: Exibe interface atualizada imediatamente

````

>  ## RF12

## RF – Resumo-Copiar e Compartilhar Medicamentos

| Campo            | Descrição |
|------------------|-----------|
| **Função**       | Gerar um resumo dos medicamentos e permitir copiar o texto ou compartilhá-lo via outros aplicativos (WhatsApp, e-mail, SMS etc.). |
| **Descrição**    | O aplicativo deverá montar automaticamente um texto com as informações relevantes do medicamento (nome, dose, horário, período do tratamento e status) e disponibilizar duas ações: Copiar texto (para área de transferência) e Compartilhar (abrir o menu nativo de compartilhamento do celular). |
| **Entradas**     | Seleção de um ou mais medicamentos associados ao perfil ativo. |
| **Origem**       | Usuário (interação no card do medicamento, no botão de opções “…”, dentro da interface). |
| **Saída**        | Texto pronto com o resumo do(s) medicamento(s), pronto para enviar para um familiar, médico, cuidador etc. |
| **Destino**      | O texto gerado não é gravado no banco. Ele é colocado:<br>• na área de transferência do dispositivo (quando o usuário escolhe “Copiar texto”), ou<br>• enviado ao mecanismo nativo de compartilhamento do sistema operacional (quando o usuário escolhe “Compartilhar”). |
| **Ação**         | 1. Usuário abre o menu de opções do medicamento (3 pontinhos).<br>2. Escolhe “Copiar texto” ou “Compartilhar”.<br>3. O app gera o resumo com nome do paciente, nome do medicamento, dose, horário e período do tratamento.<br>4. O texto é copiado ou enviado para o app de destino escolhido. |
| **Pré-condição** | Deve existir pelo menos um medicamento cadastrado para o perfil ativo. |
| **Pós-condição** | O usuário tem em mãos (copiado ou compartilhado) um resumo confiável da medicação, que pode ser enviado a terceiros sem precisar digitar tudo manualmente. |
| **Efeitos colaterais** | Nenhum. |



##  Diagrama de Sequencia

````mermaid

sequenceDiagram
    actor Usuario
    participant Home as HomePage (UI)
    participant Card as CardMedicamento
    participant Estado as EstadoHomePage
    participant Clipboard as Clipboard / SharePlus

    Usuario ->> Home: Visualiza lista de medicamentos
    Usuario ->> Card: Clica no menu "⋮"
    Card ->> Estado: _mostrarOpcoesMedicamento(med)
    Estado ->> Opcoes: Exibe "Copiar texto" e "Compartilhar"
    Usuario ->> Opcoes: Escolhe uma das opções

    alt opção == "Copiar texto"
        Estado ->> _gerarTextoMedicamentos: Monta texto com nome, dose, horários e datas
        _gerarTextoMedicamentos -->> Estado: Retorna string formatada
        Estado ->> Clipboard: Copia texto para área de transferência
        Clipboard -->> Usuario: Exibe mensagem "Resumo copiado!"
    else opção == "Compartilhar"
        Estado ->> _gerarTextoMedicamentos: Monta texto com nome, dose, horários e datas
        Estado ->> SharePlus: Abre menu de compartilhamento do sistema
        SharePlus -->> Usuario: Escolhe app (WhatsApp, E-mail, etc.)
        SharePlus -->> Usuario: Envia resumo do medicamento
    end


````

>  ## RF13

## RF – Notificações

| Campo            | Descrição |
|------------------|-----------|
| **Função**       | Notificações: lembrar o usuário de tomar um medicamento no horário agendado e permitir ações rápidas diretamente pela notificação. |
| **Descrição**    | O sistema deve emitir uma notificação local no horário programado de cada medicamento ativo, informando nome, dosagem e instrução. O disparo é feito pelo serviço interno de agendamento (NotificationService) e opera mesmo com o aplicativo em segundo plano. |
| **Entradas**     | Dados do medicamento (nome, dose, horário agendado) e data/hora em que o lembrete deve ser disparado. |
| **Origem**       | Sistema interno do app, com base nos registros da tabela MEDICAMENTO. O agendamento é executado automaticamente pelo serviço NotificationService. |
| **Saída**        | Notificação exibida no dispositivo do usuário com título (“Hora do medicamento”), mensagem (“É hora de tomar Benegrip – 10 ml”). |
| **Destino**      | Interface de notificação do sistema operacional (Android / iOS). O evento também pode gerar atualização no histórico de doses caso o usuário confirme a ação. |
| **Ação**         | 1. O usuário cadastra ou edita um medicamento com data/hora.<br>2. O app agenda automaticamente o disparo da notificação local.<br>3. No horário definido, o sistema exibe a notificação. |
| **Pré-condição** | Deve existir pelo menos um medicamento cadastrado e ativo com horário de notificações futuro. O app deve ter permissão de envio de notificações concedida pelo sistema. |
| **Pós-condição** | A notificação é exibida no horário correto. |
| **Efeitos colaterais** | Nenhum. |



##  Diagrama de Sequencia

````mermaid

sequenceDiagram
    actor Usuario
    participant MedicamentoPage (UI)
    participant EstadoMedicamento
    participant NotificationService
    participant SistemaOperacional
    participant HistoricoController
    participant BancoDeDados

    %% Cadastro ou edição de medicamento
    Usuario ->> MedicamentoPage (UI): Informa dados do medicamento (nome, dose, horário, tipo de notificação)
    MedicamentoPage (UI) ->> EstadoMedicamento: onSalvarMedicamento(dadosMedicamento)
    EstadoMedicamento ->> NotificationService: scheduleNotification(med, dataHoraAgendada)
    NotificationService ->> SistemaOperacional: Solicita agendamento de notificação local
    SistemaOperacional -->> NotificationService: Confirma agendamento
    NotificationService -->> EstadoMedicamento: Retorna sucesso no agendamento
    EstadoMedicamento ->> MedicamentoPage (UI): Exibe mensagem "Notificação agendada com sucesso"

    %% Momento do disparo
    SistemaOperacional ->> Usuario: Exibe notificação "Hora do medicamento: Benegrip 10ml"
    
    alt Usuário confirma ação "Tomar"
        Usuario ->> SistemaOperacional: Seleciona ação "Tomar"
        SistemaOperacional ->> NotificationService: Envia callback de ação
        NotificationService ->> HistoricoController: registrarDoseTomada(med)
        HistoricoController ->> BancoDeDados: INSERT em DOSE_CONFIRMADA(status=TOMADO)
        BancoDeDados -->> HistoricoController: Sucesso
        HistoricoController -->> NotificationService: Retorna confirmação registrada
        NotificationService -->> Usuario: Exibe mensagem "Dose marcada como tomada"
    else Usuário ignora notificação
        SistemaOperacional ->> NotificationService: Timeout ou ignorado
        NotificationService ->> HistoricoController: registrarDosePendente(med)
        HistoricoController ->> BancoDeDados: UPDATE DOSE_CONFIRMADA(status=PENDENTE)
        HistoricoController -->> NotificationService: Atualização concluída
    end

````

>  ## RF14

## RF – Backup

| Campo                  | Descrição                                                                                                                                                    |
|------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Função**             | Realizar a exportação completa dos dados do usuário.                                                                                                         |
| **Descrição**          | O sistema deve permitir que o usuário gere um arquivo `.json` contendo todas as informações cadastradas (usuários, medicamentos, doses, tratamentos e prefs). |
| **Entradas**           | Ação direta do usuário ao selecionar a opção **"Fazer Backup Local"** no menu de Configurações.                                                              |
| **Origem**             | Tela de **Configurações** → seção *Backup e Restauração*.                                                                                                    |
| **Saída**              | Arquivo `.json` gerado contendo os dados estruturados do aplicativo.                                                                                          |
| **Destino**            | Sistema de arquivos do dispositivo, no diretório escolhido pelo usuário durante o processo de exportação.                                                    |
| **Ação**               | 1. Usuário clica em **"Fazer Backup Local"**.<br>2. O sistema coleta dados das tabelas: usuários, medicamentos, tratamentos e doses confirmadas.<br>3. Obtém também todas as preferências salvas via SharedPreferences.<br>4. Consolida tudo em um único objeto JSON.<br>5. Gera o arquivo `.json` e solicita ao usuário que selecione o diretório de destino.<br>6. Exibe uma confirmação visual informando o sucesso da operação. |
| **Pré-condição**       | O usuário deve possuir ao menos um perfil ou medicamento cadastrado para que os dados sejam exportados.                                                      |
| **Pós-condição**       | O arquivo de backup passa a estar disponível no local escolhido pelo usuário.                                                                                |
| **Efeitos colaterais** | Nenhum.                                                                                   |


## Diagrama de Sequencia

````mermaid

sequenceDiagram
    participant U as Usuário
    participant C as Configurações (UI)
    participant E as EstadoConfigurações
    participant DB as SQLite/SharedPreferences
    participant F as FilePicker/Sistema de Arquivos

    Note over U,C: Usuário acessa a área de Configurações.
    U->>C: Toca em "Fazer backup Local"
    C->>E: onPressed() do botão
    E->>DB: Consultar dados do usuário e medicamentos
    DB-->>E: Retorna dados completos
    E->>E: Serializar dados em JSON
    E->>F: Solicita diretório/arquivo para salvar
    F-->>E: Caminho selecionado
    E->>F: Salvar arquivo .json
    F-->>E: Confirmação de gravação
    E-->>U: Exibe mensagem "Backup exportado com sucesso"

````

>  ## RF15

## RF – Restauração de Dados

| Campo                | Descrição                                                                                                     |
|----------------------|-----------------------------------------------------------------------------------------------------------------|
| **Função**           | Restaurar todos os dados internos do aplicativo a partir de um arquivo de backup.                              |
| **Descrição**        | O sistema deverá permitir que o usuário selecione um arquivo `.json` válido e importe seu conteúdo, substituindo completamente os dados atuais por aqueles presentes no backup. |
| **Entradas**         | Arquivo `.json` previamente salvo, selecionado pelo usuário via FilePicker.                                      |
| **Origem**           | Ação disparada pelo usuário na *Interface de Configurações*, ao clicar em **"Restaurar Backup"**.                |
| **Saída**            | Banco de dados SQLite e SharedPreferences atualizados conforme as informações contidas no arquivo restaurado.   |
| **Destino**          | Armazenamento interno do aplicativo  tabelas SQLite e preferências locais (SharedPreferences).                |
| **Ação**             | 1. O usuário acessa *Configurações* e seleciona **"Restaurar Backup"**. <br>2. O sistema abre o seletor de arquivos. <br>3. O usuário escolhe um arquivo `.json`. <br>4. O sistema lê e valida a estrutura do JSON. <br>5. Caso válido, apaga todos os dados atuais do banco. <br>6. Insere os dados extraídos do backup nas tabelas correspondentes. <br>7. Restaura também as preferências do usuário. <br>8. Exibe mensagem de sucesso ou erro. |
| **Pré-condição**     | O arquivo fornecido deve ser válido, íntegro e compatível com a versão atual do banco.                          |
| **Pós-condição**     | O aplicativo passa a refletir exatamente o estado registrado no backup restaurado.                             |
| **Efeitos colaterais** | Substituição irreversível dos dados existentes — informações antigas serão perdidas permanentemente.          |


## Diagrama de Sequencia

`````mermaid

sequenceDiagram
    participant U as Usuario
    participant UI as ConfiguracoesUI
    participant FP as FilePicker
    participant DB as DatabaseHelper
    participant SH as Shared
    participant FS as Arquivo

    U->>UI: Toca em "Restaurar Backup"
    UI->>FP: pickFiles() com extensao .json
    FP-->>UI: Retorna caminho do arquivo
    
    UI->>FS: Ler conteudo do arquivo
    FS-->>UI: Conteudo JSON bruto

    UI->>DB: importarBackup(json)
    
    Note over DB: Valida JSON,<br/>estrutura, versao e campos obrigatorios
    DB->>SH: getInstance()
    SH-->>DB: prefs atual
    
    DB->>DB: Sobrescrever tabelas:<br/>usuarios, medicamentos,<br/>horarios, historico
    DB-->>UI: Confirma restauracao

    UI->>U: Exibe "Backup restaurado com sucesso"


`````


> ## RF16

## RF – Reinicialização do Aplicativo


| Campo              | Descrição                                                                 |
|--------------------|---------------------------------------------------------------------------|
| **Função**         | Apagar completamente todos os dados do aplicativo e retornar ao estado inicial. |
| **Descrição**      | O sistema deverá permitir a limpeza total dos dados do usuário, medicamentos, histórico e preferências, reiniciando o app como se estivesse sendo aberto pela primeira vez. |
| **Entradas**       | Confirmação explícita do usuário por meio de um popup modal solicitando a autorização para reiniciar o aplicativo. |
| **Origem**         | Ação iniciada pelo usuário na tela **Configurações → Gerenciamento → Reinicializar Aplicativo**. |
| **Saída**          | Aplicativo completamente reiniciado, sem qualquer dado anterior. |
| **Destino**        | Banco local SQLite e SharedPreferences, ambos totalmente limpos. |
| **Ação**           | 1. O usuário clicaem “Reinicializar Aplicativo”.<br>2. O sistema exibe um popup solicitando confirmação explícita.<br>3. Caso confirmado, apaga todas as tabelas do SQLite (usuários, medicamentos, tratamentos, doses confirmadas).<br>4. Limpa também todas as preferências do SharedPreferences (tema, onboarding, configurações).<br>5. Reinicia a navegação, redirecionando o usuário à tela inicial ou fluxo de onboarding.<br>6. Exibe mensagem informando que o processo foi concluído com sucesso. |
| **Pré-condição**   | Usuário deve confirmar conscientemente a ação (segurança). |
| **Pós-condição**   | O aplicativo retorna ao estado original, sem qualquer dado persistido. |
| **Efeitos colaterais** | **Perda total de dados.** Caso o usuário não tenha feito backup, não poderá recuperar informações apagadas. |



## Diagrama de Sequencia

````mermaid

sequenceDiagram
    participant U as Usuario
    participant UI as ConfiguracoesUI
    participant D as Dialog
    participant DB as DatabaseHelper
    participant SH as Shared
    participant NAV as Navigator

    U->>UI: Toca em "Reinicializar aplicativo"
    UI->>D: showDialog(confirmacao)
    D-->>UI: Usuario confirma (true)

    UI->>DB: resetDatabase()
    DB-->>UI: Banco de dados limpo

    UI->>SH: SharedPreferences.getInstance()
    SH-->>UI: prefs
    UI->>SH: prefs.clear()
    SH-->>UI: prefs limpos

    UI->>U: Mostra Snackbar "Aplicativo reiniciado"
    UI->>NAV: pushNamedAndRemoveUntil('/', false)
    NAV-->>U: Exibe tela de Onboarding


````


> ## RF17

## RF – Relatório de Consumo (Gráfico Tomados × Não Tomados)

| Campo              | Descrição                                                                 |
|--------------------|---------------------------------------------------------------------------|
| **Função**         | Exibir um relatório detalhado e visual sobre o histórico de doses tomadas pelo usuário. |
| **Descrição**      | O sistema deverá processar os registros de doses e apresentar ao usuário um gráfico de pizza, acompanhado de valores numéricos, representando a proporção entre doses tomadas e não tomadas em determinado período. |
| **Entradas**       | Dados extraídos da tabela `dose_confirmada`, filtrados por usuário e período. |
| **Origem**         | Banco de dados local (SQLite), especificamente a tabela de doses confirmadas e medicamentos associados. |
| **Saída**          | Gráfico de pizza, estatísticas de total de doses, listagem detalhada das doses e seus status. |
| **Destino**        | Interface dedicada à tela **Relatório**, exibida ao usuário. |
| **Ação**           | 1. O usuário navega até a opção “Relatório”.<br>2. O sistema carrega os usuários disponíveis e aplica o filtro selecionado (7 dias, 30 dias ou todos).<br>3. Atualiza automaticamente registros pendentes para “não tomado” conforme lógica interna.<br>4. Consulta o banco e contabiliza o total de doses tomadas e não tomadas.<br>5. Gera um gráfico de pizza via `fl_chart` exibindo as proporções.<br>6. Apresenta resumo numérico e lista detalhada de doses logo abaixo.<br>7. Atualiza a interface sempre que o usuário mudar filtros ou perfis. |
| **Pré-condição**   | Deve existir ao menos um registro na tabela `dose_confirmada`. |
| **Pós-condição**   | O usuário visualiza de forma clara seu nível de adesão ao tratamento ao longo do período selecionado. |
| **Efeitos colaterais** | Nenhum. |


## Diagrama de Sequencia

````mermaid

sequenceDiagram
    participant U as Usuario
    participant UI as RelatorioUI
    participant ST as EstadoRelatorio
    participant DB as DatabaseHelper
    participant SQ as SQLite

    Note over U,UI: Tela de Relatórios é aberta
    UI->>ST: initState()

    ST->>DB: getUsuarios()
    DB-->>ST: Lista de usuarios

    ST->>ST: Seleciona usuario padrao
    ST->>ST: _carregarRelatorio()

    Note over ST: Primeiro passo:<br/>marcarPendentesComoNaoTomados()
    ST->>DB: marcarPendentesComoNaoTomados()
    DB->>SQ: UPDATE pendentes
    SQ-->>DB: OK
    DB-->>ST: OK

    ST->>DB: rawQuery(filtroUsuario + filtroPeriodo)
    DB->>SQ: SELECT doses confirmadas + medicamentos
    SQ-->>DB: Retorna registros
    DB-->>ST: Retorna dados

    ST->>ST: Contar TOMADOS e NAO TOMADOS
    ST->>UI: Atualiza estado (_totalTomado, _totalNaoTomado)

    UI-->>U: Renderiza gráfico PieChart

    alt lista vazia
        UI-->>U: Exibe "Nenhum registro encontrado"
    else lista possui dados
        UI-->>U: Lista cards com status, medicamento e data
    end

````