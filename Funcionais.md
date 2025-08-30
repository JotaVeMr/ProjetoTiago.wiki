> ## RF01

<img width="553" height="372" alt="image" src="https://github.com/user-attachments/assets/70fcb5a7-961d-4de0-9063-3428861fd5fe" />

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

<img width="623" height="400" alt="image" src="https://github.com/user-attachments/assets/c489c279-1f19-4e95-a145-022cb6302ab5" />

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

<img width="630" height="415" alt="image" src="https://github.com/user-attachments/assets/edc40fa8-db51-459f-841c-31eaaa4c7745" />

## Diagrama de Sequencia

```mermaid

sequenceDiagram
    participant U as Usuário
    participant P as PaginaInicial (UI)
    participant E as EstadoPaginaInicial

    Note over U, P: Após a seleção de uma data (RF02) ou carregamento inicial (RF01).
    P->>E: O widget `ListView.builder` é construído.
    E->>E: _obterMedicamentosParaDiaSelecionado()
    Note over E: Filtra 'medicamentos' usando 'isSameDay'.
    E->>E: medicamentosParaDiaSelecionado.sort()
    Note over E: Ordena por data e hora.
    E->>P: constrói a lista de lembretes
    alt lista está vazia
        P-->>U: exibe "Nenhum medicamento agendado..."
    else lista não está vazia
        P-->>U: exibe a lista de `Card`s
    end

````

***

> ## RF04

<img width="582" height="489" alt="image" src="https://github.com/user-attachments/assets/1830f663-b140-467d-8fbb-2a451cac5f2e" />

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

> ## RF05 

<img width="605" height="405" alt="image" src="https://github.com/user-attachments/assets/52ad02be-dded-4342-804a-58f19e3f9a95" />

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

>  ## RF06

<img width="642" height="428" alt="image" src="https://github.com/user-attachments/assets/3ed68aa0-6e57-41cc-ab8f-221d513e7c31" />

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

