# 🔔 Notificação Dinâmica para Prestadores

## 📖 Visão geral

Esta funcionalidade permite configurar o envio de notificações aos prestadores aprovados de uma região quando uma **tarifa dinâmica** é criada.

As notificações têm como objetivo informar os prestadores sobre a existência de uma dinâmica em sua região, permitindo que eles consultem as condições e, quando aplicável, fiquem disponíveis para receber solicitações.

O envio pode ocorrer automaticamente quando uma dinâmica é criada por meio das cotações (sendo necessário estar ativo no menu "Tabela Dinâmica > Aviso aos Prestadores") ou manualmente (sendo necessário marcar a opção de "Notificação de Dinâmica" ao criar manualmente no menu "Tabela Dinâmica > Calculos").

---

## ⚙️ Aviso

Nesta seção são realizadas as configurações gerais do aviso de dinâmica, determinando se as notificações poderão ser enviadas e qual será o intervalo mínimo entre avisos para o mesmo prestador.

<img alt="image" src="https://github.com/user-attachments/assets/459ec4e0-4c09-4bff-8694-ccf8a801aae9" />


| Campo | Descrição |
| :--- | :--- |
| **Ativo** | Define se o envio de avisos de dinâmica está habilitado. Quando desativado, nenhum aviso será enviado, independentemente de a dinâmica ter sido criada automaticamente ou manualmente. |
| **Intervalo entre avisos (minutos)** | Define o tempo mínimo entre dois avisos enviados ao mesmo prestador. Quando preenchido com zero ou deixado vazio, não existe limite de intervalo. |

---

## 📱 Push e in-app

<img alt="image" src="https://github.com/user-attachments/assets/0003d397-8b45-4fb0-8cf4-a3ab6b22edc9" />

Nesta seção é possível configurar as notificações que serão apresentadas no aplicativo do prestador.

Existem dois tipos de notificação disponíveis:

- **Notificação push:** enviada para o celular do prestador (via push), permitindo que ele receba o aviso mesmo sem estar utilizando o aplicativo naquele momento. No Android, é necessário que o prestador utilize uma versão do aplicativo que já possua suporte à notificação de dinâmica (8.4.0 ou superior).

- **Notificação in-app:** apresentada por meio de uma janela dentro do aplicativo do prestador. A janela pode aparecer imediatamente, caso o aplicativo esteja aberto, ou na próxima abertura do aplicativo, enquanto a dinâmica ainda estiver válida.

> ATENÇÃO: Caso só esteja com a opção de "Push" ativo e o motorista estiver com o app aberto, ele não receberá notificação. Caso o IN-APP estiver ativo apresentará a notificação na tela do app, mesmo que esteja com o celular aberto (em corrida por exemplo).

### Título e mensagem

Para utilizar qualquer um dos dois tipos de notificação, é obrigatório preencher o **título** e a **mensagem**.

Os textos permitem utilizar variáveis que serão substituídas automaticamente pelas informações correspondentes à dinâmica no momento do envio.

**Variáveis disponíveis:**

| Variável | Informação apresentada |
| :--- | :--- |
| `{NomeApp}` | Nome do aplicativo. |
| `{Local}` | Bairro onde a dinâmica foi criada. |
| `{Fator}` | Fator da tarifa dinâmica, por exemplo, 1,5x. |
| `{Validade}` | Informação sobre a validade da dinâmica, por exemplo, até 18:30. |
| `{Regiao}` | Região relacionada à dinâmica. |

A tela também apresenta uma prévia da notificação utilizando valores fictícios, permitindo visualizar como o conteúdo será apresentado ao prestador.

### Configurações exclusivas do in-app

Além do título e da mensagem, a notificação in-app possui configurações adicionais:

- **Título In-App (da janela):** texto opcional apresentado na parte superior da janela exibida dentro do aplicativo.
- **Imagem:** permite adicionar uma imagem à notificação. São aceitos arquivos JPG ou PNG de até 2 MB. A imagem é enviada ao salvar a configuração.
- **Botão Ficar online:** Ao marcar essa opção a notificação In-App apresentará a opção do motorista ficar online, caso ele esteja offline.

<img alt="image" src="https://github.com/user-attachments/assets/dd1e9869-910a-4c14-8e86-e3740676b354" />
<img alt="image" src="https://github.com/user-attachments/assets/07158bb3-028d-4a67-baa5-1a6b9a737806" />


---

## 💬 WhatsApp

<img alt="image" src="https://github.com/user-attachments/assets/5f306759-3e22-4b03-811d-44491ef1a70a" />

Nesta seção é possível configurar o envio de notificações de dinâmica por **WhatsApp**, utilizando templates de mensagens previamente aprovados.

Essa opção somente estará disponível quando a integração estiver ativa em:

`Configurações → APIs/Integrações → WhatsApp → API WhatsApp`

A API WhatsApp precisa estar com o status **ATIVO**.

### Configuração do envio

Para habilitar o envio de notificações por WhatsApp:

1. Marque a opção **Utiliza WhatsApp**.
2. Selecione um dos templates disponíveis e aprovados.
3. Clique em **Carregar variáveis** para carregar os campos correspondentes ao template selecionado.
4. Configure os valores que serão utilizados no preenchimento das variáveis da mensagem.

A etiqueta apresentada junto ao nome do template identifica sua categoria.

### Variáveis do template

Os templates podem possuir variáveis identificadas por números, como `{{1}}`, `{{2}}`, `{{3}}` e assim por diante.

Essas variáveis representam informações que serão substituídas automaticamente no texto da mensagem durante o envio.

O sistema disponibiliza até **5 variáveis**, conforme a seguinte correspondência:

| Lista | Informação | Descrição |
| :---: | :--- | :--- |
| `1` | Nome App | Nome do aplicativo utilizado na plataforma. |
| `2` | Local da Dinâmica | Bairro, cidade ou região onde a dinâmica foi criada. |
| `3` | Fator da Dinâmica | Fator aplicado à tarifa dinâmica, por exemplo, 1,5x. |
| `4` | Validade da Dinâmica | Informação sobre o prazo de validade da dinâmica. |
| `5` | Nome da Região | Nome da região relacionada à dinâmica. |

**Exemplo de utilização:**

Considerando o seguinte texto de template:

`Central {{1}}! Alta demanda em {{2}}. Corridas com origem na região estão com tarifa dinâmica de {{3}} {{4}}. Para mais...`

Ao configurar as variáveis, o sistema substituirá cada identificação pelo respectivo valor.

Por exemplo:

| Variável | Valor configurado |
| :---: | :--- |
| `{{1}}` | DevMobility |
| `{{2}}` | Centro |
| `{{3}}` | 1,5x |
| `{{4}}` | Até 18:30 |

**Resultado da mensagem:**

> Central DevMobility! Alta demanda em Centro. Corridas com origem na região estão com tarifa dinâmica de 1,5x até 18:30. Para mais...

**Atenção (Painel Novo):** ao trocar o template selecionado, é necessário clicar novamente em **Carregar variáveis**, para que os campos sejam atualizados conforme as variáveis utilizadas pelo novo modelo.

Caso alguma variável obrigatória não possua valor no momento do envio, a mensagem de WhatsApp não será enviada.

### Aprovação do template

Os templates utilizados precisam permanecer **aprovados** para que possam ser utilizados no envio das notificações.

Caso o template anteriormente configurado deixe de estar aprovado, o sistema apresentará um aviso informando a necessidade de selecionar outro template para continuar utilizando o envio por WhatsApp.

Quando a opção **Utiliza WhatsApp** estiver desativada, o template selecionado e os valores das variáveis permanecem salvos, permitindo que a configuração seja mantida para uma utilização futura.

## ⚠️ Atenção

- Quando a opção **Ativo** estiver desabilitada, nenhum aviso de dinâmica será enviado.
- Com o "aviso ativo", é obrigatório manter pelo menos um canal de notificação habilitado.
- Para utilizar notificações push ou in-app, o título e a mensagem são obrigatórios.
- A notificação push no Android exige uma versão do aplicativo do prestador que possua suporte ao aviso de dinâmica. (8.4.0 ou superior).
- A imagem utilizada na notificação in-app deve estar no formato JPG ou PNG e possuir até 2 MB.
- O envio pelo WhatsApp depende da utilização de um template aprovado e da API da Marktel com WhatsApp configurada.
- Caso alguma variável do template de WhatsApp não possua valor no momento do envio, a mensagem não será enviada.
- O intervalo entre avisos controla o tempo mínimo entre notificações enviadas ao mesmo prestador. Quando estiver vazio ou configurado como zero, não haverá limite.