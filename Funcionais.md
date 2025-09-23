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

<img width="586" height="507" alt="image" src="https://github.com/user-attachments/assets/47d876f1-6e4c-4ea0-8699-a8b7ea4aa7e2" />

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

<img width="680" height="474" alt="image" src="https://github.com/user-attachments/assets/5517f6db-1369-40db-b666-39060a1e2904" />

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

<img width="719" height="487" alt="image" src="https://github.com/user-attachments/assets/d3617d24-48e0-425f-92fd-bd8fad3a3a40" />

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

<img width="515" height="483" alt="image" src="https://github.com/user-attachments/assets/1b54543d-1ccd-4fec-81d2-4d511f1c1362" />

##  Diagrama de Sequencia




>  ## RF07

<img width="516" height="491" alt="image" src="https://github.com/user-attachments/assets/51203c2d-3711-4e7e-9abc-d0614192916f" />

##  Diagrama de Sequencia





>  ## RF08

<img width="519" height="440" alt="image" src="https://github.com/user-attachments/assets/1649a080-f1da-4e03-9af8-231e2584b51b" />

##  Diagrama de Sequencia



>  ## RF09

<img width="517" height="507" alt="image" src="https://github.com/user-attachments/assets/8069b34e-06ee-4ba7-b29b-b7faa027ba42" />

##  Diagrama de Sequencia



>  ## RF10

<img width="517" height="500" alt="image" src="https://github.com/user-attachments/assets/677ad2c6-c25d-4c13-9fcb-d7c53aaca946" />

##  Diagrama de Sequencia


