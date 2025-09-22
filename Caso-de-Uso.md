### **Este diagrama de caso de uso** representa as principais interações do Usuário com o sistema de gerenciamento de medicamentos. Ele ilustra as funcionalidades essenciais do aplicativo.

***


<img width="864" height="619" alt="image" src="https://github.com/user-attachments/assets/13e8b877-473d-4255-b323-d2a186a3cb28" />

````mermaid



flowchart TB
  %% Atores
  U[["👤 Usuário"]]
  A[["🛠️ Administrador"]]

  %% Casos de uso (elipses)
  UC01(("Selecionar<br/>data no calendário"))
  UC02(("Exibir agenda<br/>de medicamentos"))
  UC03(("Cadastrar<br/>medicamentos"))
  UC04(("Editar/Excluir<br/>medicamento"))
  UC05(("Confirmar dose<br/>tomada"))
  UC06(("Marcar dose<br/>como esquecida"))
  UC07(("Atualização automática<br/>de Pendente"))
  UC08(("Trocar perfil"))
  UC09(("Gerenciar perfis"))
  UC10(("Remover perfil"))
  UC11(("Incluir no histórico"))
  UC12(("Autenticação local<br/>(PIN)"))
  UC09a(("Cadastrar perfil"))
  UC09b(("Editar perfil"))
  UC09c(("Definir/alterar PIN"))
  UC08a(("Selecionar perfil ativo"))

  %% Ligações ator -> caso
  U --> UC01
  U --> UC02
  U --> UC03
  U --> UC04
  U --> UC05
  U --> UC06
  U --> UC07
  U --> UC08
  U --> UC09

  A --> UC10

  %% includes (tracejado)
  UC05 -.-> UC11
  UC06 -.-> UC11
  UC10 -.-> UC12
  UC09 -.-> UC09a
  UC09 -.-> UC09b
  UC09 -.-> UC09c
  UC08 -.-> UC08a
  UC02 -.-> UC01

  %% estilos (opcional)
  classDef actor fill:#f8f8f8,stroke:#bbb,color:#222;
  classDef usecase fill:#fff,stroke:#888,color:#111;

  class U,A actor;
  class UC01,UC02,UC03,UC04,UC05,UC06,UC07,UC08,UC09,UC10,UC11,UC12,UC09a,UC09b,UC09c,UC08a usecase;


````

