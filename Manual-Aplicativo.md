# Manual do Usuário – Aplicativo PharmSync

Bem-vindo ao **PharmSync**   
Este manual foi criado para ajudar você a usar o aplicativo de forma simples, explicando cada tela, os principais botões e alguns erros comuns que podem acontecer.

---

## 1. Tela de Boas-Vindas e Onboarding


>  Clique na imagem abaixo para assistir ao vídeo explicativo:

<a href="https://drive.google.com/file/d/1hCu5ARoywFDmKkC8ZvFu3G5ptiLPFFaw/view?usp=sharing" target="_blank">
  <img src="https://raw.githubusercontent.com/JotaVeMr/ProjetoTiago/main/imagens/Onboarding.png" width="300"/>
</a>



### Para que serve?

- Apresentar rapidamente o objetivo do PharmSync.
- Explicar, em poucas telas, como o app organiza seus medicamentos e lembretes.

### O que o usuário faz aqui?

- Desliza as telas para a esquerda/direita para ler os textos de introdução.
- No final, toca no botão para **continuar** e seguir para a configuração do perfil.

### Erros / dúvidas comuns

- **“O app abre sempre nessa tela de apresentação”**  
  Isso acontece quando o onboarding ainda não foi concluído. Basta avançar até o final para seguir.
- **“Quero ver de novo as explicações”**  
  Não há um botão direto para reabrir o onboarding, mas você pode ver essas explicações neste manual.

---

## 2. Tela de Cadastro de Perfil

>  Clique na imagem abaixo para assistir ao vídeo explicativo:

<a href="https://drive.google.com/file/d/18D2msxs2245fxrMoXYtssap5sh5cnrZv/view?usp=sharing"> <img src="https://raw.githubusercontent.com/JotaVeMr/ProjetoTiago/main/imagens/Configurar.png" width="300"/> </a>

### Para que serve?

- Registrar o **perfil do usuário/paciente** que vai usar o aplicativo.
- Pode ser usado para **um ou mais perfis** (por exemplo: você e alguém da família).

### Campos da tela

- **Nome** (obrigatório)  
- **Sobrenome** (opcional)  
- **Sexo** – Masculino, Feminino ou Outro  
- Botões:
  - **Cancelar** – limpa os campos.
  - **Salvar** – cria o perfil.
- Lista abaixo com **“Perfis cadastrados”**, mostrando todos os perfis já criados.

### Como usar

1. Digite o **Nome** e, se quiser, o **Sobrenome**.
2. Escolha o **Sexo** no campo de seleção.
3. Toque em **Salvar**.
4. O perfil é salvo, selecionado automaticamente e o app volta para a tela principal.

### Erros / dúvidas comuns

- **“Consigo entrar no app sem ter um perfil?”**  
  Não. Pelo fluxo atual, se não houver perfil cadastrado, o app leva você para essa tela até que um perfil seja criado.
- **“Apaguei todos os perfis e o app voltou para o início”**  
  Isso é o comportamento esperado. Sem perfis, é preciso cadastrar um novo para usar o app.

---

## 3. Tela Inicial (Home) – Calendário e Lista de Medicamentos

>  Clique na imagem abaixo para assistir ao vídeo explicativo:

<a href="https://drive.google.com/file/d/1k1I-9j2hbzIejq15vYXsUz38CBAVYnDD/view?usp=sharing"> <img src="https://raw.githubusercontent.com/JotaVeMr/ProjetoTiago/main/imagens/HomePage.png" width="300"/> </a>

### Para que serve?

- Mostrar de forma **rápida**:
  - O **calendário** de dias.
  - Os **medicamentos** daquele dia.
  - O **status** de cada medicamento (Tomado, Esquecido, Pendente).

### Principais elementos

- **Calendário (TableCalendar)** na parte superior.
- Dia selecionado em destaque.
- Lista de **medicamentos do dia** com:
  - Nome, tipo e dose.
  - Horário.
  - Período do tratamento (data início e fim).
  - Status: Tomado / Esquecido / Pendente.
- Menu de ações (⋮) em cada medicamento:
  - **Copiar** – copia um resumo do medicamento para a área de transferência.
  - **Compartilhar** – permite compartilhar o texto com outra pessoa (WhatsApp, e-mail etc.).
- Botão ('Adicionar novo medicamento') para **adicionar novo medicamento**.

### Como usar

1. Toque no **dia** no calendário para ver os medicamentos daquele dia.
2. Veja a lista de medicamentos logo abaixo do calendário.
3. Toque no cartão do medicamento para acessar as ações (marcar dose, editar etc. – conforme seu fluxo).
4. Use o botão de **adicionar** para incluir um novo medicamento (vai abrir a tela “Adicionar Medicamento”).

### Erros / dúvidas comuns

- **“Meu medicamento não aparece no dia certo”**  
  - Verifique se o período do tratamento (data de início e fim) está correto.
  - Confira também o horário e a data inicial na tela de edição.
- **“Aparece status Pendente mesmo sem eu marcar nada”**  
  Quando um horário passa e a dose não foi marcada como Tomada ou Esquecida, o sistema pode marcar automaticamente como **Pendente**.

---

## 4. Tela “Adicionar Medicamento”

>  Clique na imagem abaixo para assistir ao vídeo explicativo:

<a href="https://drive.google.com/file/d/1o-sv_M9SmXpb219dkUdKrdCHhlPdiTkd/view?usp=sharing"> <img src="https://raw.githubusercontent.com/JotaVeMr/ProjetoTiago/main/imagens/Tratamento.png" width="300"/> </a>

### Para que serve?

- Cadastrar um novo medicamento para o usuário selecionado.
- Definir dose, tipo, período do tratamento, horário e **opcionalmente tirar uma foto** do remédio.

### Campos da tela

- **Nome do Medicamento** (obrigatório).
- **Tipo** – Comprimido, Dose, Cápsula, Xarope.
- **Quantidade/Dosagem** (obrigatório) – exemplo: “1 comprimido”, “10 ml”.
- **Foto do medicamento (opcional)**:
  - Área com ícone de câmera.
  - Se o usuário tocar, abre a câmera para tirar foto do medicamento.
- **Início do Tratamento** – data inicial.
- **Fim do Tratamento** – data final.
- **Horário** – hora do dia em que o medicamento deve ser tomado.
- Botão **Adicionar Medicamento** ou **Salvar Alterações** (se estiver editando).

### Fluxo de cadastro

1. Preencha o **Nome** do medicamento.
2. Escolha o **Tipo**.
3. Informe a **Quantidade/Dosagem**.
4. (Opcional) Toque na área de **Foto** para tirar uma foto do medicamento.
5. Toque em **Início do Tratamento** para escolher a data inicial.
6. Toque em **Fim do Tratamento** para escolher a data final.
7. Toque em **Horário** para definir a hora em que o lembrete será disparado.
8. Ao salvar, o sistema pede o **tipo de notificação**:
   - *Não notificar* – não será criada notificação.
   - *No horário* – notificação exatamente no horário configurado.
9. O medicamento fica salvo no banco de dados e exibido na tela inicial na data/horário definidos.

### Erros / dúvidas comuns

- **“Não consigo salvar, aparece mensagem de erro”**  
  - Verifique se o **Nome** e a **Dose** foram preenchidos.  
- **“A data de fim não aceita uma data antes da data de início”**  
  Isso é intencional. O fim do tratamento não pode ser antes do início.
- **“Não quero mais receber aviso daquele medicamento”**  
  Edite o medicamento e escolha a opção de **não notificar** (dependendo de como você implementou o fluxo).

---

## 5. Tela de Relatórios

>  Clique na imagem abaixo para assistir ao vídeo explicativo:

<a href="https://drive.google.com/file/d/1b9fUhJeSNWyZSNtpBeMnGR5ewY9sZkZP/view?usp=sharing"> <img src="https://raw.githubusercontent.com/JotaVeMr/ProjetoTiago/main/imagens/Tema.png" width="300"/> </a>

### Para que serve?

- Mostrar um **resumo** das doses:
  - Tomadas.
  - Não tomadas (Esquecidas / Não Tomadas).
  - Pendentes.
- Ajudar no acompanhamento do tratamento e na análise da adesão do paciente.

### Conteúdo típico da tela

- Gráficos ou contadores com:
  - Total de doses **Tomadas**.
  - Total de doses **Não Tomadas**.
  - Total de doses **Pendentes**.
- Listagem de registros (opcional) com data/hora e status da dose.

### Como usar

1. Acesse o ícone de **Relatórios** na barra inferior.
2. Veja o resumo geral das doses.
3. Use essas informações para avaliar se o tratamento está sendo seguido corretamente.

### Erros / dúvidas comuns

- **“Os números não batem com o que eu lembro de ter tomado”**  
  - Certifique-se de marcar corretamente cada dose como **Tomada** ou **Esquecida**.
  - Lembre que o sistema pode registrar doses automaticamente como “Não Tomado”/“Pendente” se a hora passar sem confirmação, dependendo da lógica programada.

---

## 6. Tela de Configurações

>  Clique na imagem abaixo para assistir ao vídeo explicativo:

<a href="https://drive.google.com/file/d/1b9fUhJeSNWyZSNtpBeMnGR5ewY9sZkZP/view?usp=sharing"> <img src="https://raw.githubusercontent.com/JotaVeMr/ProjetoTiago/main/imagens/Tema.png" width="300"/> </a>

### Para que serve?

- Ajustar preferências gerais do aplicativo, como:
  - Tema (claro/escuro ou seguir sistema).
  - Opções de notificação.
  - Acesso a backup e restauração (dependendo da sua organização das telas).

### Opções comuns

- **Tema do aplicativo**:
  - **Seguir sistema** – o app usa o tema do próprio aparelho.
  - **Tema claro** – força modo claro.
  - **Tema escuro** – força modo escuro.
- (Opcional) **Testar notificação** – se você tiver colocado um botão de teste.
- Acessos para:
  - **Backup / Restauração de dados**.
  - Outras opções avançadas (se existirem).

### Como usar

1. Acesse a aba **Configurações** na navegação inferior.
2. Escolha o modo de **Tema** desejado.
3. Se mudar o tema, o app atualiza em tempo real.
4. Caso utilize a função de Backup/Restauração, siga as orientações da próxima seção.

### Erros / dúvidas comuns

- **“Mudei o tema e não voltou para o padrão do sistema depois do backup/reiniciar”**  
  O manual indica que:
  - Para voltar a seguir o sistema, selecione a opção **Seguir sistema** (caso disponível) ou escolha a opção equivalente na tela de configurações.
  - Se o professor estiver testando especificamente o comportamento após backup/reinício, verifique se a opção “seguir sistema” está marcada (e não tema fixo).

---

## 7. Backup e Restauração

>  Clique na imagem abaixo para assistir ao vídeo explicativo:

<a href="https://drive.google.com/file/d/1JhPHahb1HTXFBDaITr_1FVJM8XSulifj/view?usp=sharing"> <img src="https://raw.githubusercontent.com/JotaVeMr/ProjetoTiago/main/imagens/BackupRestaurar.png" width="300"/> </a>

### Para que serve?

- Permitir que o usuário:
  - **Salve** um backup dos dados (perfis, medicamentos, histórico, preferências).
  - **Restaure** esses dados depois (por exemplo, após trocar de aparelho ou reinstalar o app).

### O que é salvo no backup?

- Perfis cadastrados.
- Medicamentos e tratamentos.
- Doses confirmadas.
- Algumas configurações salvas em SharedPreferences (como tema, perfil selecionado etc.), conforme sua implementação.

### Como fazer backup

1. Vá até a tela de **Configurações** ou **Backup**.
2. Toque na opção **Exportar backup** (ou botão equivalente).
3. O app gera um arquivo (ex: `backup_pharmsync.json`) no armazenamento interno.
4. Opcionalmente, você pode enviar esse arquivo para o e-mail, nuvem etc.

### Como restaurar backup

1. Na mesma tela, escolha **Importar backup**.
2. Selecione o arquivo de backup gerado anteriormente.
3. Aguarde o término da restauração.
4. Feche e abra o app novamente, se necessário, para que todas as informações sejam recarregadas.

### Erros / dúvidas comuns

- **“Depois de restaurar, o tema não voltou ao padrão do sistema”**  
  - Confira na aba **Configurações** se a opção de **Tema** está definida como “Seguir sistema”.
- **“Perdi os dados mesmo fazendo backup”**  
  - Verifique se o arquivo usado na restauração é o mais recente.
  - Certifique-se de que o backup foi concluído antes de desinstalar o app.

---

## 8. Dicas Gerais de Uso

- Mantenha o **perfil correto** selecionado (caso use mais de um).
- Sempre que tomar ou esquecer um medicamento, atualize o **status** o quanto antes, para que os relatórios fiquem fiéis.
- Faça **backup periódico** se estiver usando o aplicativo de forma mais séria com muitos dados.
- Caso o aplicativo apresente comportamento estranho (como travar ou ficar em tela preta):
  - Feche e abra o app novamente.
  - Verifique se há atualizações pendentes.
  - Se o problema persistir, considere limpar dados ou reinstalar (lembrando de fazer backup antes).

---


