> ## RF01

<img width="495" height="412" alt="image" src="https://github.com/user-attachments/assets/61332488-ccce-417f-abbd-3632a4895a3f" />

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

<img width="554" height="482" alt="image" src="https://github.com/user-attachments/assets/06184aa8-5948-466d-a89b-5df824c55c28" />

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

<img width="521" height="543" alt="image" src="https://github.com/user-attachments/assets/6f94173a-3105-42e5-9b64-e1c9aafa25b3" />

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

<img width="539" height="493" alt="image" src="https://github.com/user-attachments/assets/288216c7-deb2-4445-b4f6-8736d9a2d21a" />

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

<img width="575" height="504" alt="image" src="https://github.com/user-attachments/assets/ef7b88df-f6e1-4899-b95f-0af7f276e658" />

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

<img width="549" height="510" alt="image" src="https://github.com/user-attachments/assets/91df5560-001a-427c-856c-4417e666e7fa" />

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

<img width="549" height="502" alt="image" src="https://github.com/user-attachments/assets/a49d2510-c08d-4be1-8836-1613c8476dfb" />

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

<img width="548" height="582" alt="image" src="https://github.com/user-attachments/assets/77c04df2-652a-4794-9bec-7339c9fd2bd2" />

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

<img width="512" height="574" alt="image" src="https://github.com/user-attachments/assets/7e355412-d50a-4e55-9045-c0986fd27488" />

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

<img width="548" height="464" alt="image" src="https://github.com/user-attachments/assets/24a69d43-b21e-498b-a894-33ef82df6a8e" />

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

<img width="547" height="472" alt="image" src="https://github.com/user-attachments/assets/10320a41-bd45-4678-9bc3-345830553028" />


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

<img width="547" height="528" alt="image" src="https://github.com/user-attachments/assets/c60ba254-5389-4545-850c-ee8f49e810e8" />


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

<img width="684" height="654" alt="image" src="https://github.com/user-attachments/assets/8a8f9c12-3c09-4f85-b26e-efb2fc63fc20" />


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