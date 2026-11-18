- [**Automação de Push Motorista**](#serviços-por-região)
  * [**Visão geral**](#gravar-serviço-por-região)
  * [**Como funciona?**](#detalhamento-dos-parâmetros)
- [**Configuração da Medição**](#serviços-por-região)
  * [**Medição**](#gravar-serviço-por-região)
  * [**Faixas de Horário**](#detalhamento-dos-parâmetros)
  * [**Push para os Motoristas**](#detalhamento-dos-parâmetros)
  * [**Mensagem do Push**](#detalhamento-dos-parâmetros)
- [**Medições de Demanda**](#serviços-por-região)
  * [**O que é?**](#gravar-serviço-por-região)


# 📲 Automação de Push Motorista

## 📖 Visão geral

A **Automação de Push** permite identificar regiões com alta demanda por corridas e enviar notificações aos motoristas que estão offline, incentivando-os a ficar online para atender às solicitações.

A identificação da alta demanda acontece durante as cotações de viagem, considerando a quantidade de solicitações realizadas por clientes em determinada região e a quantidade de motoristas livres nas proximidades.

Quando uma região apresenta alta demanda, o sistema pode:

- Exibir a área identificada no **mapa de calor do aplicativo do motorista**, juntamente com as zonas de tarifa dinâmica.
- Enviar uma **notificação push** aos motoristas offline próximos à região, desde que o envio esteja habilitado e não esteja em modo de simulação.

A funcionalidade depende da liberação do recurso pela DevBase para a plataforma. Após essa liberação, a plataforma deve habilitar sua utilização em **Configurações do sistema**.

<img alt="image" src="https://github.com/user-attachments/assets/e291daf8-5c76-4e06-9612-58f1f8a34743" />

As configurações de medição, horários, limites de envio e mensagens são realizadas no menu:

`Prestadores → Automação de push`

---

## ⚙️ Como funciona?

Quando um passageiro realiza uma **cotação de viagem** (Simulação), o sistema verifica a quantidade de clientes que solicitaram viagens nos últimos minutos e a quantidade de motoristas livres nas proximidades do local de origem.

Essa verificação considera o raio configurado para a medição e as condições definidas na faixa de horário correspondente.

Uma região é identificada com **alta demanda** quando as duas condições abaixo são atendidas:

1. A quantidade de clientes supera a quantidade de motoristas livres conforme o percentual de demanda configurado para a faixa de horário.
2. A quantidade de clientes atinge o mínimo exigido pela faixa de horário.

Quando as condições são atendidas, a alta demanda é registrada e passa a ser exibida no mapa de calor. Caso o envio de push esteja habilitado e fora do modo de simulação, os motoristas offline elegíveis também poderão receber a notificação.

- Mapa de Calor:

<img alt="image" src="https://github.com/user-attachments/assets/f46e0499-c1b7-48f2-9146-e4d44a629fff" />

---

- Notificação Push: 

<img alt="image" src="https://github.com/user-attachments/assets/50caa64f-6464-4079-b673-892002ad8ad5" />

---

- Notificação In-App:

<img alt="image" src="https://github.com/user-attachments/assets/aa0bb281-5e89-4a54-bb15-8e29a9529f23" />

---


### 📌 Regras de funcionamento

- Somente as situações identificadas como **alta demanda** são gravadas como medições.
- Enquanto uma alta demanda estiver válida, novas cotações na mesma área não realizam uma nova medição.
- Fora dos horários definidos nas faixas ativas, a região não é medida. Consequentemente, não haverá identificação de alta demanda, exibição no mapa de calor ou envio de push.
- A medição da demanda não altera o preço da corrida.

---

# 1️⃣ Configuração da Medição

Nesta tela são realizadas as configurações utilizadas para identificar regiões com alta demanda.

As configurações são realizadas por região e permitem definir os parâmetros de medição, os horários em que a verificação será executada, os limites de envio de push e as mensagens apresentadas aos motoristas.

### 📍 Configuração padrão

Além das configurações individuais por região, existe uma **configuração padrão do cliente**, que será utilizada pelas regiões que não possuem uma configuração própria.

O acesso e as permissões funcionam da seguinte maneira:

- **Usuário sem filial ou região vinculada:** pode criar ou alterar a configuração padrão do cliente.
- **Usuário com filial ou região vinculada:** visualiza e configura somente as regiões que atende.

A listagem apresenta as configurações cadastradas, indicando a quantidade de faixas de horário ativas e a situação do envio de push:

- **Desligado:** envio de push desabilitado.
- **Simulação:** realiza a medição e registra quantos motoristas receberiam o push, sem efetuar o envio.
- **Ligado:** envio de push habilitado.

---

## 📊 Medição

Esta seção define os parâmetros utilizados para identificar a alta demanda durante as cotações de viagem.

<img alt="image" src="https://github.com/user-attachments/assets/35d94ac1-2603-4ca9-a58a-ad37b0cc75ed" />

| Campo | Descrição |
| :--- | :--- |
| **Região** | Identifica a região à qual a configuração pertence. Também pode representar a configuração padrão do cliente. Após a criação, a região não pode ser alterada. |
| **Raio de verificação (km)** | Define o raio, em quilômetros, ao redor da origem da cotação utilizado para contabilizar as solicitações e os motoristas livres. Valores permitidos: 1 a 4 km. Padrão: 2 km. |
| **Janela (minutos)** | Define quantos minutos anteriores à cotação serão considerados na contagem de solicitações da região. Valores permitidos: 1 a 30 minutos. Padrão: 15 minutos. |
| **Duração (minutos)** | Define por quanto tempo a alta demanda permanecerá válida, incluindo sua exibição no mapa de calor e a validade do push relacionado à medição. Valores permitidos: 1 a 30 minutos. Padrão: 10 minutos. |
| **Raio de visão no mapa (km)** | Define a distância máxima, em quilômetros, a partir do motorista, para que as áreas de alta demanda sejam exibidas no mapa de calor. Valores permitidos: 1 a 15 km. Padrão: 5 km. |
| **Ativa** | Define se a configuração da região está habilitada para realizar medições. Uma configuração inativa não realiza medições, mesmo que exista uma configuração padrão do cliente. Para funcionar, uma configuração ativa precisa possuir pelo menos uma faixa de horário ativa. |

### 🧮 Entendendo os parâmetros de medição

A tela apresenta duas explicações dinâmicas, atualizadas conforme os valores são preenchidos:

- **Primeira explicação:** demonstra como será realizada a contagem de solicitações e motoristas livres, considerando o raio de verificação e a janela de tempo.
- **Segunda explicação:** demonstra por quanto tempo a alta demanda permanecerá válida e até qual distância os motoristas poderão visualizar a região no mapa de calor.

Essas explicações permitem compreender o comportamento da medição antes de salvar a configuração.

---

## 🕒 Faixas de Horário

<img alt="image" src="https://github.com/user-attachments/assets/811998c8-2e40-4039-a1ec-9aeea9d6ba72" />


As faixas de horário determinam **em quais dias e horários o sistema deverá realizar a verificação de alta demanda**, além de definir as condições necessárias para que uma região seja identificada como tal.

Cada faixa possui as seguintes configurações:

| Campo | Descrição |
| :--- | :--- |
| **Dias da semana** | Define em quais dias a faixa de horário será aplicada. |
| **Hora de início** | Define o horário em que a faixa começa a valer. |
| **Hora de fim** | Define o horário em que a faixa deixa de valer. |
| **Demanda (%)** | Define o percentual mínimo pelo qual a quantidade de clientes deve superar a quantidade de motoristas livres na área da cotação. |
| **Mínimo de clientes** | Define a quantidade mínima de clientes necessária para que a condição de alta demanda seja atendida. |
| **Ativa** | Permite habilitar ou desabilitar individualmente uma faixa de horário. |

### 📌 Exemplo de Funcionamento

Ao configurar a MEDIÇÃO com os seguintes parâmetros:
- **Raio de verificação (km)** = 4
- **Janela (min)** = 15
- **Duração (min)** = 10
- **Raio de visão no mapa (km)** = 5

Irá verificar a quantidade de solicitações criadas dentro de 4km (Raio de Verificação) dos últimos 15 minutos. Durante 10 minutos (Duração) será possível alertar os motoristas offline que possui alta demanda em um certo local.

Para a identificação de DEMANDA será necessário realizar a configuração da FAIXA DE HORÁRIO.

Nesta faixa é possível configurar além do horário e dias da semana o percentual de demanda, que compara a quantidade de clientes com a quantidade de motoristas livres na região da cotação, e não na cidade inteira.

Por exemplo:

- **0%:** a quantidade de clientes é igual à quantidade de motoristas livres. (1 cliente e 1 motorista online).
- **50%:** a quantidade de clientes é 50% maior que a quantidade de motoristas livres. (4 cliente e 2 motorista online).
- **200%:** a quantidade de clientes é três vezes maior que a quantidade de motoristas livres. (8 cliente e 2 motorista online).

A alta demanda somente será identificada quando as duas condições da faixa forem atendidas:

1. A quantidade de clientes atingir o percentual de demanda configurado.
2. A quantidade de clientes atingir o mínimo configurado.

**Exemplo de configuração:**

| Período | Demanda (%) |
| :--- | :---: |
| Durante o dia | 50% |
| Durante a madrugada | 200% |

Dessa forma, é possível estabelecer critérios diferentes conforme o comportamento esperado da demanda em cada período.

### 🌙 Faixas que atravessam a meia-noite

Quando o horário de fim for igual ou anterior ao horário de início, a faixa será considerada como uma faixa que atravessa a meia-noite.

Nesses casos, o sistema apresenta a indicação **(+1)** para identificar que o término ocorrerá no dia seguinte.

**Exemplo:**

Uma faixa configurada para segunda-feira, das 20:00 às 02:00, permanecerá válida até Terça às 02:00.
<img alt="image" src="https://github.com/user-attachments/assets/a2a6bd9e-c0e4-47d1-a731-99283ff021ab" />


Quando o horário de início e o horário de fim forem iguais, a faixa será considerada válida por **24 horas**.

### 🔄 Sobreposição de faixas

Caso existam duas ou mais faixas de horário sobrepostas, será considerada a faixa que possuir o **maior percentual de demanda**.

### ➕ Como cadastrar uma faixa?

Para adicionar uma nova faixa de horário:

1. Selecione os dias da semana desejados.
2. Informe o horário de início e de fim.
3. Defina o percentual de demanda.
4. Informe a quantidade mínima de clientes.
5. Clique em **Adicionar faixa**.

Após a inclusão, a faixa será apresentada na listagem.

Na listagem também é possível:

- Alterar o percentual de demanda.
- Alterar o mínimo de clientes.
- Ativar ou desativar uma faixa.
- Remover uma faixa cadastrada.

### 💡 Prévia das faixas

A tela apresenta explicações dinâmicas para facilitar a compreensão das configurações:

- **Faixas cadastradas:** cada faixa ativa apresenta uma explicação demonstrando as condições necessárias para identificar a alta demanda. Por exemplo, quantos clientes serão necessários considerando a existência de quatro motoristas livres.
- **Nova faixa:** abaixo dos campos de cadastro é apresentada uma prévia de como a faixa ficará configurada.

As explicações são atualizadas conforme os valores são preenchidos.

**Atenção:** adicionar ou remover uma faixa altera somente o rascunho da configuração na tela. As alterações somente serão gravadas após clicar em **Criar configuração** ou **Salvar alterações**.

---

## 📲 Push para os Motoristas

<img alt="image" src="https://github.com/user-attachments/assets/36db9748-d9b9-48ff-a382-3e218a7d359d" />


Nesta seção são configurados os parâmetros de envio das notificações push aos motoristas quando uma região é identificada com alta demanda.

| Campo | Descrição |
| :--- | :--- |
| **Enviar push na alta demanda** | Habilita ou desabilita o envio de notificações push. Quando desabilitado, a alta demanda continua sendo identificada e exibida no mapa de calor, mas não são enviados pushes. |
| **Simulação** | Quando habilitada, o sistema não envia notificações. A medição registra quantos motoristas receberiam o push caso o envio estivesse ativo. Recomenda-se desabilitar a simulação quando os números estiverem calibrados. |
| **Máximo de motoristas** | Define a quantidade máxima de motoristas que receberão o push para cada alta demanda. A seleção ocorre do motorista mais próximo para o mais distante. Padrão: 20. |
| **Raio dos motoristas (km)** | Define a distância máxima entre o motorista e o centro da área de alta demanda para que ele possa receber a notificação. Padrão: 5 km. |
| **Localização recente (horas)** | Define o tempo máximo desde a última localização registrada do motorista para que ele seja considerado elegível ao recebimento do push. Valores permitidos: 1 a 24 horas. Padrão: 24 horas. |
| **Pushes por motorista por dia** | Define a quantidade máxima de notificações de alta demanda que o mesmo motorista poderá receber por dia, considerando todas as regiões. Padrão: 2. |
| **Intervalo por motorista (minutos)** | Define o tempo mínimo entre dois pushes enviados ao mesmo motorista. Quando configurado como zero, não existe intervalo mínimo. Padrão: 120 minutos. |

### 👤 Quais motoristas podem receber o push?

Para receber a notificação, o motorista precisa atender a todas as condições abaixo:

- Estar aprovado na plataforma.
- Estar offline.
- Possuir o aplicativo instalado.
- Pertencer à região da configuração.
- Possuir serviço aprovado.
- Estar dentro do raio configurado para o envio.
- Atender aos limites de localização recente e frequência de notificações.

A seleção respeita o limite máximo de motoristas configurado, priorizando aqueles que estão mais próximos do centro da alta demanda.

---

## 💬 Mensagem do Push

<img alt="image" src="https://github.com/user-attachments/assets/e0cea011-a42b-484d-91ed-5eea0e3c43c7" />

Nesta seção é possível configurar o conteúdo das notificações enviadas aos motoristas.

É possível definir o título, a mensagem e o formato de apresentação da notificação, utilizando **push, in-app ou ambos**.

### Tipos de notificação

| Tipo | Descrição |
| :--- | :--- |
| **Push** | Notificação apresentada no celular do motorista. Quando utilizado, o título e a mensagem são obrigatórios. |
| **In-app** | Janela apresentada dentro do aplicativo do motorista. Quando utilizado isoladamente, o título e a mensagem são opcionais, sendo possível configurar somente uma imagem. |
| **Push e in-app** | Permite enviar os dois formatos de notificação. Basta deixar marcado ambas as flags. |

- Notificação Push: 

<img alt="image" src="https://github.com/user-attachments/assets/50caa64f-6464-4079-b673-892002ad8ad5" />

---

- Notificação In-App:

<img alt="image" src="https://github.com/user-attachments/assets/aa0bb281-5e89-4a54-bb15-8e29a9529f23" />


### Configurações do in-app

A notificação in-app permite utilizar uma imagem para apresentar o aviso ao motorista. Assim como é possível configurar um Texto e Titulo separado para a Notificação In-App ao marcar a flag de "**Personalizar título e mensagem do in-app**".

- **Imagem:** permite adicionar uma imagem no formato JPG ou PNG, com tamanho máximo de 2 MB.
- **Personalizar título e mensagem do in-app:** quando utilizado em conjunto com o push, permite definir um título e uma mensagem próprios para a janela apresentada dentro do aplicativo.

Quando o in-app for utilizado isoladamente, é possível configurar somente a imagem, sem obrigatoriedade de título e mensagem.

### Variáveis da mensagem

O título, a mensagem e os textos personalizados do in-app permitem utilizar variáveis que serão substituídas automaticamente pelas informações correspondentes à alta demanda.

As variáveis disponíveis são:

| Variável | Informação apresentada |
| :--- | :--- |
| `{NomeApp}` | Nome do aplicativo. |
| `{Local}` | Bairro onde a alta demanda foi identificada. |
| `{Regiao}` | Nome da região relacionada à alta demanda. |
| `{Validade}` | Horário até o qual a alta demanda permanecerá válida. |
| `{Distancia}` | Distância entre o motorista e a área de alta demanda. |
| `{Solicitacoes}` | Informação referente às solicitações da região. |

Após salvar a configuração ou adicionar uma faixa, a tela apresenta um exemplo da notificação utilizando valores fictícios, permitindo visualizar como o conteúdo será apresentado ao motorista.

---

## 💾 Gravação das Configurações

As alterações realizadas na tela são mantidas inicialmente como um rascunho.

Os botões **Adicionar faixa** e **Remover** permitem apenas incluir ou retirar faixas da configuração que está sendo editada. Essas ações não gravam as alterações imediatamente.

Para efetivar as modificações, é necessário utilizar a ação correspondente:

- **Criar configuração:** utilizada para cadastrar uma nova configuração.
- **Salvar alterações:** utilizada para gravar modificações em uma configuração existente.

# 2️⃣ Medições de Demanda

## 📖 O que é?

Neste menu é possível consultar as medições de alta demanda registradas pelo sistema durante as cotações de viagem.

As informações permitem acompanhar quando e onde foram identificadas situações de alta demanda, verificar a quantidade de solicitações e motoristas disponíveis, além de consultar o resultado do processamento dos pushes.

A tela é destinada à **consulta das medições**, não permitindo alterar os registros apresentados.

As medições ficam armazenadas por até **7 dias**.

## 🔎 Filtros

Ao acessar a tela, são apresentadas inicialmente as medições realizadas no dia atual.

Para consultar outros registros, é possível utilizar os seguintes filtros:

| Filtro | Descrição |
| :--- | :--- |
| **De** | Define a data inicial do período que será consultado. |
| **Até** | Define a data final do período que será consultado. |
| **Região** | Permite filtrar as medições de acordo com a região desejada. |
| **Razão mínima** | Disponível na aba Medições, permite filtrar os registros conforme a razão mínima de demanda. |

**Atenção:** o período de consulta não pode ultrapassar 7 dias, pois esse é o prazo de armazenamento das medições.

---

## 📋 Medições

<img alt="image" src="https://github.com/user-attachments/assets/bd74bfd1-b2ee-4d7c-80ec-22a7a4bc52a5" />


Apresenta uma linha para cada medição de alta demanda registrada pelo sistema, organizadas da mais recente para a mais antiga.

Cada registro reúne informações sobre a região, o local da cotação, as solicitações identificadas, a quantidade de motoristas disponíveis e o resultado do processamento do push.

### Informações apresentadas

| Informação | Descrição |
| :--- | :--- |
| **Região** | Região relacionada à medição. |
| **Local** | Local de origem da cotação que gerou a medição. A opção **Ver no mapa** abre o Google Maps com a localização do ponto da cotação. |
| **Raio** | Raio utilizado na verificação da demanda. |
| **Solicitações** | Quantidade de solicitações consideradas na medição. |
| **Não atendidas** | Quantidade de solicitações não atendidas. |
| **Motoristas livres** | Quantidade de motoristas livres identificados na área. |
| **Fila** | Informação referente à fila de solicitações. |
| **Maior espera** | Maior tempo de espera identificado na medição. |
| **Tempo médio de aceite** | Tempo médio de aceite considerado na medição. |
| **Razão** | Relação calculada entre clientes e motoristas livres na área. |
| **Clientes** | Quantidade de clientes considerada na medição. |
| **Razão mínima** | Percentual mínimo de demanda exigido pela faixa de horário aplicada. |
| **Resultado do push** | Situação do processamento da notificação. |
| **Motoristas que receberam** | Quantidade de motoristas que receberam o push ou que receberiam caso estivesse em simulação. |

### 📲 Resultado do Push

O campo de resultado do push permite identificar o que aconteceu durante o processamento da notificação.

| Status | Significado |
| :--- | :--- |
| **Pendente** | Push aguardando processamento. |
| **Enviado** | Push enviado. |
| **Simulado** | O sistema realizou a simulação, sem efetuar o envio. |
| **Push desligado** | O envio de push estava desabilitado na configuração. |
| **Erro** | Ocorreu um erro durante o processamento do push. |
| **Sem motorista** | Não foi identificado motorista elegível para receber a notificação. |

### 📌 Observação sobre medições antigas

As medições registradas antes da implementação das faixas de horário possuem um comportamento diferente na apresentação dos dados.

Nesses registros:

- A razão representa a quantidade de solicitações em relação à quantidade de motoristas livres.
- As colunas introduzidas com as faixas de horário permanecem vazias.

---

## 📊 Resumo por Hora

<img alt="image" src="https://github.com/user-attachments/assets/b5b33e58-c9f7-4d46-840e-6f08837bbaba" />


Esta aba apresenta um resumo das medições agrupadas por **região e hora do dia**.

O objetivo é facilitar a identificação dos períodos em que existe maior concentração de solicitações e menor disponibilidade de motoristas.

São apresentados indicadores como:

| Informação | Descrição |
| :--- | :--- |
| **Região** | Região à qual as medições pertencem. |
| **Hora do dia** | Horário em que as medições foram realizadas. |
| **Quantidade de medições** | Total de medições registradas naquele período. |
| **Solicitações** | Quantidade de solicitações identificadas. |
| **Razão média** | Média da razão de demanda registrada no período. |
| **Razão máxima** | Maior razão de demanda identificada no período. |
| **Fila máxima** | Maior fila registrada no período. |
| **Maior espera** | Maior tempo de espera identificado no período. |

Essas informações ajudam a identificar os horários em que costuma ocorrer falta de motoristas e servem como referência para ajustar as **faixas de horário**, os percentuais de demanda e os mínimos de clientes na Configuração da Medição.

---

## ⚠️ Atenção

- A funcionalidade depende da liberação do recurso pela DevBase e da habilitação pela plataforma.
- A medição considera somente cotações de viagem.
- Fora dos horários definidos nas faixas ativas, não são realizadas medições.
- A configuração de uma região inativa impede a medição daquela região, mesmo quando existe uma configuração padrão.
- Uma configuração ativa precisa possuir pelo menos uma faixa de horário ativa.
- Enquanto uma alta demanda estiver válida, novas cotações na mesma área não realizam uma nova medição.
- O modo de simulação não envia notificações, apenas registra quantos motoristas receberiam o push.
- Os limites de quantidade diária e intervalo entre pushes são aplicados por motorista, considerando todas as regiões.
- As alterações nas faixas somente são gravadas ao criar a configuração ou salvar as alterações.
- A exclusão de uma configuração regional faz com que a região utilize a configuração padrão, caso exista.
- As medições ficam disponíveis para consulta por até 7 dias.
- Usuários com filial ou região vinculada visualizam somente as medições das regiões que atendem.
