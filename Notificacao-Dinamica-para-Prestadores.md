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
- **Botão Ficar online:** Ao marcar essa opção a notificação In-App apresentará a opção do motorista ficar online.

**Atenção:** como a dinâmica também pode ser interessante para prestadores que já estão online, recomenda-se manter a opção **Ficar online** desativada quando o objetivo for alcançar esses prestadores.

<img alt="image" src="https://github.com/user-attachments/assets/dd1e9869-910a-4c14-8e86-e3740676b354" />
<img alt="image" src="https://github.com/user-attachments/assets/07158bb3-028d-4a67-baa5-1a6b9a737806" />


---

## 💬 WhatsApp

<img alt="image" src="https://github.com/user-attachments/assets/8d92dcab-2b62-4f7f-a788-1759d66ff508" />

Nesta seção é possível configurar o envio de notificações de dinâmica por WhatsApp.

Para utilizar esse canal, é necessário marcar a opção **Enviar WhatsApp** e selecionar um template aprovado para o envio das mensagens.

A etiqueta apresentada junto ao template identifica sua categoria, que determina o custo associado ao envio.

### Configuração do template

Após selecionar o template desejado, é necessário configurar os valores que serão utilizados para preencher as variáveis da mensagem.

Ao trocar o template selecionado, clique em **Carregar variáveis** para atualizar os campos de preenchimento de acordo com o novo modelo.

**Atenção:** caso alguma variável obrigatória não possua valor no momento do envio, a mensagem de WhatsApp não será enviada.

### Aprovação do template

Os templates utilizados precisam estar aprovados.

Caso o template anteriormente configurado deixe de estar aprovado, o sistema apresentará um aviso informando a necessidade de selecionar outro template para continuar utilizando o envio por WhatsApp.

Quando a opção **Enviar WhatsApp** estiver desativada, o template selecionado e os valores das variáveis permanecem salvos, permitindo que a configuração seja mantida para uma utilização futura.

---

## ⚠️ Atenção

- Quando a opção **Ativo** estiver desabilitada, nenhum aviso de dinâmica será enviado.
- Com o aviso ativo, é obrigatório manter pelo menos um canal de notificação habilitado.
- Para utilizar notificações push ou in-app, o título e a mensagem são obrigatórios.
- A notificação push no Android exige uma versão do aplicativo do prestador que possua suporte ao aviso de dinâmica.
- A imagem utilizada na notificação in-app deve estar no formato JPG ou PNG e possuir até 2 MB.
- O envio pelo WhatsApp depende da utilização de um template aprovado.
- Caso alguma variável do template de WhatsApp não possua valor no momento do envio, a mensagem não será enviada.
- O intervalo entre avisos controla o tempo mínimo entre notificações enviadas ao mesmo prestador. Quando estiver vazio ou configurado como zero, não haverá limite.