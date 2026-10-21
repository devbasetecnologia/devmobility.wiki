# Template de Mensagem para Retenção

Nesse menu é possível cadastrar as mensagens que serão utilizadas na Retenção Automatizada de Clientes.

Essas mensagens podem ser enviadas por Push, SMS ou e-mail e são utilizadas para comunicar ao cliente sobre a promoção disponibilizada pela automação.

Abaixo você terá um passo a passo para realizar o cadastro.

---

# 1. Acessar o menu Template Mensagens

Para cadastrar uma mensagem, acesse o menu:

**Configurações → Template Mensagens**

Nessa tela será possível cadastrar e consultar as mensagens que poderão ser utilizadas na Retenção Automatizada.

<img alt="image" src="https://github.com/user-attachments/assets/961272ca-1b0f-4b72-8ab2-e9d8636e4253" />


---

# 2. Cadastrar uma mensagem

Ao acessar o menu, preencha os campos necessários para criar o template.

<img alt="image" src="https://github.com/user-attachments/assets/af1ae5e0-5a66-4928-9d8f-71842836e675" />


## 1- Mensagem ID

É o identificador interno da mensagem.

Esse campo é preenchido automaticamente pelo sistema.

## 2- Descrição

É o nome utilizado para identificar a mensagem no sistema.

Recomenda-se utilizar uma descrição que facilite a identificação da finalidade da mensagem.

Exemplos:
- Cadastro sem corrida
- Avaliação ruim de viagem
- Simulação sem solicitação

## 3- Assunto

Campo utilizado para informar o assunto da mensagem.

Por exemplo:

> Sua primeira viagem está esperando!

Preencha esse campo de acordo com a finalidade da comunicação.

## 4- Tipo Mensagem

Define o canal pelo qual a mensagem será enviada.

As opções disponíveis são:

- **E-mail:** mensagem enviada por e-mail.
- **Push:** notificação enviada ao aplicativo do cliente.
- **SMS:** mensagem de texto enviada ao cliente.

Selecione o tipo correspondente ao canal que será utilizado na retenção.

## 5- Conteúdo da mensagem

Nessa área é definido o texto que será enviado ao cliente.

O sistema disponibiliza duas abas:

- **HTML:** permite editar o conteúdo pelo editor visual.
- **Código:** permite visualizar ou editar diretamente o código da mensagem.

No conteúdo, você poderá inserir um texto personalizado e utilizar os códigos disponíveis para preencher automaticamente informações, como o cupom de desconto gerado para o cliente.

---

# 3. Utilizar os códigos da mensagem

Os códigos permitem que o sistema preencha automaticamente determinadas informações no momento do processamento da mensagem.

Por exemplo, ao utilizar `@Cupom`, o sistema substituirá esse código pelo cupom da promoção gerada para o cliente.

## 3.1. Códigos de cupom e desconto

| Código | Informação apresentada |
|---|---|
| `@Cupom` | Cupom da promoção gerada para o cliente. |
| `@CupomDelivery` | Cupom da promoção gerada para o cliente. |
| `@ValorDesconto` | Valor ou percentual do desconto, conforme a configuração do cupom. |
| `@PercentualDesconto` | Valor ou percentual do desconto, conforme a configuração do cupom. |
| `@Desconto` | Valor ou percentual do desconto, conforme a configuração do cupom. |
| `@ValidadeDias` | Validade do cupom em dias. |
| `@ValidadeHoras` | Validade do cupom em horas. |
| `@Usuario` | Nome do cliente. |

### Como funciona o desconto?

Os códigos `@ValorDesconto`, `@PercentualDesconto` e `@Desconto` utilizam o valor parametrizado no cupom.

- Quando o desconto for percentual, será apresentado o símbolo `%`. Exemplo: `10%`.
- Quando o desconto for um valor fixo, será apresentado o símbolo da moeda. Exemplo: `R$ 10,00`.

---

---

# 4. Configurar imagem na mensagem

Além do texto, também é possível configurar uma imagem para ser exibida na mensagem de retenção.

Essa configuração permite personalizar a comunicação com o cliente, utilizando imagens relacionadas à promoção ou ao objetivo da mensagem.

Na tela de configuração da Retenção Automatizada, após selecionar o template de Push, será possível visualizar os campos relacionados à mensagem e à configuração da imagem.

## 4.1. Como configurar a imagem

Na seção de imagem, estão disponíveis as seguintes opções:

- **Título:** campo utilizado para configurar o título exibido na mensagem.
- **Selecionar uma imagem:** permite escolher uma das imagens disponíveis no sistema.
- **Enviar uma imagem:** permite selecionar um arquivo do computador para utilizar na mensagem.

Ao escolher uma imagem disponível ou enviar um arquivo, ela poderá ser utilizada na apresentação da mensagem ao cliente.

A proporção recomendada para a imagem é de 512 x 288 pixels.

<img alt="image" src="https://github.com/user-attachments/assets/731b94e1-782a-4790-9a0d-475417eed58b" />


## 4.2. Como a mensagem aparece no aplicativo

A mensagem de retenção é exibida sobre a tela do aplicativo do cliente, apresentando o conteúdo configurado no template.

Quando uma imagem é utilizada, ela aparece na parte superior da mensagem, seguida pelo título e pelo texto.

O conteúdo pode apresentar informações dinâmicas, como nome do cliente, cupom de desconto, percentual de desconto e validade da promoção.

### Exemplo com imagem

Nesse exemplo, a mensagem apresenta uma imagem relacionada à promoção, seguida do título e das informações do cupom.

A imagem ajuda a destacar a comunicação e a chamar a atenção do cliente para a oferta.

<img alt="image" src="https://github.com/user-attachments/assets/6448364d-953c-4dfd-8f47-0a9671be8501" />


### Exemplo sem imagem

Também é possível apresentar a mensagem sem uma imagem.

Nesse caso, o aplicativo exibe o título e o texto da mensagem, incluindo as informações do cupom, sem a área visual da imagem.

A escolha entre utilizar ou não uma imagem dependerá da forma como você deseja apresentar a promoção ao cliente.

<img alt="image" src="https://github.com/user-attachments/assets/22b30eec-9936-4ffc-b507-cd400e77d30e" />


## 4.3. Exemplos de utilização

As imagens podem ser utilizadas para diferentes situações de retenção, como:

- Incentivar o cliente a realizar sua primeira corrida.
- Oferecer um desconto para clientes que não solicitaram uma viagem.
- Incentivar uma nova utilização do aplicativo.
- Divulgar uma promoção relacionada ao serviço de delivery.

Recomenda-se utilizar imagens relacionadas ao conteúdo da mensagem, para que o cliente consiga identificar facilmente a finalidade da oferta.

---

# 5. Exemplo de cadastro de mensagem

Imagine que você deseja enviar uma notificação para incentivar um cliente que realizou o cadastro no aplicativo, mas ainda não fez sua primeira corrida.

Nesse caso, podemos cadastrar a mensagem da seguinte forma:

<img alt="image" src="https://github.com/user-attachments/assets/9d5005ac-9eaa-43a6-b227-2ac11a5cab1c" />

### Conteúdo da mensagem

A mensagem poderá ser cadastrada com o seguinte texto:

> Aproveite seu cupom @Cupom de boas-vindas e faça sua primeira corrida com desconto.

Nesse exemplo, o código `@Cupom` será substituído pelo cupom da promoção gerada para o cliente.

Dessa forma, a mesma mensagem poderá ser utilizada para diferentes clientes, sem a necessidade de alterar manualmente o cupom.

---

# 6. Utilizar a mensagem na Retenção Automatizada

Após cadastrar o template, acesse:

**Gestão de Clientes → Automação Retenção**

Na configuração da retenção, localize a seção correspondente ao canal desejado.

- **Configuração por Push:** marque a opção Utiliza Push e selecione a mensagem no campo Mensagem Push Utilizar.
- **Configuração por SMS:** marque a opção Utiliza SMS e selecione a mensagem no campo Mensagem SMS Utilizar.
- **Configuração por e-Mail:** marque a opção Utiliza e-Mail e selecione a mensagem no campo Mensagem e-Mail Utilizar.

A mensagem ficará disponível para seleção conforme o tipo cadastrado.

> Importante: primeiro, cadastre a mensagem no menu Template Mensagens. Depois, selecione-a na configuração da Retenção Automatizada.

Para entender como configurar os gatilhos, as regras de envio e as promoções, consulte a wiki **CRM - Retenção automatizada de clientes**.

---

# 7. Antes de finalizar

Antes de concluir o cadastro, confira:

- [ ] A descrição identifica corretamente a finalidade da mensagem.
- [ ] O assunto está preenchido de acordo com a comunicação.
- [ ] O tipo de mensagem corresponde ao canal desejado.
- [ ] O conteúdo foi revisado.
- [ ] Os códigos dinâmicos foram escritos corretamente.
- [ ] Os dados de contato e os links utilizados estão configurados no sistema.